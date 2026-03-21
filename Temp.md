
## Core Design Principles

| Principle | Description | OAS Expression |
|-----------|-------------|----------------|
| **Contract‑First DDD** | The Customer Aggregate defines the schema boundary. Entities carry a **globalId** (UUID) and are mutable; Value Objects (e.g., ISO‑4217 currency, CountryCode) are immutable and defined as simple types or schemas without identity. **Value objects MUST include pattern/format constraints for ISO standards (e.g., CountryCode `^[A-Z]{2}$`, CurrencyCode `^[A-Z]{3}$`).** Discriminators (e.g., `partyTypeCode`) enable polymorphic sub‑schemas for entities such as Individual vs Organization. Enums SHOULD include an `'unknown'` fallback value to allow safe extensibility. | `components.schemas.Customer` (Entity) vs. `components.schemas.CurrencyCode` (Value Object) |
| **Sub‑resource Ownership** | Sub‑resources belong strictly to the root aggregate. Collections are replaced atomically with **PUT**; granular updates use **PATCH (JSON Merge Patch)**. **POST is forbidden for sub‑resource creation unless explicitly allowed by domain specification.** | `PUT /parties/{id}/formalPartyIdentifiers` (replace collection) <br> `PATCH /parties/{id}/formalPartyIdentifiers/{itemId}` (partial) |
| **POST Search Pattern** | Complex, potentially sensitive queries are expressed via **POST /{resource}/search** to avoid leaking identifiers in URLs and to bypass length limits. **The filter payload MUST follow a structured grammar (see POST Search Pattern section).** | `POST /parties/search` |
| **State Signalling** | Optimistic locking for the Golden Source of Record (GSoR) uses **ETag**; local read‑replicas expose **Last-Modified** for eventual‑consistency checks. | `GET` responses include `ETag` and `Last-Modified` headers |
| **Idempotency & Saga Support** | All state‑changing operations require an **X-Idempotency-Key** header. Long‑running sagas return **202 Accepted** with a **Location** header pointing to a status poll endpoint. | `POST /parties` → `202 Accepted`, `Location: /operations/{opId}` |
| **Regulatory Schema Injection** | GDPR (`isRestricted`, `dataSubjectConsent`) and BCBS 239 (`dataLineage`) objects are **mandatory** in every response payload. | Defined in `components.schemas.BaseResponse` and referenced via `allOf` |
| **Developer Experience** | Path‑based versioning (`/v1/`), standardized error responses (RFC 7807), and comprehensive examples improve onboarding. | `servers` with versioned paths; `components.responses.ErrorResponse` |
| **CAP/PACELC Awareness** | Write‑heavy paths (GSoR) prioritize **Consistency over Availability** (CP) due to financial correctness. Read‑heavy paths (local replicas) favor **Availability** (AP) per PACELC trade‑off: *If network partition, choose Availability; else, choose Low Latency*. | Documented in section “Consistency Guarantees” |

---

## Method Level Guidelines

### 1. Global Standards (Baseline)

* **Protocol** – HTTPS only, TLS 1.2+.
* **Content‑Negotiation** – `application/json` request and response bodies. Support `application/problem+json` for errors.
* **Character Encoding** – UTF‑8.
* **Date/Time** – RFC 3339 timestamps, UTC offset `Z`.
* **Identifier Format** – Global IDs: UUID‑4 (canonical lowercase). Local IDs: domain‑specific strings, max length 64.
* **Headers** –  
  * `Accept: application/json`  
  * `Content-Type: application/json` (for bodies)  
  * `Trace-Context`: W3C Trace Context header (`traceparent`) for distributed tracing  
  * `X-Idempotency-Key`: UUID v4 for POST/PUT/PATCH/DELETE (mandatory)  
  * `ETag` (strong validator) on GET/PUT/PATCH responses  
  * `Last-Modified` (weak validator) on GET responses from replicas  
