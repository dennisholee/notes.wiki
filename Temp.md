```

# KDD: Converging Audit, Metadata, and Change Log into a Relational Database

## 1. Problem Statement

The current MongoDB design uses four collections (`primary`, `audit`, `metadata`, `change log`) with overlapping responsibilities. Migrating to a relational database is an opportunity to **converge these into fewer tables** while preserving four use cases: recent-change search, latest metadata lookup, point-in-time reconstruction, and operational reads. The target database may be **PostgreSQL or CockroachDB**, whose feature differences materially change which options are viable.

## 2. Background

The application writes domain data plus submission/verification metadata. The current write path touches `primary`, then `audit` (append-only snapshot), then `metadata` (latest snapshot + per-attribute change details), then `change log` (per-attribute accumulated history). This is four writes per change and three collections carrying overlapping history. The goal is to reduce table count and write-path complexity without losing audit fidelity or reconstruction capability.

## 3. Constraints

- Must satisfy all four use cases (recent change search, latest metadata, reconstruction, operations).
- Must capture per-attribute change details: who/when/via which app (submit and verify).
- Target database is PostgreSQL **or** CockroachDB — solutions must be evaluated against both.
- Reconstruction must survive loss/corruption of the `primary` table.
- CockroachDB does **not** support triggers; PostgreSQL has no native system-versioned temporal tables.

## 4. Assumptions

- Write volume is moderate; trigger/CDC overhead is acceptable but not free.
- Reconstruction is an occasional recovery operation, not a high-QPS workload.
- The team is comfortable with either PostgreSQL or CockroachDB operational tooling.
- Change metadata (submitter/verifier) arrives with the write and can be persisted in the same transaction as the domain change.

## 5. Options

| | **Option 1: Temporal Table + Attribute Change Table** | **Option 2: Unified Attribute Table + Trigger** | **Option 3: Snapshot Table + Latest View** | **Option 4: Changefeed + External Sink** | **Option 5: Event Sourcing** |
|---|---|---|---|---|---|
| **Description** | - `primary` as system-versioned temporal table auto-archives full snapshots<br>- One `attribute_change_log` table merges metadata + change log<br>- Reconstruction via `FOR SYSTEM_TIME AS OF`<br>- Tech: SQL Server/PG+extension; **not native in CockroachDB** | - Single `unified_change_log` table carries audit snapshot (JSON), metadata, and per-attribute history<br>- DB trigger auto-populates on every write<br>- App writes only `primary`<br>- Tech: PostgreSQL triggers; **unsupported in CockroachDB** | - One `snapshot_log` full-snapshot table (JSON) + `latest_metadata` view<br>- `changed_attributes` JSON array enables attribute search<br>- App writes one row per change<br>- Tech: standard table + view, both DBs | - App writes only `primary`<br>- CockroachDB Changefeed streams row changes to Kafka/storage/Webhook<br>- Downstream consumer writes audit/change-log tables<br>- Tech: CockroachDB Changefeed + sink | - Store event stream instead of current state<br>- Audit/change log/metadata are projections of events<br>- State rebuilt by replay<br>- Tech: DB-agnostic, architecture-level |
| **Pros** | - **High availability**: DB-managed, no app single point<br>- **Maintenance**: low app burden where native<br>- **Resilience**: strongest `AS OF` reconstruction<br>- **App complexity**: low (one extra write)<br>- **Learning curve**: moderate | - **High availability**: single table, simple<br>- **Maintenance**: lowest table count (1)<br>- **Resilience**: JSON snapshot reconstructs rows<br>- **App complexity**: lowest (write primary only)<br>- **Learning curve**: low on PG | - **High availability**: simple table+view<br>- **Maintenance**: easy to reason about<br>- **Resilience**: full JSON snapshot per version<br>- **App complexity**: low (one insert + flag)<br>- **Learning curve**: lowest | - **High availability**: CDC is designed for HA, decoupled<br>- **Maintenance**: app decoupled; sink ops needed<br>- **Resilience**: before/after envelopes enable rebuild<br>- **App complexity**: lowest write path<br>- **Learning curve**: high (CDC + queue) | - **High availability**: append-only, replayable<br>- **Maintenance**: projections must be maintained<br>- **Resilience**: theoretically strongest (full history)<br>- **App complexity**: very high (model refactor)<br>- **Learning curve**: very high |
| **Cons** | - **High availability**: depends on temporal feature maturity<br>- **Maintenance**: extension/trigger emulation on PG<br>- **Resilience**: history table growth needs retention policy<br>- **App complexity**: medium (attribute parsing)<br>- **Learning curve**: moderate-high<br>- **CockroachDB: largely unavailable** | - **High availability**: trigger adds write-path latency<br>- **Maintenance**: trigger logic hard to debug/version<br>- **Resilience**: JSON full-row per attribute is storage-heavy<br>- **App complexity**: lowest<br>- **Learning curve**: low<br>- **CockroachDB: not supported** | - **High availability**: `is_current` flag updates can hotspot<br>- **Maintenance**: view is simple, but JSON parsing in queries<br>- **Resilience**: strong via full JSON<br>- **App complexity**: low<br>- **Learning curve**: lowest<br>- **Attribute query slower than row-per-attribute** | - **High availability**: async, at-least-once, needs idempotency<br>- **Maintenance**: sink/consumer pipeline to operate<br>- **Resilience**: eventual consistency window<br>- **App complexity**: lowest app, highest infra<br>- **Learning curve**: high | - **High availability**: depends on projection infra<br>- **Maintenance**: schema evolution, snapshots, projections<br>- **Resilience**: strongest but complex to operate<br>- **App complexity**: very high<br>- **Learning curve**: very high |
| **Remarks** | Best where temporal tables are native; on CockroachDB only `AS OF SYSTEM TIME` (GC-window limited) partially substitutes audit | Cleanest convergence (1 table) but **ruled out on CockroachDB**; best fit for PostgreSQL | Best cross-DB compatibility; control JSONB size (<1MB on CockroachDB); avoid JSONB in constraints/sorting | **Strongest fit for CockroachDB**, bypasses no-trigger limitation; async trade-off must be accepted | Not justified for audit convergence alone; only if domain is inherently event-driven |
| **Score** | **3.5 / 5** (5 on SQL Server, ~2 on CockroachDB) | **4 / 5** (5 on PG, **1 on CockroachDB**) | **4 / 5** (consistent across both DBs) | **4.5 / 5** (on CockroachDB; ~3 on PG where triggers suffice) | **1.5 / 5** (for this problem) |

### Scoring Rationale (summary)

- **Option 1** scores high only where temporal tables are native; CockroachDB's lack of system-versioned history tables drags it down.
- **Option 2** is the best convergence on PostgreSQL but is **disqualified on CockroachDB** due to missing trigger support.
- **Option 3** is the most balanced and portable, with modest attribute-query performance cost.
- **Option 4** is the **recommended path for CockroachDB**: it directly resolves the no-trigger constraint and minimizes application write complexity at the cost of async consistency and pipeline operations.
- **Option 5** is architecturally the most "converged" but disproportionate to the problem; low score reflects cost/benefit, not theoretical merit.
```