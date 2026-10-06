```
# Deleting the Saga: How Distributed SQL and a Modular Monolith Removed Cross-Region Compensation

## Introduction

Your onboarding flow is split across two regions, and every time it spans the boundary you pay a tax: `try`, `confirm`, `cancel`, an outbox, a retry daemon, and a reconciliation job that runs forever. The moment you ship cross-region writes on top of per-region MongoDB replica sets, distributed consistency becomes an application problem — and application problems never stay solved. They become headcount.

This article walks through a working Proof of Concept for a bank's customer data management (CDM) platform. The thesis: **when the database is natively distributed, the application can stop pretending to be one.** A two-region CockroachDB cluster plus a Spring Modulith monolith turns a cross-domain onboarding from a Saga into a single `@Transactional` method. The PoC backs that thesis with a scenario suite that drives the running application over real HTTP against a real cluster — no mocks, no in-memory database.

Concretely: **a customer is mastered in the UK and takes out an HK-issued product holding.** Old model: three UK writes plus one HK write, orchestrated as a Saga with compensation handlers and a reconciler. This model: one `POST /api/onboarding/cross-region`, one transaction, one commit, and no cleanup path at all.

One clarification up front — the monolith is a *deployment* choice, not the source of the guarantee. The cross-region atomicity comes from the database; you could keep microservices and still delete the Saga. Spring Modulith is how this PoC chose to remove the process-layer orchestration, not a prerequisite for the guarantee.

By the end you'll know how to reason about three consistency patterns, how to migrate a document store off MongoDB without a cutover window, and where the performance and complexity trade-offs actually sit.

## Solution Overview

### The problem

The gap is structural. Core domains (Party, Relationship, Contact Point) are mastered in the UK; Product Holding is mastered in the HK market. One customer onboarding touches both. With a MongoDB replica set deployed per region, no transaction can span UK and HK, so the application manufactures cross-region atomicity itself: Saga/TCC orchestration, idempotency keys, compensation handlers, outbox tables, and a reconciliation loop for every composite operation. Those are two variants of one idea — a choreographed *Saga* compensates after the fact, while *TCC* writes tentative state up front and confirms or cancels it — both rooted in the same cause: no transaction could span the two regions.

### The solution in three capabilities

The PoC removes that machinery with three capabilities:

1. **Geo-partitioned distributed SQL as the transactional core.** Rows are homed per region with `REGIONAL BY ROW` — a CockroachDB locality that adds an implicit `crdb_region` column deciding which region owns a row and its replicas. The engine then commits across regions via Raft consensus, the protocol that coordinates those commits. Atomicity stops being a feature the application implements and becomes a property of the storage layer.

2. **A modular monolith instead of a three-layer service mesh.** Experience, process, and system layers collapse into one Spring Modulith deployable of eight modules — five bounded contexts (party, relationship, contact point, product holding, onboarding), a shared kernel, plus the migration and read-model modules. The process-layer orchestrator is deleted outright; its replacement is an in-process method call inside one SQL transaction.

3. **Consistency as a menu, not a hammer.** The PoC distinguishes three patterns and proves that choosing between them is a *database* concern: region-local ACID (A), cross-region ACID (B), and write-local/read-global eventual consistency (C) for the Customer-360 view.

The result: the multi-hop orchestrated dance collapses into one operation the database commits atomically.

### The architecture on one page

One deployment, two regions, eight modules. The only thing crossing the region boundary is Raft coordination for Pattern B transactions — never application code, and never a compensation handler.

**Architecture diagram prompt (Nano Banana / Google Gemini image generation):**

```
Design a single-panel, left-to-right architecture infographic on a pure white background, drawn
as a flat vector diagram with thin one-pixel outlines, rounded rectangles, a muted corporate
palette, and legible sans-serif labels rendered crisply and spelled exactly as quoted. The
canvas is 16:9 widescreen with generous whitespace and one obvious left-to-right reading
direction. Arrange the content as four columns.

Column one, at the far left: a single rounded rectangle labelled "Client / Cucumber E2E".

