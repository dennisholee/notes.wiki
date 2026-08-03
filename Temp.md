# OAC Entitlement Platform — Executive Deck

## 22-Slide Executive Presentation for the Customer Data Platform

**Presenter:** OAC Security Architecture
**Audience:** Customers and senior product owners of a global bank's Customer Data Platform

---

## Slide 1: OAC Entitlement Platform

**Subtitle:** Unified Access Control for the Customer Data Platform

**Layout:** 1 column

**Key Notes:**
- A single platform for unified, explainable, governed access control across a global bank's CDP
- Purpose-built for the CDP — not a general-purpose policy engine
- Seven independent access dimensions evaluated together, not one after another

**Content Body:**

> OAC Entitlement Platform

> A single platform for unified, explainable, governed access control across the bank's Customer Data Platform.

**Presenter:** OAC Security Architecture
**Date:** February 2026

**Key Takeaway:**
> One platform. Seven access dimensions. Every decision explained, governed, and auditable.

---

## Slide 2: The Authorization Crisis in CDP

**Subtitle:** Every bank team builds its own authorization — inconsistently, slowly, and with audit blind spots

**Layout:** 3 columns

**Key Notes:**
- Fragmented authorization is the root cause of both compliance risk and business friction
- Regulatory fines are the visible risk; the hidden cost is friction on every new business initiative
- Three symptoms: inconsistency, slow change, and blind audits

**Content Body:**

### 🔸 Fragmented
50+ microservices with embedded per-service authorization logic and inconsistent semantics.

### 🐢 Slow
3-month cycles to add a role, change a market boundary, or onboard a new channel.

### 🕶️ Blind
Manual evidence assembly for GDPR/UAE PDPL audits — months of effort, error-prone.

---

**The result: Customer data access is inconsistent, untraceable, and non-compliant.**

**Key Takeaway:**
> Fragmented authorization costs more than fines — it slows every new business initiative and leaves compliance to manual, error-prone effort.

---

## Slide 3: What OAC Delivers

**Subtitle:** One platform that externalizes and unifies authorization across the entire CDP

**Layout:** 2 columns

**Key Notes:**
- Define once, enforce everywhere
- Seven orthogonal boundaries evaluated simultaneously
- Decisions in under 10 milliseconds
- Complete audit trail with tamper evidence

**Content Body:**

### Column 1: Four Capabilities

| Capability | What It Means |
|---|---|
| **Define once, enforce everywhere** | One rule set protects all 50+ microservices |
| **7 orthogonal boundaries** | Tenant, geography, market, LOB, channel, purpose, regulatory regime |
| **Sub-10ms decision latency** | Fast enough for every customer-facing interaction |
| **Complete audit trail** | Tamper-evident, immutable, one-click evidence |

### Column 2: Business Value

- **New market launch:** policy change in hours, not months *(ref S2)*
- **GDPR audit:** one-click attestation bundle, not weeks of evidence gathering
- **Data breach response:** platform-wide lockdown in 2 seconds

**Priya's day:** A new brand wants to launch in a new market. Policy scope is set in hours, not months — with one-click compliance evidence ready for regulators.

**Key Takeaway:**
> OAC turns authorization from a cost centre into a business enabler — speed to market without compliance risk.

---

## Slide 4: Who Benefits from This Platform

**Subtitle:** Six business stakeholders, each with distinct needs served by the same platform

**Layout:** 3 columns

**Key Notes:**
- The platform is built around the people who own business outcomes, not the engineers
- Show three personas fully; mention the remaining three
- Each persona sees the platform in terms of their own day-to-day

**Content Body:**

### Priya — CDP Product Owner
**Their day:** Owning CDP roadmap and compliance posture.
**What OAC gives them:** New LOB/brand/market go-live in hours, not months. One-click compliance evidence.

### Raj — Relationship Manager Lead (Commercial)
**Their day:** Leading 50 RMs across 5 commercial markets.
**What OAC gives them:** Portfolio access enforced at decision time. Zero cross-portfolio leakage.

### Lin — Regional Operations Director (Retail)
**Their day:** Managing retail operations across EU/UK.
**What OAC gives them:** Multi-market, multi-geography scoping without wildcard over-grant.

**Also on this slide:**

| Persona | Their Day | What OAC Gives Them |
|---|---|---|
| Klara — Chief Data Protection Officer | Owning GDPR/UAE PDPL compliance | One-click attestation bundle, tamper-evident decision logs |
| Elena — Group Compliance Officer | Running cross-LOB regulatory reviews | Read-only cross-LOB access, always recorded, never modifiable |
| David — Policy Operations Lead | Managing 500+ policies across 15 brands | Bulk operations, domain refactoring, certification automation |

