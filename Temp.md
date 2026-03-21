# Software Factory 2.0: Agentic Engineering Blueprint

## Executive Summary

Strategic Shift: Transitioning from Assistive AI (developer copilots) to Agentic AI (autonomous workflows) to compress SDLC cycles by 40-60% while maintaining Tier-1 operational rigor.

### Core Architecture: Controlled Autonomy

| Layer      | Agent              | Primary Outcome                                                          |
|------------|--------------------|--------------------------------------------------------------------------|
| Inner Loop | Agentic IDE        | 3x faster code iteration; reduced cognitive load for engineers           |
| Outer Loop | Agent Orchestrator | Autonomous cross-service workflow execution with human-gated checkpoints |

### Key Outcomes
* Velocity with Guardrails: Agentic workflows accelerate delivery, but HITL checkpoints at phase transitions prevent costly rework from misaligned requirements.
* Audit-Ready by Design: Every agent action generates automated, human-readable ADRs (not opaque logs), satisfying BCBS-239 lineage and GDPR accountability requirements.
* Context at Scale: RAG-based orchestration overcomes microservice complexity—agents query service context on-demand, eliminating the "50-service context wall."
* Production-Grade Validation: Agents test against realistic environments (not mocks), reducing escape defects and "lazy testing" debt.
* Stable Operations: SRE Copilots augment incident response—no auto-ticket spam, only prioritized, context-rich recommendations for human responders.

### Risk Mitigation Framework
* Gartner AI TRiSM Alignment: All agentic actions are logged, verified, and traceable.
* Architectural Integrity Preserved: Agents operate within bounded contexts; no uncontrolled cross-service mutations.
* Progressive Rollout: Pilot with non-critical workflows; scale only after hitting SLO/quality gates.

## 1. Technical Architecture Diagram (Descriptive)

The architecture is updated to include Human Gates and a RAG-based Context Layer.

**Layer 1: The Agentic IDE (Inner Loop - Windsurf)**

* **User:** Senior Developers.
* **Components:**
  - Context Engine: Ingests Jira PRDs and Local Repo Context.
  - Digital Squad Personas: BA, Architect, Dev, Tester, ITSO (configured with HITL constraints).
  - Testcontainers Engine: Enforces spin-up of local containers for integration testing (no pure mocking).
  - ADR Generator: Architect Agent outputs Markdown ADRs linked to TRiSM logs.

**Layer 2: The Fleet Orchestrator (Outer Loop - Devin/Cognition)**
* **User:** Engineering Managers / System Architects.
* **Components:**
  - Service Map RAG: A Vector DB (e.g., Pinecone/pgvector) indexed with API specs (OpenAPI), C4 diagrams, and DB schemas for all 50+ services.
  - Context Retriever: Devin queries the RAG store for specific dependency info rather than holding full system state.
  - Task Decomposer: Breaks cross-service features into sub-tasks.
  - Verifier Agent: Independent review of ADRs and Code before merging.

**Layer 3: The SRE Copilot (Operations Support)**
* **User:** SRE / On-Call Engineers.
* **Components:**
  - Telemetry Ingest: Read-only access to Prometheus/Datadog.
  - Incident Summarizer: On human trigger, aggregates logs, recent PRs, and ADRs related to the alert.
  - Recommendation Engine: Suggests root cause or rollback, but requires human approval to create tickets or trigger actions.

**Layer 4: Governance & TRiSM (The Control Plane)**
* **User:** Head of Engineering / Security / Compliance.
* **Components:**
  - Audit Data Lake: Stores machine-readable logs linked to human-readable ADRs.
  - HITL Gateway: Enforces manual approval signs off between BA→Arch and Arch→Dev phases.
  - Kill Switch: Global toggle to revert agents to "Assistive Only" mode.

## 2. The "Agentic Workflow" Protocol

This protocol enforces Human-in-the-Loop checkpoints to ensure cost control and requirement accuracy.

**Phase 1: Requirement Synthesis (BA Agent + HITL Gate)**

* **Ingestion**: Stakeholder notes/PRD uploaded to Windsurf.
* **Processing**: The BA Agent analyzes text against DDD boundaries and generates draft Gherkin scenarios.
* **HITL Gate 1 (Requirement Sign-off)**:
  - The BA Agent outputs a draft but cannot trigger the Architect Agent.
  - A Human Product Owner or Lead must review and approve the Gherkin scenarios in Jira/Windsurf.
  - **Constraint**: No API credits are spent on design or code until this gate is passed.
* **TRiSM Link**: Approved requirements are tagged with a Requirement_ID used in all downstream logs.

