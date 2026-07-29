# Orthogonal Access Control for Global Customer Data Platform

## 10-Slide Executive & Engineering Presentation

---

## Slide 1: The Authorization Problem and Our Solution

**Subtitle:** From fragmented enforcement to a unified orthogonal access control plane

**Layout:** 2 columns

**Key Notes:**
- Today: authorization logic scattered across 50+ microservices, each team reinventing the same rules
- Duplicated logic → inconsistent decisions → audit gaps → compliance risk
- A single policy change today requires coordinated releases across 6+ teams

**Content Body:**

| Before (Current State) | After (With OAC) |
|------------------------|------------------|
| Each service embeds permission logic in controllers, services, and repository filters | One shared decision pipeline evaluated externally from business logic |
| Policy changes require code changes, testing, and deployments per service | Policy changes deploy in minutes via admin API — no code changes |
| Auditors inspect 50+ services to verify controls | One audit trail with explainable decisions from a single platform |
| Cross-service access patterns (ReBAC) impossible to enforce consistently | Relationship graph traversal and boundary enforcement in the same engine |

**Key Takeaway:**
> A global CDP needs consistent, auditable, and changeable access control across 5 orthogonal boundaries (tenant, geography, market, line of business, channel). This solution externalizes authorization so teams can move fast without compromising compliance.

**What we are asking for:**
> Adopt OAC as the enterprise authorization plane for the Customer Data Platform, starting with the UK core (Parties, Relationship, Contact Point) and a single regional pilot (HK Product Holding).

> 🖼️ **Image Prompt:** Split-screen diagram. Left side: chaotic web of services each with their own lock icon. Right side: clean hub-and-spoke where a central "Policy Decision Service" feeds decisions to all services with a single lock icon.

---

## Slide 2: Supported Access Control Models

**Subtitle:** Three authorization models in one deterministic decision chain

**Layout:** 3 columns

**Key Notes:**
- Each model addresses a different business pattern
- They coexist in a single engine — models are not exclusive per service
- Analogy: think of it as three layers of a security gate, not three separate gates

**Content Body:**

### Column 1: RBAC — Role-Based Access Control
**What it is:** Permissions are grouped into roles. Users are assigned roles. Access follows the role.
**Analogy:** A bank worker gets a badge that says "Teller." The badge opens teller systems, not the vault.
**CDP use case:** "CSR role can read customer accounts but cannot approve credit limit changes."

### Column 2: PBAC — Policy-Based Access Control (including ABAC)
**What it is:** Access is decided by evaluating rules against request attributes (department, time, risk score, data sensitivity). Also called ABAC (Attribute-Based Access Control) — implemented via SpEL conditions in the 9-rule chain (priority 5).
**Analogy:** "Only HR staff during business hours can view salary data."
**CDP use case:** "An operations team member can only access customer records where `lineOfBusiness == their LOB`."
**Supported attributes:** `subject.department`, `subject.market`, `environment.hour`, `environment.riskScore`, `resource.requesterId`, and any custom attribute resolved at runtime.

### Column 3: ReBAC — Relationship-Based Access Control
**What it is:** Access is granted because the requester has a relationship to the target data (ownership, management chain, delegation).
**Analogy:** "A private bank relationship manager can view their own clients, not another RM's clients."
**CDP use case:** "Private bank RM can access customers assigned to their managed group only."

**Key Takeaway:**
> The engine evaluates all three models in a fixed order: explicit deny checks first, then boundary enforcement, then relationships, then allow rules. This deterministic chain prevents loophole conflicts between different model types.

---

## Slide 3: CDP Use Cases with Policy Examples

**Subtitle:** Three real-world scenarios from the global bank CDP mapped to concrete policies

**Layout:** 3 columns

**Key Notes:**
- Use cases map directly to the domain model (Parties, Relationship, Contact Point, Product Holding)
- Policies are JSON documents stored in the policy store — no code changes
- Each policy carries scope (tenant, geography, market, LOB, channel) to enforce orthogonally

