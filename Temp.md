# Technical Architectural Governance Guideline: CDMS Orchestration Core & Market Variance Framework

## 1. Executive Summary:
* **Objective:** Establish a rigid, governed three layer architecture that decouples Global Core stability (Layer 1) from Market Variance agility (Layer 3) via a Mandatory Mediation Plane (Layer 2).
* **Prime Directive:** Unidirectional Synchronous Data Flow (L3 → L2 → L1). Asynchronous flow is permitted from L1 -> L2 -> L3.
* **Core Philosophy:** Layer 1 owns **State and Invariants**; Layer 2 owns **Canonical Translation, Routing, and Aggregate Validation**; Layer 3 owns **Cross Customer Mastering Process Orchestration and Legacy Adaptation**.
---

## 2. Foundational Domain Model & Aggregate Definitions

**Objective:** Establish a unified semantic understanding of **Aggregates**, **Entities**, and **Domain Models** across the three layer architecture. This section serves as the prerequisite context for interpreting the 6-Pillar Guideline. Misalignment on aggregate boundaries is the primary cause of architectural drift in distributed systems.

**Core Definition:** In this architecture, an **Aggregate** is a cluster of domain objects that can be treated as a single unit for the purpose of data changes and transactional consistency.

### Component Classification by Layer

| Architectural Layer                 | Aggregate Type       | Domain Model Responsibility                                                                                                             | Data Ownership                                                                        | Consistency Boundary                                                                                       |
|:------------------------------------|:---------------------|:----------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------|
| **Layer 1 (System of Record Core)** | **State**            | Represents the **System of Record** (e.g., Parties, Relationships, Contact POints). Enforces business invariants and state transitions. | **Definitive.** Persistent storage resides here (Polyglot Persistence allowed).       | **Strong Consistency.** ACID transactions within the aggregate root.                                       |
| **Layer 2 (Data Orchestration)**    | **Mediator Service** | L2 validates Aggregate structure and completeness. It holds Routing Tables and Canonical Schemas.                                       | **Transient.** Operationally stateless w.r.t. business domain state.                  | **None (Stateless).** Aggregate validation only. Transactional consistency is delegated to Layer 1.        |
| **Layer 3 (Market Variance)**       | **Market Process**   | Manages market-specific view models.                                                                                                    | **Derivative.** Data is cached or projected from L1; owned locally for process state. | Orchestration / Process State: Usually eventual consistency + compensation / manual intervention possible. |

### Transactional & Consistency Boundaries

| Boundary Type            | Definition                                                                         | Enforcement Standard                                                                                    | Relation to Pillars                                         |
|:-------------------------|:-----------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------|:------------------------------------------------------------|
| **Invariant Boundary**   | The logical perimeter within which business rules must always hold true.           | Entity Invariants enforced by L1 Aggregate Roots. Aggregate Structure validated by L2.                  | **Pillar 1 (DDD Standards)** & **Pillar 3 (Orchestration)** |
| **Transaction Boundary** | The scope of a database transaction. Must not span across network calls or layers. | Allow Sync RPC for single-aggregate updates; Require Saga only for cross-aggregate workflows.           | **Pillar 6 (Scalability)** & **Pillar 5 (Integrity)**       |
| **Context Boundary**     | The separation of ubiquitous languages between Markets (L3) and Global Core (L1).  | Enforced by **L2 Canonical Translation**. L3 terms (e.g., "Client") map to L1 terms (e.g., "Customer"). | **Pillar 2 (ACL)** & **Pillar 4 (Placement)**               |


**Domain Invariants** are logical conditions or domain rules that must remain true before and after any state change within a Layer 1 Entity.
They serve as the "system of record" truth to ensure global data integrity; if a transition violates an invariant, the transaction must be rejected and rolled back to prevent system errors.
Invariants are categorized into three types:
* Structural: Constraints on data types and mandatory fields (Schema level).
* Business: Rules governing valid logic, such as non-negative balances (Aggregate level).
* Transition: Rules governing valid state flow.

### Aggregate Interaction Flow (L3 → L2 → L1)

To ensure the 6 Pillars are interpreted correctly, the following flow defines the lifecycle of an Aggregate mutation:

1.  **Initiation (L3):** A Market Process Aggregate initiates a command based on local workflow state.
2.  **Translation & Validation (L2):** The Data Routing receives the command. L2 performs shallow structural validation only; all business invariants are enforced exclusively by L1 Aggregate Roots. For entity level invariant validation, this is delegated to L1. It identifies the target L1 Aggregate Root ID based on routing rules.
3.  **Mutation (L1):** L2 calls L1 to save the entity (SoR). The L1 Aggregate Root loads state, checks invariants, and commits changes atomically.
4.  **Notification (Event Hub):** Upon commit, L1 publishes a **Domain Event** to the **Global Event Hub**.

### Critical Distinctions for Engineering Teams

