# Proof of Concept Write-Up — Write-Skew Isolation and Native Distributed SQL for the CDM Platform

> **Audience.** Part 0 (Executive Summary) is written to be read standalone by engineering
> leadership. Parts 1–4 carry the technical evidence.
>
> **Status:** Draft for review · **Owner:** Platform Architecture
>
> **Source PoCs.** `47_NativeDistributedSQL` (geo-partitioned Distributed SQL + modular monolith)
> and `48_WriteSkewIsolation` (snapshot vs. serializable isolation).
> **Context.** `00-baseline/` (the as-is CDM platform), `02-adrs/` and `03-patterns/` (the drafted
> response), `05-validation/` (the validation specs these PoCs fulfil).

---

## Part 0 — Executive Summary

Two proof-of-concept builds test one proposition: **the CDM platform's cross-region consistency and
residency problems are storage-layer problems, and they can be solved in the storage layer rather than
in application code.** The first PoC isolates *isolation*; the second isolates *atomicity*. Together
they are the evidence behind a recommendation to replace per-region MongoDB plus TCC orchestration with
a geo-partitioned distributed SQL core and a modular monolith.

### 1. Objectives

| # | Objective | Why it matters |
| --- | --- | --- |
| O1 | Commit a composite, cross-domain *and* cross-region customer operation as one atomic unit, with **no application-level compensation** (no Saga/TCC/outbox). | Removes a permanent, cross-cutting tax on every composite feature and its failure modes (poison messages, stuck sagas, missed retries). |
| O2 | Establish whether **write skew is a real, unmitigated risk** on the current MongoDB (snapshot) platform, and what prevents it. | A silently broken governance invariant (e.g. "at least one authorized signatory") is a compliance exposure, not a performance one. |
| O3 | Settle the engine-choice question on the **right axis — isolation level, not topology**. | Prevents paying for a topology change (sharding) that does not fix the problem. |
| O4 | Prove **data residency is preserved** while cross-region atomicity is achieved. | Residency is a regulatory requirement, not an implementation detail. |
| O5 | Prove the customer master can **migrate off MongoDB with no read downtime** and a measurable zero gap. | The migration is the riskiest part of the change; it must be incremental and reversible. |
| O6 | Replace "one consistency model everywhere" with an explicit **allocation menu** (region-local ACID / cross-region ACID / write-local–read-global). | Cross-region ACID is scarce and expensive; most writes should not pay for it. |

### 2. What needs to be proofed

The programme runs two PoCs against two independent axes. Each hypothesis below is either proven by
running code or explicitly flagged as unproven.

**PoC 1 — Write-Skew Isolation (the *isolation* axis)**

| # | Hypothesis | How it is tested |
| --- | --- | --- |
| H1 | Under MongoDB's default **snapshot** isolation, two concurrent transactions that read the same predicate and write **disjoint** rows both commit and silently break a count/absence invariant. | `@engine-mongo` concurrent-resignation scenario; final `authorized` count. |
| H2 | Under a **serializable** engine (CockroachDB), the *same* application code cannot produce that state — one transaction aborts with `SQLSTATE 40001`. | `@engine-cockroach` concurrent-resignation scenario. |
| H3 | The gap can be closed in application code on snapshot isolation (**hot-row counter**) or absorbed on serializable (**retry loop**). | Guarded and retry scenarios. |
| H4 | The outcome depends on the **isolation level, not the topology** — sharding would not change it. | Single-node engines suffice; conclusion argued in write-skew ADR-006. |

**PoC 2 — Native Distributed SQL + Modular Monolith (the *atomicity* axis)**

| # | Hypothesis | How it is tested |
| --- | --- | --- |
| H5 | A cross-domain *and* cross-region onboarding commits as **one transaction** with no compensation handler. | `B1`: UK party + HK product holding in one request. |
| H6 | A failure after the cross-region writes **rolls the whole unit of work back** — rollback is the engine's job. | `B2`: simulated failure and a real constraint violation. |
| H7 | **Residency holds**: UK rows on UK nodes, HK rows on HK nodes, asserted logically and physically. | `R1`: per-row `crdb_region` + per-region `voter_constraints`. |
| H8 | **Concurrent writers** for the same key cannot both commit. | `B3`: two concurrent onboardings for one account number. |
| H9 | **Region quorum loss** aborts the transaction atomically, with no orphaned partial customer, and the cluster recovers. | `B4`: two of three HK nodes stopped. |
| H10 | The **customer-360** view can be eventually consistent and decoupled from the write path. | `RM`: the view is stale then converges. |
| H11 | The **MongoDB → distributed SQL migration** converges to a zero gap with no read downtime, idempotently. | `MIG`: backfill + dual-write + change-stream reconcile. |
| H12 | **No Saga/TCC/outbox machinery remains**: no `/try`, `/confirm`, `/cancel`, no saga/outbox table. | `M`: endpoints return 404; the schema has no such tables. |