**Content Body:**

### Use Case 1: Operations Team — LOB-Scoped Access
**Business need:** Operations staff in Retail Banking should only see customers belonging to Retail, not Enterprise.
**Model:** PBAC (boundary enforcement)
**Policy (compact):**
```json
{"name":"POL.RETAIL.OPS.READ.ALLOW.v1","effect":"ALLOW",
 "state":"ACTIVE","subjectId":"ops-retail-user","action":"read",
 "resourceType":"party","market":"retail","lineOfBusiness":"retail"}
```
BoundaryViolationRule (priority 3) denies cross-LOB automatically.

### Use Case 2: Single-Relationship Market-Scoped Access
**Business need:** A CSR in Hong Kong can only access customer records where the single relationship is also in HK.
**Model:** ReBAC + boundary enforcement
**Policy (compact):**
```json
{"name":"POL.HK.CSR.ACCESS.ALLOW.v1","effect":"ALLOW",
 "state":"ACTIVE","requiredRelationship":"assigned_csr",
 "geography":"HK","market":"retail"}
```
Multiple relationships or cross-market relationship → engine denies. The `requiredRelationship` field constrains access to users with a matching relationship edge — no `subjectRole` field needed.

### Use Case 3: Private Bank RM + Group Access
**Business need:** Private Bank RM and their managed group can access all customer data for customers they manage.
**Model:** ReBAC (hierarchical, multi-hop)
**Policy (compact):**
```json
{"name":"POL.PB.RM.GROUP.ACCESS.ALLOW.v1","effect":"ALLOW",
 "state":"ACTIVE","requiredRelationship":"manages",
 "market":"wealth-management","channel":"staff"}
```
Graph traversal: `Associate-1 → delegate_of → RM1 → manages → Customer-A`.

**Key Takeaway:**
> All three use cases are expressed as data (policy JSON + relationship edges), not code. Adding or modifying these rules takes minutes through the admin API — no service redeployment required.

> 🖼️ **Image Prompt:** Three-panel illustration. Panel 1: user with "Retail" badge looking through a window at customer records labelled "Retail" (allowed) and "Enterprise" (blocked with red X). Panel 2: staff user in HK connected by one line to a customer node. Panel 3: private bank RM connected to customers, with a team member branching off the RM.

---

## Slide 4: Comparison — Open Policy Agent vs. OAC

**Subtitle:** Why a general-purpose policy engine falls short for orthogonal, relationship-rich CDP requirements

**Layout:** 2 columns

**Key Notes:**
- OPA is a capable general-purpose policy engine (CNCF graduated). It handles PBAC well.
- OPA lacks native constructs for ReBAC graph traversal, five-dimensional boundary enforcement, and enterprise policy governance workflows.
- OAC was designed specifically for these missing patterns — not as a Rego alternative but as a purpose-built orthogonal + relational engine.

**Content Body:**

### Column 1: CDP Access Control Patterns

