# KDD: Version Management Across Multiple SOR APIs in a Spring Microservice

---

## 1. Problem Statement

The Spring microservice exposes `PUT`/`PATCH` over composite resources owned by one or more System of Record (SOR) APIs. Each SOR uses Spring Data optimistic locking via a `@Version` attribute, but expresses and validates versions differently (numeric body field, opaque string etag, header-only, server-managed only). The microservice must obtain, carry, and propagate the correct version to the owning SOR so concurrent updates are detected — including for composite resources whose SOR versions must coexist in a single response.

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

- Clients can participate in versioning (all three proposals) and treat version tokens as opaque pass-through values.
- SORs return current version on `GET` (body field or etag header).
- Conflicts surface as `OptimisticLockingFailureException` / HTTP `409`/`412`.
- The microservice is the sole writer to the SORs for these resources (no external concurrent writers beyond what optimistic locking guards).
- A single resource's SOR membership is stable and known at configuration time.

---

## 5. Options

All three proposals implement **Option 1 (ETag / If-Match)** with a **composite ETag** at the API boundary, and all four required elements: (1) a declarative configuration mechanism, (2) fetch-before-merge, (3) merge request payload with the fetched record, (4) return each merged record separately. They differ in **how the adapter is configured and how type safety is achieved**.

| | **Proposal A: Declarative (External YAML)** | **Proposal B: Java Fluent API (Generics)** | **Proposal C: Annotation-Driven + AOP** |
|---|---|---|---|
| **Summary** | SOR version behavior and merge rules declared in external YAML; loaded into `SorAdapterRegistry` at startup; routed dynamically at runtime. | Type-safe generic builder per SOR (`SorAdapterBuilder<R, V>`); version type, record type, and merger pinned at compile time; composite result assembled fluently. | Custom annotations on DTOs (`@SorBinding`, `@CompositeResource`); AOP aspect reads annotations at runtime and performs fetch, merge, route, and composite response automatically. |
| **Description** | `sor-adapters.yaml` declares per SOR: `versionField`, `versionType`, `etagSource`, `transport`, `mergeStrategy`, `fetchRequired`. On write, microservice consults config, fetches if required, merges via Jackson `readerForUpdating`, writes with native transport, returns `{ "sorName": { "record": {...}, "version": "..." } }` and a re-encoded composite ETag.<br><br>**GET response:** `ETag: W/"order-1\|inventory-v2-abc"` with body `{"orderId":123,"status":"SHIPPED","inventory":{"sku":"SKU-001","quantity":50}}`<br><br>**PUT request:** `If-Match: W/"order-1\|inventory-v2-abc"` with body `{"status":"DELIVERED","inventory":{"quantity":45}}`<br><br>**Writes:** SOR-A body `version:1`; SOR-B `If-Match: "v2-abc"`. | Generic builder: `SorAdapterBuilder.forSora("sor-a", OrderRecord.class, Long.class).versionFrom(OrderRecord::getVersion).transport(BODY).fetchBeforeMerge(SEQUENTIAL).build()`. Merger is `BiFunction<R, Object, R>` (built-in Jackson or lambda). `CompositeResultBuilder.addRecord(adapter, writeResult)` collects typed results; `build()` emits composite response and ETag.<br><br>**GET response:** same composite ETag and body as Proposal A.<br><br>**PUT request:** same `If-Match` and body as Proposal A.<br><br>**Writes:** identical to Proposal A; types enforced at compile time. | `@CompositeResource` on the aggregate DTO class; `@SorBinding(sor="sor-a", versionTransport=BODY, versionField="version")` on fields/nested objects. `CompositeResourceAspect` intercepts the controller method, issues `GET` per declared SOR (parallel configurable), merges annotated fields into fetched records, writes with native transport, and `ResponseBodyAdvice` serializes the `SorRecordMap` into the composite response with re-encoded ETag.<br><br>**GET response:** same composite ETag and body as Proposal A.<br><br>**PUT request:** same `If-Match` and body as Proposal A; no adapter code at call site. |
| **Pros** | • Adding a SOR is a YAML edit, no code change or redeploy of adapter logic<br>• Configuration centralized and auditable<br>• Operations teams can adjust behavior independently<br>• No intrusion into DTOs or controllers | • Compile-time type safety on version type `<V>` and record type `<R>`<br>• Version-type mismatch (Long vs String) becomes a compile error<br>• Merge-type mismatch caught at compile time<br>• Fluent style consistent with Spring `RestClient`<br>• Merge logic customizable via lambdas | • Minimal boilerplate — annotate DTOs only<br>• Annotations double as documentation of SOR ownership<br>• No adapter configuration or builder code at call sites<br>• Centralized cross-cutting behavior in one aspect |
| **Cons** | • YAML schema errors surface only at runtime<br>• Complex conditional merge logic hard to express declaratively<br>• Weak type safety — `versionType` is a string in config<br>• IDE support for custom YAML is limited | • Adding a SOR requires code change and redeployment<br>• Adapter logic spread across builder calls, less globally visible<br>• Team must learn the Fluent API conventions<br>• Registry iteration loses per-adapter generics (`SorAdapter<?, ?>`) | • AOP and reflection add runtime overhead and debugging difficulty<br>• Annotation expressiveness limited — complex merges fall back to code<br>• Intrusive to existing DTOs<br>• Weakest type safety of the three<br>• Implicit behavior harder to trace than explicit calls |
| **Notes** | Validate YAML against a JSON Schema at startup and fail fast. Keep `versionType` as an enum (`NUMERIC`, `STRING`, `UUID`, `TIMESTAMP`) to recover some type safety. Composite ETag codec stays non-generic (`Map<String, String>`). | Use self-typed chaining (`SorAdapterBuilder<R, V>` returns itself) and `forSora(name, Class<R>, Class<V>)` so `R`/`V` are inferred for the whole chain. Keep the registry and ETag codec non-generic at their boundaries; restore types at the call site with a checked `get(name, Class<R>, Class<V>)`. | Use an annotation processor to validate `@SorBinding` targets at compile time where possible. Log the resolved SOR bindings per request for traceability. Restrict `@CompositeResource` to controller methods to bound AOP scope. |
| **Score (out of 5)** | **3.5** | **4.5** | **3** |
| **Remarks** | Best when SOR count is large and adapter behavior changes frequently without redeploying code; type-safety gap is the main cost. | Best overall: strongest type safety, best developer experience, flexible merge customization. Cost is redeployment per SOR change and a slightly steeper learning curve. | Best when DTOs already encode SOR ownership and boilerplate must be minimal; weakest type safety and hardest to debug make it a niche fit. |

**Recommendation**: Adopt **Proposal B (generic Java Fluent API)** as the primary adapter mechanism. It gives compile-time guarantees that the version type (`Long` for SOR-A, `String` for SOR-B) and the merge record type cannot be crossed — the exact class of bug that causes silent lost updates. Use **Proposal A** only if SOR adapter behavior must change without redeployment. Use **Proposal C** only if DTO annotations are already the team's convention and merge logic is strictly simple overlays. In all cases, keep the composite ETag codec non-generic (`Map<String, String>`) and the registry typed-at-retrieval, with fetch-before-merge mandatory for SOR-C-type APIs.