### 3. Key outcomes and proposed decisions

**Outcome A — write skew is real, silent, and decided by the isolation level.** Two concurrent
resignations, each reading "2 authorized" and updating a *different* signatory row:

| Engine | Isolation | Concurrent resignations | Final authorized signatories | Verdict |
| --- | --- | --- | --- | --- |
| MongoDB | snapshot | 2 / 2 committed, no error | **0** | ❌ Write skew — invariant silently broken |
| MongoDB + hot-row counter | snapshot + mitigation | 1 / 2 committed, `WriteConflict` (112) | **1** | ✅ Prevented, at the cost of a hot row |
| CockroachDB | strict serializable | 1 / 2 committed, the other aborted `SQLSTATE 40001` | **1** | ✅ Prevented, no application coordination |
| CockroachDB + retry | serializable + retry | 1 committed, 1 aborted then refused on retry | **1** | ✅ Prevented, transient error absorbed |

The operative word is **silent**: both MongoDB clients received a success response and no error was
raised anywhere. The only trace of the breach was the final count.

**Outcome B — cross-region atomicity is achievable without compensation.** The native distributed SQL
suite (`mvn verify -Pe2e`) ran the 13-scenario set (A1, A2, B1–B4, R1, M, J) against a real two-region
CockroachDB cluster: **0 failures**. The correctness half of the hypothesis is proven; the performance
half is *not* (see §5).

**Proposed decisions** (each traceable to an ADR — native ADRs from the `47_` PoC, baseline ADRs from
`02-adrs/`):

| # | Decision | Rationale | ADR |
| --- | --- | --- | --- |
| D1 | Replace per-region MongoDB with **geo-partitioned distributed SQL** (CockroachDB reference; YugabyteDB fallback; TiDB rejected — snapshot default permits write skew). | Native cross-region ACID, residency by policy, compensation deleted. | ADR-001 (native) |
| D2 | Collapse experience/process/system into a **modular monolith** (Spring Modulith, 8 modules); delete the process-layer orchestrator. | In-process transactions; boundaries enforced at build time. | ADR-002 (native) |
| D3 | Adopt **explicit SQL over JDBC** so region pinning stays visible at every insert. | Residency becomes a code-review signal, not an implicit default. | ADR-003 (native) |
| D4 | Adopt the **A + B + C consistency allocation** — A (region-local) as default, B (cross-region) scarce, C (write-local/read-global) for the 360 view. | Pay for cross-region ACID only where atomicity is genuinely required. | ADR-004 (native) |
| D5 | Migrate via **dual-write + change-stream reconciliation + idempotent sweep**; gate cutover on `gap == 0`. | No freeze window, incremental, reversible. | ADR-005 (native) |
| D6 | Serve customer-360 from a **denormalised read model (CQRS)**; the write path never depends on it. | Avoids a cross-region join on every read. | ADR-006 (native) |
| D7 | If MongoDB is ever retained, apply a **write-skew control standard** (conflict token / hot-row counter / partial unique index) to every count/absence invariant. | Snapshot isolation cannot protect these; the mitigation must be disciplined. | ADR-3 (baseline) + write-skew ADRs |
| D8 | Record the MongoDB-vs-distributed-SQL decision on the **isolation axis, not topology**. | Sharding does not raise isolation. | ADR-006 (write-skew) |

### 4. Follow-ups

| # | Follow-up | Owner class | Blocks |
| --- | --- | --- | --- |
| F1 | Execute `MIG` and `RM` — implemented and wired, not yet run (the Docker daemon failed mid-session). | Platform Eng | Migration + read-model claims |
| F2 | Build a **three-layer baseline** and measure A vs B latency on **genuinely separated regions** (`-Dcdm.e2e.assertLatency=true`). | Performance | The performance half of the hypothesis |
| F3 | Resolve **region survival**: a two-region DB cannot set `SURVIVAL GOAL = REGION` → accept `ZONE`, add a residency-safe third region, or run two clusters. | Architecture | Production topology |
| F4 | Replace the **assumed invariant catalog** (INV-01/02/03) with real business rules; run the write-skew overlay against each. | Business + Arch | ADR-3 ratification |
| F5 | Run the three **falsification tests** (raise Mongo isolation; lower CockroachDB; omit the counter on one path). | QA | Confidence in H1–H4 |
| F6 | Confirm **TCC is still required** for external-effect flows (F-03/F-04) — distributed SQL does not remove those. | Architecture | ADR-2 scope |
| F7 | Verify the engine offers **strict serializable**, not merely serializable. | Platform | ADR-001 |
| F8 | Production hardening: TLS, authn/z, backups, DR runbooks, multi-tenancy. | Platform | Go-live |