* **Security** – OAuth 2.0 Client Credentials / Authorization Code with JWT bearer tokens; scopes map to aggregate‑level permissions (`party.read`, `party.write`).  
* **Rate Limiting** – Respond with `429 Too Many Requests` and `Retry-After` header.  
* **Timeouts** – Server‑side: 30 s for synchronous ops; long‑running ops use async pattern (202). Client‑side recommended: 10 s connect, 30 s read.  
* **Nullable Fields** – **Optional fields MUST be omitted entirely rather than set to `null`.** Schemas **MUST NOT** include `nullable: true` unless representing a true null state (e.g., `middleName`). Empty arrays (`[]`) denote an intentionally empty collection and are valid where the schema permits.  
* **Schema Design Rules** –  
  * All object schemas **MUST** explicitly define `properties` and set `additionalProperties: false` unless explicitly documented as extensible.  
  * Server‑generated fields (`globalId`, `partyIdentifier`, `dataLineage`) **MUST** be marked `readOnly: true` in request payload schemas (POST/PUT/PATCH) and **OMITTED** from `required` arrays.  
  * Value objects representing ISO‑standard codes **MUST** include pattern constraints (e.g., `countryCode: { type: string, pattern: '^[A-Z]{2}$', example: 'US' }`, `currencyCode: { type: string, pattern: '^[A-Z]{3}$', example: 'USD' }`).  
  * Enums **SHOULD** include an `'unknown'` value to allow future extensibility without breaking changes.  
  * **readOnly** fields appear only in responses; **writeOnly** fields (e.g., raw credentials) appear only in requests and are NEVER returned in responses.  

### 2. GET (Read)

* **Purpose** – Retrieve a single entity or a read‑only list.  
* **Path** – `GET /v1/{resource}/{id}`  
* **Query Parameters** – Only for pagination, filtering non‑sensitive attributes (`page`, `size`, `sort`). Sensitive filters must go via POST search.  
* **Response** –  
  * `200 OK` with payload conforming to `BaseResponse`.  
  * `ETag` (strong) for optimistic locking on updates.  
  * `Last-Modified` for replica freshness checks.  
* **Cacheability** – `Cache-Control: private, max-age=60` (adjust per data freshness SLA).  
* **Errors** – `404 Not Found`, `410 Gone` (if purged), `400 Bad Request` (invalid ID format), `429`, `5xx`.

### 3. POST (Create)

* **Purpose** – Create a new Aggregate or Entity.  
* **Create Path** – `POST /v1/parties`  
* **Search Path** – `POST /v1/parties/search` (see POST Search Pattern).  
* **Request Body** – Must contain **mandatory** regulatory fields (`isRestricted`, `dataLineage`). Fields such as `globalId`, `partyIdentifier`, and `dataLineage` are **readOnly** for create operations and MUST NOT be supplied; they are generated/populated by the server.  
* **Idempotency** – `X-Idempotency-Key` required; duplicate key returns same response (including Location header for async).  
* **Response** –  
  * Synchronous create: `201 Created`, `Location: /v1/parties/{newId}`, `ETag`.  
  * Asynchronous long‑running (e.g., global merge): `202 Accepted`, `Location: /v1/operations/{opId}`, `Retry-After`.  
* **Errors** – `400` (validation), `409 Conflict` (duplicate globalId), `422 Unprocessable Entity` (business rule), `429`, `5xx`.

### 4. POST (Search/Query)

* **Purpose** – Execute complex searches, filtering on sensitive attributes, or using large criteria sets that exceed URL length limits.
* **Path** – POST /v1/{resource}/search
* **Request Body** -
Contains filter criteria (e.g., taxId, legalName).
Supports advanced operators (match, range, contains).
Includes pagination and sorting parameters to keep the interface stateless.
* **Idempotency** – Naturally idempotent as a read operation; X-Idempotency-Key is optional but recommended if the search triggers expensive server-side processing or temporary resource allocation.
* **Response** –
200 OK with a wrapped list conforming to BaseResponse.
Includes metadata for navigation (totalElements, totalPages).
Cache-Control: no-store (standard for POST) or private if results are stable and non-sensitive.
* **Errors** – 400 Bad Request (invalid filter syntax), 403 Forbidden (unauthorized filter criteria), 413 Payload Too Large, 429, 5xx. 

### 5. PUT (Replace)

* **Purpose** – Full‑state replacement of an entity **or** a sub‑resource collection.  
* **Path** – `PUT /v1/parties/{id}` (entity) or `PUT /v1/parties/{id}/formalPartyIdentifiers` (collection).  
* **Request** – Must include current `ETag` in `If-Match` header for optimistic locking (GSoR).  
* **Body** – Complete representation; missing fields are treated as **null** and will be cleared unless the schema marks them `readOnly`. ReadOnly fields (e.g., `globalId`, `partyIdentifier`) are ignored if present and retain their server‑assigned values.  
* **Idempotency** – `X-Idempotency-Key` required.  
* **Response** –  
  * `200 OK` with updated entity and new `ETag`.  
  * For collection replace: `200 OK` with updated collection array.  