**Key Takeaway:**
> One platform, six distinct stakeholder outcomes — speed to market, portfolio safety, operational reach, compliance, cross-brand governance, and policy management at scale.

---

## Slide 5: How Access Decisions Are Made

**Subtitle:** A simple yes or no — with a full audit trail behind it

**Layout:** 1 column

**Key Notes:**
- The platform is deliberately simple from the outside: request, check, decide, record
- Complexity is hidden — teams see one consistent interface
- Every decision is recorded, so every question can be answered later

**Content Body:**

```
A person or system requests access
        ↓
The request is checked against the defined rules
        ↓
The full context is reviewed (brand, region, market, product, purpose)
        ↓
Access allowed or denied
        ↓
The decision is recorded for audit
```

**Raj's Story — No More Manual Checking** *(Scenario S5)*

> Raj runs a team of 50 RMs across 5 commercial markets. Every RM must only see clients assigned to them personally — and never a client outside their assigned market. Today, that relies on managers checking manually.
>
> **With OAC**, when an RM requests a client's details, the platform asks itself: *"Is this client assigned to this RM?"* and *"Is this client in this RM's market?"*
>
> 🟢 Assigned client, correct market → **Access allowed**
> 🔴 Different RM, wrong market → **Access refused** — every attempt recorded

**Key Takeaway:**
> What a customer team sees is a simple yes or no — with a full audit trail behind it. Raj's portfolio boundary is enforced at decision time, not by manual supervision.

---

## Slide 6: Seven Orthogonal Boundaries

**Subtitle:** Access is evaluated across 7 independent dimensions simultaneously — no single dimension alone grants access

**Layout:** 3 columns

**Key Notes:**
- Seven dimensions are evaluated together on every request
- A single dimension never unlocks data by itself
- Example: a user can have the right market but the wrong purpose — denied

**Content Body:**

| Boundary | CDP Example |
|---|---|
| **Tenant** | Brand isolation for multi-brand bank |
| **Geography** | EU data stays in EU |
| **Market** | B2C vs. B2B vs. Private separation |
| **Line of Business** | Retail vs. Commercial vs. Cards |
| **Channel** | Staff vs. Customer vs. System |
| **Purpose** | Marketing ≠ Fraud Detection ≠ Support |
| **Regulatory Regime** | GDPR vs. UAE PDPL rules on the same profile |

**Lin's Story — One Policy, Two Regions, Five Markets** *(Scenario S2)*

> Lin runs retail operations across the EU and UK. Her teams need to see retail and cards customers in both regions — but NOT insurance, NOT wealth management, and NOT customers anywhere else.
>
> **With OAC**, one set of rules sets exactly that scope: retail + cards, EU + UK. The platform evaluates all seven dimensions on every request.
>
> 🟢 Retail customer, UK, retail ops team → **Access allowed**
> 🔴 Wealth customer, same region, same team → **Access refused** — market and LOB dimensions do not match
>
> No wildcard over-grant. No "one rule for most, manual exception for the rest."

**Scenario anchor (S24 — GDPR vs UAE PDPL):**

> GDPR subject profile (EU) → requires `marketing-consent: GRANTED`
> UAE PDPL subject profile (UAE) → different obligations apply under its own regime
> Same principal, different profiles, different rules.

**Key Takeaway:**
> Access is granted only when every relevant dimension is satisfied — no single dimension, alone, unlocks data. Lin's one policy covers her region with zero cross-geography or cross-LOB leakage.

---

## Slide 7: Consent and Privacy by Design

**Subtitle:** Privacy controls are evaluated IN the decision path — not as an afterthought

**Layout:** 3 columns

**Key Notes:**
- Four privacy controls run inside every decision, not bolted on afterwards
- Purpose limitation and consent operate per-purpose
- Suppression overrides everything — it cannot be bypassed by consent or policy

**Content Body:**

### 🎯 Purpose Limitation — *"Fraud is not marketing"* *(Scenario S13)*
Card operations sees card data for **fraud investigation only**. The same person requesting card data for a marketing campaign is refused — the purpose dimension does not match. *(S7: credit analysts access financials for credit assessment only.)*

### ✅ Consent Enforcement — *"I withdrew marketing consent"* *(Scenario S23)*
A retail customer withdraws marketing consent. **Within one second**, every marketing team across every product line loses access. Fraud detection and regulatory reporting continue — separate legal grounds. Analytics consent remains valid — a separate choice.