### 5. Key notes from the PoCs

- **Correctness is proven; performance is not.** Every node ran on a single host, so inter-region
  latency is not realistic, and no three-layer baseline exists to compare against. Quote correctness
  with confidence; quote latency with a caveat.
- **Write skew is silent.** Both clients received success; the only trace was that `authorized` became
  `0`. The danger is the *absence of a signal*, not an error.
- **Isolation level, not topology, decides the question.** A sharded MongoDB cluster would exhibit the
  same anomaly.
- **The monolith is a deployment choice, not the source of the guarantee.** The atomicity comes from the
  database; you could keep microservices and still delete the Saga.
- **Two findings surfaced late:** a two-region database cannot set `SURVIVAL GOAL = REGION`, and
  in-region replica placement needs at least three nodes per region.
- **The migration gap is a proxy**, not proof of in-flight safety; idempotent replay closes the residue,
  and the gap must read zero before cutover.
- **Design principle:** pay for cross-region ACID only where atomicity is genuinely required.

---

## Part 1 — Context and Baseline

The `00-baseline/` set describes the as-is platform this PoC programme targets. It is assumption-based
(not code-verified) but it frames the problem correctly.

**As-is topology.** CDMS is a two-layer Java + MongoDB platform. Layer 2 (Orchestration) persists
journey fulfilments across four domains — Party, Relationship, Contact Point, Product Holding — using
**TCC**. MongoDB runs on **two regional replica sets**.

**The structural constraint.** A MongoDB multi-document transaction's boundary is one replica set, so
**two replica sets are two transaction domains — no transaction spans regions**
(`00-baseline/topology-fact-sheet.md` §Transaction domain). Every cross-region atomicity guarantee the
business expects is therefore manufactured in application code: Saga/TCC orchestration, idempotency
keys, compensation handlers, outbox tables, and a reconciliation loop.

**Baseline findings the PoCs respond to:**

| Finding | Source | What the PoCs show |
| --- | --- | --- |
| TCC is used where it may not be needed (F-01/02/05/06 are same-RS). | `tcc-inventory.md` | Distributed SQL collapses the same-RS cases to one transaction (Pattern A/B). |
| TCC is genuinely needed for external-effect (F-03/04) and cross-region (F-07) flows. | `tcc-inventory.md` | Cross-region atomicity is solved (Pattern B); **external effects are not** (follow-up F6). |
| Write skew is real and unmitigated by default (INV-01/02/03). | `invariant-catalog.md` | Confirmed and reproduced — H1 vs H2. |
| Dual-writer risk between the single-domain and the cross-domain SOR. | `baseline-report.md` | The monolith + explicit SQL remove the dual-writer split. |
| No transaction spans the two replica sets. | `transaction-map.md` | The entire premise of PoC 2. |

The baseline recommends *working within* the MongoDB constraint (regional domicile, first-match TCC
routing, a write-skew control standard). The PoCs test the stronger move: **remove the constraint at the
storage layer** so those workarounds become unnecessary for the majority of flows.

---

## Part 2 — PoC 1: Write-Skew Isolation

> **In one sentence.** Two concurrent resignations each read "2 authorized" and update a *different*
> record: a snapshot-isolated store commits both and silently leaves zero signatories, while a
> serializable engine aborts one.

### 2.1 The invariant a database cannot enforce

The rule under test is a governance rule: **a party must always keep at least one authorized
signatory.** Two signatories, `alice` and `bob`, resign at the same instant.

```java
public final class SignatoryGuard {
    public static final int MIN_AUTHORIZED = 1;

    public static boolean revoke(Tx tx, String partyId, String signatoryId) {
        if (tx.countAuthorized(partyId) <= MIN_AUTHORIZED) {
            return false;   // refuse: would leave the party with no authorized signatory
        }
        tx.setAuthorized(partyId, signatoryId, false);
        return true;
    }
}
```