* **Errors** – `400`, `404`, `409` (version mismatch via `412 Precondition Failed` if `If-Match` missing/mismatch), `422`, `429`, `5xx`.

### 6. PATCH (Partial Update)

* **Purpose** – Granular, mutable updates to individual fields or sub‑resource items.  
* **Path** – `PATCH /v1/parties/{id}` (entity) or `PATCH /v1/parties/{id}/formalPartyIdentifiers/{itemId}` (sub‑item).  
* **Patch Format** – **JSON Merge Patch** (RFC 7386) only. The `Accept-Patch` header MUST be `application/merge-patch+json`; any other value (including `application/json-patch+json`) results in `415 Unsupported Media Type`.  
* **Precondition** – `If-Match: <current ETag>` required for GSoR writes; optional for replica‑only fields (treated as eventual).  
* **Idempotency** – `X-Idempotency-Key` required.  
* **Response** –  
  * `200 OK` with updated resource and new `ETag`.  
  * `204 No Content` if the update is semantically empty (still return ETag? recommend 200 with same ETag).  
* **Errors** – Same as PUT, plus `400` for malformed patch, `422` for illegal state transitions.

### 6. DELETE (Remove)

* **Purpose** – Logical deletion (soft‑delete) or hard removal where regulated.  
* **Path** – `DELETE /v1/parties/{id}`  
* **Precondition** – `If-Match` with current ETag (optional for soft‑delete if using tombstone flag).  
* **Idempotency** – `X-Idempotency-Key` required; repeat DELETE with same key returns `204` (or `200` with deletion receipt).  
* **Response** –  
  * `204 No Content` (successful removal).  
  * `200 OK` with deletion receipt (includes `deletedAt` timestamp).  
* **Errors** – `404` (already deleted), `409` (delete blocked by business rule, e.g., active accounts), `412` (ETag mismatch), `429`, `5xx`.

### 7. HEAD & OPTIONS (Metadata)

* **HEAD** – Mirrors GET response headers (ETag, Last-Modified, Cache‑Control) without body. Useful for freshness checks.  
* **OPTIONS** – Returns `Allow` header listing supported methods; **must** include `Accept-Patch: application/merge-patch+json`.  
* **Responses** – `200 OK` with minimal body (optional) or `204 No Content`.  
* **Errors** – `405 Method Not Allowed` if method not supported for the resource.

### 8. Common Error Responses by Method

All errors follow **RFC 7807** (`application/problem+json`).

| Status | Title | Typical Use‑Case | Example `type` URI |
|--------|-------|------------------|--------------------|
| 400 | Bad Request | Malformed JSON, missing mandatory fields, invalid UUID format | `https://api.example.com/problems/v1/bad-request` |
| 401 | Unauthorized | Missing or invalid Bearer token | `https://api.example.com/problems/v1/unauthorized` |
| 403 | Forbidden | Valid token but insufficient scope (`party.write` missing) | `https://api.example.com/problems/v1/forbidden` |
| 404 | Not Found | Resource does not exist or has been purged | `https://api.example.com/problems/v1/not-found` |
| 405 | Method Not Allowed | Unsupported HTTP verb on endpoint | `https://api.example.com/problems/v1/method-not-allowed` |
| 409 | Conflict | Duplicate globalId on CREATE, version mismatch on UPDATE (when not using ETag) | `https://api.example.com/problems/v1/conflict` |
| 410 | Gone | Resource intentionally removed (GDPR erasure) | `https://api.example.com/problems/v1/gone` |
| 412 | Precondition Failed | Missing or mismatched `If-Match`/`If-Unmodified-Since` | `https://api.example.com/problems/v1/precondition-failed` |
| 415 | Unsupported Media Type | Request `Content-Type` not `application/json` | `https://api.example.com/problems/v1/unsupported-media-type` |
| 422 | Unprocessable Entity | Semantic validation fails (e.g., invalid date range, business rule) | `https://api.example.com/problems/v1/unprocessable-entity` |
| 429 | Too Many Requests | Rate limit exceeded; include `Retry-After` | `https://api.example.com/problems/v1/too-many-requests` |
| 500 | Internal Server Error | Unexpected server fault | `https://api.example.com/problems/v1/internal-server-error` |
| 503 | Service Unavailable | Dependency down or circuit breaker open | `https://api.example.com/problems/v1/service-unavailable` |