### 🔒 Data Minimisation — *"Give me what I need, nothing more"* *(Scenario S13)*
A fraud investigator sees the PAN **masked**; the CVV is **never returned**. Only fields necessary for the declared purpose leave the platform. *(S11: ops staff see portfolio positions but never total net worth.)*

### 🚫 Suppression Override — *"The court said no one"* *(Scenario S17)*
A court orders a litigation hold. **No one** except the legal review team can access that customer's data — not with consent, not with a manager's override. DNC, Do-Not-Sell, and deceased records work the same way. *(S25: deceased records blocked from marketing and analytics; estate teams retain access.)*

**What this means for customers:**

> Klara (CDPO): "Every privacy control — purpose, consent, minimisation, suppression — is enforced inside the decision itself. Customers see their rights work across the whole bank, not system by system."

**Key Takeaway:**
> Customer privacy controls work across the whole bank — not just within one system. Each story is a real regulatory requirement, enforced at decision time.

---

## Slide 8: Governance and Change Control

**Subtitle:** No rule goes live unchecked — approval, certification, and full traceability

**Layout:** 3 columns

**Key Notes:**
- Maker-checker: the person who writes the rule cannot approve it
- Certification cadence: 90 days for critical controls, 180 for high-impact, yearly for the rest
- Every change is traceable and reversible

**Content Body:**

### 1️⃣ Nothing goes live without approval
The person who writes the rule cannot be the person who approves it.

### 2️⃣ Rules are re-certified on a regular cycle
90 days for critical controls, 180 for high-impact, yearly for the rest.

### 3️⃣ Every change is fully traceable
Who changed what, when, and why, with the option to undo safely.

**Business example (Policy Operations):**

> David manages all access rules: when 47 rules need to be updated after a new regulation, he updates them in one operation with a preview of what will change. No more manually editing rule-by-rule.

**Key Takeaway:**
> Governance is built into the platform — every rule is approved, certified, and traceable, so compliance evidence is always ready.

---

## Slide 9: Customer Access by Business Context

**Subtitle:** Access follows real business relationships — across markets and product lines, not beyond them

**Layout:** 2 columns

**Key Notes:**
- The same person can have different access in different business contexts
- Context is not just "who" — it is "who in which relationship to the customer"
- The platform checks the actual business connection, not just a role label

**Content Body:**

### Panel A — Retail Context 🟢 *(Scenario S1 flavour)*

An analyst in the **retail** team requests customer profile data.

The platform checks: *"Is this analyst connected to this customer in the retail context?"*

**Yes → Access allowed** 🟢

### Panel B — Wealth Context 🔴 *(Scenario S9)*

The **same analyst** requests a **private banking** customer profile.

The platform checks: *"Is this analyst connected to this customer in the wealth context?"*

**No → Access denied** 🔴

**Private Bank RM — Exclusive Portfolio** *(Scenario S9)*

> A private bank RM manages a portfolio of 40 high-net-worth clients. They see their own managed clients — never another RM's book. Their team lead sees the team's combined book, nothing beyond. This is Scenario S9: access follows the actual management relationship, not a job title.

**Key Takeaway:**
> Access follows real business relationships — across markets and product lines, not beyond them. The same person can have different access in different contexts.

---

## Slide 10: Multi-Brand Bank, Strictly Separated

**Subtitle:** Cross-brand access is always deliberate, always verified, always recorded

**Layout:** 1 column

**Key Notes:**
- Brand membership is explicit — no implied access across brands
- Access follows stated membership, verified at decision time
- Every cross-brand access is recorded

**Content Body:**

Three brand blocks — Retail EU, Commercial UK, Cards Germany.

**Elena's Story — Group Compliance Review, Cross-LOB** *(Scenario S19)*

> Elena's group compliance team must read across all LOBs for regulatory reviews — Retail, Commercial, Cards, Insurance. But that power must be **read-only, fully recorded, and never modifiable**.
>
> **With OAC**, an auditor is a member of the **retail-EU** and **commercial-UK** brands — access allowed for both. ✅
>
> The same auditor requests **cards-Germany** data — **access refused**, they are not a member of that brand. ❌ A cross-LOB request outside stated membership is always deliberate, always verified, always recorded.

```
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│  Retail EU       │  │  Commercial UK   │  │  Cards Germany   │
│  ✅ Member       │  │  ✅ Member       │  │  ❌ Not member   │
└──────────────────┘  └──────────────────┘  └──────────────────┘
```