This is a **count/absence constraint** ("at least one remains"). It cannot be expressed as a unique
index, a foreign key, or a `CHECK` constraint, because it is a property of the *set* of rows, not of any
single row. The database has nothing to enforce — correctness depends entirely on the isolation level
the engine provides.

### 2.2 What write skew is

Write skew is a concurrency anomaly in which two transactions each read a common predicate, then write
to **disjoint** sets of data, and both commit — even though the combined effect violates a rule that
both transactions individually observed as true.

| Transaction | Reads | Writes |
| --- | --- | --- |
| T1 (alice) | `countAuthorized(P1)` → **2** | `alice.authorized = false` |
| T2 (bob) | `countAuthorized(P1)` → **2** | `bob.authorized = false` |

Four conditions combine, and **all four are required**:

1. **The reads overlap** — both see the pre-write snapshot (`2`).
2. **The writes are disjoint** — there is no write-write conflict.
3. **Each decision depends on the other's write** — a read-write dependency cycle.
4. **Both commit** — producing a state no serial order could produce.

Snapshot isolation detects only *write-write* conflicts, so disjoint writes pass through. A serializable
engine that tracks *read-write* dependencies detects the cycle even though the writes are disjoint.

### 2.3 How the PoC isolates one variable

Same rule, same port, same harness, two engines — the only difference is the default isolation level.

```text
core/                SignatoryGuard (the rule) · SignatoryStore (the port) · Tx (the surface)
adapter-mongo/       MongoSignatoryStore   — snapshot isolation (engine default, never overridden)
adapter-cockroach/   JdbcSignatoryStore    — strict SERIALIZABLE (engine default, never lowered)
e2e/                 Cucumber scenarios + the latch harness + the evidence report
docker/              docker-compose files + schema init
```

Three design decisions make the result trustworthy:

1. **The invariant lives in an engine-agnostic `core`.** The rule sees only `SignatoryStore` and `Tx`;
   `SignatoryGuard.revoke` is byte-identical on both engines, so any difference is attributable to the
   adapter — and therefore to the isolation level.
2. **Raw drivers keep the isolation level visible.** The MongoDB sync driver and plain JDBC; no ORM that
   could quietly lower isolation. `connection.setAutoCommit(false)` stays at CockroachDB's `SERIALIZABLE`
   default; the code never calls `setTransactionIsolation`.
3. **A latch forces the one interleaving that exhibits the anomaly.** Write skew appears only when both
   transactions read, *then* both write. A `CountDownLatch(2)` barrier removes scheduler randomness.

### 2.4 Setup

A Maven multi-module build (`core`, `adapter-mongo`, `adapter-cockroach`, `e2e`). The `e2e` module gates
the suite behind a profile, and the suite class ends in `*IT`, so a plain `mvn test` never needs Docker:

```xml
<profile>
    <id>e2e</id>
    <build><plugins><plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-surefire-plugin</artifactId>
        <configuration><includes><include>**/*IT.java</include></includes></configuration>
    </plugin></plugins></build>
</profile>
```

MongoDB needs a replica set before it accepts transactions (an init sidecar runs `rs.initiate`);
CockroachDB runs single-node with an init sidecar that applies the schema. The CockroachDB schema also
defines the `party_counter` row that only the *mitigation* touches:

```sql
CREATE TABLE IF NOT EXISTS signatory (
    id STRING PRIMARY KEY, party_id STRING NOT NULL, authorized BOOL NOT NULL
);
CREATE TABLE IF NOT EXISTS party_counter (   -- the hot row a snapshot engine needs
    party_id STRING PRIMARY KEY, seq INT NOT NULL
);
```

### 2.5 The two adapters

```java
// MongoSignatoryStore — snapshot isolation; countAuthorized reads the pre-write snapshot
public <T> T inTransaction(Function<Tx, T> action) {
    try (ClientSession session = client.startSession()) {
        session.startTransaction();
        try { T r = action.apply(new MongoTx(session, signatory(), counter()));
              session.commitTransaction(); return r; }
        catch (RuntimeException e) { session.abortTransaction(); throw e; }
    }
}
```

```java
// JdbcSignatoryStore — strict SERIALIZABLE (the CockroachDB default, never lowered)
try (Connection connection = DriverManager.getConnection(url)) {
    connection.setAutoCommit(false);   // stays at SERIALIZABLE
    try { T r = action.apply(new JdbcTx(connection)); connection.commit(); return r; }
    catch (Exception e) { rollback(connection); throw ...; }
}
```