| Pattern | Why the CDP Needs It | OPA Support | OAC Support |
|---------|---------------------|-------------|-------------|
| **RBAC** | Staff roles (CSR, RM, Ops) need consistent permission sets across 50+ services | ✅ Rego-based | ✅ Built-in policy fields |
| **PBAC (including ABAC)** | Access depends on attributes: department, market, LOB, risk score, time of day — implemented via SpEL conditions at rule chain priority 5 | ✅ Rego native | ✅ SpEL conditions |
| **ReBAC** | Staff should only see customers they manage (via org chart, delegation, or assignment) | ⚠️ Requires external data integration (OPA-envoy-plugin, custom gRPC sidecar) | ✅ Native MongoDB $graphLookup with bounded BFS |
| **5 orthogonal boundaries** | Cross-tenant, cross-geography, cross-LOB data isolation is a regulatory requirement | ⚠️ Must encode in every Rego rule; no built-in violation check | ✅ Engine-first class with BoundaryViolationRule (priority 3) |
| **Field-level masking** | PII fields (SSN, email) must be masked or removed per staff role and context | ⚠️ Partial — achievable via custom response manipulation in Rego | ✅ Native fieldMask caveat evaluator |
| **Consistency tokens** | Permission revocations (employee termination) must take effect immediately, not eventually | ❌ No built-in mechanism | ✅ ConsistencyTokenRule (priority 5) |
| **Endpoint resiliency mode** | Read-only reporting can stay available during PDP outage; payment approval must deny | ⚠️ Requires custom proxy logic or sidecar configuration | ✅ Configurable per endpoint class |
| **Maker-checker policy lifecycle** | Regulators require that no single person can author and approve their own access rules | ❌ OPA has no governance workflow | ✅ Policy state machine + SOD enforcement |
| **Emergency break-glass** | Incident response may need temporary override of normal access rules with full audit trail | ❌ Not supported | ✅ Time-bounded break-glass with approval trace |

### Column 2: Differentiation
**Scaling for global deployment:**
- OPA bundles are stateless — you manage distribution and signed delivery yourself.
- OAC pre-positions signed policy bundles, enabling local enforcement during control-plane outages. Core domains (Parties, Relationship, Contact Point) in UK host the global PDP; regional PDPs in HK, SG, etc. host regional Product Holding policies with local policy sync.

**Key Takeaway:**
> OPA solves PBAC well. OAC solves the full orthogonal + relational matrix that a global CDP needs. If your only model is attribute conditions, OPA works. If you also need ReBAC, five-boundary enforcement, governance workflows, and consistency-guaranteed decision paths, OAC eliminates the integration work you would otherwise build on top of OPA.

---

## Slide 5: Global Deployment — UK Core with Regional Domains

**Subtitle:** Data residency, latency, and resilience for a globally distributed customer data platform

**Layout:** 2 columns

**Key Notes:**
- Core domains (Parties, Relationship, Contact Point) are global, hosted in UK with data residency compliance
- Regional domains (Product Holding) are local to each region (HK, SG, EU, etc.)
- Policy evaluation must work across both core and regional domains without cross-region latency on every call

**Content Body:**

### Column 1: Deployment Topology

```
UK (Primary Region)                          HK (Regional Region)
┌─────────────────────────┐                 ┌─────────────────────────┐
│  Core PDP Cluster       │                 │  Regional PDP Cluster   │
│  ┌───────────────────┐  │   Policy Sync   │  ┌───────────────────┐  │
│  │ Policy Decision   │◄─┼─────────────────┼─┤│ Policy Decision   │  │
│  │ Service           │  │                 │  │ Service           │  │
│  └───────────────────┘  │                 │  └───────────────────┘  │
│  ┌───────────────────┐  │                 │  ┌───────────────────┐  │
│  │ Core Policy Store │  │                 │  │ Regional Policy   │  │
│  │ + Relationship DB │  │                 │  │ Store (cached)    │  │
│  └───────────────────┘  │                 │  └───────────────────┘  │
│  ┌───────────────────┐  │                 │  ┌───────────────────┐  │
│  │ Domains:          │  │                 │  │ Domains:          │  │
│  │ • Parties (core)  │  │                 │  │ • Product Holding │  │
│  │ • Relationship    │  │                 │  │   (regional)      │  │
│  │ • Contact Point   │  │                 │  └───────────────────┘  │
│  └───────────────────┘  │                 └─────────────────────────┘
└─────────────────────────┘
```

**Disaster recovery targets:**
- **RTO:** < 15 minutes for regional PDP failover
- **RPO:** < 5 minutes policy data replication window

