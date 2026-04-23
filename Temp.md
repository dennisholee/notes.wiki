

## Feature Roadmap

This roadmap maps development phases to the product specification in PRODUCT.md. Each phase groups prioritized work that implements the product capabilities: ingestion, processing, delivery, administration/control plane, observability, and scaling.

| Phase | Focus | Key Features |
|---|---|---|
| 1: Atomic Core (MVP A) | Core runtime & connectors | - `Source`, `Sink`, and `Transformer` interfaces and a sequential Pipeline Runner
|  |  | - Core connectors (HTTP, File, JDBC/SQL) and a local YAML configuration loader
|  |  | - Basic metrics (per-flow counters) and structured logging; unit tests
| 2: Persistent Control Plane (MVP B) | Management & runtime control | - MongoDB-backed configuration store and migrations
|  |  | - CRUD REST APIs for flow management and a component registry
|  |  | - Dynamic lifecycle APIs: `/start`, `/stop`, `/pause` per flow; Java 21 virtual-thread friendly model
| 3: Distributed Coordination | Cluster coordination & scaling | - MongoDB change-stream listeners for auto-config updates
|  |  | - Atomic leader election for non-parallel sources and node assignment
|  |  | - TTL-indexed node heartbeats and cluster-wide status aggregation
| 4: High-Performance Processing | Throughput & parallelism | - Partitioned/parallel execution (Kafka/partitioning support)
|  |  | - Low-latency internal queues (Disruptor/RingBuffer or equivalent)
|  |  | - Dynamic parallelism tuning via control-plane APIs; efficient enrichment paths (Redis/DB)
| 5: Resilience & Governance | Reliability & data quality | - Persistent Dead Letter Queue (DLQ) storage and replay APIs
|  |  | - JSON Schema validation component, per-record validation and retry policies
|  |  | - Backpressure signaling, retry/backoff, and delivery mode support (at-least-once / exactly-once)
| 6: Enterprise Observability | Metrics, tracing, dashboards | - Prometheus metrics (EPS, latency, error rates) and OpenTelemetry tracing
|  |  | - Structured log correlation (`flow_id`, `trace_id`) and pre-configured Grafana JSON dashboard templates
| 7: Advanced Intelligence | Extensibility & complex behavior | - Scriptable transformers (Groovy/JS) and content-based routing
|  |  | - Windowed aggregates with state store (MongoDB or pluggable store) and DLQ replay tooling
| 8: Automation & Ops | Deployment, security, and scaling | - Configuration versioning and instant rollbacks
|  |  | - Kubernetes Operator, HPA integration, and Vault/Kubernetes secret management

Notes:
- Ingestion responsibilities (multi-protocol connectors, parallel ingestion, backpressure) span Phases 1 and 4.
- Processing (composable components, mapping, enrichment) spans Phases 1, 4, and 7.
- Delivery guarantees, DLQ, and transactional integrity are concentrated in Phase 5.
- Administration, REST control APIs, and the component registry appear in Phase 2.
- Observability and dashboards are Phase 6 priorities.

This roadmap intentionally maps one-to-one with the Product Specification to make phase-level scoping and implementation planning straightforward.

Do you want me to expand on the specific technical requirements for the Phase 3 Leader Election logic?