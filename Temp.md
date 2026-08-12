# Orthogonal Access Control for Customer Data Mastering — Capabilities & Architecture

## 7-Slide Minimal Deck for Security Platform Architects

**Presenter:** OAC Security Architecture
**Audience:** Security and platform architects for Customer Data Mastering (CDM) services
**Sources:** [PRD](../../PRD.md) · [ARCHITECTURE](../../ARCHITECTURE.md)

---

## Slide 1: OAC Platform Overview

**Subtitle:** A centralized, decoupled authorization plane that externalizes access logic from CDM microservices

**Key Notes:**
- Authorization logic embedded in CDM controllers and repositories creates inconsistent enforcement, slow policy changes, and weak auditability — proving access means reading code.
- OAC externalizes authorization into a dedicated decision pipeline sitting between Spring Boot CDM services and customer data stores.
- Three authorization models evaluated in a single decision context: PBAC, RBAC, and Attribute-Assisted ReBAC.
- Deterministic, deny-first, boundary-enforced, caveat-aware evaluation with explainable outcomes.
- Enterprise-grade: sub-10 ms P95 evaluation, 99.95% availability, 10K+ decisions/sec, >95% local cache hit ratio.

**Content Body:**

```
CDM Service (before OAC)                    CDM Service (with OAC)
┌───────────────────────────┐              ┌───────────────────────────┐
│ Controller                │              │ Controller                │
│   ↓ auth logic embedded   │              │   ↓ @RequireAccess        │
│ Service                   │     →        │ Service                   │
│   ↓ repo filter logic     │              │   ↓ no auth logic         │
│ Repository                │              │ Repository                │
└───────────────────────────┘              └─────────┬─────────────────┘
                                                     │ POST /v1/decisions/check-permission
                                              ┌──────▼──────────────────┐
                                              │ Policy Decision Service │
                                              │   (PDP — 8-Rule Chain) │
                                              └─────────────────────────┘
```

**Key Takeaway:**
> Authorization moves from embedded, per-service code to a shared, explainable decision plane — one place to enforce, audit, and evolve access control across all CDM services.

---

## Slide 2: Orthogonal Boundary Model

**Subtitle:** Five independent dimensions that scope every authorization decision simultaneously

**Key Notes:**
- Every CDM authorization decision is evaluated against five orthogonal dimensions — independent, and all must be satisfied at once.
- Boundaries are not hierarchical; a principal must match every dimension on the resource.
- Wildcard `*` matches any value for scoped, cross-cutting access (e.g., platform security administration).
- Missing required boundary context fires the MissingBoundaryContextRule (priority 2) — denial before any allow logic.

**Content Body:**

| Dimension | Purpose for CDM | Example Values |
|-----------|-----------------|----------------|
| `tenant` | Multi-tenancy isolation (e.g., separate bank instances) | `acme-bank`, `premier-credit` |
| `geography` | Data residency and regulatory compliance | `US`, `EU`, `UK`, `AP` |
| `market` | Business-line market segmentation | `retail`, `enterprise`, `wealth-mgmt` |
| `lineOfBusiness` | Product-vertical separation | `cards`, `mortgages`, `deposits` |
| `channel` | Staff vs. customer vs. system path separation | `staff`, `customer`, `system` |

```
Request Boundary Context          Resource Boundary Values        Evaluation
┌──────────────────────────┐     ┌──────────────────────────┐    ┌──────────┐
│ tenant   = "acme-bank"   │     │ tenant   = "acme-bank"   │ ✅ │  MATCH   │
│ geography = "US"         │     │ geography = "US"         │ ✅ │  MATCH   │
│ market    = "retail"     │  vs │ market    = "retail"     │ ✅ │  MATCH   │
│ LOB       = "cards"      │     │ LOB       = "deposits"   │ ❌ │ VIOLATION│
│ channel   = "staff"      │     │ channel   = "staff"      │ ✅ │  MATCH   │
└──────────────────────────┘     └──────────────────────────┘    └──────────┘
                                  Result: DENY — BoundaryViolationRule (priority 3)
```

**Key Takeaway:**
> Five orthogonal boundaries are enforced simultaneously — one dimension mismatch denies the request, regardless of any allow policy.

