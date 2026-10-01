# PoC 2 — Native Distributed SQL and the Modular Monolith

> **Status:** Draft for review · **Owner:** Platform Architecture
> **Source PoC.** `47_NativeDistributedSQL` — article, `architecture.md`, ADR-001…006.
> **Context.** `00-baseline/` (the as-is CDM platform), `02-adrs/` and `03-patterns/` (the drafted response), `05-validation/` (the validation specs this PoC fulfils).

## 1. Goals

Prove that when the database is **natively distributed**, the application can stop manufacturing cross-region atomicity:

- A **cross-domain and cross-region** customer operation commits as **one atomic unit** with **no application-level compensation** (no Saga/TCC/outbox).
- **Data residency is preserved** while cross-region atomicity is achieved.
- The customer master can **migrate off MongoDB with no read downtime** and a measurable zero gap.
- Reads can be **write-local / read-global**, decoupled from the write path — replacing "one consistency model everywhere" with an explicit allocation menu.

## 2. Objectives and outcome

The PoC isolates the *atomicity* axis. Each objective is proven by running code or explicitly flagged as unproven.

| # | Objective (hypothesis) | Outcome |
| --- | --- | --- |
| O1 | A cross-domain *and* cross-region onboarding commits as one transaction with no compensation handler. | ✅ B1 |
| O2 | Failure after the cross-region writes rolls the whole unit of work back (engine's job). | ✅ B2 |
| O3 | Residency holds — UK rows on UK nodes, HK rows on HK nodes, logically and physically. | ✅ R1 |
| O4 | Concurrent writers for the same key cannot both commit. | ✅ B3 |
| O5 | Region quorum loss aborts atomically (no orphaned partial customer) and the cluster recovers. | ✅ B4 |
| O6 | The customer-360 view can be eventually consistent and decoupled from the write path. | 🟡 RM — implemented, pending run |
| O7 | MongoDB → distributed SQL migration converges to a zero gap, no read downtime, idempotently. | 🟡 MIG — implemented, pending run |
| O8 | No Saga/TCC/outbox machinery remains (no `/try`/`confirm`/`cancel`, no saga/outbox table). | ✅ M |

**Outcome.** The native distributed SQL suite (`mvn verify -Pe2e`) ran the 13-scenario set (A1, A2, B1–B4, R1, M, J) against a real two-region CockroachDB cluster: **0 failures**. **Correctness is proven; performance is not** — every node ran on a single host, so inter-region latency is unrealistic and no three-layer baseline exists to compare against.

## 3. Key functionalities, high-level implementation details and outcome

### 3.1 Key functionalities

Seven features carry the thesis:

1. **Cross-region onboarding as one `@Transactional` method.** `OnboardingService` replaces the deleted process layer; it calls the owning modules in-process and delegates atomicity to the database. There is no `catch` block — nothing to catch.
2. **Rollback is the database's job.** The negative test writes UK and HK rows, then throws; the exception propagates out of the boundary and the engine aborts the whole unit of work (`"rolledBack": true`).
3. **Region pinning is visible in the code.** Each adapter pins its home region as a constant; the value travels as a named parameter in hand-written SQL.
4. **Residency is asserted, not assumed.** `GET /api/residency` aggregates per-region row counts; the suite checks residency logically (`crdb_region` on every row) and physically (per-region `voter_constraints`).
5. **An eventually-consistent customer-360, decoupled from the write path.** CQRS: the write path and one flat projection are separate models, enforced at compile time by an ArchUnit rule; the E2E scenario asserts the view is 404 immediately after a write, then converges once the projector runs.
6. **MongoDB migration with a measurable zero gap.** `MigrationService` runs three idempotent phases — backfill sweep, strangler dual-write, change-stream reconciliation (persisted resume token) — always followed by a full sweep, so convergence never depends on the stream being up.
7. **Boundaries enforced by the build.** Spring Modulith `ApplicationModules.verify()` fails the build on any `internal`-package reach or dependency cycle; nine ArchUnit rules pin hexagonal layering, CQRS separation, and DTO naming.

```java
@Transactional
public OnboardingOutcome onboardCrossRegion(OnboardingCommand request) {
    OnboardingOutcome uk = onboardUkLocal(request);           // party, relationship, contact_point -> uk
    UUID productHoldingId = productHoldingService.createProductHolding(
            uk.partyId(), request.productType(), request.accountNumber(), request.market());
    return new OnboardingOutcome(uk.partyId(), uk.relationshipId(),
            uk.contactPointId(), productHoldingId, "B_CROSS_REGION");
}
```

**What became of TCC?**

| Old TCC / Saga piece | Replacement |
| --- | --- |
| `Try` — tentative/reserved state | the write itself, inside `@Transactional` |
| `Confirm` — finalize | the database **commit** |
| `Cancel` — undo | the database **rollback** |
| Orchestrator / process layer | `OnboardingService` — an in-process method call |
| Outbox table + retry daemon | nothing to enqueue — one transaction, no async hop |
| Reconciliation loop | nothing to reconcile — no partial state ever exists |

### 3.2 High-level implementation

- **Geo-partitioned distributed SQL as the transactional core.** Rows are homed per region with `REGIONAL BY ROW` (an implicit `crdb_region` column decides which region owns a row and its replicas); the engine commits across regions via Raft consensus. Atomicity stops being an application feature and becomes a property of the storage layer.
- **A modular monolith instead of a three-layer service mesh.** Experience, process, and system layers collapse into one Spring Modulith deployable of eight modules — five bounded contexts, a shared kernel, plus the migration and read-model modules. The process-layer orchestrator is deleted.
- **Consistency as a menu, not a hammer.** Three patterns (A/B/C) are distinguished, and choosing between them is a *database* concern:

| Pattern | Consistency | Residency | Latency | Typical use |
| --- | --- | --- | --- | --- |
| **A — region-local ACID** | Strong within a region | Preserved by geo-partitioning | Local | Maintain Party/Relationship/Contact Point (UK) or Product Holding (HK) |
| **B — cross-region ACID** | Strong globally, SERIALIZABLE | Preserved (data stays partitioned; only coordination crosses) | Elevated | Onboarding that atomically creates a UK party and an HK product holding |
| **C — write-local / read-global** | Eventual across regions | Preserved | Local writes, async reads | Customer-360 view spanning UK and HK |

**A is the default** — every row lands in one region, so most writes should be A. **B is the scarce resource** — data stays partitioned, only coordination crosses via Raft; reserved for operations that genuinely need global atomicity. **C trades a little staleness for locality** — a projector maintains the denormalised `customer_360` view; reads never pay a cross-region join.

> **Clarification.** The monolith is a *deployment* choice, not the source of the guarantee. The atomicity comes from the database; you could keep microservices and still delete the Saga.

### 3.3 Outcome

`mvn verify -Pe2e` runs the suite against a real two-region CockroachDB cluster over real HTTP — no mocks, no in-memory database, the same `docker/init-db.sql` the manual path uses.

| Scenario | What it proves |
| --- | --- |
| A1 | Three UK tables commit in one region-local transaction |
| A2 | An HK product holding commits locally; an unknown party is rejected without writing |
| B1 | Cross-domain + cross-region commit is one transaction |
| B2 | Failure rolls back the whole transaction |
| B3 | Concurrent writers are serialised |
| B4 | Region quorum loss aborts atomically, then recovers |
| R1 | Residency holds (logical + physical replica placement) |
| M | No `/try`/`confirm`/`cancel`, no saga/outbox table |
| J | The full front-to-back journey reads consistently |

**Executed:** A1, A2, B1–B4, R1, M, J — **13 scenarios, 0 failures**. `MIG` and `RM` are implemented and wired into the suite but are not part of the executed set. A separate build-only layer runs the build-enforced checks (Modulith `verify()`, nine ArchUnit rules) and service tests through hand-written fake ports (no mocking framework, no Spring context).

**What is not claimed.** Latency is deliberately not asserted: with every node on one host there is no realistic inter-region hop and no baseline to compare against. The repo records ~16–24 ms for Pattern A and ~18–45 ms for Pattern B on a single host — ranges that overlap, so they are not a meaningful comparison. The assertion "cross-region costs more than region-local" is gated behind `-Dcdm.e2e.assertLatency=true` for genuinely separated regions.

### 3.4 End-to-end flow

**Input:** one `OnboardingCommand` (`legalName`, `partyType`, `market`, `lineOfBusiness`, `contactPointType`, `contactPointValue`, `productType`, `accountNumber`).

**Processing (Pattern B):** `OnboardingController.onboardCrossRegion` → `OnboardingService.onboardCrossRegion` opens a `@Transactional` unit of work. `partyService.createParty` inserts a Party row with `crdb_region = 'uk'`; the relationship and contact-point services insert in `uk`. `productHoldingService.createProductHolding` calls `partyService.requirePartyExists` (referential integrity *inside* the transaction), then inserts with `crdb_region = 'hk'`. Spring commits; CockroachDB coordinates both regions under `SERIALIZABLE`.

**Output:** `OnboardingOutcome` — `partyId`, `relationshipId`, `contactPointId`, `productHoldingId`, and the `pattern` tag (`A_REGION_LOCAL` / `B_CROSS_REGION`).

**Failure contracts:** domain failures extend one `CdmDomainException` base and map to HTTP 422 via one `GlobalExceptionHandler`; a quorum-loss commit (B4) surfaces as HTTP 500 with no partial write observable.

## 4. Trade-offs and limitations

- **Performance.** A cross-region commit costs *at least one extra network round trip* and must be budgeted (ADR-004). `SERIALIZABLE` is the strongest isolation, chosen deliberately: under contention the cost surfaces as *retries* rather than lock waits, with zero serialisation logic in the application. **The correctness half is proven; the performance half is not.**
- **Complexity moves, and the direction is the value.** What disappears is the dominant cost — permanent compensation machinery and its failure modes. What appears is *platform-level* database capability (Raft quorums, geo-partitioning, survival goals, replica placement), owned once rather than per feature. Two patterns (A vs B) replace one, demanding a judgment at each write, mitigated by the residency proof and the scenario matrix. Boundary enforcement (Modulith `verify()` + ArchUnit) replaces network enforcement — cheaper, but valid only while one team owns the domain end to end.
- **Limitations.** All six nodes share one kernel; only quorum loss is fault-injected (crash-during-commit retry, clock skew, and asymmetric partition are not). The PoC runs under `SERIALIZABLE` but does not separately verify *strict serializable*, and it observes Raft's *effect* without directly observing the protocol. Line coverage sits in the high-90s (a hygiene indicator, not a correctness claim). A two-region database cannot set `SURVIVAL GOAL = REGION`, and in-region replica placement needs ≥3 nodes per region.

## 5. Decision implications and recommendation

| # | Decision | Rationale | ADR |
| --- | --- | --- | --- |
| D1 | Replace per-region MongoDB with **geo-partitioned distributed SQL** (CockroachDB reference; YugabyteDB fallback; TiDB rejected — snapshot default permits write skew). | Native cross-region ACID, residency by policy, compensation deleted. | ADR-001 |
| D2 | Collapse experience/process/system into a **modular monolith** (Spring Modulith, 8 modules); delete the process-layer orchestrator. | In-process transactions; boundaries enforced at build time. | ADR-002 |
| D3 | Adopt **explicit SQL over JDBC** so region pinning stays visible at every insert. | Residency becomes a code-review signal, not an implicit default. | ADR-003 |
| D4 | Adopt the **A + B + C consistency allocation** — A (region-local) default, B (cross-region) scarce, C (write-local/read-global) for the 360 view. | Pay for cross-region ACID only where atomicity is genuinely required. | ADR-004 |
| D5 | Migrate via **dual-write + change-stream reconciliation + idempotent sweep**; gate cutover on `gap == 0`. | No freeze window, incremental, reversible. | ADR-005 |
| D6 | Serve customer-360 from a **denormalised read model (CQRS)**; the write path never depends on it. | Avoids a cross-region join on every read. | ADR-006 |

**Recommendation.** Proceed with geo-partitioned distributed SQL (CockroachDB reference; YugabyteDB fallback) as the CDM transactional core, a modular monolith for the application shape, and the A/B/C consistency allocation — replacing per-region MongoDB plus TCC orchestration for the composite flows in scope. Gate ratification on the follow-ups below, in particular `MIG`/`RM` execution and a latency measurement on a genuinely separated topology.

**The principle that survives all of it:** pay for cross-region ACID only where atomicity is genuinely required. Customer-360 is a read requirement, so it belongs to Pattern C, not Pattern B. If you are about to write a Saga for a composite operation that spans regions, first ask whether the database could just *be* distributed instead.

## 6. Follow-ups

| # | Follow-up | Owner | Blocks |
| --- | --- | --- | --- |
| F1 | Execute `MIG` and `RM` — implemented and wired, not yet run (the Docker daemon failed mid-session). | Platform Eng | Migration + read-model claims |
| F2 | Build a **three-layer baseline** and measure A vs B latency on **genuinely separated regions** (`-Dcdm.e2e.assertLatency=true`). | Performance | The performance half of the hypothesis |
| F3 | Resolve **region survival**: accept `ZONE`, add a residency-safe third region, or run two clusters. | Architecture | Production topology |
| F6 | Confirm **TCC is still required** for external-effect flows (F-03/F-04) — distributed SQL does not remove those. | Architecture | ADR-2 scope |
| F7 | Verify the engine offers **strict serializable**, not merely serializable. | Platform | ADR-001 |
| F8 | Production hardening: TLS, authn/z, backups, DR runbooks, multi-tenancy. | Platform | Go-live |

## Sources

`47_NativeDistributedSQL` — article, `architecture.md`, ADR-001…006. Baseline context: `00-baseline/` (`baseline-report`, `tcc-inventory`, `topology-fact-sheet`, `transaction-map`).

