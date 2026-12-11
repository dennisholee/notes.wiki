```
# KDD: API Design for Multi-SOR Version Adapters Supporting ETag / If-Match

---

## 1. Problem Statement

The Spring microservice exposes `PUT`/`PATCH` over composite resources owned by multiple SOR APIs, each with a different version contract (numeric body field, opaque string etag, header-only, server-managed). The microservice must fetch, merge, and write back to each SOR with the correct version, and return each SOR's merged record separately — while presenting one composite ETag to clients.

---

## 2. Background

- SOR-A: numeric `@Version`, accepts `If-Match` and body `version`; validates.
- SOR-B: opaque string etag (`If-Match: W/"..."`); no numeric version.
- SOR-C: ignores client versions; locks server-side only.
- Composite resources aggregate SORs (e.g., order v`1` from A, inventory v`"v2-abc"` from B); both versions returned and routed back.
- External contract: **Option 1 (ETag / If-Match)** with one composite ETag (e.g., `W/"order-1|inventory-v2-abc"`).

---

## 3. Constraints

- Cannot change SOR APIs.
- Only one `ETag` per HTTP response.
- Hibernate often ignores caller-set `@Version` on `save()`; validation must rely on SOR `WHERE version = ?` or microservice pre-validation.
- No distributed transaction; partial failure needs compensation.
- Composite ETag codec stays non-generic (stringified versions).

---

## 4. Assumptions

- Clients treat composite ETag as opaque.
- SORs return current version on `GET`.
- Conflicts surface as `OptimisticLockingFailureException` / `409` / `412`.
- Microservice is sole writer to SORs for these resources.
- SOR membership per resource is stable at configuration time.
- All proposals support: declarative config, fetch-before-merge, merge payload with record, return merged records separately.

---

## 5. Options

| | **A: Declarative (YAML)** | **B: Java Fluent API (Generics)** | **C: Annotation-Driven + AOP** |
|---|---|---|---|
| **Summary** | SOR version behavior and merge rules declared in YAML; loaded into registry at startup. | Generic builder per SOR (`SorAdapterBuilder<R, V>`); version and record types pinned at compile time. | Annotations on DTOs (`@SorBinding`, `@CompositeResource`); AOP performs fetch, merge, route, response. |
| **Description** | `sor-adapters.yaml` per SOR: `versionField`, `versionType`, `etagSource`, `transport`, `mergeStrategy`, `fetchRequired`. On write: consult config → fetch if required → Jackson `readerForUpdating` merge → write with native transport → return `{ "sorName": { "record": {...}, "version": "..." } }` + re-encoded ETag.<br><br>**GET:** `ETag: W/"order-1\|inventory-v2-abc"`; body `{"orderId":123,"status":"SHIPPED","inventory":{"sku":"SKU-001","quantity":50}}`<br>**PUT:** `If-Match: W/"order-1\|inventory-v2-abc"`; body `{"status":"DELIVERED","inventory":{"quantity":45}}`<br>**Writes:** SOR-A body `version:1`; SOR-B `If-Match: "v2-abc"`. | `SorAdapterBuilder.forSora("sor-a", OrderRecord.class, Long.class).versionFrom(OrderRecord::getVersion).transport(BODY).fetchBeforeMerge(SEQUENTIAL).build()`. Merger is `BiFunction<R, Object, R>`. `CompositeResultBuilder.addRecord(adapter, writeResult).build()` emits response + ETag.<br><br>**GET / PUT / Writes:** identical wire format to A; types enforced at compile time. | `@CompositeResource` on DTO class; `@SorBinding(sor="sor-a", versionTransport=BODY, versionField="version")` on fields. `CompositeResourceAspect` issues `GET` per SOR, merges annotated fields, writes, and `ResponseBodyAdvice` serializes `SorRecordMap`.<br><br>**GET / PUT / Writes:** identical wire format to A; no adapter code at call site. |
| **Pros** | • Add SOR via YAML only, no redeploy<br>• Centralized, auditable config<br>• Ops can adjust behavior independently<br>• No DTO/controller intrusion | • Compile-time `<R, V>` safety; version-type and merge-type mismatches are compile errors<br>• Fluent style matches Spring `RestClient`<br>• Merge customizable via lambdas | • Minimal boilerplate — annotate DTOs only<br>• Annotations document SOR ownership<br>• Cross-cutting logic centralized in one aspect |
| **Cons** | • YAML errors surface only at runtime<br>• Complex conditional merges hard to express<br>• Weak type safety (`versionType` is a string)<br>• Limited IDE support | • Add SOR requires code change + redeploy<br>• Logic spread across builder calls<br>• Registry iteration loses per-adapter generics (`SorAdapter<?, ?>`) | • AOP/reflection overhead, harder debugging<br>• Annotation expressiveness limited<br>• Intrusive to DTOs<br>• Weakest type safety |
| **Notes** | Validate YAML against JSON Schema at startup; `versionType` as enum (`NUMERIC`, `STRING`, `UUID`, `TIMESTAMP`); ETag codec stays `Map<String, String>`. | Self-typed chaining; `forSora(name, Class<R>, Class<V>)` infers types; typed registry `get(name, Class<R>, Class<V>)`; codec stays non-generic. | Use annotation processor for compile-time target checks; log resolved bindings per request; restrict `@CompositeResource` to controllers. |
| **Score (out of 5)** | **3.5** | **4.5** | **3** |
| **Remarks** | Best for many frequently changing SORs; type-safety gap is the main cost. | Best overall: strongest type safety and DX; cost is redeploy per SOR change. | Best when DTOs already encode SOR ownership and merges are simple overlays. |

**Recommendation**: Adopt **B (generic Fluent API)** as the primary mechanism — compile-time `<R, V>` safety prevents the version-type and merge-type crossings that cause silent lost updates. Use **A** only if adapter behavior must change without redeployment. Use **C** only if DTO annotations are already the team's convention and merges are simple. In all cases: composite ETag codec stays non-generic, registry is typed at retrieval, fetch-before-merge is mandatory for SOR-C-type APIs.
```