---

## Slide 3: Unified Authorization Models

**Subtitle:** PBAC, RBAC, and Attribute-Assisted ReBAC evaluated in a single deterministic context

**Key Notes:**
- **PBAC (Policy-Based):** SpEL conditions evaluated at runtime — e.g., `subject.department == 'compliance'`, `environment.hour >= 9 && environment.hour < 17`.
- **RBAC (Role-Based):** Coarse-grained role assignments resolving to `requiredRole` — e.g., `cdm_steward`, `cdm_viewer`.
- **Attribute-Assisted ReBAC:** Relationship graph traversal (bounded BFS, max 3 hops) refined by boundary and attribute context — e.g., "alice manages ORD-789 and is in market=retail."
- Models coexist per service — a single decision may evaluate policies from all three in priority order.

**Content Body:**

```
Policy Types & Their Interaction

POL.PBAC — condition-based
  "subject.market == resource.market"           ────┐
POL.RBAC — role-based                                │
  requiredRole: "cdm_steward"                   ────┤  Unified
POL.REBAC — relationship + attribute                 ├──►  Decision
  requiredRelationship: "manages"               ────┤  Pipeline
  + subject.market == 'retail'                        │
POL.GLOBAL — guardrail deny                          │
  effect: DENY, channel == 'customer'            ────┘

All models matched by subject/resource/action, evaluated in 8-rule priority
order with caveats (time window, IP range, field mask) applied at rule 7.
```

**Key Takeaway:**
> Three authorization models run in one engine — teams choose the model per use case without fragmenting enforcement.

---


## Slide 4: Deterministic 8-Rule Decision Chain

**Subtitle:** Strict priority-ordered pipeline — the first matching rule short-circuits all lower rules

**Key Notes:**
- Rules 1–8 execute in lock-step priority. Explicit deny always wins; boundary violations cannot be overridden; default is deny.
- Caveats (time window, IP range, field masks) are evaluated at rule 7 and can downgrade ALLOW → DENY.
- Consistency tokens (rule 5) guarantee read-after-write causal safety for critical CDM operations (e.g., termination, account closure).
- Decisions return matched policy references, decision codes, and evidence refs for explainable audit.

**Content Body:**

```
POST /v1/decisions/check-permission
                │
    ┌───────────▼───────────┐
    │ 1. ExplicitDenyRule   │──── DENY ──► HTTP 403  (POL.GLOBAL.ACCESS.DENY.v1)
    └───────────┬───────────┘
    ┌───────────▼───────────┐
    │ 2. MissingBoundaryCtx │──── DENY ──► HTTP 403  (tenant/geo/market/LoB/channel missing)
    └───────────┬───────────┘
    ┌───────────▼───────────┐
    │ 3. BoundaryViolation  │──── DENY ──► HTTP 403  (request boundary ≠ resource boundary)
    └───────────┬───────────┘
    ┌───────────▼───────────┐
    │ 4. DependencyOutage   │──── DENY ──► HTTP 503  (MongoDB down, not on FAIL_OPEN list)
    └───────────┬───────────┘
    ┌───────────▼───────────┐
    │ 5. ConsistencyToken   │──── DENY ──► HTTP 409  (stale token, causal safety violation)
    └───────────┬───────────┘
    ┌───────────▼───────────┐
    │ 6. ReBacRelationship  │──── DENY ──► HTTP 403  (no graph path, max 3 hops BFS)
    └───────────┬───────────┘
    ┌───────────▼───────────┐
    │ 7. AllowRule          │──── ALLOW (caveat eval: TimeWindow, IpRange, FieldMask)
    │   Caveat fail → DENY  │      Field-level masks returned in attributeAccessMap
    └───────────┬───────────┘
    ┌───────────▼───────────┐
    │ 8. DefaultDenyRule    │──── DENY ──► HTTP 403  (no policy matched)
    └───────────────────────┘
```

**Key Takeaway:**
> A single, deterministic 8-rule chain produces consistent decisions across every CDM service — deny-first, boundary-enforced, and caveat-aware.

---

## Slide 5: Deployment & Integration Architecture

