---
title: OAC Entitlement Platform Executive Deck
documentType: Guide
version: 1.2
status: Draft
approvers: TBD
lastUpdated: 2026-02-08
---

| Version | Date | Author | Change Summary |
|---|---|---|---|
| 1.0 | 2026-02-08 | OAC Security Architecture | Initial executive deck outline for CDP entitlement platform presentation |
| 1.1 | 2026-02-08 | OAC Security Architecture | Replaced technical personas (developer/architect/SRE) with business personas for product owner audience; expanded Appendix A5 with full 26-scenario banking reference table |
| 1.2 | 2026-02-08 | OAC Security Architecture | Rewrote for product owner value proposal: removed technical jargon, JSON code blocks, decision codes, and AI template labels from main slides; rewrote scenario reference in business language |

## 1. Overview

This document is the slide-by-slide outline for a 22-slide executive presentation of the OAC Entitlement Platform to customers and senior product owners of a global bank's Customer Data Platform. Each slide includes the key message, visual layout, speaker notes, and where applicable the persona anchor, request walkthrough, and scenario reference.

The deck is built from the canonical content in [POLICY_ARCHITECTURE.md](../POLICY_ARCHITECTURE.md) v1.5 and [POLICY_EXAMPLES.md](../POLICY_EXAMPLES.md) v2.1. All 47 policy examples and 26 banking scenarios are available as appendix material.

## 2. Personas

Business personas tailored to the product owner and senior stakeholder audience. Each persona is a stakeholder the product owner recognises — not an implementer.

| Persona | Role | Day-to-Day | What OAC Gives Them |
|---|---|---|---|
| Priya | CDP Product Owner | Owns the CDP roadmap and compliance posture | New LOB/brand/market go-live in hours, not months. One-click compliance evidence |
| Raj | Relationship Manager Lead (Commercial) | Runs a team of 50 RMs across 5 markets | Portfolio access enforced at decision time with complete audit trail. Zero cross-portfolio leakage |
| Lin | Regional Operations Director (Retail) | Manages retail operations across EU and UK markets | Multi-market, multi-geography scoping without wildcard over-grant. One policy covers the region |
| Klara | Chief Data Protection Officer (CDPO) | Owns GDPR/CCPA compliance across all LOBs | Tamper-evident decision logs. One-click attestation bundle. Consent verified per-access, per-purpose |
| Elena | Group Compliance Officer | Runs cross-LOB regulatory reviews | Read-only cross-LOB access, always recorded, never modifiable |
| David | Policy Operations Lead | Manages the entitlement catalogue across 15 brands, 500+ policies | Bulk operations. Domain refactoring. Certification cadence automation. Immutable version history |

## 3. Banking Scenario Reference

The 8 scenarios used as walkthroughs in the main deck. The full 26-scenario catalogue is in Appendix A5.

| Ref | Scenario | LOB | Key OAC Features | Sources |
|---|---|---|---|---|
| S1 | Ops team single-market access | Retail | Boundary-scoped ReBAC | §4.36, E39 |
| S2 | Regional ops multi-market | Retail | Multi-value scoping, DomainMembershipRule | §4.32, §4.33 |
| S5 | Private bank RM exclusive portfolio | Private Banking | Composable domains, multi-hop | §4.36 |
| S9 | RM direct portfolio | Commercial | ReBAC direct relationship | §3.8, E7 |
| S13 | Card ops PCI-DSS restriction | Cards | Purpose limitation, field masking | §4.17, E12 |
| S17 | Insurance litigation hold | Insurance | Suppression lists | §4.26, E35 |
| S19 | Group compliance cross-LOB | Enterprise | Multi-value scoping, cross-boundary | §4.32, §4.10 |
| S23 | Marketing opt-out cascade | Enterprise | Multi-type consent, SubjectConsentRule | §4.19, E16 |

---

## ACT 1 — The Business Problem (Slides 1–3)

### Slide 1 — Title

**Key message**: A single platform for unified, explainable, governed access control across a global bank's CDP.

