```
# PoC 1 — Write-Skew Isolation: snapshot vs. serializable

> **Status:** Draft for review · **Owner:** Platform Architecture
> **Source PoC.** `48_WriteSkewIsolation` — article, `docs/DESIGN.md`, `docs/reports/write-skew-evidence-2026-09-26.md`, ADR-001…006.
> **Context.** `00-baseline/` (the as-is CDM platform) and `05-validation/concurrency-test-spec.md` (the spec this PoC fulfils).

## 1. Goals

Prove two propositions with running code:

- **Write skew is a real, unmitigated risk** on the current MongoDB (snapshot) platform: two concurrent transactions that read a common predicate and write **disjoint** rows both commit and silently break a count/absence invariant.
- **The deciding factor is the isolation level, not the topology**: the same application code cannot produce the anomaly on a serializable engine, and sharding MongoDB would not change the outcome.

## 2. Objectives and outcome

| # | Objective (hypothesis) | Outcome |
| --- | --- | --- |
| O1 | Concurrent transactions that read the same predicate and write disjoint rows both commit under snapshot isolation. | ✅ Proven — final `authorized` = **0**, no error raised. |
| O2 | The same code aborts on serializable (CockroachDB) — `SQLSTATE 40001`. | ✅ Proven — final `authorized` = **1**. |
| O3 | The gap can be closed in application code on snapshot (**hot-row counter**) or absorbed on serializable (**retry loop**). | ✅ Both mitigations hold the invariant. |
| O4 | The outcome depends on the **isolation level, not the topology** (ADR-006). | ✅ Proven by construction — single-node engines suffice. |

**Outcome.** Write skew is **real and silent** under snapshot isolation and **prevented** by serializable isolation with no application coordination. Both MongoDB clients received a success response; the only trace of the breach was the final count.

| Engine | Isolation | Concurrent resignations | Final `authorized` | Verdict |
| --- | --- | --- | --- | --- |
| MongoDB | snapshot | 2 / 2 committed, no error | **0** | ❌ Write skew — invariant silently broken |
| MongoDB + hot-row counter | snapshot + mitigation | 1 / 2 committed, `WriteConflict` (112) | **1** | ✅ Prevented, at the cost of a hot row |
| CockroachDB | strict serializable | 1 / 2 committed, other aborted `SQLSTATE 40001` | **1** | ✅ Prevented, no application coordination |
| CockroachDB + retry | serializable + retry | 1 committed, 1 aborted then refused on retry | **1** | ✅ Prevented, transient error absorbed |

## 3. Key functionalities, high-level implementation details and outcome

### 3.1 Key functionality — the invariant a database cannot enforce

The rule under test is a governance rule: **a party must always keep ≥1 authorized signatory.** Two signatories resign at the same instant. It is a **count/absence constraint** — a property of the *set* of rows, not of any single row — so it cannot be expressed as a unique index, foreign key, or `CHECK`. The database has nothing to enforce; correctness depends entirely on the isolation level the engine provides.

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

**Write skew** is the anomaly: each transaction reads the same predicate (`countAuthorized → 2`), writes a **different** row, and both commit. Snapshot isolation detects only *write-write* conflicts, so disjoint writes pass through; a serializable engine tracks *read-write* dependencies and detects the cycle.

### 3.2 High-level implementation

Same rule, same port, same harness, two engines — the only difference is the default isolation level.

```text
core/                SignatoryGuard (the rule) · SignatoryStore (the port) · Tx (the surface)
adapter-mongo/       MongoSignatoryStore   — snapshot (engine default, never overridden)
adapter-cockroach/   JdbcSignatoryStore    — strict SERIALIZABLE (engine default, never lowered)
e2e/                 Cucumber scenarios + the latch harness + the evidence report
docker/              docker-compose files + schema init
```

Three design decisions make the result trustworthy:

1. **The invariant lives in an engine-agnostic `core`.** `SignatoryGuard.revoke` is byte-identical on both engines, so any difference is attributable to the adapter — and therefore to the isolation level.
2. **Raw drivers keep the isolation level visible.** MongoDB sync driver and plain JDBC; no ORM, and the code never calls `setTransactionIsolation`. `setAutoCommit(false)` stays at CockroachDB's `SERIALIZABLE` default.
3. **A latch forces the one interleaving that exhibits the anomaly.** A `CountDownLatch(2)` barrier makes both transactions read *then* write, removing scheduler randomness.

```java
// MongoSignatoryStore — snapshot; countAuthorized reads the pre-write snapshot
public <T> T inTransaction(Function<Tx, T> action) {
    try (ClientSession session = client.startSession()) {
        session.startTransaction();
        try { T r = action.apply(new MongoTx(session, signatory(), counter()));
              session.commitTransaction(); return r; }
        catch (RuntimeException e) { session.abortTransaction(); throw e; }
    }
}

