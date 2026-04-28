```
# CDMS Capability Matrix Extraction and DDD Technical Decomposition

## 1) Architectural Hierarchy Extracted From Matrix

### Business Functions (Primary Bounded Contexts)
- Prospecting
- Onboarding
- Servicing
- Privacy and Compliance
- Offboarding

### Business Processes (Sub-Domains)

#### Prospecting
- Market Analysis and Lead Generation
- Pre-Onboarding Analysis

#### Onboarding
- Customer Due Diligence
- Profile Creation
- Relationship Management

#### Servicing
- Profile Maintenance
- Product and Account Management
- Hierarchy Management
- Consent and Privacy Management
- Regulatory Compliance
- Data Governance and Quality

#### Offboarding
- Exit Management
- Data Privacy Management

---

## 2) Business Service Capabilities (Potential Microservices)

### Prospecting

#### Sub-Domain: Market Analysis and Lead Generation
- Prospect Identity Resolution: Matching and resolving duplicate prospect identities. Role: Stateless search and match API plus deterministic merge policy.
- Lead Scoring and Prioritization: Scores prospect quality and urgency. Role: Decision engine API.
- Market Segmentation Analysis: Segments prospects by demographic and behavioral attributes. Role: Batch and streaming segmentation service.
- Campaign Management: Tracks campaign targeting and response linkage. Role: CRUD service with event publishing.
- Pre-Fin Services (label appears as Pre-Fin Services in matrix): Early pre-sales readiness capability. Role: Pre-check utility service.

#### Sub-Domain: Pre-Onboarding Analysis
- Prospect Risk Assessment: Initial risk scoring and risk class assignment. Role: Rule and model-driven scoring service.
- Create Prospect Profile: Creates canonical prospect profile. Role: Aggregate creation service.
- Initial KYC Data Collection: Gathers baseline KYC attributes. Role: KYC intake service.
- Sanctions Screening (Preliminary): Initial sanctions watchlist checks. Role: External screening adapter.
- Maintain Contact History: Captures and updates prospect interaction history. Role: Append-first timeline service.

### Onboarding

#### Sub-Domain: Customer Due Diligence
- Party Internal Search and Retrieve: Internal data retrieval for known parties. Role: Query gateway.
- Create Customer (GRID) Creation: Creates customer record and global reference identity. Role: Master identity creation service.
- Enhanced Due Diligence: Additional checks for high-risk parties. Role: Stateful review workflow.
- Adverse Media Screening: Negative news and media checks. Role: External intelligence adapter.
- Onboard to Market: Completes market onboarding readiness. Role: Stage gate transition service.
- Update KYC Data: Maintains KYC recency and completeness. Role: KYC update service.

#### Sub-Domain: Profile Creation
- Individual Customer Registration: Registers person party type. Role: Aggregate instantiation service.
- Organization Customer Registration: Registers organization party type. Role: Aggregate instantiation service.
- Tax Profile Creation: Creates tax identity and tax classification. Role: Tax profile CRUD service.
- Contact Point Registration: Registers channels and addresses. Role: Contact point CRUD service.
- Initial Segmentation and Classification: Initial party categorization. Role: Rules-driven classification service.

#### Sub-Domain: Relationship Management
- Update Customer Data: Mutates party master attributes. Role: Party aggregate update service.
- Update Segmentation and Classification: Reclassification service. Role: Rule and model refresh endpoint.
- Customer Lifecycle Management: Moves customer through lifecycle states. Role: State machine coordinator.
- Cross-sell and Up-sell Identification: Recommends next products. Role: Recommendation service.
- Update Consent and Preference: Updates privacy and channel preferences. Role: Consent policy service.
- Update Party Relationships: Maintains ownership and relationship graphs. Role: Relationship graph updater.

### Servicing

#### Sub-Domain: Profile Maintenance
- Update Customer Tax Details: Tax profile mutation. Role: Tax update service.
- Update Contact Point: Contact channels and addresses updates. Role: Contact CRUD service.
- Update Party Agreement: Agreement amendment service. Role: Contract aggregate updater.
- Update Customer-to-Account Linkage: Maintains party-account mapping. Role: Linkage service.
- Address Change Management: Validates and applies address changes. Role: Address workflow service.
- Name Change Processing: Processes legal and preferred name changes. Role: Controlled identity mutation workflow.

#### Sub-Domain: Product and Account Management
- Product Holdings Update: Updates product positions and balances. Role: Holdings updater.
- Account Linkage Management: Maintains account-party relationships. Role: Linkage service.
- Product Eligibility Assessment: Checks product eligibility rules. Role: Rule evaluation service.
- Portfolio Aggregation: Aggregates positions across accounts and products. Role: Read model projection service.

#### Sub-Domain: Hierarchy Management
- Create and Update Party Group: Creates and maintains hierarchical groups. Role: Hierarchy aggregate service.
- Householding: Groups related parties into household entities. Role: Grouping and survivorship workflow.
- Corporate Hierarchy Management: Corporate ownership and control hierarchy maintenance. Role: Graph hierarchy manager.
- Ultimate Beneficial Owner Tracking: Tracks UBO relationships and evidence. Role: Compliance graph service.
- Related Party Identification: Detects related entities and relationships. Role: Relationship inference service.

#### Sub-Domain: Consent and Privacy Management
- Right to Erasure: Executes privacy deletion requests. Role: Stateful privacy workflow.
- Opt-in and Opt-out: Marketing and communication preference management. Role: Consent toggle service.
- Data Subject Access Requests: Handles subject data access requests. Role: Regulated case workflow service.
- Consent Capture and Management: Captures legal basis and preference records. Role: Consent master management service.
- Audit Logging: Immutable logging for privacy actions. Role: Audit append store writer.
- Privacy Preference Management: Manages fine-grained privacy preferences. Role: Preference policy service.

#### Sub-Domain: Regulatory Compliance
- KYC Refresh and Periodic Review: Scheduled refresh and due diligence. Role: Time-based state machine.
- Ongoing Monitoring: Continuous compliance monitoring. Role: Streaming monitoring service.
- Transaction Monitoring Support: Supports AML transaction investigations. Role: Monitoring and enrichment adapter.
- Suspicious Activity Reporting Support: SAR preparation support. Role: Case and report assembly service.
- Regulatory Reporting Data Provision: Provides regulator-ready datasets. Role: Reporting data publisher.
- Compliance Attestation: Attestation capture and sign-off workflow. Role: Governance workflow service.

#### Sub-Domain: Data Governance and Quality
- Data Stewardship: Assignment and stewardship execution. Role: Human-in-the-loop governance service.
- Data Quality Monitoring: Monitors DQ metrics. Role: Data quality observability service.
- Golden Record Management: Maintains mastered golden record. Role: MDM survivorship core service.
- Survivorship Rules Management: Manages conflict resolution policies. Role: Rule management service.
- Data Issue Resolution: Tracks and resolves quality issues. Role: Case management workflow.
- Final Compliance Check: End-state compliance gate. Role: Validation gate service.

### Offboarding

#### Sub-Domain: Exit Management
- Validate Exit Complete and Record Exit Details: Ensures all closure preconditions met and records exit completion. Role: Exit state validator and recorder.
- Account Closure Process: Closes linked accounts and confirms settlement. Role: Closure orchestrated workflow.
- Product Termination: Terminates product relationships and contracts. Role: Contract and holding termination workflow.
- Relationship Dissolution: Dissolves role and relationship links. Role: Relationship graph mutation service.

#### Sub-Domain: Data Privacy Management
- Reconcile and Deactivate: Deactivates party and reconciles residual links. Role: Deactivation workflow.
- Data Retention Management: Applies retention schedules and legal windows. Role: Policy scheduler.
- Right to be Forgotten Execution: Executes compliant erasure where allowed. Role: Regulated deletion workflow.
- Legal Hold Management: Applies and releases legal holds. Role: Legal constraint policy service.
- Data Archival: Archives post-closure data. Role: Immutable archival writer.

---

## 3) CDMS Orchestration Layer (Application and Workflow Coordination)

### Orchestration Components and Architectural Role
- Entity Resolution: Matching and merge coordinator. Role: Deterministic orchestration of identity services.
- Lead Scoring Engine: Coordinates scoring pipeline. Role: Decision orchestration.
- Data Enrichment Service: Enriches party records with external/internal data. Role: Enrichment workflow.
- Initial Risk Assessment Service: Coordinates risk checks and initial risk state. Role: Risk gate orchestrator.
- Customer Onboarding Orchestrator: End-to-end onboarding stage manager. Role: Stateful process orchestrator.
- Market Eligibility Checker: Eligibility precondition coordinator. Role: Rule gate orchestrator.
- Geo Coding Service: Address geocoding flow coordinator. Role: External geospatial adapter orchestration.
- Contact History Logger: Centralized write-behind logging of contact events. Role: Event sink and timeline writer.
- Segment Reclassifier: Reclassification trigger and consistency coordinator. Role: Re-segmentation orchestrator.
- Consent Manager: Coordinates consent writes and propagation. Role: Policy enforcement orchestrator.
- Relationship Mapper: Maps and reconciles relationship graph edges. Role: Graph orchestration.
- Tax Profile Updater: Synchronizes tax profile updates across dependents. Role: Consistency orchestrator.
- Agreement Service: Coordinates agreement lifecycle transitions. Role: Contract workflow orchestrator.
- Hierarchy Maintenance Service: Coordinates hierarchy updates and validations. Role: Graph integrity orchestrator.
- Position Sync Service: Synchronizes product and account positions across systems. Role: Data sync orchestrator.
- Data Purge Orchestrator: Runs purge flow with policy checks. Role: Regulated deletion state machine.
- Preference Propagation Service: Propagates preference updates to downstream consumers. Role: Event fan-out orchestrator.
- Regulatory Report Aggregator: Assembles report payloads from distributed services. Role: Aggregation orchestrator.
- Exit Readiness Checker: Validates all offboarding criteria before closure. Role: Exit precondition gate.
- Party Deactivation Service: Executes deactivation sequence and downstream notifications. Role: Lifecycle transition orchestrator.
- Retention Policy Engine: Applies retention/hold logic to purge/archive actions. Role: Policy decision engine.

---

## 4) Supporting CDMS Services and Business Data Operations

### Supporting CDMS Services (Infrastructure and Shared Domain Services)
- Third-party Data Ingestion: External data intake adapters.
- Identity Stitching: Cross-source identity linking service.
- Entity Resolution: Shared mastering resolution service.
- External Party Data Search and Retrieval: Federation and retrieval adapter.
- Address Validation: Address verification utility.
- External Party Data Monitoring: Ongoing external signal monitoring.
- Party Data Maintenance: Shared party CRUD support.
- Party Merge and Purge: Controlled merge and purge execution.
- Data Quality Validation: Rule-based DQ checks.
- External Party Data Search and Retrieval (repeat support lane item): Replicated retrieval capability for additional flow.
- Financial Crime Risk Scoring: AML risk model service.
- Address Validation (repeat support lane item): Reused address utility.
- Entity Resolution (repeat support lane item): Reused identity resolution utility.
- Watchlist Screening: Sanctions and watchlist check adapter.
- Event Publishing: Domain event publication capability.
- Data Quality Rules Engine: Rule authoring and execution for DQ.
- Change Data Capture: Change stream emission.
- Real-time Data Synchronization: Low-latency synchronization bus integration.
- Workflow Management: Generic workflow runtime capability.
- Audit Trail Generation: Action provenance capture.
- Data Validation and Exception Management: Validation with exception queueing.
- Product Data Integration: Product data federation and harmonization.
- Account Validation Service: Account status and integrity validation.
- Hierarchies and Grouping Data Services: Graph and grouping support service.
- Roles and Relationship Service: Role relation management utility.
- Consent Master Store: Consent persistence backend.
- Data Masking: Sensitive data masking capability.
- Compliance Rules Engine: Compliance policy execution.
- Automated Workflow Management: Rules-triggered automation runtime.
- Data Quality Engine: DQ scoring and monitoring execution.
- Matching and Merging Services: Probabilistic plus deterministic MDM merge.
- Entitlements Management: Access and rights control support.
- Data Retention Policy Enforcement: Enforces retention policy outcomes.
- Data Purge Services: Low-level deletion execution.
- Secure Deletion Services: Cryptographic and irreversible delete.
- Graph Database Services: Graph persistence and query runtime.
- Regulatory Reporting: Regulatory report generation backend.
- Data Lineage Tracking: End-to-end lineage capture.
- Case Management Integration: Integrates with case systems.
- Data Profiling Tools: Profiling engines for DQ.
- Archive Services: Archival storage and retrieval.
- Audit Trail Preservation: Long-term immutable audit storage.
- Privacy Impact Assessment Tools: Privacy risk assessment tooling.

### Business Data Operations (Domain Model and Aggregates)

#### Core Aggregates and Entities Appearing in Matrix
- Party: Master party aggregate (individual and organization as subtypes).
- Individual: Person entity under Party aggregate.
- Organization: Corporate entity under Party aggregate.
- Contact Points: Value objects and entity set for channels and addresses.
- Contact History: Event-sourced interaction timeline entity.
- Segmentation and Classification: Classification entity and model snapshot.
- Financial Crime Risk: Risk profile entity.
- Tax: Tax profile aggregate/entity.
- Product Holdings: Holdings aggregate.
- Party Agreement: Agreement aggregate.
- Roles and Relationship: Relationship aggregate and role edges.
- Hierarchies and Groupings: Graph-based aggregate for structures.
- Consents and Preferences: Consent aggregate.
- All Domain Models: Composite projection reference.
- All Domain Models (for retention): Retention-scoped composite projection.

#### Domain Storage Role Classification
- Party, Agreement, Holdings, Consent: System of record aggregates requiring ACID writes.
- Contact History, Audit Trail, Lineage: Append-only event and evidence stores.
- Segmentation, Risk, Next-Best-Action outputs: Analytical projections and model outputs.
- Hierarchies, Roles, Related Party links: Graph-oriented persistent store.

---

## 5) Cross-Functional Capabilities and Technical Service Foundation

### Cross-Functional Capabilities
- Identity and Access Management
- Integration Services
- Data Quality Services
- Analytics and Intelligence
- Audit and Monitoring

### Technical Services
- Single Sign-On
- Multi-factor Authentication
- Role-Based Access Control
- Attribute-based Access Control
- API Gateway
- Event driven Architecture
- Batch Integration
- Real-time Data Sync
- Change Data Capture
- Data Profiling
- Data Cleansing
- Data Standardization
- Data Enrichment
- Duplicate Detection
- Survivorship Rules
- Customer 360 View
- Next Best Action
- Churn Prediction
- Lifetime Value Calculation
- Risk Scoring
- Complete Audit Trail
- Data Lineage
- Impact Analysis
- Compliance Reporting
- Performance Monitoring

---

## 6) Dependency Mapping (Business Logic to Technical Implementation)

### Typical End-to-End Dependency Chains
- Prospecting chain: Prospect Identity Resolution -> Lead Scoring and Prioritization -> Data Enrichment Service -> Lead Scoring Engine -> Segmentation and Classification projection.
- Onboarding chain: Create Prospect Profile -> Initial KYC Data Collection -> Initial Risk Assessment Service -> Customer Onboarding Orchestrator -> Create Customer (GRID) Creation -> Party aggregate persistence.
- Relationship chain: Update Party Relationships -> Relationship Mapper -> Hierarchies and Grouping Data Services -> Graph Database Services -> Roles and Relationship aggregate.
- Consent and privacy chain: Update Consent and Preference -> Consent Manager -> Consent Master Store -> Preference Propagation Service -> downstream policy consumers.
- Compliance chain: KYC Refresh and Periodic Review -> Ongoing Monitoring -> Compliance Rules Engine -> Regulatory Report Aggregator -> Regulatory Reporting.
- Offboarding and retention chain: Validate Exit Complete and Record Exit Details -> Exit Readiness Checker -> Party Deactivation Service -> Retention Policy Engine -> Data Archival or Data Purge Orchestrator (policy-dependent).

### Service Logic Patterns by Layer
- Business Services: Domain logic APIs and bounded-context operations.
- Orchestration: Stateful sequence control, stage gating, compensating action routing.
- Supporting Services: Shared infrastructure, validation, integration, persistence adapters.
- Data Operations: Aggregate roots, entities, graph links, audit evidence, analytical projections.

---

## 7) Microservice Candidate Catalog (Condensed)

- Identity and MDM cluster: Entity Resolution, Identity Stitching, Party Data Maintenance, Party Merge and Purge, Golden Record Management.
- Risk and Compliance cluster: Initial Risk Assessment Service, Financial Crime Risk Scoring, Watchlist Screening, Ongoing Monitoring, Regulatory Report Aggregator.
- Onboarding cluster: Customer Onboarding Orchestrator, Market Eligibility Checker, Create Customer (GRID) Creation, Enhanced Due Diligence.
- Relationship and Hierarchy cluster: Relationship Mapper, Hierarchy Maintenance Service, Householding, Corporate Hierarchy Management, UBO Tracking.
- Product and Account cluster: Product Holdings Update, Account Linkage Management, Product Eligibility Assessment, Position Sync Service.
- Consent and Privacy cluster: Consent Manager, Consent Master Store, Preference Propagation Service, Right to Erasure, Right to be Forgotten Execution.
- Data Governance and DQ cluster: Data Quality Engine, Data Quality Rules Engine, Data Quality Monitoring, Survivorship Rules Management, Data Issue Resolution.
- Offboarding and Retention cluster: Exit Readiness Checker, Party Deactivation Service, Retention Policy Engine, Data Archival, Secure Deletion Services.

---

## 8) Notes on Extraction Fidelity

- The matrix is high density and this extraction captures all clearly legible structural elements and labels from the provided image.
- One label in Prospecting appears as Pre-Fin Services and is retained as shown.
- Repeated items in support and data rows are intentionally preserved because they indicate reuse across multiple bounded contexts.

```