### 2.6 Results

| Engine | Isolation | Concurrent resignations | Final `authorized` | Verdict |
| --- | --- | --- | --- | --- |
| MongoDB | snapshot | 2 / 2 committed, no error | **0** | ❌ Write skew — invariant silently broken |
| MongoDB + hot-row counter | snapshot + mitigation | 1 / 2 committed, `WriteConflict` (112) | **1** | ✅ Prevented, at the cost of a hot row |
| CockroachDB | strict serializable | 1 / 2 committed, the other aborted `SQLSTATE 40001` | **1** | ✅ Prevented, no application coordination |
| CockroachDB + retry | serializable + retry | 1 committed, 1 aborted then refused on retry | **1** | ✅ Prevented, transient error absorbed |

Representative traces (the interleaving shape is fixed by the latch; which thread loses varies, the end
state does not):

```text
# MongoDB — the failure is SILENT: two success responses, invariant broken
mode=plain interleaving=read-read-then-write-write (latch-forced)
tx-alice | READ   party=P1 -> 2 authorized
tx-bob   | READ   party=P1 -> 2 authorized
tx-alice | WRITE  signatory=alice authorized=false
tx-bob   | WRITE  signatory=bob   authorized=false   <-- different documents: no conflict
tx-alice | COMMIT revoked=true
tx-bob   | COMMIT revoked=true
harness  | VERIFY party=P1 authorized=0 (minimum required=1)
```

```text
# CockroachDB — the failure is LOUD: one abort, invariant held
tx-alice | READ   party=P1 -> 2 authorized
tx-bob   | READ   party=P1 -> 2 authorized
tx-alice | WRITE  signatory=alice authorized=false
tx-bob   | ABORT  SQLSTATE 40001 (RETRY_SERIALIZABLE)
harness  | VERIFY party=P1 authorized=1 (minimum required=1)
```

```text
# CockroachDB + retry — the aborted transaction re-reads and is REFUSED (deterministic business answer)
tx-bob   | ABORT  SQLSTATE=40001 (RETRY_SERIALIZABLE)
tx-bob   | RETRY  after SQLSTATE 40001 -> revoked=false   <-- re-read counts 1, guard refuses
harness  | VERIFY party=P1 authorized=1 (minimum required=1)
```

Reproducibility: the verdict table was byte-identical across runs. What is stable — end states, commit
counts, error codes — is exactly what the assertions depend on; which thread loses is not asserted.

### 2.7 The two mitigations (and why they are not interchangeable)

**Mitigation 1 — the hot-row counter (engineer the conflict).** If snapshot isolation is the only option,
reintroduce a serialization point the engine does not provide. Every mutation first writes a shared
`party_counter` row:

```java
public static boolean revokeGuarded(Tx tx, String partyId, String signatoryId) {
    tx.touch(partyId);          // write the shared counter row first
    return revoke(tx, partyId, signatoryId);
}
```

Both resignations now *write the same row*, manufacturing a write-write conflict snapshot isolation
**can** detect. *Cost:* a hot row — every resignation for a party serialises. *Risk:* it is a discipline,
not a guarantee — one code path that omits `touch` reopens the hole with no runtime signal.

**Mitigation 2 — the serialization retry loop (absorb the error).** With a serializable engine the work is
*absorption*: catch `SQLSTATE 40001`, re-read, re-attempt. On the retry the transaction sees the
committed resignation, reads `1`, and refuses — deterministically:

```java
static boolean isSerializationFailure(Throwable error) { return "40001".equals(sqlState(error)); }
```

The first **prevents** the anomaly on an engine that cannot detect it; the second **absorbs** the aborts a
serializable engine correctly raises.

### 2.8 Limitations and falsification

- **Existence proof, not a frequency estimate.** The interleaving is *forced* by a latch. It proves the
  anomaly is reachable in the real engine; it says nothing about production frequency (though the
  vulnerable window — from the read until the first writer commits — is wider than intuition suggests).
- **Single-node, default isolation, one invariant.** No read/write-concern tuning and no explicit
  isolation overrides; results apply to the defaults exercised.
- **The guarded scenario validates one mitigation, not all of them.**
- **How to falsify:** (1) raise MongoDB's isolation to serializable and show the skew still occurs;
  (2) lower CockroachDB to snapshot and show the skew appears; (3) omit the counter write on one guarded
  path and show the invariant still breaks.

### 2.9 Decision implications