### Column 2: How Decisions Cross Regions
- **Core-to-regional queries:** UK PDP evaluates global policies (Parties, Relationship). Decision includes regional context if needed for Product Holding.
- **Regional queries to core:** HK PDP evaluates Product Holding policies locally. For Party or Relationship data, it calls UK PDP with consistency token for causal safety.
- **Resilience:** Each region pre-positions signed policy bundles. If the UK control plane becomes unavailable, regional PDPs continue enforcing the last known good policy set with default-deny semantics for un-cached resources.

**Key Takeaway:**
> The architecture avoids requiring a synchronous call from HK to UK for every decision. Core-domain policies are evaluated in UK; regional policies are evaluated locally. Pre-positioned bundles ensure business continuity during control-plane outages.

> 🖼️ **Image Prompt:** World map with UK and Hong Kong highlighted. UK region shows larger data center icon with "Core Domains: Parties, Relationship, Contact Point". HK region shows smaller icon with "Regional Domain: Product Holding". Dashed line between them labelled "Policy Sync (async, signed bundles)". A local request arrow inside HK stays within HK for Product Holding decisions.

---

## Slide 6: Alignment with the Semantic Data Contract

**Subtitle:** How a single semantic contract drives consistency across aggregates, APIs, and entitlements

**Layout:** 1 column

**Key Notes:**
- The semantic contract is the source of truth — not JSON, not YAML, not code
- Three artifacts generated from one contract: aggregate models, OpenAPI specs, and entitlement policies
- Contract changes flow through to all three artifacts, preventing drift between "what the API says" and "what access control enforces"

**Content Body:**

```
                         ┌──────────────────────────┐
                         │   Semantic Data Contract  │
                         │  (Unified domain model)  │
                         └──────────────────────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    │              │              │
                    ▼              ▼              ▼
         ┌────────────────┐ ┌────────────┐ ┌────────────────┐
         │ Aggregate      │ │ OpenAPI    │ │ Entitlement    │
         │ Domain Models  │ │ Contracts  │ │ Policies       │
         │ (Java POJOs)   │ │ (REST API) │ │ (JSON rules)   │
         └────────────────┘ └────────────┘ └────────────────┘
                    │              │              │
                    └──────────────┼──────────────┘
                                   │
                                   ▼
                         ┌──────────────────────────┐
                         │  Enforcement Runtime     │
                         │  (PDP + PEP Library)     │
                         └──────────────────────────┘
```

**How it works for entitlements:**
- The contract defines domain resources (Party, Relationship, ContactPoint, ProductHolding) with their attributes
- Entitlement policies reference these resource types and attributes directly — e.g., `resourceType: "party"`, `fieldMask: "party.contact.email"`
- When the contract evolves (e.g., a new Party subtype is added), policy authors can immediately reference the new attribute in policies without waiting for a platform release
- The policy store validates that resource types and attributes referenced in policies exist in the current contract version

**Key Takeaway:**
> Centralizing the semantic contract eliminates the most common source of access control bugs: the disconnect between how services model resources and how policies reference them. Policies stay in sync because they share the same vocabulary as the APIs they protect.

> 🖼️ **Image Prompt:** Central pillar labelled "Semantic Data Contract" at top, with three output arrows flowing to labelled boxes: "Domain Models (Java)", "API Contracts (OpenAPI)", "Entitlement Policies (JSON)". All three feed into a single "Consistent Enforcement" box at bottom. Use consistent colour scheme to show shared lineage.

---

## Slide 7: Entitlement Decision Engine — Performance & Resilience

**Subtitle:** High-availability, sub-5ms decisions with horizontal scalability

**Layout:** 2 columns

**Key Notes:**
- Engine is stateless — horizontally scalable behind a load balancer
- Local policy bundles cached in the enforcement library eliminate network round-trips for repeat decisions
- Consistency tokens provide causal safety without global distributed transactions

**Content Body:**

### Column 1: Performance Targets

