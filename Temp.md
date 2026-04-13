Layer 1 — Business Function
Defines the strategic scope of the customer lifecycle. This is the conversation with business leadership about outcomes—acquisition, retention, compliance, and exit. Success is measured in business KPIs: onboarding velocity, data quality, and regulatory adherence.
Layer 2 — Business Process
Captures the operational workflows that realize each business function. These processes encode policy, sequencing rules, SLAs, and team hand-offs. Process owners are accountable for throughput, exception rates, and compliance.
Layer 3 — Business Services
Coarse-grained capabilities mapped to API contracts and product backlogs. Each service represents a discrete business capability with measurable acceptance criteria and clear ownership of customer value.
Layer 4 — CDMS Orchestration
The coordination layer for complex, stateful workflows. Orchestrators manage sequencing, retries, compensation logic, and exception handling across multi-step processes. When downstream steps fail, the orchestrator owns recovery. Observability and runbook coverage here are non-negotiable.
Layer 5 — Supporting Services
Reusable domain services consumed across multiple orchestrators. Centralizing these capabilities reduces duplication and raises governance consistency. A single, well-governed service is an asset; fragmented implementations are a liability.
Layer 6 — Business Data Operations
Defines the canonical golden records for the enterprise. Schema changes here cascade across every service, workflow, and regulatory report. This layer requires rigorous governance, version control, and explicit change management owned by a data governance board.
Layer 7 — Cross-Functional Capabilities
Foundational platforms that enable every layer above: identity and access, integration, data quality, analytics, and audit. These are not enhancements—they are the bedrock of a safe, scalable, and compliant system.