Here is the refined Non-Functional Requirements (NFR) questionnaire. The questions have been sharpened for **precision and conciseness**, and an **Example Response** column has been added to guide stakeholders on the expected level of detail.

### **Enterprise Integration Hub: NFR Q&A Questionnaire**

| Category | Target Respondent(s) | Question (Q) | Example Response (A) | Actual Response |
| :--- | :--- | :--- | :--- | :--- |
| **1. Performance & Scalability** | Solution Architects, Performance Engineers | **Q1.1:** What are the average and peak transaction rates (TPS / msg/sec) per protocol (REST, Kafka, MQ, SFTP)? | "REST: 500 TPS avg, 2,000 TPS peak. Kafka: 10,000 msg/sec." | |
| | | **Q1.2:** What are the maximum acceptable latency thresholds (p95, p99) for synchronous vs. asynchronous integrations? | "Synchronous (REST): p95 < 200ms. Asynchronous (Kafka/MQ): p95 < 5s." | |
| | | **Q1.3:** What are the min, average, and max payload sizes? | "REST/JSON: 1KB–50KB. SFTP/NAS files: Up to 5GB." | |
| | | **Q1.4:** What is the maximum allowed time budget for data transformation and external enrichment? | "Max 500ms per external enrichment call; total transformation < 1 second." | |
| | | **Q1.5:** What is the required horizontal scale-out time to handle sudden traffic spikes? | "Auto-scale to handle 3x load within 2 minutes." | |
| **2. Availability & Resilience** | Infrastructure Architects, IT Operations | **Q2.1:** What is the required uptime SLA per market or Line of Business (LOB)? | "Core Banking LOB: 99.99%. Retail LOB: 99.9%." | |
| | | **Q2.2:** What are the Recovery Time Objective (RTO) and Recovery Point Objective (RPO)? | "RTO: 1 hour. RPO: 15 minutes." | |
| | | **Q2.3:** How should the hub handle downstream system unavailability? | "Circuit breaker opens after 5 failures, retries with exponential backoff, then routes to DLQ." | |
| | | **Q2.4:** If an external enrichment source fails, should the payload be rejected, routed with partial data, or held pending? | "Route with partial data and flag payload with `enrichment_failed` metadata." | |
| | | **Q2.5:** Is active-active or active-passive multi-region deployment required? | "Active-active across 2 AWS regions for critical LOBs." | |
| **3. Data Jurisdiction & "Data Visas"** | DPO, Legal/Compliance, Enterprise Architects | **Q3.1:** Are there strict data residency requirements for specific markets (e.g., EU, China, Brazil)? | "Yes. EU and China data must be processed and stored exclusively within their respective regions." | |
| | | **Q3.2:** What "data visas" or legal mechanisms are required for cross-border data transfers? | "Standard Contractual Clauses (SCCs) and explicit customer consent for EU-to-US transfers." | |
| | | **Q3.3:** Must the routing engine dynamically apply jurisdiction-specific blocking or masking rules? | "Yes. Drop payloads containing Chinese citizen IDs if routed outside China." | |
| | | **Q3.4:** What are the data retention periods and secure deletion (e.g., crypto-shredding) requirements? | "Retain logs for 90 days. Crypto-shredding required within 30 days of a deletion request." | |
| **4. Privacy & Data Protection** | Privacy Officers, Security Architects | **Q4.1:** Which privacy regulations apply, and how are "Right to be Forgotten" requests handled? | "GDPR, CCPA. Hub must propagate deletion requests to all downstream systems via a dedicated control topic." | |
| | | **Q4.2:** Is data minimization enforced during transformation (e.g., stripping unnecessary fields)? | "Yes. Payloads must be stripped of fields not explicitly required by the target system schema." | |
| | | **Q4.3:** How must PII, PCI, or PHI be masked or tokenized in logs, monitoring, and DLQs? | "All PII masked (e.g., `***-**-1234`) in logs. DLQ payloads must be encrypted at rest." | |
| | | **Q4.4:** What are the mandatory encryption standards for data in transit and at rest? | "In transit: TLS 1.3 / mTLS. At rest: AES-256 for databases and NAS volumes." | |
| **5. Interoperability & Protocols** | Integration Developers, Enterprise Architects | **Q5.1:** Which specific protocol versions must be supported for ingress/egress? | "REST (HTTP/2), Kafka (2.8+), IBM MQ (9.x), SFTP (SSH-2), NAS (SMB 3.0)." | |
| | | **Q5.2:** Which data formats must be natively parsed, validated, and transformed? | "JSON, XML, CSV, EDIFACT, Avro." | |
| | | **Q5.3:** How should schema evolution be handled to prevent breaking integrations? | "Use a central Schema Registry; enforce backward compatibility for consumers, forward for producers." | |
| | | **Q5.4:** What authentication patterns are required for external enrichment sources? | "OAuth 2.0 Client Credentials with short-lived JWTs (5 min expiry)." | |
| | | **Q5.5:** What are the file handling requirements for NAS/SFTP (e.g., locking, partial reads)? | "Wait for a `.complete` marker file before processing. Prevent concurrent reads via file locking." | |
| **6. Observability & Monitoring** | SREs, IT Operations, Support Teams | **Q6.1:** Is distributed tracing (e.g., correlation IDs) required end-to-end? | "Yes. OpenTelemetry with a unique correlation ID propagated across all ingress, transform, and egress steps." | |
| | | **Q6.2:** What specific metrics must be exposed and dashboarded? | "Queue depth, p95 processing latency, external enrichment error rates, throughput per LOB." | |
| | | **Q6.3:** What are the severity levels and routing paths for alerts? | "P1 (System down): PagerDuty to on-call SRE. P3 (High error rate): Slack alert to integration team." | |
| | | **Q6.4:** Are business-facing dashboards required for integration health and volumes? | "Yes. Grafana dashboard showing daily payload volumes and enrichment success rates, segmented by Market/LOB." | |
| **7. Security & Access Control** | Security Architects, IAM Teams | **Q7.1:** What authentication/authorization mechanisms are required for APIs and message brokers? | "REST: OAuth 2.0 / OIDC. Kafka/MQ: mTLS and SASL/SCRAM." | |
| | | **Q7.2:** How must credentials (e.g., API keys, SFTP passwords) be stored and rotated? | "Stored in HashiCorp Vault. Auto-rotated every 90 days." | |
| | | **Q7.3:** Are there strict network segmentation or egress allow-listing requirements? | "Yes. Hub resides in a private VPC. Egress to external enrichment APIs is restricted to allow-listed IPs." | |
| | | **Q7.4:** Do critical payloads require digital signatures or immutable audit logs for non-repudiation? | "Yes. Financial payloads require SHA-256 digital signatures and immutable CloudTrail-style audit logs." | |
| **8. Extensibility & Multi-Tenancy** | Enterprise Architects, Platform Product Owners | **Q8.1:** How should resources and data be isolated between different Markets and LOBs? | "Logical isolation via Kubernetes namespaces and dedicated Kafka topics per LOB." | |
| | | **Q8.2:** What is the target timeframe for onboarding a new Market or LOB? | "< 2 weeks for logical onboarding (new routing rules, configs) without core hub changes." | |
| | | **Q8.3:** How easily can new protocols, formats, or enrichment providers be added? | "Via pluggable adapter pattern; new adapters deployed as sidecars without hub downtime." | |
| | | **Q8.4:** What audit trail is required for administrative configuration changes? | "Immutable log capturing who changed a routing rule, timestamp, and previous vs. new config version." | |
| **9. Maintainability & Deployability** | DevOps Engineers, Release Managers | **Q9.1:** What is the target infrastructure model and CI/CD integration? | "Kubernetes (EKS). Fully automated CI/CD via GitOps (ArgoCD) with automated contract testing." | |
| | | **Q9.2:** How must configuration changes (e.g., new routing rules) be applied? | "Zero-downtime hot-reloads. In-flight payloads must complete under the old config before the new config activates." | |
| | | **Q9.3:** What are the requirements for automated testing of integration flows? | "100% contract testing for APIs. External enrichment services mocked in staging. Load testing before major releases." | |

---

### **How to Use This Table:**
1. **Copy to Spreadsheet:** Paste directly into Excel, Google Sheets, or Confluence.
2. **Assign Ownership:** Route specific rows to the "Target Respondent(s)" listed to ensure accurate, domain-specific answers.
3. **Replace Examples:** The "Example Response" column is purely illustrative. Stakeholders must replace it with actual, quantifiable project constraints in the "Actual Response" column.
4. **Conflict Detection:** Review the completed "Actual Response" column for contradictions (e.g., one LOB demands 99.99% uptime, while another demands aggressive cost-optimized batch processing). Resolve these before finalizing the Architecture Design Document (ADD).