Column two, middle-left: two rounded rectangles stacked vertically, the upper one labelled
"OnboardingController" and the lower one labelled "OnboardingService @Transactional". A solid
arrow labelled "HTTP JSON" runs from column one into "OnboardingController", and a solid arrow
labelled "in-process" runs straight down from "OnboardingController" into the
"OnboardingService @Transactional" box.

Column three: four rounded rectangles stacked vertically and evenly spaced, labelled from top to
bottom "PartyService", "RelationshipService", "ContactPointService", and
"ProductHoldingService". Four short solid arrows fan out from "OnboardingService @Transactional"
into the left edge of these four boxes.

Column four, at the right: two database cylinders stacked vertically, the upper one labelled
"CockroachDB region uk" and the lower one labelled "CockroachDB region hk", enclosed in one
gently shaded vertical band that shows they are a single distributed database. A horizontal
double-headed line labelled "Raft consensus" joins the two cylinders. From the top three service
boxes, arrows point right into "CockroachDB region uk" and share the single label
"SQL crdb_region = uk"; from the bottom service box, one arrow points right into the
"CockroachDB region hk" cylinder labelled "SQL crdb_region = hk".

Still in column four, below "CockroachDB region hk", place a smaller cylinder labelled
"customer_360 projection", reached by a dashed arrow labelled "async projector"; below that
cylinder place a rounded rectangle labelled "ReadModelService", reached from the projection
cylinder by a solid arrow labelled "single-row read".

At the bottom left, beneath "Client / Cucumber E2E", add one more rounded rectangle labelled
"Legacy MongoDB" with a long dashed arrow that curves below the main diagram and enters
"OnboardingService @Transactional" from underneath, carrying the label
"backfill / dual-write / change-stream".