**Subtitle:** How OAC embeds alongside Customer Data Mastering services

**Key Notes:**
- **PEP (Policy Enforcement Point):** Spring Boot starter library — `@RequireAccess` annotation or interceptor in each CDM service. Zero business-logic coupling.
- **PDP (Policy Decision Point):** Centralized decision service hosting the 8-rule chain, BFS graph traversal, SpEL evaluation, and caveat engine.
- **PAP (Policy Administration Point):** Admin API for policy CRUD, lifecycle promotion, approval workflows, and audit queries.
- Policies are cached locally in each service (>95% hit ratio), enabling degraded operation during control-plane outages.
- All service-to-service traffic is mutually authenticated; decisions and policy changes stream to an immutable audit trail.

**Content Body:**

```
                      ┌──────────────────────────────┐
                      │   Identity Provider (IdP)     │
                      │   JWT: sub, roles, tenant...  │
                      └──────────────┬───────────────┘
                                     │
   ┌─────────────────────────────────┼──────────────────────────────────┐
   │  Customer Data Mastering Zone   │                                  │
   │                                 │                                  │
   │  ┌───────────────────┐  ┌──────▼────────┐  ┌────────────────────┐ │
   │  │ Entity Resolution │  │ Golden Record  │  │ Data Stewardship   │ │
   │  │ Service           │  │ Service        │  │ Service            │ │
   │  │  @RequireAccess   │  │ @RequireAccess │  │  @RequireAccess    │ │
   │  └────────┬──────────┘  └──────┬─────────┘  └─────────┬──────────┘ │
   │           │                    │                       │            │
   │           └────────────────────┼───────────────────────┘            │
   │                                │  POST /v1/decisions/check-permission
   └────────────────────────────────┼────────────────────────────────────┘
                                    │
            ┌───────────────────────▼────────────────────────┐
            │         OAC Policy Decision Service (PDP)       │
            │  ┌─────────────────┐  ┌───────────────────────┐ │
            │  │ 8-Rule Chain    │  │ Relationship Graph    │ │
            │  │ (Precedence)    │  │ (MongoDB, BFS ≤3 hop) │ │
            │  └─────────────────┘  └───────────────────────┘ │
            │  ┌─────────────────┐  ┌───────────────────────┐ │
            │  │ Policy Store    │  │ Admin API (PAP)        │ │
            │  │ (MongoDB)       │  │ Policy CRUD + Gov      │ │
            │  └─────────────────┘  └───────────────────────┘ │
            └──────────────────────┬─────────────────────────┘
                                   │
                      ┌────────────▼───────────┐
                      │  Audit Event Stream    │
                      │  (immutable decisions)  │
                      └────────────────────────┘
```

**Key Takeaway:**
> A thin enforcement SDK in each CDM service delegates decisions to a centralized PDP/PAP — consistent enforcement, centralized governance, no per-service authorization code.

---

## Slide 6: Policy Governance Lifecycle

**Subtitle:** Maker-checker, separation of duties, release gates, and certification cadences

**Key Notes:**
- Lifecycle: Draft → Validated → Approved → Staged → Active → Deprecated → Retired. No production activation without owner assignment and recorded approvals.
- Separation of duties: Author (creates), Approver (promotes), Tenant Admin (scoped assignments), Platform Security Admin (global deny guardrails — not overridable), Auditor (read-only).
- Six release gates: schema validation → semantic conflict analysis → simulation coverage → blast-radius classification → approval (seniority-gated) → rollback plan attached.
- Certification cadence: critical guardrails every 90 days, high-impact domain policies every 180 days, standard policies every 365 days; past-SLA policies move to restricted state.
- Naming standard: `POL.<DOMAIN>.<RESOURCE>.<ACTION>.<EFFECT>.v<MAJOR>` — e.g., `POL.RETAIL.GOLDEN_RECORD.VIEW.ALLOW.v1`.

**Content Body:**