**Visual**: Title slide with large title "OAC Entitlement Platform", subtitle "Unified Access Control for the Customer Data Platform", presenter name/date.

---

### Slide 2 — The Authorization Crisis in CDP

**Key message**: Every bank team builds its own authorization — inconsistently, slowly, and with audit blind spots.

**Visual**: Three horizontal pain-point boxes with icons.
- **Fragmented**: 50+ microservices with embedded per-service authorization logic and inconsistent semantics
- **Slow**: 3-month cycles to add a role, change a market boundary, or onboard a new channel
- **Blind**: Manual evidence assembly for GDPR/CCPA audits — months of effort, error-prone

**Bottom bar**: "The result: Customer data access is inconsistent, untraceable, and non-compliant."

**Speaker notes**: Frame with the actual cost of fragmented authorization — regulatory fines are just the visible risk; the hidden cost is the friction on every new business initiative.

---

### Slide 3 — What OAC Delivers

**Key message**: One platform that externalizes and unifies authorization across the entire CDP.

**Visual**: Two columns.
- **Left — Four capabilities with icons**:
  - Define once, enforce everywhere
  - 7 orthogonal boundaries (tenant, geography, market, LOB, channel, purpose, regulatory regime)
  - Sub-10ms decision latency
  - Complete audit trail with tamper evidence
- **Right — Value statements**:
  - New market launch: policy change in hours, not months (ref S2)
  - GDPR audit: one-click attestation bundle, not weeks of evidence gathering
  - Data breach response: platform-wide lockdown in 2 seconds

---

## ACT 2 — The Authorization Model (Slides 4–8) with Personas and Walkthroughs

### Slide 4 — Who Benefits from This Platform

**Key message**: Six business stakeholders, each with distinct needs served by the same platform.

**Visual**: 6-persona cards (presented as cards, not a crowded table — show 3 fully, mention 3).

| Persona | Their Day | What OAC Gives Them |
|---|---|---|
| Priya (CDP Product Owner) | Owning CDP roadmap and compliance posture | New LOB/brand/market go-live in hours, not months. One-click compliance evidence |
| Raj (RM Lead) | Leading 50 RMs across 5 commercial markets | Portfolio access enforced at decision time. Zero cross-portfolio leakage |
| Lin (Regional Ops Director) | Managing retail operations across EU/UK | Multi-market, multi-geography scoping without wildcard over-grant |
| Klara (Chief Data Protection Officer) | Owning GDPR/CCPA compliance | One-click attestation bundle, tamper-evident decision logs |
| Elena (Group Compliance Officer) | Running cross-LOB regulatory reviews | Read-only cross-LOB access, always recorded, never modifiable |
| David (Policy Operations Lead) | Managing 500+ policies across 15 brands | Bulk operations, domain refactoring, certification automation |

---

### Slide 5 — How Access Decisions Are Made

**Visual**: Simple 5-step horizontal flow with labels:
`A person or system requests access → The request is checked against the defined rules → The full context is reviewed (brand, region, market, product, purpose) → Access allowed or denied → The decision is recorded for audit`

**Business example (Commercial RM)**:

> Raj's RMs can only access the clients assigned to them. When an RM requests a client's details, the platform asks: "Is this client assigned to this RM?" If yes, access is granted. If a different RM tries, access is refused.

**Bottom line**: What a customer team sees is a simple yes or no — with a full audit trail behind it.

---

### Slide 6 — Seven Orthogonal Boundaries

**Key message**: Access is evaluated across 7 independent dimensions simultaneously — no single dimension alone grants access.

**Visual**: 7-column grid with icons and CDP example per boundary.

| Boundary | CDP Example |
|---|---|
| Tenant | Brand isolation for multi-brand bank |
| Geography | EU data stays in EU |
| Market | B2C vs. B2B vs. Private separation |
| Line of Business | Retail vs. Commercial vs. Cards |
| Channel | Staff vs. Customer vs. System |
| Purpose | Marketing ≠ Fraud Detection ≠ Support |
| Regulatory Regime | GDPR vs. CCPA rules on the same profile |

