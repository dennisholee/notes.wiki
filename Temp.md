
1. PROSPECTING DOMAIN
Goal: High-volume ingestion, identity resolution, and initial risk filtering.

Business Service | Process Microservice | Data Model Interaction | Supporting CDMS Services Consumed
-- | -- | -- | --
Prospect Identity Resolution | IdentityStitchingService | Party, Individual, Organization | • Entity Resolution Engine (Fuzzy Matching)• Third-party Data Ingestion (Bureau APIs)• Identity Stitching (Graph Linking)
Lead Scoring | LeadScoringEngine | Segmentation & Classification, Party | • Data Enrichment Service• Analytics & Scoring Engine• External Party Data Search
Pre-fill Services | DataEnrichmentService | Contact Points, Party | • Address Validation Service• Third-party Data Ingestion• Data Quality Rules (Format Standardization)
Prospect Risk Assessment | InitialRiskAssessmentSvc | Financial Crime Risk, Party | • Watchlist Screening Service (Sanctions/PEP)• Adverse Media Search• Risk Scoring Engine
Maintain Contact History | InteractionLogger | Contact History, Party | • Event Publishing (Kafka/Bus)• Audit Logging• Data Retention Policy Engine


2. ONBOARDING DOMAIN

Goal: Regulatory compliance, "Golden Record" creation, and strict validation.


Business Service | Process Microservice | Data Model Interaction | Supporting CDMS Services Consumed
-- | -- | -- | --
Create Customer (GRID) | CustomerCreationOrchestrator | Party, Individual/Org, Tax | • Unique ID Generation Service (GRID)• Survivorship Rules Engine• Workflow Orchestration (BPMN)• Party Merge & Purge (Duplicate Check)
Update KYC Data | KycDataValidator | Party, Financial Crime Risk | • Document Verification Service (OCR)• Biometric Verification• Watchlist Screening Service• Data Validation & Exception Mgmt
Onboard to Market | MarketEligibilityChecker | Segmentation & Classification, Party | • Rules Engine (Eligibility Logic)• Product Catalog Service• Consent Master Store (Check Marketing Opt-in)
Beneficial Ownership ID | UboGraphBuilder | Hierarchies & Groupings, Roles & Relationship | • Graph Database Service (Relationship Mapping)• Entity Resolution (Linking UBOs)• Data Lineage Tracking
Address Validation | GeoCodingService | Contact Points | • Address Validation Service (Postcode/Geo)• Data Standardization Service


3. SERVICING DOMAIN

Goal: Lifecycle management, relationship mapping, and product linkage.


Business Service | Process Microservice | Data Model Interaction | Supporting CDMS Services Consumed
-- | -- | -- | --
Update Segmentation | SegmentReclassifier | Segmentation & Classification, Party | • Event-Driven Architecture (Trigger on Life Events)• Real-time Data Sync• Change Data Capture (CDC)
Update Consent & Preference | ConsentManager | Consents and Preferences, Party | • Consent Master Store• Privacy Preference Management• Audit Logging (Immutable Ledger)
Update Party Relationship | RelationshipMapper | Roles & Relationship, Party | • Graph Database Service• Role-Based Access Control (RBAC)• Data Validation (Circular Reference Check)
Update Tax Details | TaxProfileUpdater | Tax, Party | • Tax Residency Validation Service• Regulatory Reporting Data Prep• Data Masking (For TIN display)
Update Party Agreement | ContractLinkageService | Party Agreement, Product Holdings | • Document Management System (DMS) Integration• Digital Signature Service• Entitlements Management
Hierarchy Management | HierarchyMaintenanceSvc | Hierarchies & Groupings, Party | • Graph Database Service• Householding Logic Engine• Data Quality Monitoring
Product Holdings Update | PositionSyncService | Product Holdings, Party | • API Gateway (Core Banking Integration)• Real-time Data Sync• Data Reconciliation Service


4. PRIVACY & COMPLIANCE DOMAIN

Goal: Regulatory adherence, data rights execution, and auditability.



Business Service | Process Microservice | Data Model Interaction | Supporting CDMS Services Consumed
-- | -- | -- | --
Right to Erasure (GDPR) | DataPurgeOrchestrator | All Models (PII Fields) | • Data Masking / Anonymization Service• Legal Hold Management• Data Lineage Tracking (Impact Analysis)• Secure Deletion Service
Opt-in / Opt-out | PreferencePropagationSvc | Consents and Preferences | • Event Publishing (Broadcast to Channels)• Consent Master Store• Real-time Data Sync
Audit Logging | AuditTrailWriter | Contact History (System Events) | • Immutable Ledger / Blockchain (Optional)• Log Aggregation Service (ELK/Splunk)• Data Retention Policy Engine
Regulatory Reporting | RegReportAggregator | Financial Crime Risk, Tax, Party | • Data Profiling Tools• Batch Processing Engine• Data Quality Rules (Completeness Check)


5. OFFBOARDING DOMAIN

Goal: Clean exit, archival, and relationship dissolution.


Business Service | Process Microservice | Data Model Interaction | Supporting CDMS Services Consumed
-- | -- | -- | --
Validate Exit Complete | ExitReadinessChecker | Product Holdings, Party Agreement | • Workflow Orchestration (Approval Chains)• Entitlements Management (Revoke Access)• Data Validation (Zero Balance Check)
Reconcile & Deactivate | PartyDeactivationService | Party, Roles & Relationship | • State Machine Service (Active → Inactive)• Event Publishing (Notify Downstream)• Access Control Service (Block Login)
Data Retention Mgmt | RetentionPolicyEngine | Contact History, Audit Trail | • Archive Service (Cold Storage)• Data Retention Policy Engine• Secure Deletion Service