```
Policy Lifecycle State Machine

  ┌────────┐   validate   ┌───────────┐   approve   ┌──────────┐
  │ DRAFT  │─────────────►│ VALIDATED │────────────►│ APPROVED │
  └────────┘              └───────────┘             └────┬─────┘
                                                         │ stage
                    ┌────────────────────────────────────┘
                    ▼
  ┌────────┐  monitor  ┌──────────┐  deprecate  ┌────────────┐  retire  ┌──────────┐
  │ ACTIVE │◄──────────│ STAGED   │────────────►│ DEPRECATED │─────────►│ RETIRED  │
  └────┬───┘           └──────────┘             └────────────┘          └──────────┘
       │     emergency break-glass (time-bounded, fully audited)
       └────────────────────────────────────────────────────────────────►

Governance Roles (cannot be combined):
  Author  ─── creates/edits policies (no approval power)
  Approver ─── reviews and promotes (no authorship on same policy)
  Tenant Admin ─── manages tenant-local assignments only
  Platform Security Admin ─── global deny guardrails + break-glass
  Auditor ─── read-only review of immutable history + evidence
```

**Key Takeaway:**
> Every policy change is gated, role-separated, and certified — policies can evolve fast without weakening control evidence.

---

## Slide 7: CDM Authorization Patterns

**Subtitle:** Concrete authorization scenarios for customer data mastering services

**Key Notes:**
- **Golden record read:** `cdm_viewer` in `market=retail, geography=US` reads golden customer records only where resource boundaries match — cross-market leakage blocked at rule 3.
- **Steward write:** `cdm_steward` role + ReBAC `manages` edge to a customer set → write allowed at rule 7, subject to business-hours caveat.
- **Cross-market merge:** Entity resolution across markets requires an explicit ALLOW policy with joint approval from both market owners — fully captured in the audit trail.
- **Field masking:** `customer.ssn` and `customer.dateOfBirth` masked for viewer roles via `attributeAccessMap` in the decision response, applied transparently by the PEP.
- **Consistency gating:** After a steward merges records, subsequent reads must present the updated consistency token — prevents stale reads from replicas (rule 5).

**Content Body:**

```
CDM Authorization Scenarios

Scenario 1: Golden Record Read (Retail Staff)
  Subject: alice (market=retail, channel=staff, role=cdm_viewer)
  Resource: customer-golden-001 (market=retail, LOB=cards)
  → Rules 1-6 pass, Rule 7: POL.RBAC.GOLDEN_RECORD.READ.ALLOW.v1 matches
  → ALLOW with attributeAccessMap: {ssn: MASK, dateOfBirth: MASK}

Scenario 2: Cross-Market Access Attempt (Blocked at Boundary)
  Subject: alice (market=retail, geography=US)
  Resource: customer-golden-002 (market=wealth-mgmt, geography=US)
  → Rule 3 fires: BoundaryViolationRule — market mismatch (retail ≠ wealth-mgmt)
  → DENY. decisionCode: DECISION_BOUNDARY_DENY

Scenario 3: Data Steward Merge (ReBAC + Caveat)
  Subject: bob (role=cdm_steward, relationship: manages→customer-set-1)
  Resource: customer-golden-003 (belongs_to: customer-set-1)
  → Rule 6: ReBacRelationshipRule — BFS finds bob→manages→customer-set-1→belongs_to→customer-golden-003
  → Rule 7: POL.REBAC.GOLDEN_RECORD.MERGE.ALLOW.v1 + TimeWindow caveat (09:00-17:00)
  → ALLOW if within window, else DENY with DECISION_POLICY_DENY_CAVEAT_VIOLATION
```

**Key Takeaway:**
> Boundary isolation, relationship-aware access, field masking, and causal consistency all apply to real CDM workflows — not just abstract policy concepts.

---

## Deck Summary

| Slide | What It Communicates |
|-------|---------------------|
| 1 | Why OAC exists — the problem and the value proposition for CDM |
| 2 | How boundaries work — five independent dimensions, violation = deny |
| 3 | What models are unified — PBAC, RBAC, ReBAC evaluated as one |
| 4 | When decisions are made — 8-rule deterministic chain with precedence |
| 5 | Where components sit — PEP/PDP/PAP topology around CDM services |
| 6 | Who governs — lifecycle state machine, RACI, certification cadences |
| 7 | So what for CDM — concrete scenarios with golden records, stewardship, cross-market isolation |
