```
# KDD: Version Management Across Multiple SOR APIs in a Spring Microservice

---

## 1. Problem Statement

The Spring microservice exposes `PUT`/`PATCH` over resources owned by one or more System of Record (SOR) APIs. Each SOR uses Spring Data optimistic locking via a `@Version` attribute, but expresses and validates versions differently (numeric body field, opaque string etag, header-only, server-managed only). The microservice must obtain, carry, and propagate the correct version to the owning SOR so concurrent updates are detected, not silently lost — including for composite resources whose SOR versions must coexist.

---

## 2. Background

- Microservice is an intermediary; SORs own the data.
- SOR types observed:
  - **SOR-A**: Spring Data JPA style, numeric `@Version`, accepts `If-Match` and body `version`; truly validates.
  - **SOR-B**: SAP/OData style, opaque string etag (`If-Match: W/"..."`), no numeric version.
  - **SOR-C**: Legacy; ignores client versions, locks server-side only (Hibernate `save()` overwrites caller-set `@Version`).
- Supports **PUT** (full replace) and **PATCH** (partial update).
- Composite resources aggregate data from multiple SORs (e.g., order from SOR-A v`1`, inventory from SOR-B v`"v2-abc"`); both versions must be returned and routed back.

---

## 3. Constraints

- Cannot change SOR APIs; must adapt to their contracts.
- HTTP allows only one `ETag` per response.
- Hibernate/Spring Data often ignores a caller-set `@Version` on `save()` if the entity is fetched first; validation must rely on the SOR's `WHERE version = ?` or microservice pre-validation.
- If `@Retryable` wraps `@Transactional` with the transaction proxy outermost, optimistic-lock failures mark the transaction rollback-only and retries run in a dead transaction.
- No distributed transaction across SORs; partial failure requires compensation, not rollback.
- `PATCH` bodies may be sparse; keep version metadata separate where possible.

---

## 4. Assumptions

- Clients can participate in versioning (Options 1, 2) or explicitly cannot (Option 3).
- Microservice maintains an **SOR adapter registry**: version field name, type, transport (header/query/body), and whether the SOR truly validates.
- SORs return current version on `GET` (body field or etag header).
- Conflicts surface as `OptimisticLockingFailureException` / HTTP `409`/`412`.
- Retries are bounded (e.g., 3) with backoff; only optimistic-lock exceptions are retried.
- Clients treat version tokens as opaque pass-through values.

---

## 5. Options

| | **Option 1: ETag / If-Match** | **Option 2: Body Version Field** | **Option 3: Fetch-then-Retry** |
|---|---|---|---|
| **Summary** | Versions travel in HTTP headers; microservice issues a composite ETag and parses it back on write. | Client sends a `versions` object in the body; microservice routes each version to its SOR in that SOR's native format. | Client sends no version; microservice fetches current versions, writes, and retries on conflict. |
| **Description** | On `GET`, builds one opaque composite ETag from all SOR versions; on write, parses `If-Match` and converts each component to the owning SOR's expected format.<br><br>**GET response:**<br>`ETag: W/"order-1\|inventory-v2-abc"`<br>`{"orderId":123,"status":"SHIPPED","inventory":{"sku":"SKU-001","quantity":50}}`<br><br>**PUT request:**<br>`If-Match: W/"order-1\|inventory-v2-abc"`<br>`{"status":"DELIVERED","inventory":{"quantity":45}}`<br><br>**Microservice writes:** SOR-A `If-Match: "1"` + body `version:1`; SOR-B `If-Match: "v2-abc"`. | Response carries a named `versions` object; client echoes it on write. Microservice routes via adapter registry: SOR-A numeric body field; SOR-B string → `If-Match`; SOR-C pre-validated via `GET`+compare (no version sent).<br><br>**GET response:**<br>`{"orderId":123,"status":"SHIPPED","inventory":{"sku":"SKU-001","quantity":50},"versions":{"order":1,"inventory":"v2-abc"}}`<br><br>**PUT request:**<br>`{"status":"DELIVERED","inventory":{"quantity":45},"versions":{"order":1,"inventory":"v2-abc"}}`<br><br>**Microservice writes:** SOR-A body `version:1`; SOR-B `If-Match: "v2-abc"`; SOR-C pre-validate. | Microservice does `GET` (all SORs) → apply changes → write with fetched versions → on `409`/`412`, re-fetch and retry (bounded, backoff). Only viable path for SOR-C.<br><br>**PUT request (no version):**<br>`{"status":"DELIVERED","inventory":{"quantity":45}}`<br><br>**Internal fetch:** SOR-A `version:1`; SOR-B `etag:"v2-abc"`.<br><br>**Writes:** SOR-A `If-Match: "1"`; SOR-B `If-Match: "v2-abc"`. On `409`, re-fetch (SOR-A → `2`) and retry `If-Match: "2"`.<br><br>**Conflict after retries:**<br>`409 {"title":"Concurrent modification","detail":"Please retry."}` |
| **Pros** | • Standards-compliant REST<br>• Version metadata separated from body<br>• Works well with sparse `PATCH`<br>• Single concurrency token at API boundary<br>• Clients need no SOR knowledge | • Explicit and easy to document<br>• Supports heterogeneous types naturally<br>• No header parsing<br>• Composite versions expressed clearly<br>• IDE/tooling friendly | • Zero client burden<br>• Only viable option for SOR-C<br>• Resilient via bounded retry<br>• Encapsulates SOR heterogeneity |
| **Cons** | • One ETag per response forces custom composite codec<br>• Weak/strong validator differences need normalization<br>• Simple HTTP tooling may mishandle composite ETags | • Silent lost updates if SOR ignores body version (needs pre-validation)<br>• Metadata mixed with payload<br>• Clients must echo `versions` correctly<br>• Type conversion at boundary | • Extra `GET` adds latency<br>• Race window makes retry mandatory<br>• Retry/transaction proxy ordering pitfall<br>• Partial failure needs compensation<br>• Conflict surfaces only after retries |
| **Notes** | Composite ETag is opaque; never compare across SORs. Normalize `W/` per SOR. Map SOR `412`/`409` to client with component identification. | Adapter registry mandatory. SOR-C: pre-validate and return `409` before writing. Never assume `save()` honors a set `@Version`. | Keep retry proxy outside transaction proxy (`@EnableRetry(order = 1)`) or split with `REQUIRES_NEW`. Retry only optimistic-lock exceptions; cap with backoff. |
| **Score (out of 5)** | **4** | **3.5** | **3** |
| **Remarks** | Best default for a clean public API; cost is the composite-ETag codec. | Best for internal/controllable clients; capped by the Hibernate-ignore trap. | Best as fallback for SOR-C-type APIs and non-version-aware clients; not ideal alone. |

**Recommendation**: Use **Option 1** as the uniform external contract, backed by the **SOR adapter registry**; internally route via **Option 2** translation, and apply **Option 3** fetch-then-retry for SORs that ignore client versions. The three are complementary layers, not exclusive choices.
```