**Key Takeaway:**
> Cross-brand access is always deliberate, always verified, and always recorded. Auditors read across LOBs — but only where membership exists, and every access is in the audit trail.

---

## Slide 11: Customer Segments, Protected at Every Step

**Subtitle:** Segmentation is a governed business tool, not a free-for-all

**Layout:** 2 columns

**Key Notes:**
- Every segment action has an owner and a protection
- Small groups are protected by design — totals only until the privacy threshold is met
- Deletion requires a second approver

**Content Body:**

| Business Action | Protection |
|---|---|
| Create a segment | Only approved teams can create |
| View segment definition | Only the owning team |
| View segment members | Individual customers hidden until the group is large enough — totals only for small groups |
| Edit a segment | Only the team that owns it |
| Export a segment | The platform checks the destination and the required data protections |
| Delete a segment | Requires both owner approval and a second approver |

**Business example:**

> A campaign team requests customer lists for a group of 12 customers. The platform returns only a summary — no individual rows — until the group exceeds the privacy threshold.

**Key Takeaway:**
> Segmentation is a governed business tool, not a free-for-all.

---

## Slide 12: Controlled Data Sharing and Export

**Subtitle:** Data leaves the bank only when it is safe and lawful to do so

**Layout:** 2 columns

**Key Notes:**
- Exports are checked before data leaves — destination, protections, and legal basis
- Expired agreements block exports automatically
- Protections like masking or hashing are applied before data leaves

**Content Body:**

```
Request to export
        ↓
The platform checks the destination
        ↓
Access allowed with protections OR access denied
```

| Check | What It Means |
|---|---|
| Is the destination approved? | Some destinations are simply not allowed |
| What protections are needed? | Protections such as masking or hashing are applied before data leaves |
| Is the legal arrangement current? | If the agreement for sending data to that destination has expired, the export is blocked |

**Business example:**

> A campaign manager exports a segment to a social platform. The legal agreement is current and the required protections are applied — export proceeds. Another destination has an expired agreement — export blocked automatically.

**Key Takeaway:**
> Data leaves the bank only when it is safe and lawful to do so.

---

## Slide 13: Customer Rights, Automated

**Subtitle:** Data subject requests move from manual, multi-week processes to automated, verifiable workflows

**Layout:** 2 columns

**Key Notes:**
- Customers are verified as themselves before their own data is released
- Deletion is tracked across every system, with lawful exceptions noted
- Deadlines are built into the workflow

**Content Body:**

### Customer requests their own data

- The platform confirms the person is the customer
- The request is logged with a 30-day deadline
- The customer receives their full data — no field masking, since it is their own

### Customer requests deletion

- The platform records every system that must erase the data
- Each system confirms the deletion within 72 hours
- Where the law requires keeping records (e.g., tax records), the platform notes the exception and blocks deletion of that part

**Key Takeaway:**
> Data subject requests move from manual, multi-week processes to automated, verifiable workflows.

---

## Slide 14: Customer Self-Service Portal

**Subtitle:** Customers exercise their own rights directly — no call centre, no forms

**Layout:** 1 column

**Key Notes:**
- The customer is in control of their own consent choices
- Withdrawals take effect immediately — no staff involvement
- Each consent type is independent

**Content Body:**

```
View my consent
        ↓
Withdraw my consent
        ↓
Submit a data request
        ↓
Opt out of data sharing
        ↓
Opt out of profiling
```

**Business example:**

> A customer withdraws marketing consent in the portal. The next marketing campaign sees the withdrawal immediately — no staff involvement. The customer's analytics consent remains valid, because it is a separate choice.

**Key Takeaway:**
> Customers exercise their own rights directly — no call centre, no forms.

---

## Slide 15: Policy Administration at Scale

**Subtitle:** Manage 500+ policies across 15 brands with operational efficiency

**Layout:** 3 columns

**Key Notes:**
- Bulk operations make policy changes atomic and safe
- Domain refactoring previews impact before the change
- Tagging and search give instant answers
- Compliance packs are generated in one click

**Content Body:**

### Bulk Operations
Activate / deprecate / re-tag 50 policies in one atomic action.

### Domain Refactoring
Split `retail` → `retail-b2c` + `retail-b2b` with impact preview.

### Tagging and Search
"Show all GDPR policies affecting tenant X" — instant.

### Compliance Reporting
One-click attestation bundle with SHA-256 tamper evidence.

**David's day:**

> Bulk re-tag 47 policies with GDPR. Run a refactor plan when a market splits. Generate the quarterly compliance pack in one click.