- Snapshot isolation is silent about count/absence invariants; serializable prevents the anomaly with no
  application coordination.
- The decision axis is **isolation level, not topology** — recorded in write-skew ADR-006 and carried
  into native ADR-001.
- If MongoDB is retained, a write-skew control standard (conflict token / hot-row counter / partial
  unique index) is mandatory for INV-01/02/03 — this is ADR-3 in the baseline set, now with measured
  backing.

---

## Part 3 — PoC 2: Native Distributed SQL and the Modular Monolith

> **Thesis.** When the database is natively distributed, the application can stop pretending to be one.
> A two-region CockroachDB cluster plus a Spring Modulith monolith turns a cross-domain, cross-region
> onboarding from a Saga into a single `@Transactional` method.

### 3.1 The problem

Core domains (Party, Relationship, Contact Point) are mastered in the UK; Product Holding is mastered in
the HK market. One onboarding touches both. On per-region MongoDB replica sets, no transaction can span
UK and HK, so the application manufactures cross-region atomicity itself: Saga/TCC orchestration,
idempotency keys, compensation handlers, outbox tables, and a reconciliation loop. Saga (compensate
after the fact) and TCC (tentative state, then confirm/cancel) are two variants of one idea, both rooted
in the same cause: no transaction could span the two regions.

### 3.2 Three capabilities

1. **Geo-partitioned distributed SQL as the transactional core.** Rows are homed per region with
   `REGIONAL BY ROW` (an implicit `crdb_region` column decides which region owns a row and its
   replicas). The engine commits across regions via Raft consensus. Atomicity stops being a feature the
   application implements and becomes a property of the storage layer.
2. **A modular monolith instead of a three-layer service mesh.** Experience, process, and system layers
   collapse into one Spring Modulith deployable of eight modules — five bounded contexts, a shared
   kernel, plus the migration and read-model modules. The process-layer orchestrator is deleted; its
   replacement is an in-process method call inside one SQL transaction.
3. **Consistency as a menu, not a hammer.** Three patterns (A/B/C) are distinguished, and choosing
   between them is a *database* concern.

> Clarification: the monolith is a *deployment* choice, not the source of the guarantee. The cross-region
> atomicity comes from the database; you could keep microservices and still delete the Saga.

### 3.3 The three consistency patterns

| Pattern | Consistency | Residency | Latency | Typical use |
| --- | --- | --- | --- | --- |
| **A — region-local ACID** | Strong within a region | Preserved by geo-partitioning | Local | Maintain Party/Relationship/Contact Point (UK) or Product Holding (HK) |
| **B — cross-region ACID** | Strong globally, SERIALIZABLE | Preserved (data stays partitioned; only coordination crosses) | Elevated | Onboarding that atomically creates a UK party and an HK product holding |
| **C — write-local / read-global** | Eventual across regions | Preserved | Local writes, async reads | Customer-360 view spanning UK and HK |

**Pattern A is the default** — every row lands in one region, the commit path never leaves the boundary,
no coordination penalty; most writes should be A. **Pattern B is the scarce resource** — data stays
partitioned, only coordination crosses via Raft; reserved for operations that genuinely need global
atomicity. **Pattern C trades a little staleness for locality** — writes touch the source tables as
normal, a projector maintains the denormalised `customer_360` view, and reads never pay a cross-region
join.

### 3.4 Architecture walkthrough (seven features)

**1. Cross-region onboarding as one `@Transactional` method.** `OnboardingService` replaces the deleted
process layer; it calls the owning modules in-process and delegates atomicity to the database.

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

**What became of TCC?**

| Old TCC / Saga piece | What replaces it |
| --- | --- |
| `Try` — write tentative, reserved state | the write itself, inside `@Transactional` |
| `Confirm` — finalize | the database **commit** |
| `Cancel` — undo | the database **rollback** |
| Orchestrator / process layer | `OnboardingService` — an in-process method call |
| Outbox table + retry daemon | nothing to enqueue — one transaction, no async hop |
| Reconciliation loop | nothing to reconcile — no partial state ever exists |

The heart of it is *tentative state*: TCC's `Try` phase exists only because a participant might later
have to be undone. When commit is atomic and rollback is the engine's job, there is no "later".

**2. Rollback is the database's job.** The negative test writes UK and HK rows, then throws; the
exception propagates out of the `@Transactional` boundary and the engine aborts the whole unit of work.
The controller proves it by comparing residency snapshots before and after: `"rolledBack": true`.