Use solid arrows for synchronous calls and database writes, and dashed arrows for the asynchronous
projection and the migration path. Add a bold title across the top reading
"One deployment, two regions, eight modules", and a slim caption strip along the bottom reading
"Only Raft coordination crosses the region boundary — never application code, never a compensation handler".
Render no other text.
```

*Generate at 16:9 with Nano Banana — Google's Gemini 2.5 Flash Image model, in the Gemini app or Google AI Studio — then drop the PNG in where the architecture diagram belongs. It shares the flat-vector house style of the pattern panels below. This diagram carries twelve labels, so if any come back garbled, regenerate with Nano Banana Pro (Gemini 3 Pro Image), which holds dense text more reliably.*

## The Three Consistency Patterns, Illustrated

Not every operation needs the same guarantee. The PoC proves that choosing between these three is a *database* concern, not an application one.

| Pattern | Consistency | Residency | Latency | Typical use |
| --- | --- | --- | --- | --- |
| **A — region-local ACID** | Strong within a region | Preserved by geo-partitioning | Local | Maintain Party / Relationship / Contact Point (UK) or Product Holding (HK) |
| **B — cross-region ACID** | Strong globally, SERIALIZABLE | Preserved (data stays partitioned; only coordination crosses) | Elevated | Onboarding that atomically creates a UK party and an HK product holding |
| **C — write-local / read-global** | Eventual across regions | Preserved | Local writes, async reads | Customer-360 view spanning UK and HK |

The table's real lesson is allocation. **Pattern A is the default** — every row lands in one region, the commit path never leaves the boundary, and there is no coordination penalty; most writes should be A. **Pattern B is the scarce resource** — data stays partitioned, only coordination crosses via Raft, so it is reserved for the minority of operations that genuinely need global atomicity. **Pattern C trades a little staleness for locality** — writes touch the source tables as normal, a projector (a changefeed consumer in production) maintains the denormalised `customer_360` view, and reads never pay a cross-region join.

### Diagram prompts

*Paste each prompt into Nano Banana — Google's Gemini 2.5 Flash Image model, available in the Gemini app and in Google AI Studio. Nano Banana reads a prompt as a design brief, not as a pile of keywords, so each one below is written as prose: it names the exact text to draw inside double quotes, describes a 16:9 widescreen layout in plain words, and states the style positively ("a pure white background" instead of "no background texture"). Do not append Midjourney flags — the model renders 16:9 natively from the description. Generate one pattern per turn, then refine conversationally by asking for a single change (for example, "make the HK box a warmer amber"). If the labels in the output come back garbled, switch to Nano Banana Pro (Gemini 3 Pro Image), which holds dense text more reliably than the Flash model. Every prompt below assumes this shared house style:*

```
A flat vector infographic for a technical article, drawn on a pure white background with
thin one-pixel outlines and a muted corporate palette. The canvas is a clean 16:9 widescreen
layout with generous whitespace, balanced margins, and one obvious reading direction.
Labels are set in a legible sans-serif at a single consistent size, rendered crisply and
spelled exactly as quoted. Shapes are simple rounded rectangles joined by clean arrows,
with flat solid fills; there are no people, no photography, no decorative gradients, no
glow, and no drop shadows.
```

**Pattern A — region-local ACID** *(accent: steel blue and slate grey):*

```
Design a single-panel technical infographic titled "Pattern A — Region-Local ACID". At the
top centre sits a small steel-blue rounded rectangle labelled "OnboardingService
@Transactional". A single solid arrow points straight down from it into one large slate-grey
rounded rectangle that fills the lower two-thirds of the frame and is labelled "Region: UK".
Inside that region box, three table-shaped rounded rectangles are stacked vertically,
labelled "party", "relationship", and "contact_point". A short dashed loop arrow connects
those three tables to one another inside the region box, showing that the transaction never
leaves it. Across the bottom of the frame runs a slim caption strip reading "Pattern A —
Region-Local ACID: no cross-region traffic on the commit path". Keep the steel-blue accent
for the service box and the slate-grey accent for the region, and render no other text.
```

**Pattern B — cross-region ACID** *(accent: steel blue for UK, warm amber for HK):*

```
Design a single-panel technical infographic titled "Pattern B — Cross-Region ACID". Two
large rounded rectangles sit side by side and fill the lower two-thirds of the frame: the
left one is steel blue and labelled "Region: UK", holding three stacked table-shaped boxes
labelled "party", "relationship", and "contact_point"; the right one is warm amber and
labelled "Region: HK", holding one table-shaped box labelled "product_holding". Above the
two regions, centred, sits a small rounded rectangle labelled "OnboardingService
@Transactional". A single bold arrow runs from that service box down to a point between the
two regions and then splits left and right to touch both region boxes; it carries the label
"one SERIALIZABLE transaction". In the vertical gap between the two region boxes, draw a
horizontal double-headed line labelled "Raft consensus". Across the bottom of the frame runs
a slim caption strip reading "Pattern B — Cross-Region ACID: data stays partitioned,
coordination crosses". Render no other text.
```

**Pattern C — write-local / read-global** *(accent: steel blue, warm amber, sage green for the projection):*

```
Design a single-panel technical infographic titled "Pattern C — Write-Local / Read-Global".
Divide the 16:9 frame into two zones. On the left, two rounded rectangles are stacked
vertically: the upper one is steel blue and labelled "Region: UK", holding three small
source-table boxes labelled "party", "relationship", and "contact_point"; the lower one is
warm amber and labelled "Region: HK", holding one source-table box labelled
"product_holding". On the right stands a tall sage-green rounded rectangle labelled
"customer_360 (denormalised)", set apart from the two regions as its own projection column.
A solid arrow labelled "write path" enters from the left edge and points into both region
boxes. Between the regions and the projection column, place a small rounded rectangle
labelled "Projector (changefeed consumer)" with a dashed arrow pointing right into
"customer_360"; from "customer_360" a second dashed arrow labelled "read path" points right
into a small rounded rectangle labelled "ReadModelService" at the right edge. Across the
bottom of the frame runs a slim caption strip reading "Pattern C — Write-Local / Read-Global:
reads hit the projection, never a cross-region join". Use solid arrows for the write path
and dashed arrows for projection and reads, and render no other text.
```

## Architecture Walkthrough

Each feature below serves the thesis directly, in the same shape: product value, engineering mechanism, implementation snapshot. Seven features, in three strands — atomicity (1–2), residency (3–4), and the reads-and-boundaries that keep the rest cheap (5–7). Each names the part of the flow above it exercises.

### 1. Cross-Region Onboarding as One `@Transactional` Method

*In the flow: the single `C` transaction fanning out to `D`–`G` and committing across `H` and `I`.*

If the engine can commit across regions, the application never needs `try`/`confirm`/`cancel`, outbox tables, or a reconciler.

**🎯 Product Value:** A customer can be mastered in the UK and given an HK-issued product holding in a single atomic step. If anything fails, there is no partial customer — so there is no "cleanup" ticket, no support queue, and no data-fix script.

**⚙️ Engineering Mechanism:** `OnboardingService` replaces the deleted process layer. It calls the owning modules *in-process* and delegates atomicity to the database. `onboardCrossRegion` reuses `onboardUkLocal` (three UK writes) and adds the HK product holding in the same transaction.

**💻 Implementation Snapshot:**

```java
@Transactional
public OnboardingOutcome onboardCrossRegion(OnboardingCommand request) {
    OnboardingOutcome uk = onboardUkLocal(request);           // party, relationship, contact_point -> uk
    UUID productHoldingId = productHoldingService.createProductHolding(
            uk.partyId(), request.productType(), request.accountNumber(), request.market());
    return new OnboardingOutcome(
            uk.partyId(), uk.relationshipId(), uk.contactPointId(), productHoldingId, "B_CROSS_REGION");
}
```

There is no `catch` block here. There is nothing to catch.

**What became of TCC?** Each piece of the old pattern maps onto something the engine now does natively:

| Old TCC / Saga piece | What replaces it |
| --- | --- |
| `Try` — write tentative, reserved state | the write itself, inside `@Transactional` |
| `Confirm` — finalize the tentative write | the database **commit** |
| `Cancel` — undo the tentative write | the database **rollback** (Feature 2) |
| Orchestrator / process layer | `OnboardingService` — an in-process method call |
| Outbox table + retry daemon | nothing to enqueue — one transaction, no async hop |
| Reconciliation loop | nothing to reconcile — no partial state ever exists |

The heart of it is *tentative state*: TCC's `Try` phase exists only because a participant might later have to be undone. When the commit is atomic and rollback is the engine's job, there is no "later" — so there is nothing to reserve, confirm, or cancel.

### 2. Rollback Is the Database's Job, Not the Application's

*In the flow: the same `C → {D, E, F, G}` unit of work, aborted before `H` and `I` can commit.*

Atomicity only matters if it survives failure — so the proof is the rollback.

**🎯 Product Value:** Failure handling becomes a non-feature. The compliance story — "no orphaned customer records" — is guaranteed by the engine rather than audited after the fact.

**⚙️ Engineering Mechanism:** The negative test writes UK and HK rows, then throws. The exception propagates out of the `@Transactional` boundary and the engine aborts the whole unit of work. `GlobalExceptionHandler` notes the ordering explicitly: by the time the HTTP handler runs, the transaction has already aborted.

**💻 Implementation Snapshot:**

```java
@Transactional
public void onboardCrossRegionWithFailure(OnboardingCommand request) {
    onboardCrossRegion(request);
    throw new IllegalStateException(
            "Simulated downstream failure after cross-region writes; expect a full rollback");
}
```

The controller proves it by comparing residency snapshots before and after: `"rolledBack": true`.

### 3. Region Pinning Is Visible in the Code

*In the flow: the adapter behind each of `D`–`G`, and the region each one pins to.*

Residency is a regulatory requirement, so it has to be visible at the point of every write and machine-checked — not asserted in a policy document.

**🎯 Product Value:** Data residency is non-negotiable for regulated customer data. Making the region column explicit at every insert turns a regulatory requirement into a code-review signal.

**⚙️ Engineering Mechanism:** Each adapter pins its home region as a constant — `JdbcPartyRepository` pins `uk`, `JdbcProductHoldingRepository` pins `hk` — and the value travels as a named parameter in hand-written SQL.

**💻 Implementation Snapshot:**

```java
// JdbcPartyRepository — UK-mastered golden record
private static final Region HOME_REGION = Region.UK;