**Key Takeaway:**
> Policy administration at scale — one person can govern 500+ policies across 15 brands without losing control.

---

## Slide 16: Emergency Response and Resilience

**Subtitle:** Platform-wide lockdown in 2 seconds during a security incident

**Layout:** 2 columns

**Key Notes:**
- Lockdown requires maker-checker activation — no single person
- Lockdown suspends ALLOW policies but keeps DENY and suppression active
- Break-glass for incident responders is time-bounded and fully audited

**Content Body:**

```
Incident
        ↓
Lockdown Activation (maker-checker)
        ↓
ALLOW policies suspended except emergency allowlist
        ↓
DENY + suppression remain active
        ↓
Break-glass for incident responders
        ↓
Lockdown lifted with full audit trail
```

| Bottom Metric | Target |
|---|---|
| Lockdown activation | < 2 seconds |
| Consent / suppression / membership propagation | Sub-second |
| Platform uptime | 99.95% |

**Product owner takeaway:**

> "In a data breach, the platform can be placed in lockdown in under 2 seconds — protecting all customer data across every brand and LOB while the incident is contained."

**Key Takeaway:**
> In a crisis, the platform protects every customer, every brand, and every LOB in under 2 seconds.

---

## Slide 17: Policy Safe Deployment

**Subtitle:** Preview policy impact before enforcement — no surprises in production

**Layout:** 2 columns

**Key Notes:**
- Shadow mode observes real traffic without enforcing
- Canary deployment starts at 10% traffic with auto-rollback
- No "deploy and pray"

**Content Body:**

### Shadow Mode

```
DRAFT policy evaluated against live traffic (no enforcement)
        ↓
Shadow dashboard (24h observation)
        ↓
DENY rate normal?
        ↓
Promote to ACTIVE
```

### Canary Deployment

```
New Policy Set
        ↓
10% traffic
        ↓
Auto-rollback if DENY rate spikes >50%
        ↓
Full promotion
```

> 🛡️ **"No 'deploy and pray' — every policy change is validated before enforcement."**

**Key Takeaway:**
> Every policy change is validated before enforcement — shadow preview and canary deployment make production surprises a thing of the past.

---

## Slide 18: Observability and Audit

**Subtitle:** Every decision is explained, every change is traceable

**Layout:** 3 columns

**Key Notes:**
- Three lenses: policy effectiveness, coverage, and certification health
- Decisions are tamper-evident with a SHA-256 hash chain
- Change history is immutable; compliance evidence is one click away

**Content Body:**

### Policy Effectiveness
- ALLOW / DENY rates
- Top DENY sources

### Coverage Analysis
- Uncovered resource types
- Uncovered purposes and tenants

### Certification Health
- % within window by tenant and regime

---

> 🔐 **Decisions are tamper-evident with SHA-256 hash chain. Change history is immutable. Compliance evidence is one click away.**

**Key Takeaway:**
> Every decision is explained, every change is traceable — audit confidence without the audit effort.

---

## Slide 19: Implementation Roadmap

**Subtitle:** Delivered in priority phases aligned to CDP compliance milestones

**Layout:** 1 column

**Key Notes:**
- P0 delivers the core compliance controls immediately
- Later phases add governance, automation, and operational tooling
- Every phase maps to a compliance milestone

**Content Body:**

```
P0 (Immediate)
    Consent registry · purpose limitation · data minimisation ·
    suppression lists · multi-value scoping · composable domains

P1 (Sprint 13–17)
    Regulatory regime · export restriction · aggregation ·
    children's data · automated decision gates · erasure ·
    inheritance · composability · shadow evaluation · lockdown · bulk ops

P2 (Sprint 18–19)
    Version history · notifications · compliance attestation ·
    conflict resolution · canary deployment · multi-resource ·
    linting · tagging

P3 (Sprint 16–20)
    Domain refactoring · usage dashboard · scheduling ·
    delegated authoring · quotas
```

**Key Takeaway:**
> Aligned to the implementation plan — every phase maps to a compliance milestone.

---

## Slide 20: What This Means for the Bank

**Subtitle:** Summarized in business outcomes, not technical features

**Layout:** 3 columns

**Key Notes:**
- Five outcomes across compliance, speed, efficiency, risk, and trust
- Each outcome is measurable and auditable
- This is the close — connect each outcome back to the personas

**Content Body:**

### 1. GDPR/UAE PDPL Compliance
7 boundary dimensions enforced at decision time, not audit time.