```java
@Transactional
public void onboardCrossRegionWithFailure(OnboardingCommand request) {
    onboardCrossRegion(request);
    throw new IllegalStateException("Simulated downstream failure after cross-region writes");
}
```

**3. Region pinning is visible in the code.** Each adapter pins its home region as a constant, and the
value travels as a named parameter in hand-written SQL.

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

**4. Residency is asserted, not assumed.** `GET /api/residency` aggregates per-region row counts; the
suite checks residency twice — logically through `crdb_region` on every row, and physically through
per-region `voter_constraints` pinning voting replicas to the home region.

**5. An eventually-consistent Customer-360, decoupled from the write path.** This is CQRS: the write path
and the read path (one flat projection) are separate models, enforced at compile time by an ArchUnit
rule. The E2E scenario asserts the view returns 404 immediately after a write, then converges once the
projector runs.

**6. MongoDB migration with a measurable zero gap.** `MigrationService` implements three idempotent
phases — a backfill sweep, a strangler dual-write, and change-stream reconciliation using a persisted
resume token — always followed by a full sweep, so convergence never depends on the stream being up.

```java
public MigrationGap gap() {
    long legacyCount = scoped(legacy.findAll()).size();
    long customerCount = partyService.countByLegalNamePrefix(PREFIX);
    return new MigrationGap(legacyCount, customerCount, legacyCount - customerCount, lastMechanism);
}
```

`gap()` is a proxy — legacy count minus customer-prefix count, not proof that no in-flight write is
momentarily unrepresented. The idempotent replay closes that residue.

**7. Boundaries enforced by the build.** Spring Modulith's `ApplicationModules.verify()` fails the build
on any `internal`-package reach or dependency cycle; nine ArchUnit rules pin hexagonal layering, CQRS
separation, and DTO naming.

```java
@Test void moduleBoundariesAreRespected() { MODULES.verify(); }

@Test void writePathDoesNotDependOnTheReadModel() {
    noClasses().that().resideInAnyPackage("io.forest.cdm.party..", /* ... */ "io.forest.cdm.migration..")
               .should().dependOnClassesThat().resideInAPackage("io.forest.cdm.readmodel..")
               .check(PRODUCTION_CLASSES);
}
```

**Coda — compensation is deleted by construction.** There is no `/try`, `/confirm`, or `/cancel`
endpoint, and no `saga` or `outbox` table, anywhere. A dedicated E2E scenario (`@PoC-M`) asserts the
endpoints return 404 and no saga/outbox table exists; the schema (`docker/init-db.sql`) contains only the
four domain tables and the `customer_360` projection.

### 3.5 End-to-end flow

**Input:** one `OnboardingCommand` record (`legalName`, `partyType`, `market`, `lineOfBusiness`,
`contactPointType`, `contactPointValue`, `productType`, `accountNumber`).

**Processing (Pattern B, ordered):** `OnboardingController.onboardCrossRegion` →
`OnboardingService.onboardCrossRegion` opens a `@Transactional` unit of work. `partyService.createParty`
inserts a Party row with `crdb_region = 'uk'`; the relationship and contact-point services insert their
rows in `uk`. Then `productHoldingService.createProductHolding` calls `partyService.requirePartyExists`
(referential integrity *inside* the transaction), then inserts with `crdb_region = 'hk'`. Spring commits;
CockroachDB coordinates the two regions under `SERIALIZABLE` and returns.

**Output:** `OnboardingOutcome` — `partyId`, `relationshipId`, `contactPointId`, `productHoldingId`, and
the `pattern` tag (`A_REGION_LOCAL` / `B_CROSS_REGION`).

**Failure contracts:** domain failures extend one `CdmDomainException` base and map to HTTP 422 via one
`GlobalExceptionHandler`; a quorum-loss commit (B4) surfaces as HTTP 500 with no partial write
observable.

### 3.6 Validation

`mvn verify -Pe2e` runs the scenario suite against a real two-region CockroachDB cluster over real HTTP —
no mocks, no in-memory database, the same `docker/init-db.sql` the manual path uses.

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
| J | The full front-to-back journey reads consistently |

A separate build-only layer runs the build-enforced checks — Spring Modulith `verify()`, nine ArchUnit
rules — and service tests through hand-written fake ports (no mocking framework, no Spring context). The
migration (`MIG`) and read-model (`RM`) scenarios are implemented and wired into the suite; they are not
part of the executed set.

**What is not claimed.** Latency is deliberately not asserted: with every node on one host there is no
realistic inter-region hop, and no three-layer baseline exists to compare against.