| Concept            | Correct Implementation                                                                           | **Anti-Pattern (Violation)**                                               |
|:-------------------|:-------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------|
| **Aggregate Root** | L2 Service exposes methods only on the Root Entity. Child entities are private to the aggregate. | L3 calling L1 repositories directly to update child entities.              |
| **Identity**       | Global Unique Identifiers (Snowflake ID) generated at L1. L3 references by ID only.              | L3 generating IDs for L1 entities; L2 modifying IDs during routing.        |
| **State Loading**  | L1 Entities load full state required for invariant check into memory per request.                | L1 performing lazy loading across network boundaries during transaction.   |
| **CDMS Framework** | Used in L3 for local data orchestration and view composition.                                    | Used in L1 for core transactional logic (violates separation of concerns). |

---

## 3. The 6-Pillar Architectural Guideline

### Pillar 1: Data Driven Domain Command-to-Event Standards
**Objective:** Standardize the transformation of market-specific intent into global domain actions, explicitly defining Layer 2 as the deterministic routing plane for Layer 1 System of Records (SoR).

| Technical Attribute                                | Functional Requirement & Standard                                                                                                                                              | Enforcement Mechanism                                                                 |
|:---------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------|
| **Command Ingress (L3)**                           | Market Commands must be encapsulated within a **Market Context Envelope**.                                                                                                     | API Gateway Policy (Kong/Apigee).                                                     |
| **Canonical Translation & Aggregate Routing (L2)** | L2 must resolve **Aggregate Identity** to specific Layer 1 System of Record (SoR) entities. No business logic other than mapping and deterministic routing is permitted.       | Static Code Analysis (ArchUnit); L2 Service Unit Tests.                               |
| **Entity Interaction (L1)**                        | L1 Global Aggregates (SoR) must enforce **Invariants** strictly. Commands are rejected if invariants are violated; no partial state updates allowed.                           | Domain Model Unit Tests; Database Constraints (ACID); Repository Pattern Enforcement. |
| **Event Egress (L1→L3)**                           | L1 Domain Events must be published to the **Global Event Hub**.                                                                                                                | Consumer Contract Tests (Pact).                                                       |
| **Context Propagation**                            | Market-specific metadata lost during canonicalization must be passed through in **Request Headers** or **Payload** for synchronous flows. Async flows may use a Context Store. |                                                                                       |



### Pillar 2: Anti-Corruption Layer (ACL) Guideline
**Objective:** Define boundaries between Legacy/Market systems and the Global Core to prevent domain model pollution.

| Technical Attribute         | Functional Requirement & Standard                                                                                                          | Enforcement Mechanism                                              |
|:----------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------|
| **L3 Translation Adapters** | Responsible for wrapping Legacy Source System APIs. Must convert Legacy Formats to **L3 Internal Models**.                                 | Interface Segregation; Adapter Pattern Enforcement.                |
| **L2 Command to Entity**    | Responsible for converting L2 Aggregate Models to **L1 Canonical Commands**. Must handle data type normalization and unit standardization. | Pipeline Logic Review; Data Quality (DQ) Hub Checks.               |
| **Legacy Wrapping**         | Legacy systems must be fronted by a **Facade Service** in L3. Direct database access to legacy systems by L2/L1 is prohibited.             | Network Policy (Deny All except L3 Adapter); Credential Vaulting.  |
| **Progressive Adoption**    | New markets must implement the **Standard Interface**.                                                                                     | Technical Debt Tracking; Architecture Review Board (ARB) Sign-off. |

### Pillar 3: Orchestration Governance
**Objective:** Prevent "Orchestration Bloat" where L2 absorbs logic belonging to L3 or L1.

| Technical Attribute           | Functional Requirement & Standard                                                                                                  | Enforcement Mechanism                                                     |
|:------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------|
| **Market Orchestration (L3)** | Holds all **Process Flow Logic** (BPM), decision trees, and market-specific routing rules. Stateful orchestration resides here.    | Process Engine Configuration; Logic Localization Audit.                   |
| **Canonical Mediation (L2)**  | Holds **Transformation Logic** only. Statelessness required.                                                                       | Function Complexity Metrics (Cyclomatic); Statelessness Linting.          |
| **Global Core (L1)**          | Holds **Entity State** and **Business Invariants**. No process flow logic. Pure CRUD + Domain Logic.                               | Aggregate Design Review; Repository Pattern Enforcement.                  |

### Pillar 4: Placement Decision Matrix (Standards)
**Objective:** Define the quantitative triggers for feature placement. (See Section 3 for the full Logic Tree).

| Technical Attribute     | Functional Requirement & Standard                                                                                             | Enforcement Mechanism                                          |
|:------------------------|:------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------|
| **Reuse Frequency**     | If a capability is consumed by ≥3 Markets, it is a candidate for L2 promotion (Canonicalization).                              | Service Usage Metrics; API Analytics Dashboard.                |
| **Data Sovereignty**    | Data subject to residency laws must remain in L1 Regional Shards. L2 must not persist PII.                                    | Data Classification Tags; DLP (Data Loss Prevention) Scanners. |
| **Change Velocity**     | High churn logic (>weekly changes) must remain in L3. Stable logic (>quarterly changes) is eligible for L1/L2.                | Change Management Records; Deployment Frequency Metrics.       |