jdbc.update("""
        INSERT INTO party (id, party_type, legal_name, master_region, crdb_region)
        VALUES (:id, :partyType, :legalName, :masterRegion, :crdbRegion)
        """, params);

// JdbcProductHoldingRepository — market data is homed in the market region
private static final Region HOME_REGION = Region.HK;
```

That one-line difference between the two adapters is precisely what makes onboarding span regions.

### 4. Residency Is Asserted, Not Assumed

*In the flow: the rows behind `H` and `I`, audited per region.*

Residency is only meaningful if it can be audited.

**🎯 Product Value:** An auditor can ask "where does this customer's data physically live?" and get a machine-checked answer, not an architecture diagram.

**⚙️ Engineering Mechanism:** `GET /api/residency` aggregates per-region row counts from each module. The end-to-end suite checks residency twice — logically through `crdb_region` on every row, and physically through per-region `voter_constraints` pinning voting replicas to the home region.

**💻 Implementation Snapshot:**

```java
public Map<Region, Long> countsByRegion() {
    Map<Region, Long> counts = new EnumMap<>(Region.class);
    jdbc.query("SELECT crdb_region::string AS region, count(*) AS total FROM party GROUP BY crdb_region", rs -> {
        Region region = Region.fromSqlName(rs.getString("region"));
        if (region != null) counts.put(region, rs.getLong("total"));
    });
    return counts;
}
```

### 5. An Eventually-Consistent Customer-360, Decoupled from the Write Path

*In the flow: `I → J` (the projector) and `J → K` (the single-row read).*

Customer-360 is a read requirement; serving it from the write model would pay a cross-region join on every request.

**🎯 Product Value:** A cross-region 360 view without paying cross-region ACID — or a four-table cross-region join — on every read. Reads hit a single denormalised row.

**⚙️ Engineering Mechanism:** This is CQRS: the write path (source tables) and read path (one flat projection) are separate models, enforced at compile time by an ArchUnit rule. `ReadModelService` maintains `customer_360` *outside* the write transaction — the write path never touches it — and `project()` sweeps all parties, upserting one flat row each.

**💻 Implementation Snapshot:**

```java
public int project() {
    int projected = 0;
    for (PartyRow party : partyService.listParties(PROJECTION_LIMIT)) {
        projection.upsert(build(party));
        projected++;
    }
    lastRun = Instant.now().toString();
    return projected;
}
```

The E2E scenario asserts the view returns 404 immediately after a write, then converges once the projector runs — eventual consistency, proven rather than asserted.

### 6. MongoDB Migration with a Measurable Zero Gap

*In the flow: `L` feeding `C` through backfill, dual-write and change-stream reconciliation.*

Moving the customer master is a separate, riskier problem than designing its target, and it cannot take a read outage.

**🎯 Product Value:** Moving the customer master off MongoDB with no read downtime, no freeze window, and a single number — the migration gap — that must read zero before cutover.

**⚙️ Engineering Mechanism:** `MigrationService` implements three idempotent phases: a backfill sweep, a strangler dual-write, and change-stream reconciliation using a persisted resume token. (A change stream is MongoDB's ordered feed of writes; the token lets the migrator resume where it left off after a restart.) A full sweep always follows, so convergence never depends on the stream being up.

**💻 Implementation Snapshot:**

```java
public MigrationGap gap() {
    long legacyCount = scoped(legacy.findAll()).size();
    long customerCount = partyService.countByLegalNamePrefix(PREFIX);
    return new MigrationGap(legacyCount, customerCount, legacyCount - customerCount, lastMechanism);
}
```

`gap()` is a proxy — legacy count minus customer prefix count, not proof that no in-flight write is momentarily unrepresented during the sweep. The idempotent replay is what closes that residue.

### 7. Boundaries Enforced by the Build, Not by Convention

*In the flow: a build-time guarantee over every node `C`–`K`.*

A modular monolith stays modular only if the build refuses to compile a boundary violation.

**🎯 Product Value:** A modular monolith that cannot decay into a big ball of mud. The safety that microservices supposedly provide — enforced isolation — is restored without the network hops.

**⚙️ Engineering Mechanism:** Two fitness functions guard the architecture. Spring Modulith's `ApplicationModules.verify()` fails the build on any `internal`-package reach or dependency cycle; nine ArchUnit rules pin hexagonal layering, CQRS separation, and DTO naming.

**💻 Implementation Snapshot:**

```java
@Test
void moduleBoundariesAreRespected() {
    MODULES.verify();   // fails on internal-package reach or cycles
}