### 2. Speed to Market
New brand / market / purpose — policy change in hours, not months *(S2)*.

### 3. Operational Efficiency
Bulk operations, domain refactoring, self-service portal.

### 4. Risk Reduction
Shadow preview, canary deployment, platform lockdown, immutable audit.

### 5. Customer Trust
Consent enforcement, data minimisation, purpose limitation — visible and verifiable.

**Key Takeaway:**
> One platform delivers compliance, speed, efficiency, risk reduction, and trust — business outcomes, not features.

---

## Slide 21: Next Steps

**Subtitle:** Clear call to action

**Layout:** 3 columns

**Key Notes:**
- Action 1: engage LOB stakeholders
- Action 2: select 3 pilot use cases from the 26 banking scenarios
- Action 3: stand up the policy governance working group

**Content Body:**

### 1️⃣ Deep-Dive
Schedule a deep-dive with the LOB stakeholders (CDP Product, Operations, Compliance, RM Leads).

### 2️⃣ Pilot Use Cases
Identify 3 pilot use cases for P0 phased delivery (from the 26 banking scenarios).

### 3️⃣ Governance Working Group
Establish policy governance working group (Security + CDP Product + Legal + Compliance).

**Key Takeaway:**
> Three concrete next steps — deep-dive, pilot selection, and governance — to move from proposal to delivery.

---

## Slide 22: Summary by Persona

**Subtitle:** What each business stakeholder walks away with

**Layout:** 3 columns

**Key Notes:**
- Close the loop on the six personas
- Each takeaway is a value statement, not a feature list
- End with the product owner's own outcome

**Content Body:**

### Priya — CDP Product Owner
> "New brand or market launch: policy change in hours, not months. Audit-ready evidence in one click."

### Raj — RM Lead
> "My RMs can only access their own clients — enforced at decision time, proven to compliance."

### Lin — Regional Ops Director
> "One policy covers EU + UK retail ops. No wildcards, no cross-geography leaks."

| Persona | Takeaway |
|---|---|
| Klara — Chief Data Protection Officer | "GDPR audit: one click. Tamper-evident. Auditor-accepted. Consent enforced per-purpose across all LOBs." |
| Elena — Group Compliance Officer | "Cross-LOB reviews read everything they need — recorded, read-only, and never modified." |
| David — Policy Ops Lead | "500 policies. Bulk ops. Domain refactoring. Immutable history. Certification on autopilot." |

**Key Takeaway:**
> Every stakeholder leaves with a clear, measurable outcome — speed, safety, reach, trust, oversight, and control.

---

## Appendix A1 — Detailed Policy Example: Purpose Boundary (E14)

**Layout:** 1 column

**Content Body:**

A customer profile resource declares its permitted purpose as `marketing-campaign`. A principal requesting the same profile for `fraud-detection` is denied because the request purpose is not within the resource's permitted purposes.

**Policy:**
```json
{
  "name": "POL.CDP.PROFILE.READ.ALLOW.MARKETING.v1",
  "effect": "ALLOW",
  "state": "ACTIVE",
  "action": "read",
  "resourceType": "customer-profile",
  "purpose": "marketing-campaign",
  "tenant": "acme"
}
```

**Resource metadata:**
```json
{
  "resourceId": "prof-1001",
  "resourceType": "customer-profile",
  "permittedPurposes": ["marketing-campaign", "customer-support"]
}
```

**Request (allow):** purpose = `marketing-campaign`

| Decision | Code | Firing Rule |
|---|---|---|
| ALLOW | `DECISION_POLICY_ALLOW` | Rule 11 — `AllowRule` |

**Request (deny):** purpose = `fraud-detection`

| Decision | Code | Firing Rule |
|---|---|---|
| DENY | `DECISION_BOUNDARY_DENY` | Rule 5 — `BoundaryViolationRule` |

**Key Takeaway:**
> Purpose limitation is enforced in the decision path — the same profile is accessible for marketing, denied for fraud detection.

---

## Appendix A2 — Detailed Consent Example: Multi-Type Consent (E16)

**Layout:** 1 column

**Content Body:**

A customer withdrew marketing consent but retained analytics consent. Each consent type is evaluated independently.

**ConsentRegistry document:**
```json
{
  "subjectId": "sub-456",
  "consentVersion": 47,
  "consentAttributes": {
    "marketing-consent": { "status": "WITHDRAWN", "withdrawnAt": "2026-02-01T10:00:00Z" },
    "analytics-consent": { "status": "GRANTED", "grantedAt": "2026-01-15T09:00:00Z" }
  }
}
```