**Scenario anchor (S24 — GDPR vs CCPA)**:

> GDPR subject profile (EU) → requires `marketing-consent: GRANTED`
> CCPA subject profile (California) → checks `DNS: false`, no consent check
> Same principal, different profiles, different rules.

**Business example (Regional Operations)**:

> Lin needs her retail operations teams in the EU and UK to see retail and cards customers. Her team does NOT need access to insurance or wealth management customers, or customers in other regions. One set of rules sets exactly that scope — and the platform refuses anything outside it.

**Bottom line**: Access is granted only when every relevant dimension is satisfied — no single dimension, alone, unlocks data.

---

### Slide 7 — Consent and Privacy by Design

**Key message**: Purpose limitation, consent verification, data minimisation, and suppression lists are evaluated IN the decision path — not as an afterthought.

**Visual**: 4 capability cards with icons.

| Card | What it does |
|---|---|
| **Purpose Limitation** | Data accessed for marketing CANNOT be used for credit scoring (ref S7, S13) |
| **Consent Enforcement** | Per-purpose consent (marketing ≠ analytics ≠ ad-targeting) validated per-access (ref S23) |
| **Data Minimisation** | Return only fields necessary for the declared purpose — PAN masked, CVV never returned (ref S13) |
| **Suppression Override** | DNC, Do-Not-Sell (CCPA), litigation hold, deceased — override all consent (ref S17, S25) |

**Business example (Marketing Opt-Out)**:

> A retail customer withdraws marketing consent. Within one second, every marketing team across every product line loses access to that customer's data. Fraud detection and regulatory reporting continue, because those have separate legal grounds.

**Bottom line**: Customer privacy controls work across the whole bank — not just within one system.

---

### Slide 8 — Governance and Change Control

**Visual**: Three governance highlights.

1. **Nothing goes live without approval** — the person who writes the rule cannot be the person who approves it
2. **Rules are re-certified on a regular cycle** — 90 days for critical controls, 180 for high-impact, yearly for the rest
3. **Every change is fully traceable** — who changed what, when, and why, with the option to undo safely

**Business example (Policy Operations)**:

> David manages all access rules: when 47 rules need to be updated after a new regulation, he updates them in one operation with a preview of what will change. No more manually editing rule-by-rule.

---

## ACT 3 — CDP Entitlement Capabilities with Request Walkthroughs (Slides 9–14)

### Slide 9 — Customer Access by Business Context

**Visual**: Two side-by-side panels.

**Panel A — Retail context**: An analyst in the retail team requests customer profile data. The platform checks: "Is this analyst connected to this customer in the retail context?" Yes → **Access allowed**.

**Panel B — Wealth context**: The same analyst requests a private banking customer profile. The platform checks: "Is this analyst connected to this customer in the wealth context?" No → **Access denied**.

**Bottom line**: Access follows real business relationships — across markets and product lines, not beyond them.

---

### Slide 10 — Multi-Brand Bank, Strictly Separated

**Visual**: Three brand blocks with a person having access to two.

**Elena's Story (Group Compliance Officer)**: Elena's compliance team is a member of the retail-EU and commercial-UK brands. Access is allowed for both. The same officer requests access to cards-Germany data. Access is refused — they are not a member of that brand.

**Bottom line**: Cross-brand access is always deliberate, always verified, and always recorded. No shortcuts.

---

### Slide 11 — Customer Segments, Protected at Every Step

**Visual**: Six rows, one per segment action, with a business rule.

| Business Action | Protection |
|---|---|
| Create a segment | Only approved teams can create |
| View segment definition | Only the owning team |
| View segment members | Individual customers hidden until the group is large enough — totals only for small groups |
| Edit a segment | Only the team that owns it |
| Export a segment | The platform checks the destination and the required data protections |
| Delete a segment | Requires both owner approval and a second approver |

**Business example**: A campaign team requests customer lists for a group of 12 customers. The platform returns only a summary — no individual rows — until the group exceeds the privacy threshold.

**Bottom line**: Segmentation is a governed business tool, not a free-for-all.

---