| Metric | Target | How Achieved |
|--------|--------|-------------|
| P95 latency, single-point CheckPermission | < 5 ms | Rule chain short-circuits at first match. Cached SpEL compilation. Local policy cache in enforcement library. |
| P99 latency, complex 3-hop ReBAC traversal | < 15 ms | MongoDB $graphLookup bounded to 3 hops. Indexed on `(subjectId, resourceId, relationshipType)`. |
| Cache hit ratio (steady state) | > 95% | Enforcement library caches recent decisions. Policy bundles signed and pre-positioned. |
| Throughput per PDP instance | 10,000+ decisions/sec | Stateless horizontal scaling. No per-request database queries for cached policies. |

**Resilience mechanisms:**
- **Fail-closed by default:** If the PDP is unreachable and no cached decision exists, the request is denied unless the endpoint is explicitly approved for fail-open
- **Pre-positioned bundles:** Signed policy bundles are pushed to regional PDPs and enforcement libraries ahead of need
- **Timeout isolation:** Attribute resolvers have independent timeout budgets — a slow resolver does not block the full decision chain
- **Health check gates:** PDP exposes `/health` that checks MongoDB connectivity, policy store integrity, and relationship store reachability

**Adoption path (typical):**
> Add starter dependency → Configure properties → Annotate endpoints → Publish initial policies → Enforcing in under 4 hours.

### Column 2: Policy Hierarchy & 9-Rule Precedence Chain

```
Global Guardrail Policies
    └── Market-Level Policies (retail, enterprise, wealth)
           └── LOB-Level Policies (cards, supply-chain, platform)
                  └── Relationship-Specific Policies (per-type)
                         └── Break-Glass Policies (time-bounded)
```

**9-Rule Chain (deterministic precedence, high to low):**

| Prio | Rule | What It Evaluates | Deny Outcome |
|------|------|-------------------|--------------|
| 1 | ExplicitDeny | Policy has effect=DENY | Immediate deny |
| 2 | MissingBoundaryContext | 5 boundary fields present? | Missing context deny |
| 3 | BoundaryViolation | Subject vs resource boundary alignment | Cross-boundary deny |
| 4 | DependencyOutage | MongoDB reachable? Endpoint classified? | Fail-closed or approved fail-open |
| 5 | SpelCondition | Attribute-based condition passes? | Condition-failed deny |
| 6 | ConsistencyToken | Request token matches latest stored? | Stale-token deny |
| 7 | ReBacRelationship | Graph path subject→resource with required type? | No-relationship deny |
| 8 | AllowRule | ALLOW policy matched? Caveats pass? | Caveat-failed deny |
| 9 | DefaultDeny | No rule matched | Default deny |

**Key Takeaway:**
> The engine achieves high throughput and low latency because it is stateless, caches aggressively, short-circuits evaluation on first match, and pre-positions policies. It achieves high availability through fail-closed defaults, pre-positioned bundles, and independent timeout budgets per resolver.

---

## Slide 8: Policy Lifecycle and Conflict Resolution

**Subtitle:** Maker-checker governance, deterministic conflict handling, and supported enforcement features

**Layout:** 2 columns

**Key Notes:**
- Every policy moves through a defined state machine with separation of duties
- Policy authors cannot self-approve — enforced by the admin API
- Conflicts are resolved by a fixed precedence order, not by "last write wins"

**Content Body:**

### Column 1: Policy Lifecycle State Machine

```
DRAFT ──(validate)──► VALIDATED ──(approve)──► APPROVED ──(publish)──► ACTIVE
  ▲                        │                        │                    │
  │                        │                        │                    │
  └──(edit)────────────────┘                        │                    │
                                                     │                    │
                                                     ▼                    ▼
                                              DEPRECATED ──(retire)──► RETIRED
```

