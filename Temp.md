```
# CDMS Core Engineering — Quarterly OKR Operating Plan (Final, With Application Responsibilities)

**Team**: 10 people — 2 perm Tech Leads (both with application responsibilities), 1 perm Tech Mid, 1 perm BAU Mid (engineering experience), 5 contractor devs, 1 BA (legacy API support)

**Quarter scope**: 4 Objectives + 1 capacity constraint (BAU) + 1 cross-cutting measurement foundation

---

## 1. Quarterly OKR Table

### O1: Make the CDMS event and integration pipeline the preferred pathway for domain teams — fast to onboard, stable to run, measurable in performance

**Perm Owner**: Tech Lead A (also OKR Program Owner; production owner of Event Hub + Integration Bridge)

| KR | Baseline | Target | Measure | Owner (Perm Accountable / Executing) |
|---|---|---|---|---|
| KR1: Event Hub adopters (domains with ≥1 production flow) | 1 | 3 | Production config count | Tech Lead A / C1 |
| KR2: Median time from domain initiation to first production event flow | Not measured — measure Week 1–2 | ≤5 working days | Timestamp at initiation vs go-live | Tech Lead A / C1 |
| KR3: Event Hub end-to-end p99 latency | Not measured — baseline Month 1 | Baseline + 20% improvement | Monitoring pipeline | Tech Lead A / C1 |
| KR4: Integration Bridge audit coverage (% of ingestion flows with complete audit records) | 0% | 100% | Config audit | Tech Lead A / C2 |
| KR5: Integration Bridge exception handling success rate | Not measured | ≥90% | Exception logs + sampling | Tech Lead A / C2 |
| KR6: Unified performance baseline coverage (Event Hub, Bridge, Entitlement, Heritage API) | Partial/unknown | 100% — **due end of Month 1** | Measurement registry | Tech Lead A / C3 (Mid-BAU engineering review) |
| KR7: Automated performance regression detection pipeline in production | None | 1 pipeline, fires alert on release-induced regression | CI/CD + monitoring | Tech Lead A / C3 |

**Gating rule**: KR6 gates KR3 and O2 KR2. If baseline is not recorded by end of Month 1, "improvement %" targets are unverifiable and marked red in the Month 1 review.

---

### O2: Make Entitlement and Data Quality non-intrusive capabilities domain teams can adopt without modifying business code

**Perm Owner**: Tech Mid (reports to Tech Lead A; builds on Tech Lead A's framework surface)

| KR | Baseline | Target | Measure | Owner (Perm / Executing) |
|---|---|---|---|---|
| KR1: Domains connected via Entitlement sidecar | 0 | 2 | Sidecar deployment records | Tech Mid / C4 |
| KR2: Entitlement policy decision latency (sidecar mode) | Not measured | ≤50ms p95 | Sidecar metrics | Tech Mid / C4 |
| KR3: Data Quality MVP domains with policy enforcement enabled via sidecar | 0 | 1 | Policy config + runtime logs | Tech Mid / C5 |
| KR4: Data Quality policy interception accuracy | Not measured | ≥95% | Sampling verification | Tech Mid / C5 |

---

### O3: Retire the Heritage API and make CDMS the single entry point for all consumers

**Perm Owner**: Tech Lead B (production owner of Heritage API + policy framework; O4 secondary)

| KR | Baseline | Target | Measure | Owner (Perm / Executing) |
|---|---|---|---|---|
| KR1: Heritage REST APIs still in production | Count in Week 1 | Reduce by ≥70% | API inventory + gateway logs | Tech Lead B / C1–C2 (shared, as assigned) |
| KR2: Consumers migrated to new implementation | 0 | All active consumers in your control (≥90% of traffic) | Consumer registry + traffic proportion | Tech Lead B / **BA** (consumer coordination) |
| KR3: Migration-induced P1/P2 incidents | — | 0 | Incident records | Tech Lead B (guardrail — perm-owned) |
| KR4: Heritage API traffic proportion | 100% | ≤10% | Gateway traffic stats | Tech Lead B / **BA** (traffic tracking) |

**BA's remit**: owns consumer inventory, cutover scheduling, traffic reporting, and domain team coordination. Tech Lead B owns the technical transition and the zero-incident guardrail.

---

### O4: Make agent orchestration a configurable, observable capability (scoped to 2 KRs)

**Perm Owner**: Tech Lead B (secondary — **can-slip to next quarter** if O3 load spikes)

| KR | Baseline | Target | Measure | Owner (Perm / Executing) |
|---|---|---|---|---|
| KR1: Orchestration flows defined via new orchestration layer (not hard-coded) | 0 | ≥2 production flows | Orchestration config registry | Tech Lead B / C4 (if capacity) |
| KR2: Orchestration observability coverage (% steps with trace/log/metrics) | Not measured | 100% of steps in adopted flows | Tracing pipeline (reuses O1 KR7) | Tech Lead B / C4 |

**Decision gate (end of Month 1)**: no domain team committed to a production orchestration flow → defer O4, redeploy C4 to O2/O3 execution.

---

### Capacity Constraint (not an Objective): BAU

| Item | Constraint | Owner |
|---|---|---|
| BAU (upgrades, patches, security, maintenance) | **≤25% of team capacity per month** (≤2.5 person-months out of 10) | Mid-BAU (reports to Sponsor) |

**Non-negotiable**: Mid-BAU approves all security patches and production changes. Contractors execute; Mid-BAU owns the outcome.

---

### Explicit Prioritization

**Must-protect (cannot slip)**:
- O1 KR2 (onboarding time) — adoption proof
- O1 KR6 (baseline coverage) — gates all performance claims
- O2 KR3 (DQ sidecar adoption) — MVP proof point
- O3 KR3 (zero migration incidents) — guardrail
- O4 KR1 (orchestration adoption proof) — or defer O4 entirely

**Can-slip to next quarter**:
- O2 KR2 (Entitlement latency)
- O3 KR4 (traffic proportion)
- O4 KR2 (orchestration observability — partially covered by O1 KR7)
- O1 KR4 (audit coverage — can be phased)

---

## 2. Monthly and Weekly Tracking

### Weekly Tracker (20 minutes)

**Pre-meeting (24h before)**: every KR owner updates: current value (one number), confidence (1–10), top blocker (one sentence). **Tech Lead B also adds "priority surface this week: Heritage API / policy framework"** to the tracker — this resolves the dual-surface triage conflict during cutover weeks.

| Time | Segment | Content |
|---|---|---|
| 2 min | Green KR acknowledgment | 10 seconds each, no discussion |
| 10 min | Yellow/Red deep dive | Confidence ≤6: blocker, who unblocks, next action |
| 3 min | BAU standing item | Mid-BAU reports person-days + cumulative % of monthly ceiling. Weekly BAU >10% of monthly capacity → flag immediately |
| 2 min | Tech Lead B surface priority | Confirm which surface is priority this week; if Heritage API, O4 orchestration pauses |
| 2 min | Next-week commitments | Each Red/Yellow owner states one action |
| 1 min | Dependencies | Cross-team blockers raised, owner assigned before leaving |

**Meeting owner**: Tech Lead A (Program Owner); Tech Lead B co-facilitates when A is out.

**Escalation at weekly**: technical blockers go to the **production owner of the affected surface** — Event Hub/Bridge → Tech Lead A; Heritage API/policy framework → Tech Lead B; Entitlement/DQ sidecar → Tech Mid, then Tech Lead A (framework architecture reviewer); BAU incident beyond contractor capability → Mid-BAU first, then Tech Lead of affected surface.

**Rule**: Contractors and BA present their numbers; perms present adoption/blocker status. No blocker leaves the room without an owner and a next action.

---

### Weekly Tracker Template (columns)

| KR | Owner | Current value | Confidence (1–10) | Blocker (one sentence) | Next action (one) | Action owner | Due |
|---|---|---|---|---|---|---|---|
| O1 KR1 | Tech Lead A / C1 | | | | | | |
| O1 KR2 | Tech Lead A / C1 | | | | | | |
| O1 KR3 | Tech Lead A / C1 | | | | | | |
| O1 KR4 | Tech Lead A / C2 | | | | | | |
| O1 KR5 | Tech Lead A / C2 | | | | | | |
| O1 KR6 | Tech Lead A / C3 | | | | | | |
| O1 KR7 | Tech Lead A / C3 | | | | | | |
| O2 KR1 | Tech Mid / C4 | | | | | | |
| O2 KR2 | Tech Mid / C4 | | | | | | |
| O2 KR3 | Tech Mid / C5 | | | | | | |
| O2 KR4 | Tech Mid / C5 | | | | | | |
| O3 KR1 | Tech Lead B / C1–C2 | | | | | | |
| O3 KR2 | Tech Lead B / BA | | | | | | |
| O3 KR3 | Tech Lead B | | | | | | |
| O3 KR4 | Tech Lead B / BA | | | | | | |
| O4 KR1 | Tech Lead B / C4 | | | | | | |
| O4 KR2 | Tech Lead B / C4 | | | | | | |
| BAU | Mid-BAU | person-days + cumulative % of ceiling | | | | | |

**Plus two standing fields at the top of the tracker**:
- **Tech Lead B priority surface this week**: Heritage API / policy framework
- **O4 status**: Active / Deferred (decision gate)

---

### Monthly Tracker (30 minutes — perms only)

**Attendees**: Tech Lead A, Tech Lead B, Tech Mid, Mid-BAU. Sponsor attends **only if** a KR is red or BAU >25%; otherwise async written summary.

| Item | Content | Output |
|---|---|---|
| KR confidence review | 1–10 confidence per KR | List of KRs ≤6 |
| Baseline completion check | All "not measured" KRs must have baseline in Month 1 | Baseline values logged; unmeasured = red |
| Cross-team dependency check | Domain team cooperation needed for adoption; in their schedule? | Dependency list + escalations |
| Resource reallocation | Any KR to downgrade/cut/add people | Written decision (continue/adjust/cut) |
| BAU capacity trend | Monthly BAU % + BAU-caused OKR delay count | >25% for 2 consecutive months → escalate to sponsor |
| Mid-BAU engineering contribution | Actual hours contributed to engineering KR | <20% of monthly capacity for 2 consecutive months → BAU over-ceiling, escalate |
| Tech Lead hands-on work ratio | % of time on hands-on application work (target ≤30%) | >30% for 2 consecutive months → capacity signal, escalate |
| O3 consumer coordination (BA-led) | Consumers with confirmed cutover dates vs. non-responsive | Consumer status list |
| O4 decision gate (Month 1 only) | Any domain team committed to production orchestration flow? | Keep O4 / defer O4 decision |
| Tech Lead B surface priority trend | Is Heritage API cutover still the priority, or has it shifted? | Confirm next month's priority surface |

### Monthly Tracker Template (columns)

| KR | Owner | Current value | Confidence (1–10) | Trend vs last month | Decision (continue/adjust/cut) | Decision owner | Follow-up date |
|---|---|---|---|---|---|---|---|
| (all 17 KRs + BAU) | | | | | | | |

**Plus standing monthly indicators**:

| Indicator | Target | If missed |
|---|---|---|
| BAU capacity consumption | ≤25% | >25% for 2 consecutive months → Sponsor escalation |
| BAU-caused OKR delay count | 0 | Any delay logged and attributed |
| Mid-BAU engineering contribution | ≥20% of monthly capacity | <20% for 2 consecutive months → BAU over-ceiling |
| Tech Lead A hands-on ratio | ≤30% | >30% for 2 consecutive months → capacity escalation |
| Tech Lead B hands-on ratio | ≤30% | >30% for 2 consecutive months → capacity escalation |
| Performance baseline coverage (O1 KR6) | 100% by end of Month 1 | Unmeasured → all improvement-% KRs marked red |

---

### Quarterly Review (90 minutes — sponsor chairs)

| Objective | Review question |
|---|---|
| O1 | Did domain teams adopt faster and more stably? Was onboarding time reduction real? |
| O2 | Did domain teams integrate without modifying business code? Did policies take effect? |
| O3 | **Can the Heritage API be decommissioned next quarter?** If not, O3 is incomplete even if KR1 hit 70% |
| O4 | **Did any domain team use orchestration in production?** If not, it was a framework demo |
| BAU | Quarter capacity trend; next quarter's ceiling decision |
| Tech Lead application load | Did hands-on ratio stay ≤30%? If not, what structural change is needed next quarter? |

**Contractors and BA attend only for their KR sections** if still on the team. If rotated out, the perm accountable partner presents.

---

## 3. Team Organization

### Structure (with reporting lines and application responsibilities)

```
Executive Sponsor
        │
        ├── Tech Lead A — Event Hub + Integration Bridge production owner
        │       │         O1 owner + OKR Program Owner + line manager for Tech Mid
        │       ├── Tech Mid — O2 owner (Entitlement + DQ sidecar)
        │       │       ├── C4 — Entitlement sidecar build
        │       │       └── C5 — Data Quality MVP build
        │       ├── C1 — Event Hub coverage + performance
        │       ├── C2 — Integration Bridge audit + exception
        │       └── C3 — Measurement foundation (O1 KR6/KR7)
        │
        ├── Tech Lead B — Heritage API + policy framework production owner
        │       │         O3 owner + O4 secondary + line manager for BA
        │       ├── BA — O3 consumer inventory, cutover scheduling, traffic reporting
        │       └── C1–C2 — O3 API transition support (shared, as assigned)
        │
        └── Mid-BAU — BAU owner (reports to Sponsor directly)
                └── C5 BAU rotation (dotted line)