// JdbcSignatoryStore — strict SERIALIZABLE (the CockroachDB default, never lowered)
try (Connection connection = DriverManager.getConnection(url)) {
    connection.setAutoCommit(false);   // stays at SERIALIZABLE
    try { T r = action.apply(new JdbcTx(connection)); connection.commit(); return r; }
    catch (Exception e) { rollback(connection); throw ...; }
}
```

Two mitigations close or absorb the gap — they are **not interchangeable**:

- **Hot-row counter (engineer the conflict).** If snapshot isolation is the only option, every mutation first writes a shared `party_counter` row, manufacturing a write-write conflict the engine *can* detect. *Cost:* a hot row serialises every resignation for a party. *Risk:* it is a discipline — one path that omits `touch` reopens the hole with no runtime signal.
- **Retry loop (absorb the error).** On a serializable engine the work is *absorption*: catch `SQLSTATE 40001`, re-read, re-attempt. The retry reads `1` and the guard refuses — deterministically (`isSerializationFailure`).

### 3.3 Outcome

Representative traces (the interleaving shape is fixed by the latch; which thread loses varies, the end state does not):

```text
# MongoDB — the failure is SILENT: two success responses, invariant broken
tx-alice | READ  party=P1 -> 2 authorized
tx-bob   | READ  party=P1 -> 2 authorized
tx-alice | WRITE signatory=alice authorized=false
tx-bob   | WRITE signatory=bob   authorized=false   <-- different documents: no conflict
tx-alice | COMMIT revoked=true
tx-bob   | COMMIT revoked=true
harness  | VERIFY party=P1 authorized=0 (minimum required=1)
```

```text
# CockroachDB — the failure is LOUD: one abort, invariant held
tx-alice | WRITE signatory=alice authorized=false
tx-bob   | ABORT SQLSTATE 40001 (RETRY_SERIALIZABLE)
harness  | VERIFY party=P1 authorized=1 (minimum required=1)
```

Reproducibility: the verdict table was byte-identical across runs. What is asserted — end states, commit counts, error codes — is exactly what is stable; which thread loses is not.

## 4. Decision implications

- Snapshot isolation is **silent** about count/absence invariants; serializable **prevents** the anomaly with no application coordination.
- The decision axis is **isolation level, not topology** — recorded in write-skew ADR-006 and carried into native ADR-001.
- If MongoDB is retained, a **write-skew control standard** (conflict token / hot-row counter / partial unique index) is mandatory for INV-01/02/03 (baseline ADR-3), now with measured backing.

## 5. Limitations and falsification

- **Existence proof, not a frequency estimate.** The interleaving is *forced* by a latch; it proves the anomaly is reachable, not how often it occurs.
- **Single-node, default isolation, one invariant.** No read/write-concern tuning and no explicit isolation overrides.
- **The guarded scenario validates one mitigation, not all of them.**
- **Falsification:** (1) raise MongoDB's isolation to serializable and show the skew still occurs; (2) lower CockroachDB to snapshot and show the skew appears; (3) omit the counter write on one guarded path and show the invariant still breaks.

## 6. Follow-ups

| # | Follow-up | Owner | Blocks |
| --- | --- | --- | --- |
| F4 | Replace the **assumed invariant catalog** (INV-01/02/03) with real business rules; run the write-skew overlay against each. | Business + Arch | ADR-3 ratification |
| F5 | Run the three **falsification tests**. | QA | Confidence in O1–O4 |

## Sources

`48_WriteSkewIsolation` — article, `docs/DESIGN.md`, `docs/reports/write-skew-evidence-2026-09-26.md`, ADR-001…006. Baseline context: `00-baseline/invariant-catalog.md`.


```