| State | Editable | Evaluated by Engine | Requires Approval For Next State |
|-------|----------|-------------------|----------------------------------|
| DRAFT | ✅ Yes | ❌ No | — |
| VALIDATED | ❌ No | ❌ No | ✅ Approver |
| APPROVED | ❌ No | ❌ No | ✅ Release gate |
| ACTIVE | ❌ No | ✅ Yes | — |
| DEPRECATED | ❌ No | ✅ Yes (until expiry) | — |
| RETIRED | ❌ No | ❌ No | — |

**Governance controls:**
- **Maker-checker:** Policy author cannot self-approve
- **Release gates for promotion:** Syntax validation → conflict analysis → simulation → blast-radius classification → required approvals
- **Certification cadence:** Critical guardrails every 90 days, standard policies every 365 days
- **Emergency break-glass:** Time-bounded policy override with mandated approval trace and post-event review within 24 hours

### Column 2: Conflict Resolution & Features

**Deterministic precedence (simplified):**
```
Explicit DENY > Boundary Violation > SpEL Condition > Consistency >
ReBAC > ALLOW (with caveats) > Default DENY
```

**What this means in practice:**
- An explicit DENY policy always wins, regardless of other ALLOW policies
- A boundary violation (wrong market, wrong channel) cannot be bypassed by any ALLOW rule
- A caveat (time window, IP range) that fails downgrades an ALLOW to DENY — not a "soft deny"
- No matching policy → DENY by default

**Policy features supported:**

| Feature | Mechanism | Example |
|---------|-----------|---------|
| Time windows | Caveat evaluator | "Only 09:00-17:00 UTC" |
| Source IP restrictions | Caveat evaluator | "Only from 10.0.0.0/8" |
| Field-level masking | Caveat evaluator | "SSN → NONE, Email → MASK" |
| SpEL conditions | Expression language | "subject.department == 'compliance'" |
| ReBAC relationships | Graph traversal | "Must manage the resource owner" |
| Break-glass | Time-bounded override | Emergency access for incident response |
| Consistency tokens | Causal guarantee | "Token-based read-after-write safety" |

**Key Takeaway:**
> Policy governance is not an afterthought — it is enforced at the platform level. Authors write, approvers validate, the engine evaluates. The precedence chain guarantees that security guardrails (DENY, boundaries) always take priority over convenience rules (ALLOW with conditions).

> 🖼️ **Image Prompt:** Left side shows a traffic light hierarchy: red "DENY" at top, then orange "Boundary", then yellow "Dependency/Consistency", then green "ALLOW" at bottom. Right side shows a flowchart-like state machine: DRAFT → VALIDATED (with "approver signature" icon) → APPROVED → ACTIVE, with a side door labelled "BREAK GLASS (Time-bounded)".

---

## Slide 9: Deployment and Security Architecture

**Subtitle:** Secure, resilient policy enforcement across UK core and regional deployments

**Layout:** 2 columns

**Key Notes:**
- Three trust zones: public internet (terminated at gateway), internal service mesh (mutual-auth), and policy store (direct access from PDP only)
- Every inter-component channel uses mTLS with workload identity certificates
- Audit trail is tamper-evident — policy and decision changes are recorded in append-only structures

**Content Body:**

### Column 1: Security Perimeters

```
Zone 1: External (Internet)
   │
   ├── API Gateway / Load Balancer (TLS termination, rate limiting)
   │
Zone 2: Internal Service Mesh (mTLS between all services)
   │
   ├── Spring Boot Services (with enforcement library)
   │     │
   │     ├── PDP (Policy Decision Service) ─── mTLS ───► MongoDB
   │     │
   │     ├── PAP (Policy Admin API) ─── mTLS ───► MongoDB
   │     │
   │     └── Attribute Resolvers (directory, risk service)
   │
Zone 3: Data Store (MongoDB 7.0 cluster, encrypted at rest)
   │
   ├── policies collection (policy documents)
   ├── relationships collection (ReBAC edges)
   ├── audit_events collection (immutable append-only)
   └── consistency_tokens collection (causal safety)
```