@Test
void writePathDoesNotDependOnTheReadModel() {
    ArchRule rule = noClasses()
            .that().resideInAnyPackage("io.forest.cdm.party..", "io.forest.cdm.relationship..",
                                       "io.forest.cdm.contactpoint..", "io.forest.cdm.productholding..",
                                       "io.forest.cdm.onboarding..", "io.forest.cdm.migration..")
            .should().dependOnClassesThat().resideInAPackage("io.forest.cdm.readmodel..");
    rule.check(PRODUCTION_CLASSES);
}
```

### Coda — Compensation Is Deleted by Construction

Taken together, the seven features add up to one deletion:

**🎯 Product Value:** The compliance and cost argument in one line: there is no `/try`, `/confirm`, or `/cancel` endpoint, and no `saga` or `outbox` table, anywhere. That is entire classes of code, tests, and operational runbooks that no longer exist.

**⚙️ Engineering Mechanism:** A dedicated E2E scenario (`@PoC-M`) asserts the endpoints return 404 and no saga/outbox table exists. The schema (`docker/init-db.sql`) contains only the four domain tables and the `customer_360` projection.

## How It Works End-to-End

**Inputs:** a single `OnboardingCommand` record drives every flow. Its eight fields are `legalName`, `partyType`, `market`, `lineOfBusiness`, `contactPointType`, `contactPointValue`, `productType`, and `accountNumber`. The same request fans out to a region-local or cross-region transaction purely by which modules it touches.

**Processing logic (Pattern B, ordered):** the request reaches `OnboardingController.onboardCrossRegion`, which calls `OnboardingService.onboardCrossRegion` and opens a `@Transactional` unit of work. Inside it, `partyService.createParty` inserts a Party row with `crdb_region = 'uk'`, and `relationshipService` and `contactPointService` insert their rows in `uk` too. Finally `productHoldingService.createProductHolding` calls `partyService.requirePartyExists` — referential integrity *inside* the transaction — then inserts with `crdb_region = 'hk'`. Spring commits; CockroachDB coordinates the two regions under `SERIALIZABLE` and returns.

**Outputs:** `OnboardingOutcome` — `partyId`, `relationshipId`, `contactPointId`, `productHoldingId`, and the `pattern` tag (`A_REGION_LOCAL` or `B_CROSS_REGION`); the negative test returns `rolledBack: true` plus before/after `ResidencySnapshot` maps.

**Failure contracts:** domain failures extend one `CdmDomainException` base and map to HTTP 422 via one `GlobalExceptionHandler`; a quorum-loss commit (scenario B4, in the validation matrix below) surfaces as HTTP 500 with no partial write observable.

## Validation

The correctness half of the hypothesis is proven by running code; the performance half is explicitly *not*, and the repo does not blur that line. `mvn verify -Pe2e` runs the scenario suite against a real two-region CockroachDB cluster over real HTTP — no mocks, no in-memory database, and the same `docker/init-db.sql` the manual path uses, so the schema cannot drift.

The executed suite (A1, A2, B1–B4, R1, M, J — 13 scenarios, 0 failures) proves:

| Scenario | What it proves |
| --- | --- |
| A1 | Three UK tables commit in one region-local transaction |
| A2 | An HK product holding commits locally; an unknown party is rejected without writing |
| M | No `/try`/`confirm`/`cancel`, no saga/outbox table |
| B1 | Cross-domain + cross-region commit is one transaction |
| B2 | Failure rolls back the whole transaction |
| B3 | Concurrent writers are serialised |
| B4 | Region quorum loss aborts atomically, then recovers |
| R1 | Residency holds (logical + physical replica placement) |
| J | The full front-to-back journey reads consistently across UK and US |

A separate build-only layer runs 20 tests — Spring Modulith `verify()`, nine ArchUnit rules, and service tests through hand-written fake ports, with no mocking framework and no Spring context. The migration (MIG) and read-model (RM) scenarios are implemented and wired into the suite; they are not part of the executed set above.

**What is not claimed.** Latency is deliberately not asserted here: with every node on one host there is no realistic inter-region hop, and no three-layer baseline exists to compare against — see *Trade-Offs*. Per-PoC evidence (scenarios, timings, module coverage) is written to `target/poc-reports/` rather than restated here.

## Trade-Offs

Two questions decide whether this architecture pays for itself: what it costs at runtime, and what it costs to build and operate.

### Performance

**Cross-region commit is a budgeted cost, not a surprise.** ADR-004 states the rule plainly: a cross-region commit costs *at least one extra network round trip*, and that must be budgeted rather than wished away. That is the whole reason Pattern A and Pattern B are separate — you pay the round trip only where atomicity is genuinely required, and every other operation pays nothing for the geography it doesn't touch.

**The numbers on hand are not a budget.** The repo records ~16–24 ms for Pattern A and ~18–45 ms for Pattern B on a single host. Those ranges overlap, so they are not a meaningful comparison — every node shared one kernel, collapsing the inter-region latency Pattern B is designed to absorb. The assertion "cross-region costs more than region-local" exists but is gated behind `-Dcdm.e2e.assertLatency=true` for genuinely separated regions. **The correctness half of the hypothesis is proven; the performance half is not, because no three-layer baseline and no geographically separated cluster have been measured.**

**SERIALIZABLE is the strongest isolation, chosen deliberately.** Spring's `TransactionTemplate` leaves isolation at `DEFAULT`, so every `@Transactional` method runs under CockroachDB's `SERIALIZABLE` default — where the cost surfaces as *retries under contention* rather than lock waits, with zero serialisation logic in the application. There is no silent downgrade anywhere in the config; revisit only if write throughput becomes the binding constraint.

**The read path is engineered to avoid the expensive join.** A Customer-360 read that joined `party`, `relationship`, `contact_point`, and `product_holding` would pay the cross-region penalty on *every* request; `ReadModelService` instead projects them into one region-local `customer_360` row, paying the staleness cost once. Operational levers exist but are modest — a Hikari pool capped at 8 connections with a 30-second `query-timeout`, and schema owned by cluster bootstrap (`docker/init-db.sql`) so drift is impossible. Those are hygiene, not tuning; tuning is out of scope.

**Bottom line for performance:** treat cross-region ACID as a scarce resource, meter it with `-Dcdm.e2e.assertLatency=true` on separated regions, and route everything that can tolerate eventual consistency into Pattern C. Until a geographically separated cluster is measured, quote correctness with confidence and latency with a caveat.

### Complexity

The most common objection is that this architecture "just moves complexity around." It does — and the direction of the move is the entire value proposition.

**What disappears is the dominant cost.** The compensation machinery named in the problem statement is not a one-time build cost; it is a permanent, cross-cutting tax on every composite feature, with its own failure modes (poison messages, missed retries, stuck sagas). The PoC deletes it, and `m_no_saga.feature` asserts as a test that the endpoints return 404 and no saga/outbox table exists.

**What appears is operational database capability.** The replacement complexity is the skill of running a distributed SQL engine: Raft quorums, geo-partitioning, survival goals, and replica placement. It is real and new, but it is a *platform-level* concern owned once, not a *feature-level* concern re-implemented per operation. The repo surfaced two findings a programme team would otherwise hit late: a two-region database cannot set `SURVIVAL GOAL = REGION`, and in-region replica placement needs at least three nodes per region.

**Two patterns to reason about instead of one.** Pattern A vs B demands a judgement at each write: does this operation *really* need global atomicity? It is easy to get wrong in either direction — paying for cross-region ACID where it isn't needed, or hiding a genuine atomicity requirement inside a "local" path. The mitigation is the residency proof and the scenario matrix: the choice is visible in code and asserted by tests, not left to folklore.

**Explicit SQL is a deliberate trade.** ADR-003 chose hand-written SQL over JPA precisely so region pinning stays visible at every insert; the cost is manual statement maintenance and no ORM for large schemas, accepted because the query surface is small and the team owns SQL fluency, with Spring Data JDBC named as the fallback if the statement count grows. The migration is a similar trade: dual-write plus change-stream reconciliation plus an idempotent sweep is more moving parts than a big-bang cutover, but ADR-005 chose it because the alternative's risk (downtime, hard-to-unwind failure, no rollback once writes resume) is unacceptable for a customer master — and the complexity is bounded, because the gap is a single number that must read zero and every phase is idempotent.

**Boundary enforcement replaces network enforcement.** Microservices buy isolation with network hops; this monolith buys it with Spring Modulith's `verify()` plus nine ArchUnit rules — a compile-time and test-time guarantee instead of a runtime one, cheaper to enforce but valid only while one team owns the domain end to end and independent deployment is not required. Break that assumption and the architecture breaks with it.

**Net assessment:** for this workload, the ledger is a net reduction. The permanent compensation tax disappears, the operational capability is owned once at the platform level, and the residual per-operation decisions — A vs B, read-model staleness — are made explicit and machine-checked rather than implicit and fragile.

### Limitations

**Stated plainly in the repo.** All six nodes share one kernel, so inter-region latency is not realistic; only quorum loss is fault-injected (crash-during-commit-retry, clock skew, and asymmetric partition are not). The epistemic limits are stated too: the PoC runs under CockroachDB's `SERIALIZABLE` default but does not separately verify the stronger *strict serializable* guarantee, and it observes Raft's *effect* — atomic cross-region commit, clean quorum-loss abort — without directly observing the protocol itself. Coverage is 92.7–100% line, a hygiene indicator rather than a correctness claim, with residual branches enumerated in `target/poc-reports/` rather than papered over.

## Where This Fits

The pattern fits any enterprise where regulated customer data is mastered across geographies and composite operations must span them.

- **Banking / financial services** — the PoC's own domain: cross-border onboarding, KYC, and product holding where residency and atomicity are both mandatory.
- **Insurance** — the canonical adjacent fit: a policy issued in one market against a customer mastered in another — the same UK-party / HK-product-holding asymmetry, one transaction.
- **Telecommunications** — customer, subscription, and device records homed per country, with cross-country porting as an atomic operation.
- **Retail / loyalty** — a global profile with region-mastered order and entitlement data, plus a denormalised 360 for reads.
- **Any regulated multi-region master-data store** — wherever "where does this row physically live?" is an audit question rather than an implementation detail.

## Closing Notes

The trade-offs are real and the repo names them: a modular monolith trades independent deployment for one deploy cycle (one team must own the customer domain end to end), and a two-region topology cannot survive a whole-region loss without a Raft quorum outside the region — so you either accept `ZONE` survival, add a residency-safe third region holding no customer data, or run two independent clusters.

The design principle that survives all of it: **pay for cross-region ACID only where atomicity is genuinely required.** Customer-360 is a read requirement, so it belongs to Pattern C, not Pattern B. If you are about to write a Saga for a composite operation that spans regions, stop and ask whether the database could just *be* distributed instead.

## Appendix — Hero Image Prompt

**Combined hero image (triptych):**

```
A single 16:9 widescreen infographic made of three equal-width panels arranged left to
right on a pure white background, in the flat vector style described above. Each panel is a
self-contained mini-diagram with a bold heading across its top and a slim caption strip
along its bottom. Left panel, headed "A — Region-Local ACID": a small steel-blue service box
labelled "OnboardingService @Transactional" above one slate-grey region box labelled
"Region: UK" that holds three stacked table boxes labelled "party", "relationship", and
"contact_point", with a single solid arrow dropping into the region and a short dashed loop
arrow among the three tables. Centre panel, headed "B — Cross-Region ACID": a steel-blue
region box labelled "Region: UK" and a warm amber region box labelled "Region: HK" side by
side, joined by one bold arrow labelled "one SERIALIZABLE transaction" and a horizontal
double-headed line labelled "Raft consensus", with a small service box labelled
"OnboardingService @Transactional" above them. Right panel, headed "C — Write-Local /
Read-Global": a steel-blue "Region: UK" box stacked above a warm amber "Region: HK" box on
the left, feeding a dashed arrow through a box labelled "Projector (changefeed consumer)"
into one tall sage-green box labelled "customer_360 (denormalised)" on the right, with a
separate dashed arrow labelled "read path" leaving it. Keep all three panels the same width,
use one palette and one line weight across them, and render no text beyond the headings,
labels, and captions described above.
```

```