### Pillar 5: Structural Integrity & Boundary Enforcement
**Objective:** Programmatically enforce the Closed Layered Architecture.

| Technical Attribute      | Functional Requirement & Standard                                                                                                                       | Enforcement Mechanism                                          | Comment             |
|:-------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------|---------------------|
| **Network Segmentation** | Synchronous calls must follow the hierarchy (L3→L2→L1). Skip-level calls (e.g., L3→L1) are prohibited. Asynchronous call from L1 to L2/L3 is permitted. |                                                                |                     |
| **Dependency Linting**   | Code dependencies must follow layer hierarchy. L3 libraries cannot import L1 packages.                                                                  | Build Tool Plugins (ArchUnit); CI/Pipeline Gates.              |                     |
| **Service Registry**     | All services must register endpoints. Cross-layer calls must be validated against the **Allowed Communication Matrix**.                                 | Service Mesh Control Plane; Automated Registry Validation.     | Pending capability. |
| **Schema Registry**      | All message payloads must be validated against versioned schemas. Breaking changes require major version bumps.                                         | Confluent Schema Registry; Protobuf/Avro Compatibility Checks. | Pending capability. |


### Pillar 6: Scalability & Asynchronous Patterns
**Objective:** Define latency budgets and reliability patterns.

| Technical Attribute              | Functional Requirement & Standard                                                                                                                        | Enforcement Mechanism                                          |
|:---------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------|
| **Latency Budget (Sync)**        | Total L3→L2→L1→L2→L3 round trip must not exceed 500ms for user-facing actions.                                                                           | End-to-End Tracing; SLI Dashboards; Alerting Policies.         |
| **Asynchronous Fire-and-Forget** | Non-critical updates (Logging, Analytics) must use Event-Driven architecture via Message Broker (Kafka/RabbitMQ).                                        | Messaging Pattern Linting; Queue Depth Monitoring.             |
| **Retry & Circuit Breaking**     | L2 must implement **Circuit Breakers** for L1 calls. L3 must implement **Retries with Exponential Backoff** for L2 calls.                                | Resilience4j / Hystrix Configuration; Chaos Engineering Tests. |
| **Idempotency**                  | All L1 Commands must be idempotent. **Messaging Infrastructure** must guarantee **At-Least-Once** delivery. L1 handles duplication via idempotency keys. | Idempotency Key Validation; Database Unique Constraints.       |

---

## 4. L3 vs. L2 Decision Matrix (Logic Tree)

**Instruction:** Use this matrix to determine the canonical placement of new capabilities. Decisions are binary and mandatory.

| Decision Trigger       | Condition                                                         | Placement Decision           | Rationale & Constraint                                                  | Comment |
|:-----------------------|:------------------------------------------------------------------|:-----------------------------|:------------------------------------------------------------------------|---------|
| **Market Specificity** | Is logic unique to a single market or region?                     | **Layer 3**                  | L2 must remain market-agnostic. L3 owns variance.                       |         |
| **Canonical Reuse**    | Is the data model used by ≥ 3 Markets identically?                | **Layer 2**                  | Candidate for Canonical Schema definition in L2.                        |         |
| **State Ownership**    | Does the feature create/modify Global State (Customer, Product)?  | **Layer 1**                  | L1 owns Global Aggregates. L2/L3 are stateless regarding core entities. |         |
| **Legacy Integration** | Does the feature require connecting to a legacy SOR?              | **Layer 3**                  | ACLs reside in L3. L2 only sees normalized data.                        |         |
| **Data Residency**     | Does data require strict local sovereignty (cannot leave region)? | **Layer 1** (Regional Shard) | PII must remain within regional boundaries. L2 passes tokens only.      | TBC     |

---

## 5. Architectural Red Flags (Anti-Patterns)

| Anti-Pattern             | Description                                                                   | Risk Severity | Mitigation Strategy                                                                 |
|:-------------------------|:------------------------------------------------------------------------------|:--------------|:------------------------------------------------------------------------------------|
| **Layer Bypass (L3→L1)** | Market services directly calling Global Core APIs, skipping L2 mediation.     | **Critical**  | Enforce via Service Mesh mTLS policies; Block L1 ingress from L3 CIDRs.             |
| **Orchestration Bloat**  | L2 Pipeline accumulating business logic, decision trees, or state management. | **High**      | Code complexity scanning; Refactor logic to L3 DOM upon detection.                  |
| **Chatty I/O**           | L3 making synchronous sequential calls to L2 for single transaction contexts. | **High**      | Enforce Batch API patterns; Require Async/Event-driven design for multi-step flows. |