**Macro access controls (platform-level — guard the perimeter and enforce common standards):**

1. **Centralized API Gateway with DSP policies** — All external traffic terminates at the gateway. Digital Service Provider (DSP) policies at this layer enforce request-level guardrails: rate limiting, IP allowlisting, TLS protocol enforcement, and OAuth2 token validation before traffic reaches any application.

2. **AuthGuard filter (in-application chain)** — A platform-wide servlet filter that integrates with the enterprise identity and common policy framework. It:
   - Validates JWT/OIDC tokens and resolves the authenticated principal
   - Enforces cross-cutting platform policies (e.g., geographic access restrictions, device trust signals)
   - Propagates resolved identity context (subject, roles, boundary claims) into the request
   - **Invokes the OAC filter** as the next step in the chain for fine-grained entitlement checks

**Micro access controls (service-level — granular entitlement decisions):**

3. **OAC filter (in-application chain)** — Positioned after AuthGuard in the same request pipeline. It:
   - Receives the already-resolved identity and boundary context from AuthGuard
   - Calls the Policy Decision Service via `POST /v1/decisions/check-permission`
   - Applies the decision outcome: ALLOW → response proceeds (with field masks applied); DENY → HTTP 403
   - Emits audit events for every decision (correlated via request ID)

**Cross-cutting security:**
- **Mutual TLS (mTLS):** Every service-to-service call between AuthGuard, OAC filter, PDP, and attribute resolvers is mutually authenticated
- **Workload identity:** Service accounts use distinct credentials from human users; never inherit human permissions
- **Sensitive attribute minimization:** Only attributes required by the active policy set are resolved; regulated data (PII) not stored in decision logs
- **Tamper-evident audit:** MongoDB `audit_events` uses strict append-only access; deletions require separate privilege elevation with audit

### Column 2: Data Flow + Observability

```
User Request                              Policy Sync (UK ↔ HK)
     │                                          │
     ▼                                          ▼
┌──────────────┐                       ┌──────────────────┐
│ Spring Boot  │──POST /v1/decisions──►│  PDP (UK or Reg) │
│ Service w/   │    check-permission   │                  │
│ Enforcement  │◄──── ALLOW/DENY ──────│ Policy Store     │
│ Library      │    + field masks      │ Relationship DB  │
└──────────────┘                       │ Audit Event Log  │
     │                                 └──────────────────┘
     ▼
┌──────────────┐
│ Data Store   │── Decision outcome enforced before data returned
└──────────────┘
```

**Key design decisions:**
- The enforcement library sends a decision request **before** accessing data — never after
- The PDP reads policies from a local cache (updated via signed bundles) — it does not query MongoDB on every decision
- Audit events are published asynchronously to avoid adding latency to the decision path
- Regional policy sync is asynchronous with signed bundle delivery — stale bundles are better than no bundles

**Observability (metrics exported):**
- Decision latency histograms (P50/P95/P99)
- Deny rate by boundary dimension (tenant, geo, market, LOB, channel)
- Cache hit ratio per enforcement library instance
- Policy sync lag (seconds since last signed bundle received)

**Key Takeaway:**
> Security is layered: the outermost layer (API gateway) authenticates users, the service mesh (mTLS) authenticates service-to-service calls, and the policy engine enforces data-level authorization. Every layer is independently verifiable and auditable.

> 🖼️ **Image Prompt:** Three-zone security diagram. Zone 1 (red): Internet with a firewall icon. Zone 2 (blue): Internal mesh with Spring Boot service box, PDP box, and Admin API box connected by mTLS lines (padlock icons). Zone 3 (green): MongoDB cluster with three collections labelled. Arrows show decision flow: User → Service → PDP → Decision returned → Data accessed.

---

## Slide 10: Enforcing Policies from External Realms — The Data Fabric

**Subtitle:** Ingest, normalize, validate, and enforce — OAC as the single enforcement point for all authorization domains