**Marketing policy** requires `marketing-consent` → **DENY** `DECISION_CONSENT_WITHDRAWN` *(Rule 8 — `SubjectConsentRule`)*.

**Analytics policy** requires `analytics-consent` → **ALLOW** `DECISION_POLICY_ALLOW` *(Rule 8 passes → Rule 11 — `AllowRule`)*.

| Consent Type | Status | Decision |
|---|---|---|
| `marketing-consent` | WITHDRAWN | 🔴 DENY (`DECISION_CONSENT_WITHDRAWN`) |
| `analytics-consent` | GRANTED | 🟢 ALLOW (`DECISION_POLICY_ALLOW`) |

**Key Takeaway:**
> Consent is per-purpose and evaluated per-access — withdrawing one consent type never affects another.

---

## Appendix A3 — Detailed Suppression Example: DNC (E17)

**Layout:** 1 column

**Content Body:**

A customer has an active Do-Not-Contact suppression flag. Even though marketing consent is granted and a policy allows the read, suppression fires first and cannot be overridden.

**Policy (would otherwise allow):**
```json
{
  "name": "POL.CDP.PROFILE.MARKETING.ALLOW.v1",
  "effect": "ALLOW",
  "state": "ACTIVE",
  "action": "read",
  "resourceType": "customer-profile",
  "purpose": "marketing-campaign"
}
```

**Suppression state on resource:**
```json
{
  "suppressionFlags": {
    "DNC": { "active": true, "source": "call-centre-opt-out", "effectiveFrom": "2026-01-20T00:00:00Z" }
  }
}
```

| Decision | Code | Firing Rule |
|---|---|---|
| DENY | `DECISION_SUPPRESSED` | Rule 2 — `SuppressionRule` |

**Key Takeaway:**
> Suppression overrides everything — consent, policy, and boundary checks. A customer's opt-out can never be bypassed.

---

## Appendix A4 — Rule Chain Overview

**Layout:** 1 column

**Content Body:**

Simplified 13-rule decision chain. The first matching rule determines the outcome; every DENY returns a decision code for audit.

| Priority | Rule | Decision Code on DENY |
|---|---|---|
| 1 | Explicit Deny | `DECISION_EXPLICIT_DENY` |
| 2 | Suppression | `DECISION_SUPPRESSED` |
| 2.5 | Domain Membership | `DECISION_DOMAIN_NOT_IN_SCOPE` |
| 3 | Cross-Boundary Justification | `DECISION_CROSS_BOUNDARY_NO_JUSTIFICATION` |
| 4 | Missing Boundary Context | `DECISION_MISSING_BOUNDARY_CONTEXT` |
| 5 | Boundary Violation | `DECISION_BOUNDARY_DENY` |
| 6 | Dependency Outage | `DECISION_DEPENDENCY_UNAVAILABLE` |
| 7 | Attribute Condition | `SPEL_CONDITION_FAILED` / `SPEL_EVALUATION_ERROR` |
| 8 | Subject Consent | `DECISION_CONSENT_REQUIRED` / `DECISION_CONSENT_WITHDRAWN` / `DECISION_CONSENT_EXPIRED` |
| 9 | Consistency Token | `CONSISTENCY_VIOLATION` |
| 10 | Access Relationship | `DECISION_REBAC_NO_RELATIONSHIP` |
| 11 | Allow | `DECISION_CAVEAT_FAILED` |
| 12 | Default Deny | `DECISION_DEFAULT_DENY` |