**Phase 2: Architectural Guardrails (Architect Agent + HITL Gate)**

- **Review**: Upon Human Gate 1 approval, the Architect Agent is triggered.
- **ADR Generation**: The Agent analyzes the requirements and generates/updates a Markdown Architecture Decision Record (ADR) in `/docs/adr/`.
  * **Content**: Context, Decision, Consequences, and TRiSM Metadata (linked to agent session logs).
- **HITL Gate 2 (Design Sign-off)**:
  * A Human System Architect must review the ADR.
  * **Constraint**: The Developer Agent is locked until the ADR is merged/approved.
- **RAG Update**: Once approved, the new API contracts are indexed into the Service Map RAG for future Fleet Orchestrator queries.

**Phase 3: Test-Forward Implementation (Dev & Tester Agents)**

- **Test Generation (Inverted Test Guardrail)**: The Tester Agent generates integration tests using Testcontainers/LocalStack.
  * **Constraint**: Pure mocking is forbidden for database and external API interactions. The test must spin up a ephemeral container to verify connectivity and schema validity.
- **Implementation**: The Developer Agent writes code to pass the containerized tests.
- **Security Scan**: The ITSO Agent runs local scans (SBOM, secrets).
- **Pre-Commit Audit**: Aggregates Tester and ITSO reports. If Audit_Status != GREEN, commit is blocked.

**Phase 4: Fleet Orchestration (Devin / Macro Agent)**

- **Context Retrieval**: Devin queries the Service Map RAG to understand dependencies for the feature (e.g., "Which services consume order.created?").
- **Coordination**: Devin creates a "Deployment Wave" based on retrieved dependency data.
- **Verification**: The Verifier Agent checks that code changes align with the approved ADRs.
- **Approval**: Devin opens a "Meta-PR" tagging the Human Lead for final approval.

**Phase 5: SRE Copilot (Human-Triggered Support)**

- **Alert**: Production telemetry breaches threshold.
- **Human Invocation**: On-call engineer clicks "Analyze with AI" in the dashboard.
- **Copilot Action**: The SRE Agent gathers logs, recent ADRs, and deployment history related to the service.
- **Summary**: Agent presents a "Hypothesis Report" (e.g., "Latency spike correlates with PR #1024 deploying new Redis logic").
- **Decision**: Human decides whether to rollback, hotfix, or create a Technical Debt ticket. No auto-ticketing.

## 3. TRiSM & Traceability Integration (ADR Focused)

To satisfy "Zero-Black-Box" while ensuring human readability, we use ADRs as the primary audit artifact.

### The Automated ADR Schema

Every architectural decision generated by the Architect Agent must follow this Markdown structure. This serves as the human-readable interface for the TRiSM framework.

```markdown
# ADR-0042: Selection of Redis for Session Persistence

## Status
Accepted

## Context
Requirement JIRA-101 requires <10ms session lookup. 
Current DB load is high during peak traffic.

## Agent Decision Log (TRiSM Link)
- **Agent ID:** windsurf-arch-agent-v4
- **Session ID:** [Link to Machine-Readable Log]
- **Reasoning:** Evaluated Memcached vs Redis. Redis chosen for persistence capabilities required by Compliance Agent.
- **Alternatives Rejected:** Memcached (no persistence), Local In-Memory (no scaling).

## Decision
We will use Redis Cluster for session storage.

## Consequences
- Infrastructure cost increase by 5%.
- New dependency added to SBOM.
- Requires update to Docker Compose for local testing.
```

### The Automated Audit Pipeline

- **ADR Validation**: The Verifier Agent checks that every PR modifying core logic links to a valid ADR.
- **Drift Detection**: If code violates the decision in the ADR (e.g., code uses Local In-Memory despite ADR-0042), the build fails.
- **Traceability**: The Machine-Readable Log (JSON) is stored in the Audit Data Lake, indexed by the ADR Number. Humans read the ADR; Auditors/Systems read the Log.

## 4. Digital Squad Skills (Windsurf Configuration)

Updated to reflect HITL and Testing constraints.

| Persona         | Role Definition                                    | Key Constraint / Guardrail                                                                                   |
|-----------------|----------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| BA Agent        | Requirement Synthesis. Outputs draft Gherkin.      | HITL: Cannot trigger downstream agents until Human PO approves scenarios.                                    |
| Architect Agent | Design & ADRs. Generates Markdown ADRs.            | HITL: Cannot authorize dev start until Human Architect merges ADR. Updates Service Map RAG.                  |
| Developer Agent | Implementation. Writes logic.                      | Must reference valid ADR ID in commit messages.                                                              |
| Tester Agent    | Quality Assurance. Generates Testcontainers tests. | Inverted Test: Forbidden from using pure mocks for DB/External APIs. Must verify against running containers. |
| ITSO Agent      | Security Liaison. Scans for secrets/compliance.    | Hard fail on hardcoded secrets; validates SBOM against ADR consequences.                                     |