**Layout:** 2 columns

**Key Notes:**
- The entitlement engine is not the only source of policies — data fabric, IGA systems, regulatory frameworks, and business agreement systems all produce access rules
- OAC becomes the unified enforcement point without requiring every policy to be authored within OAC
- The ingestion pipeline normalizes external policies into the same JSON format and lifecycle as native policies

**Content Body:**

### Column 1: External Policy Ingestion Pipeline

```
External Sources                           OAC Pipeline
┌──────────────────┐       ┌─────────────────────────────────┐
│ Data Fabric      │──────►│ Ingest Adapters                 │
│ (governance      │       │ ┌──────┐ ┌──────┐ ┌──────────┐ │
│  layer)          │       │ │Data  │ │IGA   │ │Regulatory│ │
└──────────────────┘       │ │Fabric│ │Sync  │ │Compliance│ │
                           │ └──┬───┘ └──┬───┘ └────┬─────┘ │
┌──────────────────┐       │    └───┬────┘          │       │
│ IGA System       │──────►│        │               │       │
│ (identity        │       │        ▼               │       │
│  governance)     │       │ ┌──────────────┐       │       │
└──────────────────┘       │ │Normalization │◄──────┘       │
                           │ │ - Map schema │               │
┌──────────────────┐       │ │ - Validate   │               │
│ Regulatory       │──────►│ │ - Assign     │               │
│ Compliance       │       │ │   owner      │               │
│ (BCBS 239, SOX)  │       │ └──────┬───────┘               │
└──────────────────┘       │        ▼                       │
                           │ ┌──────────────┐               │
                           │ │ Policy Store │               │
                           │ └──────────────┘               │
                           └─────────────────────────────────┘
                                  ↓
                           Enforced by OAC PDP
```

### Column 2: How It Works + Sizing

| Step | What Happens | Guarantees |
|------|-------------|------------|
| **1. Ingest** | External system pushes policy definitions via OAC admin API or webhook | Idempotent — duplicates are merged, not duplicated |
| **2. Normalize** | External policy mapped to OAC policy schema (fields, effects, scope, conditions) | Unknown scope attributes flagged for manual mapping |
| **3. Validate** | Syntax checks, boundary scope validation, conflict detection with existing policies | Conflicts produce warnings; ingestion continues with explicit override rules |
| **4. Enforce** | Policy stored as ACTIVE or PENDING_APPROVAL depending on origin trust level | Precedence chain applies equally to ingested and native policies |
| **5. Audit** | Source origin metadata preserved (system + external policy ID + ingestion timestamp) | Full traceability from enforcement outcome back to original external rule |

**Order-of-magnitude sizing (per region):**
- 3 PDP instances behind load balancer
- 1 MongoDB 7.0 replica set (3 nodes, minimum)
- Enforcement library adds < 2 MB to service JAR size
- Estimated 10,000+ decisions/sec per PDP instance

**Example — Data Fabric policy ingested:**
```json
{"name":"DF.RETAIL.PII.MASK.v1","effect":"ALLOW",
 "fieldMasks":[{"field":"customer.ssn","level":"NONE"}],
 "market":"retail","channel":"customer",
 "sourceSystem":"data-fabric","sourcePolicyId":"df-pol-2026-07-001"}
```

**Key Takeaway:**
> The entitlement engine does not replace data fabric, IGA, or regulatory controls. It becomes the single enforcement point where policies from those realms converge. This eliminates the need for each realm to build its own PDP — a unified engine means unified audit, unified precedence, and unified governance.

> 🖼️ **Image Prompt:** Multiple pipeline sources (Data Fabric, IGA, Regulatory) feeding into a central "Ingestion & Normalization" funnel. The funnel outputs to the OAC PDP box, which then enforces decisions across Spring Boot services. Each source keeps its own label/colour but all converge into the same policy store format.