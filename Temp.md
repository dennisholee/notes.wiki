
Feature Name | Banking Domain | Business Impact (1-5) | Change Impact (1-5) | Total RPN | Recommended Regression Pack
-- | -- | -- | -- | -- | --
Entity Resolution | KYC/AML | 5 | 5 | 25 | Tier 1 (Critical)
Customer Onboarding Orchestrator | Customer Onboarding | 5 | 5 | 25 | Tier 1 (Critical)
Initial Risk Assessment Service | KYC/AML | 5 | 4 | 20 | Tier 1 (Critical)
KYC Refresh & Periodic Review | KYC/AML | 5 | 4 | 20 | Tier 1 (Critical)
Ongoing Monitoring | KYC/AML | 5 | 4 | 20 | Tier 1 (Critical)
Consent Manager | Privacy & Compliance | 5 | 4 | 20 | Tier 1 (Critical)
Right to Erasure | Privacy & Compliance | 5 | 4 | 20 | Tier 1 (Critical)
Regulatory Report Aggregator | Regulatory Compliance | 5 | 4 | 20 | Tier 1 (Critical)
Account Closure Processing | Offboarding | 5 | 4 | 20 | Tier 1 (Critical)
Data Retention Management | Data Governance | 5 | 4 | 20 | Tier 1 (Critical)
Individual Customer Registration | Customer Onboarding | 4 | 4 | 16 | Tier 1 (Critical)
Organization Customer Registration | Customer Onboarding | 4 | 4 | 16 | Tier 1 (Critical)
Party Deactivation Service | Offboarding | 4 | 4 | 16 | Tier 1 (Critical)
Lead Scoring Engine | Customer Onboarding | 4 | 3 | 12 | Tier 2 (High)
Data Enrichment Service | Customer Onboarding | 4 | 3 | 12 | Tier 2 (High)
Market Eligibility Checker | Customer Onboarding | 4 | 3 | 12 | Tier 2 (High)
Update Customer Data | Customer Servicing | 4 | 3 | 12 | Tier 2 (High)
Account Linkage Management | Customer Servicing | 4 | 3 | 12 | Tier 2 (High)
Hierarchy Maintenance Service | Customer Servicing | 4 | 3 | 12 | Tier 2 (High)
Data Quality Engine | Data Governance | 4 | 3 | 12 | Tier 2 (High)
Compliance Rules Engine | Regulatory Compliance | 4 | 3 | 12 | Tier 2 (High)
Identity Stitching | KYC/AML | 4 | 3 | 12 | Tier 2 (High)
Third-party Data Ingestion | Customer Onboarding | 4 | 3 | 12 | Tier 2 (High)
Segment Recalculator | Customer Servicing | 3 | 3 | 9 | Tier 2 (High)
Relationship Mapper | Customer Servicing | 3 | 3 | 9 | Tier 2 (High)
Tax Profile Updater | Customer Servicing | 3 | 3 | 9 | Tier 2 (High)
Agreement Service | Customer Servicing | 3 | 3 | 9 | Tier 2 (High)
Preference Propagation Service | Privacy & Compliance | 3 | 3 | 9 | Tier 2 (High)
Exit Readiness Checker | Offboarding | 3 | 3 | 9 | Tier 2 (High)
Retention Policy Engine | Data Governance | 3 | 3 | 9 | Tier 2 (High)
Product Holdings Update | Customer Servicing | 3 | 3 | 9 | Tier 2 (High)
Data Purge Orchestrator | Data Governance | 4 | 2 | 8 | Tier 3 (Medium/Low)
Geo Coding Service | Customer Onboarding | 3 | 2 | 6 | Tier 3 (Medium/Low)
Position Sync Service | Customer Servicing | 3 | 2 | 6 | Tier 3 (Medium/Low)
Address Validation | Customer Onboarding | 3 | 2 | 6 | Tier 3 (Medium/Low)
Party Data Maintenance | Customer Servicing | 3 | 2 | 6 | Tier 3 (Medium/Low)
Party Merge & Purge | Data Governance | 3 | 2 | 6 | Tier 3 (Medium/Low)
Matching & Merging Services | Data Governance | 3 | 2 | 6 | Tier 3 (Medium/Low)
Data Validation & Exception Mgmt | Data Governance | 3 | 2 | 6 | Tier 3 (Medium/Low)
Opt-in/Opt-out | Privacy & Compliance | 3 | 2 | 6 | Tier 3 (Medium/Low)
Data Stewardship | Data Governance | 3 | 2 | 6 | Tier 3 (Medium/Low)
Data Quality Monitoring | Data Governance | 3 | 2 | 6 | Tier 3 (Medium/Low)
Single Sign-On (SSO) | Identity & Access Mgmt | 4 | 2 | 8 | Tier 3 (Medium/Low)
Multi-factor Authentication | Identity & Access Mgmt | 4 | 2 | 8 | Tier 3 (Medium/Low)
Role-based Access Control | Identity & Access Mgmt | 4 | 2 | 8 | Tier 3 (Medium/Low)
API Gateway | Integration Services | 4 | 2 | 8 | Tier 3 (Medium/Low)
Batch Integration | Integration Services | 3 | 2 | 6 | Tier 3 (Medium/Low)
Real-time Data Sync | Integration Services | 3 | 2 | 6 | Tier 3 (Medium/Low)
Change Data Capture | Integration Services | 3 | 2 | 6 | Tier 3 (Medium/Low)
Customer 360 View | Analytics & Intelligence | 3 | 2 | 6 | Tier 3 (Medium/Low)
Risk Scoring | Analytics & Intelligence | 4 | 2 | 8 | Tier 3 (Medium/Low)
Complete Audit Trail | Audit & Monitoring | 4 | 2 | 8 | Tier 3 (Medium/Low)
Compliance Reporting | Regulatory Compliance | 4 | 2 | 8 | Tier 3 (Medium/Low)
Data Cleansing | Data Quality Services | 3 | 2 | 6 | Tier 3 (Medium/Low)
Data Standardization | Data Quality Services | 3 | 2 | 6 | Tier 3 (Medium/Low)
Data Profiling | Data Quality Services | 2 | 2 | 4 | Tier 3 (Medium/Low)
Event Driven Architecture | Integration Services | 3 | 2 | 6 | Tier 3 (Medium/Low)
Secure Deletion Services | Privacy & Compliance | 3 | 2 | 6 | Tier 3 (Medium/Low)
Data Retention Policy Enforcement | Data Governance | 3 | 2 | 6 | Tier 3 (Medium/Low)


REGRESSION TIER DEFINITIONS
Tier 1 (Critical - RPN 16-25):
Execute Full Regression Suite + Targeted Sanity
Mandatory for all releases containing these features
Includes end-to-end workflows, integration testing, and performance validation
Tier 2 (High - RPN 9-15):
Execute Critical Path Regression (Major workflows only)
Focus on primary business scenarios and key integrations
Performance and security testing for affected areas
Tier 3 (Medium/Low - RPN 1-8):
Execute Smoke/Sanity Test only
Basic functionality validation
Automated regression suite execution