```

**Key structural rules**:
- **Tech Lead A and Tech Lead B each own an application surface in production** — this is what gives them standing to own adoption KRs.
- **Tech Mid reports to Tech Lead A** — O2 builds on Tech Lead A's framework surface; Tech Lead A is the technical reviewer.
- **Mid-BAU reports to Sponsor, not to an Objective owner** — BAU escalation ("BAU is squeezing OKRs") must not be filtered through someone whose Objective is being squeezed.
- **BA reports to Tech Lead B** — O3 consumer coordination is the critical path for migration.
- **C4 and C5 are shared across O2 and O3** — primary allocation determines task direction; secondary coordinated at weekly. With 5 contractors and no spare capacity, no contractor is dedicated to a single Objective.

### Contractor Allocation (5 devs + 1 BA)

| Person | Primary | Secondary | Accountable Perm |
|---|---|---|---|
| C1 | O1 Event Hub coverage + performance | O3 API transition support | Tech Lead A |
| C2 | O1 Integration Bridge audit + exception | O3 API transition support | Tech Lead A |
| C3 | O1 KR6/KR7 measurement build | BAU execution backup | Tech Lead A / Mid-BAU review |
| C4 | O2 Entitlement sidecar + O4 orchestration (if kept) | — | Tech Mid (O2) / Tech Lead B (O4) |
| C5 | O2 Data Quality MVP | BAU rotation | Tech Mid / Mid-BAU |
| **BA** | **O3 consumer inventory, cutover scheduling, traffic reporting** | O1/O3 adoption reporting | Tech Lead B |

### Effective Perm Capacity

| Perm | Application responsibility | Time split (target) |
|---|---|---|
| Tech Lead A | Event Hub + Bridge production owner | 30% hands-on / 50% O1 / 20% governance (Program Owner) |
| Tech Lead B | Heritage API + policy framework production owner | 30% hands-on / 50% O3+O4 / 20% architecture review |
| Tech Mid | Entitlement + DQ sidecar (builds on Tech Lead A's framework) | 40% hands-on / 50% O2 / 10% review |
| Mid-BAU | BAU systems (upgrades, patches, security) | 55% BAU / 30% engineering contribution / 15% escalation |

**Effective perm capacity for Objectives ≈ 3.3 FTE.** With 5 contractors fully allocated, the can-slip list and the O4 decision gate are non-negotiable.

---

## 4. Roles and Responsibilities

| Role | Who | Responsibilities | Explicitly NOT responsible for |
|---|---|---|---|
| **Executive Sponsor** | Manager / head of engineering | Chairs quarterly review; decides BAU >25% trade-offs; removes cross-department blockers; receives Mid-BAU escalation directly | Writing KRs; chasing weekly progress |
| **OKR Program Owner** | Tech Lead A (rotates to Tech Lead B next quarter) | Cycle calendar, tracking table, KR quality, weekly facilitation, monthly summary, escalation. **In monthly 1-on-1s with Tech Mid, Program Owner hat comes off — manager mode only** | Owning others' KRs; being "OKR police"; treating confidence scores as performance ratings |
| **Objective Owner** | Tech Lead A (O1), Tech Mid (O2), Tech Lead B (O3, O4 secondary) | Owns outcome + adoption proof; negotiates with domain teams; trade-off calls; presents quarterly | Writing every KR; all execution |
| **Application / Production Owner** | Tech Lead A (Event Hub + Bridge), Tech Lead B (Heritage API + policy framework) | Named production owner; on-call escalation point; change approval; architectural decision authority; SLO accountability; domain team technical contact for adoption | Writing most code personally; being the only PR reviewer; absorbing contractor execution when a KR slips |
| **KR Owner** | Named perm or contractor/BA per KR | 24h pre-update (value, confidence, blocker); owns the number; early escalation | Chasing cross-team political blockers alone — perm partner handles |
| **Perm Accountable Partner** | Named perm per contractor-owned KR | Reviews "still the right thing"; adoption relationships; presents quarterly if contractor rotated; reviews Week 4 handover | Micromanaging execution |
| **BA (Legacy API Support)** | Named BA (reports to Tech Lead B) | O3 consumer inventory, cutover scheduling, traffic reporting, adoption status reporting; domain team coordination for migration timing | Writing production code; owning migration guardrail (Tech Lead B owns zero-incident KR) |
| **BAU Owner** | Mid-BAU (reports to Sponsor) | BAU backlog, capacity tracking, patch/security approval, first technical escalation, monthly BAU report, contractor BAU rotation | Doing all BAU personally; owning an Objective |
| **Contractor Executor** | C1–C5 | KR execution; tracking updates; Week 4 handover note; presents numbers at weekly | Adoption relationships; guardrail KR sole ownership; cross-team negotiation |

### Ownership Rules

1. **Adoption/coverage KRs → perm-owned.** (O1 KR1, O2 KR3, O3 KR2, O4 KR1) — BA supports O3 KR2 operationally; Tech Lead B remains accountable.
2. **Performance/execution KRs → contractor-executed, perm-accountable.** (O1 KR3, O2 KR2, O1 KR4/KR5, O3 KR1/KR4)
3. **Guardrail KRs → perm-owned.** (O3 KR3 zero incidents)
4. **Contractor-owned KRs must be quarter-completable.** No cross-quarter KR on a contractor.
5. **Every contractor KR has a named perm accountable partner.**
6. **Objective owners have task-prioritization authority over contractors assigned to their Objective for the quarter**; line management (leave, performance, contract renewal) stays with Tech Leads. Write into OKR charter and communicate at kickoff.
7. **BA is accountable to Tech Lead B for O3 adoption operations**, not to contractors.
8. **Tech Leads' hands-on application work ≤30% of time.** >30% for 2 consecutive months → capacity escalation, not heroics.
9. **Tech Lead A dual-hat rule**: weekly OKR meeting = Program Owner mode; monthly 1-on-1 with Tech Mid = manager mode. Red KR = scope decision in monthly review, never a performance rating in the tracking table.

---

## 5. Anything Else

### Quarter Kickoff Agenda (half day)

| Time | Item |
|---|---|
| 30 min | Why OKRs; what changes; what does NOT change (not linked to bonuses; not a task checklist) |
| 45 min | Walk through 4 Objectives + BAU constraint + KR table; each KR owner confirms number and baseline plan |
| 30 min | Governance: weekly/monthly/quarterly cadence, 24h rule, escalation path (including production-owner escalation table) |
| 30 min | Perm/contract/BA operating rules: prioritization authority, handover note, BA's O3 remit, Tech Lead hands-on ≤30% rule, dual-hat rules |
| 30 min | BAU ceiling: what 25% means, Mid-BAU tracking, direct-to-Sponsor escalation |
| 30 min | Domain team adoption plan: targets for O1/O2/O4, relationship owners |
| 15 min | Q&A and written charter distribution |

### Decision Log

Every monthly decision (continue/adjust/cut, BAU escalation, O4 deferral, KR revision, Tech Lead surface priority change) gets a row: date, decision, rationale, owner, follow-up date.

### Handover Note Requirement

Every contractor writes a handover note by **Week 4**: what is done, what remains, where config/code lives, known risks. Perm accountable partner reviews. Mandatory — with 5 contractors and no spare capacity, rotation risk is high.

### Baseline Measurement Plan (Week 1–2)

All "not measured" KRs (O1 KR2, KR3, KR5, O2 KR2, KR4, O4 KR2) must have baseline recorded by end of Week 2. **O1 KR6 due end of Month 1** and gates all "improvement %" claims.

### Escalation Path

1. Blocker within an Objective → Objective Owner
2. Technical blocker → **production owner of affected surface** (Event Hub/Bridge → Tech Lead A; Heritage API/policy framework → Tech Lead B; Entitlement/DQ sidecar → Tech Mid → Tech Lead A; BAU incident → Mid-BAU → Tech Lead of affected surface)
3. Cross-Objective/cross-team blocker → Program Owner at weekly; unresolved 1 week → Sponsor
4. BAU >25% for 2 consecutive months → **Mid-BAU → Sponsor directly**
5. Security/patch risk requiring scope trade-off → **Mid-BAU → Sponsor directly**
6. Migration consumer not responding → **BA → Tech Lead B → Sponsor** (2-week rule: unresponsive consumer for 2 weeks triggers escalation)
7. Tech Lead hands-on ratio >30% for 2 consecutive months → Program Owner → Sponsor (capacity signal)
8. O4 decision gate (end of Month 1) → Tech Lead B → Program Owner → defer or keep

### Four Risks to Watch

**Risk 1 — Mid-BAU engineering contribution absorbed by BAU.** Tracked monthly: <20% for 2 consecutive months → BAU over-ceiling, escalate.

**Risk 2 — O4 becomes a framework demo.** Decision gate end of Month 1: no committed domain team → defer O4, redeploy C4.

**Risk 3 — BA bottleneck on O3.** Weekly consumer status; unresponsive consumer for 2 weeks → Tech Lead B → Sponsor.

**Risk 4 — Tech Leads' hands-on work crowds out adoption work.** The trap of "application responsibility" is silently becoming "Tech Lead does the engineering." Tracked monthly: hands-on >30% for 2 consecutive months → capacity escalation. Adoption KRs (O1 KR1/KR2, O3 KR2) are perm-owned and non-delegable — if Tech Lead A is coding instead of negotiating with domain teams, O1 adoption stalls even if KR3 latency improves.

### What NOT to Do

- **Do not link OKRs to bonuses or contractor performance reviews.**
- **Do not create a separate "system performance improved by X%" KR.**
- **Do not write BAU as an Objective.**
- **Do not let a contractor or BA own an adoption or guardrail KR as sole accountable owner.**
- **Do not run monthly meetings with contractors or BA present.**
- **Do not treat the BA as a passive support role.**
- **Do not let Tech Leads spend >30% on hands-on work without escalating.**
- **Do not blur Program Owner mode and manager mode in Tech Lead A's dual-hat role.**

---

### Summary One-Pager

| Element | Design |
|---|---|
| Headcount | 10: 2 perm leads (both application owners), 1 perm tech mid (reports to Tech Lead A), 1 perm BAU mid (reports to Sponsor), 5 contractor devs, 1 BA (reports to Tech Lead B) |
| Objectives | 4 (O1 Pipeline+measurement, O2 Policy, O3 Migration, O4 Orchestration scoped) |
| Constraint | BAU ≤25% capacity, Mid-BAU owns, direct-to-Sponsor escalation |
| KRs | 17 total; 5 must-protect; 4 can-slip; 2 gated (Month 1 baseline, O4 decision gate) |
| Application ownership | Tech Lead A: Event Hub + Bridge; Tech Lead B: Heritage API + policy framework |
| Perm time split | Tech Leads ≤30% hands-on / ≥50% Objective / ~20% governance |
| Weekly | 20 min, 24h pre-update, BAU standing item, Tech Lead B surface priority, blockers leave with owner+action |
| Monthly | 30 min perms-only, confidence + BAU trend + Mid-BAU contribution + Tech Lead hands-on ratio + BA consumer status |
| Quarterly | 90 min sponsor-chaired, asks "can old thing be retired / did anyone adopt it" |
| Escalation | Technical → production owner; BAU → Mid-BAU → Sponsor directly; consumer → BA → Tech Lead B → Sponsor |

If you tell me whether Tech Lead A and Tech Lead B share an on-call rotation or have separate ones, I can refine the production-owner escalation table — shared on-call changes whether "production owner" is a named person or a rotation, and that affects how incident triage is written into the charter.
```