### Slide 12 — Controlled Data Sharing and Export

**Visual**: Three-step flow: `Request to export → The platform checks the destination → Access allowed with protections OR access denied`

| Check | What It Means |
|---|---|
| Is the destination approved? | Some destinations are simply not allowed |
| What protections are needed? | Protections such as masking or hashing are applied before data leaves |
| Is the legal arrangement current? | If the agreement for sending data to that destination has expired, the export is blocked |

**Business example**: A campaign manager exports a segment to a social platform. The legal agreement is current and the required protections are applied — export proceeds. Another destination has an expired agreement — export blocked automatically.

**Bottom line**: Data leaves the bank only when it is safe and lawful to do so.

---

### Slide 13 — Customer Rights, Automated

**Visual**: Two sets of outcomes.

**Customer requests their own data**:
- The platform confirms the person is the customer
- The request is logged with a 30-day deadline
- The customer receives their full data — no field masking, since it is their own

**Customer requests deletion**:
- The platform records every system that must erase the data
- Each system confirms the deletion within 72 hours
- Where the law requires keeping records (e.g., tax records), the platform notes the exception and blocks deletion of that part

**Bottom line**: Data subject requests move from manual, multi-week processes to automated, verifiable workflows.

---

### Slide 14 — Customer Self-Service Portal

**Visual**: Five-step customer journey:
`View my consent → Withdraw my consent → Submit a data request → Opt out of data sharing → Opt out of profiling`

**Business example**: A customer withdraws marketing consent in the portal. The next marketing campaign sees the withdrawal immediately — no staff involvement. The customer's analytics consent remains valid, because it is a separate choice.

**Bottom line**: Customers exercise their own rights directly — no call centre, no forms.

---

## ACT 4 — Operations and Governance (Slides 15–18)

### Slide 15 — Policy Administration at Scale

**Key message**: Manage 500+ policies across 15 brands with operational efficiency.

**Visual**: 4 capability tiles.
- **Bulk Operations** — Activate/deprecate/re-tag 50 policies in one atomic action
- **Domain Refactoring** — Split `retail` → `retail-b2c` + `retail-b2b` with impact preview
- **Tagging and Search** — "Show all GDPR policies affecting tenant X" — instant
- **Compliance Reporting** — One-click attestation bundle with SHA-256 tamper evidence

**David's day**: Bulk re-tag 47 policies with GDPR. Run a refactor plan when a market splits. Generate the quarterly compliance pack in one click.

---

### Slide 16 — Emergency Response and Resilience

**Key message**: Platform-wide lockdown in 2 seconds during a security incident.

**Visual**: Incident flow:
`Incident → Lockdown Activation (maker-checker) → ALLOW policies suspended except emergency allowlist → DENY + suppression remain active → Break-glass for incident responders → Lockdown lifted with full audit trail`

**Bottom metrics**:
- < 2s lockdown activation
- Sub-second consent/suppression/membership propagation
- 99.95% platform uptime

**Product owner takeaway**: "In a data breach, the platform can be placed in lockdown in under 2 seconds — protecting all customer data across every brand and LOB while the incident is contained."

---

### Slide 17 — Policy Safe Deployment

**Key message**: Preview policy impact before enforcement — no surprises in production.

**Visual**: Two horizontal flows.

**Shadow Mode**:
`DRAFT policy evaluated against live traffic (no enforcement) → Shadow dashboard (24h observation) → DENY rate normal? → Promote to ACTIVE`

**Canary Deployment**:
`New Policy Set → 10% traffic → Auto-rollback if DENY rate spikes >50% → Full promotion`

**Callout**: "No 'deploy and pray' — every policy change is validated before enforcement."

---

### Slide 18 — Observability and Audit

**Key message**: Every decision is explained, every change is traceable.

**Visual**: 3-column metrics dashboard mockup.
- Policy effectiveness: ALLOW/DENY rates, top DENY sources
- Coverage analysis: Uncovered resource types, purposes, tenants
- Certification health: % within window by tenant/regime