**Decision colour convention:** 🟢 ALLOW (green #c8e6c9) · 🔴 DENY (red #ffcdd2) · 🔵 Neutral (blue #e3f2fd)

**Key Takeaway:**
> The rule chain is deterministic and fixed — security guardrails (suppression, boundaries, consent) always fire before convenience rules (allow).

---

## Appendix A5 — Banking Scenario Reference Table

**Layout:** 1 column

**Content Body:**

Full 26-scenario catalogue across all lines of business. Each scenario maps to the OAC policy feature that enforces it. The ★ marks the 8 persona walkthroughs (S1, S2, S5, S9, S13, S17, S19, S23) plus the S24 GDPR vs UAE PDPL anchor on Slide 6, with the slide reference in the `Walkthrough` column. Supplementary cross-references (S7, S11, S25) appear unstarred on Slide 7.

| Ref | Scenario | LOB | Business Access Rule | Walkthrough |
|---|---|---|---|---|
| ★ S1 | Ops team single-market access | Retail | Team can only access customers whose relationship is in the same market as the team | Slide 9 |
| ★ S2 | Regional ops multi-market | Retail | Team can access customers in their assigned markets and regions only | Slide 3, Slide 6 |
| S3 | Branch-based access | Retail | Tellers can only access customers assigned to their branch, during branch hours | — |
| S4 | Customer self-service | Retail | Customers can view and manage their own data and consent | — |
| ★ S5 | RM direct portfolio | Commercial | RMs can only access clients assigned to them | Slide 5 |
| S6 | RM team hierarchy | Commercial | Team leads can access clients of their team members | — |
| S7 | Credit analyst purpose constraint | Commercial | Credit analysts access financial data only for credit assessment, not marketing | Slide 7 (purpose) |
| S8 | Corporate delegation | Commercial | Companies can appoint time-limited delegates with explicit permissions | — |
| ★ S9 | Private bank RM exclusive portfolio | Private Banking | Private bank RMs and their teams access only their managed clients | Slide 9 |
| S10 | Cross-border wealth advisory | Private Banking | Cross-border client access requires the client's explicit consent and a valid licence | — |
| S11 | HNW portfolio masking | Private Banking | Ops staff see portfolio positions but never total net worth or full asset detail | Slide 7 (minimisation) |
| S12 | Profiling objection | Private Banking | Automated investment recommendations pause while the objection is reviewed manually | — |
| ★ S13 | Card ops PCI-DSS restriction | Cards | Card operations see card data for fraud only; card numbers always masked | Slide 7 (purpose + minimisation) |
| S14 | Payment M-of-N approval | Payments | Large payments require 2-or-more approvers; no one can approve their own | — |
| S15 | Sanctions screening | Payments | Sanctioned destinations are blocked everywhere, no exceptions | — |
| S16 | Insurance product scoping | Insurance | Agents only see policies for products they are licensed to sell | — |
| ★ S17 | Insurance litigation hold | Insurance | Court-ordered legal hold blocks all access except the legal review team | Slide 7 (suppression) |
| S18 | Underwriting automated gate | Insurance | Large policies require a human underwriter before approval | — |
| ★ S19 | Group compliance cross-LOB | Enterprise | Group auditors can read across all LOBs, always recorded, never modified | Slide 10 |
| S20 | Enterprise analytics aggregation | Enterprise | Analytics return only aggregated results; individual customers hidden below the threshold | — |
| S21 | Regional CEO full access | Enterprise | Role-based regional access across all LOBs, always logged for governance review | — |
| S22 | Emergency break-glass | Enterprise | Time-limited emergency access during incidents, auto-expiring, post-review required | — |
| ★ S23 | Marketing opt-out cascade | Enterprise | Withdrawing marketing consent stops all marketing across all LOBs within 1 second | Slide 7 (consent) |
| ★ S24 | GDPR vs UAE PDPL regime | Enterprise | EU and UAE customers are treated under their own legal regimes | Slide 6 |
| S25 | Deceased customer suppression | Enterprise | Deceased customer records are blocked from marketing and analytics; estate teams retain access | Slide 7 (suppression) |
| S26 | Trading desk geography fencing | Treasury | Regional desks access only their regional instruments; cross-region requires authorisation | — |

**Usage:** The full catalogue supports Q&A and internal LOB discussions. The main deck surfaces the 9 starred scenarios as persona-led walkthroughs — the `Walkthrough` column shows exactly which slide tells each story.

---

## Design Guidelines Applied

| Element | Guidance |
|---|---|
| Template | Clean corporate template with OAC brand colours |
| Diagrams | Simplified slide visuals — reduced text, step flows, and panels |
| Tables | Banking scenario reference (S1–S26) in Appendix A5 |
| Tone | Business outcome language — no "SpEL", "ReBAC", "MongoDB $graphLookup" in main slides |
| Duration | 40 minutes core presentation + 20 minutes Q&A |
| Color scheme | Green (#c8e6c9) for ALLOW, red (#ffcdd2) for DENY, blue (#e3f2fd) for neutral |

## Related Documents

- [POLICY_ARCHITECTURE.md](../POLICY_ARCHITECTURE.md) — Canonical policy architecture reference (v1.5)
- [POLICY_EXAMPLES.md](../POLICY_EXAMPLES.md) — Policy examples with BDD test references (v2.1)
- [PRD.md](../PRD.md) — Product requirements
- [entitlement-proposal.md](entitlement-proposal.md) — Existing presentation material
- [executive-entitlement-deck-outline.md](executive-entitlement-deck-outline.md) — Source slide-by-slide outline