### 3.7 Trade-offs

**Performance.** A cross-region commit costs *at least one extra network round trip* and must be budgeted
(ADR-004). The repo records roughly 16–24 ms for Pattern A and 18–45 ms for Pattern B on a single host —
those ranges overlap, so they are not a meaningful comparison. The assertion "cross-region costs more
than region-local" exists but is gated behind `-Dcdm.e2e.assertLatency=true` for genuinely separated
regions. **The correctness half is proven; the performance half is not.** `SERIALIZABLE` is the strongest
isolation, chosen deliberately: under contention the cost surfaces as *retries* rather than lock waits,
with zero serialisation logic in the application.

**Complexity.** The objection "this just moves complexity around" is correct — and the direction of the
move is the value. What disappears is the dominant cost: permanent compensation machinery with its own
failure modes. What appears is *platform-level* database capability (Raft quorums, geo-partitioning,
survival goals, replica placement), owned once rather than per feature. Two patterns (A vs B) replace
one, demanding a judgment at each write, mitigated by the residency proof and the scenario matrix.
Boundary enforcement (Modulith `verify()` + ArchUnit) replaces network enforcement — cheaper, but valid
only while one team owns the domain end to end.

**Limitations.** All six nodes share one kernel; only quorum loss is fault-injected (crash-during-commit
retry, clock skew, and asymmetric partition are not). The PoC runs under CockroachDB's `SERIALIZABLE`
default but does not separately verify *strict serializable*, and it observes Raft's *effect* without
directly observing the protocol. Line coverage (a hygiene indicator rather than a correctness claim) sits
in the high-90s across modules.

### 3.8 Decision implications

- A geo-partitioned distributed SQL core makes cross-region atomicity a storage property, deleting
  Saga/TCC/outbox for the composite flows in scope (ADR-001, ADR-004).
- A modular monolith restores the isolation microservices supposedly provide — with no network hops —
  enforced by the build (ADR-002).
- Residency is preserved and machine-checked; migration is incremental and gated on a zero gap (ADR-003,
  ADR-005).
- Reads belong to Pattern C, not Pattern B (ADR-006).

---

## Part 4 — Combined Recommendation

The two PoCs answer the two questions the baseline could only flag.

| Baseline finding / open question | Resolving PoC | Evidence | Recording ADR |
| --- | --- | --- | --- |
| No transaction spans the two replica sets | PoC 2 | B1, B2, B4 | ADR-001 |
| TCC used where it may not be needed | PoC 2 | A1, B1, M | ADR-002 |
| Write skew unmitigated by default (INV-01/02/03) | PoC 1 | write-skew verdict table (§2.6) | ADR-3 (baseline), ADR-006 (write-skew) |
| Dual-writer risk between SORs | PoC 2 | single-writer modules + explicit SQL | ADR-004 |
| Engine choice | PoC 1 | isolation-over-topology conclusion | ADR-001, ADR-006 (write-skew) |
| Migration risk (no cutover window) | PoC 2 | MIG (implemented, pending run) | ADR-005 |
| Customer-360 read cost | PoC 2 | RM (implemented, pending run) | ADR-006 (native) |

**Recommendation.** Proceed with geo-partitioned distributed SQL (CockroachDB reference; YugabyteDB
fallback) as the CDM transactional core, a modular monolith for the application shape, and the A/B/C
consistency allocation — replacing per-region MongoDB plus TCC orchestration for the composite flows in
scope. Gate ratification on the follow-ups in §4 of the executive summary, in particular the `MIG`/`RM`
execution and a latency measurement on a genuinely separated topology.

**The principle that survives all of it:** pay for cross-region ACID only where atomicity is genuinely
required. Customer-360 is a read requirement, so it belongs to Pattern C, not Pattern B. If you are about
to write a Saga for a composite operation that spans regions, first ask whether the database could just
*be* distributed instead.

---

## Appendix — Source map

| Section | Primary source |
| --- | --- |
| Part 1 | `00-baseline/*` (`baseline-report`, `invariant-catalog`, `tcc-inventory`, `topology-fact-sheet`, `transaction-map`) |
| Part 2 | `48_WriteSkewIsolation` — article, `docs/DESIGN.md`, `docs/reports/write-skew-evidence-2026-09-26.md`, ADR-001…006 |
| Part 3 | `47_NativeDistributedSQL` — article, `architecture.md`, ADR-001…006 |
| Part 4 | Synthesis of the two PoCs against the baseline findings |