All API error responses must adhere to the RFC 7807 (Problem Details) standard. This structure ensures that both machines and humans can consistently interpret failure reasons across all services.

*All error objects must include:*  

Attribute |	Type |	Description
-|-|-|
type |	URI	| A URI reference that identifies the problem type (e.g., https://api.example.com).
title	| String |	A short, human-readable summary of the problem type.
status |	Integer |	The HTTP status code generated by the origin server for this occurrence.
detail |	String |	A human-readable explanation specific to this occurrence of the problem.
instance |	URI |	A URI reference that identifies the specific occurrence of the problem (e.g., a request ID or JSON pointer).
sourceDetails	| Object	| Metadata regarding the reporting system (EIM ID, App Name, Layer Type).
errors	| Array	| A recursive collection of error objects used to bubble up errors from downstream systems.

**Unified Error Schema (components.schemas):**

```yaml
    SourceDetails:
      type: object
      required: [eimId, applicationName, transactionName, layerType]
      properties:
        eimId:
          type: integer
          example: 239183
        applicationName:
          type: string
          example: "CDMS"
        transactionName:
          type: string
          example: "CUST_UPD_01"
        layerType:
          type: string
          example: "SYSTEM API"

    ErrorComment:
      type: object
      properties:
        comment:
          type: string
          example: "Regex validation failed on field: customerEmail"

    NestedError:
      type: object
      required: [type, title, status, detail, sourceDetails]
      properties:
        type:
          type: string
          example: "/problem-details/types/invalid-email-format"
        title:
          type: string
          example: "Malformed Email Address"
        status:
          type: integer
          example: 400
        detail:
          type: string
          example: "The email address provided 'john.doe@invalid' is missing a top-level domain."
        sourceDetails:
          $ref: '#/components/schemas/SourceDetails'
        errors:
          type: array
          items:
            $ref: '#/components/schemas/ErrorComment'

    ProblemDetails:
      type: object
      required:
        - type
        - title
        - status
        - detail
        - sourceDetails
        - errors
        - instance
        - extendedDetails
        - supportTeamName
        - supportContactEmail
        - errorDateTime
      properties:
        type:
          type: string
          format: uri
          example: "https://api.example.com"
        title:
          type: string
          example: "Invalid Customer Information"
        status:
          type: integer
          example: 400
        detail:
          type: string
          example: "The update request failed because one or more fields contain invalid data or violate business rules."
        sourceDetails:
          $ref: '#/components/schemas/SourceDetails'
        errors:
          type: array
          items:
            $ref: '#/components/schemas/NestedError'
        instance:
          type: string
          example: "/v1/customers/CUST-77421/update"
        extendedDetails:
          type: object
          properties:
            invalidFields:
              type: array
              items:
                type: string
            suggestedFix:
              type: string
          example:
            invalidFields: ["email", "postalCode"]
            suggestedFix: "Ensure email follows RFC 5322..."
        supportTeamName:
          type: string
          example: "Customer Data Management Team"
        supportContactEmail:
          type: string
          format: email
          example: "cdm-support@example.com"
        errorDateTime:
          type: string
          format: date-time
          example: "2024-05-20T16:45:12Z"
```

**Example Error Objects (components.responses):**

```json
{
  "type": "https://api.example.com",
  "title": "Invalid Customer Information",
  "status": 400,
  "detail": "The update request failed because one or more fields contain invalid data or violate business rules.",
  "sourceDetails": {
    "eimId": 239183,
    "applicationName": "CDMS",
    "transactionName": "CUST_UPD_01",
    "layerType": "SYSTEM API"
  },
  "errors": [
    {
      "type": "/problem-details/types/invalid-email-format",
      "title": "Malformed Email Address",
      "status": 400,
      "detail": "The email address provided 'john.doe@invalid' is missing a top-level domain.",
      "sourceDetails": {
        "eimId": 239183,
        "applicationName": "CNS",
        "transactionName": "VAL_SRV",
        "layerType": "SYSTEM_API"
      },
      "errors": [
        {
          "comment": "Regex validation failed on field: customerEmail"
        }
      ]
    }
  ],
  "instance": "/v1/customers/CUST-77421/update",
  "extendedDetails": {
    "invalidFields": ["email", "postalCode"],
    "suggestedFix": "Ensure email follows RFC 5322 and postal code matches the provided state."
  },
  "supportTeamName": "Customer Data Management Team",
  "supportContactEmail": "cdm-support@example.com",
  "errorDateTime": "2024-05-20T16:45:12Z"
}
```

---

## API Lifecycle & Versioning Strategy

### Versioning
* **Path‑Based** – Major version in the URI: `/v1/{resource}...`. Minor/patch versions are **backward‑compatible** and communicated via release notes; no URI change.  
* **Deprecation** – When a version is to be retired, add a `Deprecation` header with a sunset date (ISO‑8601) and a `Warning` header (per RFC 7234) indicating the removal timeline.  
* **Sunset** – After the sunset date, the endpoint returns `410 Gone` with a pointer to the new version.  
* **Tracing** – Use standard W3C Trace Context (`traceparent`) for distributed tracing; custom headers like `X-Request-ID` are deprecated.

### Change Management
* **Breaking Changes** – Only allowed on major version bump. Examples:  
  * removing a required field,  
  * changing data type,  
  * altering HTTP status codes for success scenarios (2xx),  
  * modifying header semantics (e.g., changing meaning of `ETag` or `Last-Modified`),  
  * changing error type URIs (including version segment).  
* **Non‑Breaking** – Adding new optional fields, new endpoints, new enum values (with “unknown” fallback), adding new headers (optional).  
* **Backward‑Compatibility Checks** – Automated CI job that compares the new OAS file against the released baseline using tools like `openapi-diff`; fails if breaking changes are detected without a major version bump.  
* **Schema Evolution Guidelines** –  
  * Use **additive-only** changes for minor/patch versions (add new optional fields, new enum values).  
  * Mark fields slated for removal with `deprecated: true` and provide a removal timeline in the `description`.  
  * Never change the type or meaning of an existing field; if required, introduce a new field and deprecate the old.  
  * For value objects, prefer extending with new pattern‑constrained strings rather than altering existing ones.  
  * Ensure `readOnly`/`writeOnly` semantics are respected: fields that are server‑generated (`globalId`, `dataLineage`) must be `readOnly: true` in request payloads for CREATE/UPDATE and omitted from `required` arrays.  
  * All object schemas **MUST** explicitly define `properties` and set `additionalProperties: false` unless explicitly documented as extensible.

### Documentation & DX
* **Interactive Docs** – Hosted Swagger UI / Redoc at `https://developer.example.com/v1/docs`.  
* **SDK Generation** – OpenAPI Generator produces client libraries (Java, Go, TypeScript) versioned to match the API major version.  
* **Mock Server** – Prism or WireMock instances provide contract‑based mocks for consumer‑driven testing.  
* **Changelog** – Each release includes a `CHANGELOG.md` section summarizing new, deprecated, and removed elements, linked from the `info.x-changeLog` extension.

---

## Appendices (Optional)

### A. Sample Party Schema (OAS 3.1 Snippet)



### B. Header Reference Table

| Header | Direction | Required? | Description |
|--------|-----------|-----------|-------------|
| `Authorization` | Request | Yes (unless public) | Bearer token (`Bearer <jwt>`). |
| `Trace-Context` | Request/Response | Yes | W3C Trace Context header (`traceparent`) for distributed tracing. |
| `X-Idempotency-Key` | Request (POST,PUT,PATCH,DELETE) | Yes | UUID v4; ensures idempotent semantics. |
| `If-Match` | Request (PUT,PATCH,DELETE) | Conditional | Must match current ETag for GSoR writes. |
| `If-Unmodified-Since` | Request (GET,HEAD) | Optional | Weak validation for replica reads. |
| `ETag` | Response | Yes (GET,PUT,PATCH) | Strong validator for optimistic locking. |
| `Last-Modified` | Response | Yes (GET,HEAD from replica) | Timestamp for freshness checks. |
| `Content-Type` | Request/Response | Yes | `application/json` (or `application/problem+json` for errors). |
| `Accept` | Request | Yes | `application/json`. |
| `Accept-Patch` | Request (PATCH) | Yes | Must be `application/merge-patch+json`; any other value results in 415. |
| `Deprecation` | Response | Optional | Sunset date for deprecated version. |
| `Warning` | Response | Optional | Human‑readable deprecation notice. |
| `Retry-After` | Response | Optional (429, 502, 503) | Seconds until retry. |
