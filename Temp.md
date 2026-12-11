Problem Statement
The PATCH API accepts sparse payloads for resources spanning one or more SOR APIs, each enforcing optimistic locking with a version attribute expressed and validated differently (numeric body field, opaque token, header-only, server-managed only).

A PATCH request carries no reliable version by default, so the API lacks an explicit version-carriage contract for validating against each SOR.

A sparse payload cannot be applied directly; the API must obtain the current record and its version before the update is valid, including composite resources whose SOR versions must be returned and echoed back in a single response.

The API must reject stale or missing versions rather than silently overwrite, and return each SOR's merged record separately.

The ask is a PATCH API contract and behavior handling version carriage and merge semantics across heterogeneous SORs.

Assumptions
Clients treat version tokens and composite concurrency tokens as opaque and echo back what they received on read.

SORs return their current record and version on read.

Conflicts surface as optimistic-lock failures / HTTP 409 / 412, distinguishable from business validation errors.

The microservice is the sole writer to the SORs; a resource's SOR membership is stable at configuration time.

PATCH payloads are merge-patch style field overlays; version metadata is kept separate from resource fields.

Constraints
Cannot change SOR APIs; must adapt to each SOR's version contract and transport (body / header / query).

Only one concurrency token per HTTP response — multiple SOR versions cannot each be a first-class token at the API boundary.

Persistence frameworks often ignore a caller-set version on save; validation must rely on the SOR's conditional update or API-side pre-validation (mandatory for SOR-C).

No distributed transaction across SORs; partial failure must be surfaced with compensation semantics, not rollback.

Version-type and merge-type crossings must be prevented at compile time; retry must not run inside a transaction already marked for rollback.