### Persona-to-Persona Handover (With Gates)

- BA → Human: BA Agent proposes specs. Human clicks "Approve Requirements."
- Human → Architect: Approval triggers Architect Agent.
- Architect → Human: Architect Agent proposes ADR. Human clicks "Approve Design."
- Human → Developer: Approval unlocks Developer Agent to write code.
- Pre-Commit Audit: Tester (Containerized) + ITSO must pass before PR open.

## 5. Fleet Orchestrator & RAG Strategy (Addressing Context Limits)

To solve the problem of Devin not knowing all 50 microservices simultaneously:

### The Service Map Index (RAG)

- **Ingestion**: A nightly job scans all 50+ repos for:
  - openapi.yaml / swagger.json
  - docker-compose.yml (for dependency info)
  - /docs/adr/ (for architectural constraints)
  - Mermaid C4 diagrams.
- **Vectorization**: These artifacts are embedded and stored in a Vector DB.
- **Query Protocol**: When Devin plans a cross-service feature:
  - Prompt: "I need to change the Checkout Service. What depends on it?"
  - Action: Devin queries Vector DB for embedding("Checkout Service API").
  - Result: Returns list of downstream consumers and relevant ADRs.
- **Benefit**: Devin operates with precise, retrieved context rather than trying to fit 50 services into a limited context window.

## 6. Bootstrapping the System (AI Building AI)

### Bootstrap Sequence

**Step 1: The RAG Indexer (Week 1)**
* Task: Developer Agent builds the script to scan repos and populate the Vector DB.
* Oversight: Human Architect validates that sensitive code is not indexed (only specs/ADRs).

**Step 2: The ADR Generator (Week 2)**
* Task: Architect Agent configured to output Markdown ADRs with TRiSM metadata links.
* Oversight: Human Architect reviews the ADR template for compliance.

**Step 3: The Testcontainers Library (Week 3)**
* Task: Tester Agent builds a shared library of container configs (DB, Redis, Kafka) for local testing.
* Oversight: Human SRE validates resource limits to prevent local machine exhaustion.

**Step 4: The HITL Gates (Week 4)**
* Task: Platform Eng implements the Jira/Windsurf status checks that block agent progression without human approval.
* Oversight: Eng Lead verifies that agents cannot bypass these status checks.

## 7. Governance & Senior Oversight

### The "Kill Switch" Mechanism

- **Global Toggle**: CI/CD feature flag (`AGENT_MODE_ENABLED`).
- **Behavior**:
  - `TRUE`: Agents can generate ADRs and Code (subject to HITL).
  - `FALSE`: Agents revert to "Chat/Completion" mode only.
- **Trigger**: Activated by Engineering Lead if agent quality degrades or RAG returns incorrect dependencies.

### Manual Approval Gates (Reinforced)

- Requirement Gate: Human PO must approve BA Agent output.
- Design Gate: Human Architect must approve Architect Agent ADR.
- Production Gate: Humans must approve deployment to Production (Agents can deploy to Staging).
- Incident Gate: Humans must approve any ticket creation or rollback suggested by the SRE Copilot.

## 8. Implementation Checklist (First Build)

| Priority | Item                        | Owner          | Definition of Done                                                                 |
|----------|-----------------------------|----------------|------------------------------------------------------------------------------------|
| P0       | HITL Gate Implementation    | Platform Eng   | Jira/Windsurf workflow blocks agent progression without human status change.       |
| P0       | ADR Template & Generator    | Architect      | Architect Agent outputs valid Markdown ADRs with TRiSM links.                      |
| P1       | Service Map RAG Index       | DevOps         | Vector DB populated with API specs and ADRs for all 50 services.                   |
| P1       | Testcontainers Library      | QA Lead        | Shared library of container configs available for Tester Agent.                    |
| P2       | SRE Incident Copilot        | SRE Lead       | Dashboard button triggers agent summary (no auto-ticketing).                       |
| P2       | Verifier Agent Pipeline     | Security Eng   | GitHub Action checks for ADR linkage and Containerized Test pass.                  |
| P3       | Bootstrap Governance        | Architect      | Agents used to write the OPA policies that govern the agents.                      |