**Bottom**: "Decisions are tamper-evident with SHA-256 hash chain. Change history is immutable. Compliance evidence is one click away."

---

## ACT 5 — Roadmap and Call to Action (Slides 19–22)

### Slide 19 — Implementation Roadmap

**Key message**: Delivered in priority phases aligned to CDP compliance milestones.

**Visual**: 4-phase timeline with P0→P3 groupings.

- **P0 (Immediate)**: Consent registry, purpose limitation, data minimisation, suppression lists, multi-value scoping, composable domains
- **P1 (Sprint 13–17)**: Regulatory regime, export restriction, aggregation, children's data, automated decision gates, erasure, inheritance, composability, shadow evaluation, lockdown, bulk ops
- **P2 (Sprint 18–19)**: Version history, notifications, compliance attestation, conflict resolution, canary deployment, multi-resource, linting, tagging
- **P3 (Sprint 16–20)**: Domain refactoring, usage dashboard, scheduling, delegated authoring, quotas

**Bottom**: "Aligned to the implementation plan — every phase maps to a compliance milestone."

---

### Slide 20 — What This Means for the Bank

**Key message**: Summarized in business outcomes, not technical features.

**Visual**: 5 outcome statements with icons.

1. **GDPR/CCPA compliance**: 7 boundary dimensions enforced at decision time, not audit time
2. **Speed to market**: New brand/market/purpose — policy change in hours, not months (S2)
3. **Operational efficiency**: Bulk operations, domain refactoring, self-service portal
4. **Risk reduction**: Shadow preview, canary deployment, platform lockdown, immutable audit
5. **Customer trust**: Consent enforcement, data minimisation, purpose limitation — visible and verifiable

---

### Slide 21 — Next Steps

**Key message**: Clear call to action.

**Visual**: 3 action items with icons.

1. Schedule a deep-dive with the LOB stakeholders (CDP Product, Operations, Compliance, RM Leads)
2. Identify 3 pilot use cases for P0 phased delivery (from the 26 banking scenarios)
3. Establish policy governance working group (Security + CDP Product + Legal + Compliance)

---

### Slide 22 — Summary by Persona

**Key message**: What each business stakeholder walks away with.

**Visual**: 6 persona cards with takeaway quotes.

| Persona | Takeaway |
|---|---|
| Priya (CDP Product Owner) | "New brand or market launch: policy change in hours, not months. Audit-ready evidence in one click." |
| Raj (RM Lead) | "My RMs can only access their own clients — enforced at decision time, proven to compliance." |
| Lin (Regional Ops Director) | "One policy covers EU + UK retail ops. No wildcards, no cross-geography leaks." |
| Klara (CDPO) | "GDPR audit: one click. Tamper-evident. Auditor-accepted. Consent enforced per-purpose across all LOBs." |
| Elena (Group Compliance Officer) | "Cross-LOB reviews read everything they need — recorded, read-only, and never modified." |
| David (Policy Ops Lead) | "500 policies. Bulk ops. Domain refactoring. Immutable history. Certification on autopilot." |

---

## Appendix Slides (Backup Material for Q&A)

### A1 — Detailed Policy Example: Purpose Boundary (E14)

Full policy document + CheckPermission request + decision result for the purpose boundary scenario.

### A2 — Detailed Consent Example: Multi-Type Consent (E16)

ConsentRegistry document showing marketing-consent WITHDRAWN, analytics-consent GRANTED, and the resulting decisions.

### A3 — Detailed Suppression Example: DNC (E17)

Policy that would otherwise ALLOW marketing, with DNC suppression flag active → `DECISION_SUPPRESSED`.

### A4 — Rule Chain Overview

Simplified rule chain with the decision codes on DENY.

### A5 — Banking Scenario Reference Table

Full scenario catalogue across all lines of business. Each scenario maps to the OAC policy feature that enforces it. The 8 scenarios highlighted in the main deck are marked with ★.

