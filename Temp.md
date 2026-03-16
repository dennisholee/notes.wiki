Layer / Component | Definition | Scope (Examples) | Role (The "Why/How")
--|--|--|--
Business Function | Highest-level strategic capability areas defining the customer lifecycle. | Prospecting, Onboarding, Servicing, Compliance, Offboarding. | Aligns IT with broad business goals; answers "What major outcome are we supporting?"
Business Process | Logical grouping of activities achieving a distinct operational objective. | Customer Due Diligence, Relationship Management, Consent Management. | Maps the workflow sequence; answers "How is the work organized logically?"
Business Service | Discrete, actionable units of work delivering specific value. | Update KYC Data, Validate Exit Complete, Lead Scoring. | Represents the specific action; answers "What specific task is being performed?"
CDMS Orchestration Services | Intelligent microservices that execute logic and coordinate calls. | CustomerCreationOrchestrator, DataPurgeOrchestrator. | Acts as the controller/sequencer; answers "Who coordinates the execution logic?"
Supporting CDMS Services | Shared, reusable platform capabilities and technical utilities. | Entity Resolution, Address Validation, Audit Logging, Event Publishing. | Provides shared utilities; answers "What utility enables this action?"
Business Data Operations | Canonical domain entities representing the "Golden Record." | Party, Individual, Organization, Financial Crime Risk. | Defines schema and state; answers "What data is being mutated?"
Cross-Functional Capabilities | Horizontal enablers ensuring consistency and governance. | Data Governance, Customer 360, Analytics, IAM. | Ensures uniform security/quality; answers "What overarching capabilities support the ecosystem?"
Technical Services | Underlying infrastructure and protocols hosting the application. | API Gateway, Kafka, Kubernetes, CI/CD, Cloud Storage. | Provides the runtime foundation; answers "On what technical foundation does it run?"