| Ref | Scenario | LOB | Business Access Rule |
|---|---|---|---|
| ★ S1 | Ops team single-market access | Retail | Team can only access customers whose relationship is in the same market as the team |
| ★ S2 | Regional ops multi-market | Retail | Team can access customers in their assigned markets and regions only |
| S3 | Branch-based access | Retail | Tellers can only access customers assigned to their branch, during branch hours |
| S4 | Customer self-service | Retail | Customers can view and manage their own data and consent |
| ★ S5 | RM direct portfolio | Commercial | RMs can only access clients assigned to them |
| S6 | RM team hierarchy | Commercial | Team leads can access clients of their team members |
| S7 | Credit analyst purpose constraint | Commercial | Credit analysts access financial data only for credit assessment, not marketing |
| S8 | Corporate delegation | Commercial | Companies can appoint time-limited delegates with explicit permissions |
| ★ S9 | Private bank RM exclusive portfolio | Private Banking | Private bank RMs and their teams access only their managed clients |
| S10 | Cross-border wealth advisory | Private Banking | Cross-border client access requires the client's explicit consent and a valid licence |
| S11 | HNW portfolio masking | Private Banking | Ops staff see portfolio positions but never total net worth or full asset detail |
| S12 | Profiling objection | Private Banking | Automated investment recommendations pause while the objection is reviewed manually |
| ★ S13 | Card ops PCI-DSS restriction | Cards | Card operations see card data for fraud only; card numbers always masked |
| S14 | Payment M-of-N approval | Payments | Large payments require 2-or-more approvers; no one can approve their own |
| S15 | Sanctions screening | Payments | Sanctioned destinations are blocked everywhere, no exceptions |
| S16 | Insurance product scoping | Insurance | Agents only see policies for products they are licensed to sell |
| ★ S17 | Insurance litigation hold | Insurance | Court-ordered legal hold blocks all access except the legal review team |
| S18 | Underwriting automated gate | Insurance | Large policies require a human underwriter before approval |
| ★ S19 | Group compliance cross-LOB | Enterprise | Group auditors can read across all LOBs, always recorded, never modified |
| S20 | Enterprise analytics aggregation | Enterprise | Analytics return only aggregated results; individual customers hidden below the threshold |
| S21 | Regional CEO full access | Enterprise | Role-based regional access across all LOBs, always logged for governance review |
| S22 | Emergency break-glass | Enterprise | Time-limited emergency access during incidents, auto-expiring, post-review required |
| ★ S23 | Marketing opt-out cascade | Enterprise | Withdrawing marketing consent stops all marketing across all LOBs within 1 second |
| ★ S24 | GDPR vs CCPA regime | Enterprise | EU and California customers are treated under their own legal regimes |
| S25 | Deceased customer suppression | Enterprise | Deceased customer records are blocked from marketing and analytics; estate teams retain access |
| S26 | Trading desk geography fencing | Treasury | Regional desks access only their regional instruments; cross-region requires authorisation |

**Usage**: The full catalogue supports Q&A and internal LOB discussions. The main deck surfaces the 8 starred scenarios as request walkthroughs.

---

## Design Guidelines

| Element | Guidance |
|---|---|
| Template | Clean corporate template with OAC brand colours (from existing entitlement-proposal docs) |
| Diagrams | Convert Mermaid diagrams from ARCHITECTURE.md to simplified slide visuals; reduce text |
| Tables | Use banking scenario reference (S1–S26) as appendix material |
| Tone | Business outcome language; avoid "SpEL", "ReBAC", "MongoDB $graphLookup" in main slides |
| Duration | 40 minutes core presentation + 20 minutes Q&A |
| Color scheme | Use the Mermaid color convention: green (#c8e6c9) for ALLOW, red (#ffcdd2) for DENY, blue (#e3f2fd) for neutral |

## Related Documents

- [POLICY_ARCHITECTURE.md](../POLICY_ARCHITECTURE.md) — Canonical policy architecture reference (v1.5)
- [POLICY_EXAMPLES.md](../POLICY_EXAMPLES.md) — Policy examples with BDD test references (v2.1)
- [PRD.md](../PRD.md) — Product requirements
- [entitlement-proposal.md](entitlement-proposal.md) — Existing presentation material