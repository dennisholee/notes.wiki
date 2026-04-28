Key Components:
Control Plane: Centralized management exposing REST APIs for flow lifecycle control
Worker Nodes: Java 21/Spring Boot 3 engines executing Source→Pipeline→Sink logic
MongoDB Coordination: Change Streams for real-time config propagation + TTL indexes for leader election
Component Registry: Pluggable architecture using reflection/Spring Context for composable processors


Data Flow Characteristics:
Parallel Ingestion: Virtual threads handle IO-bound polling with MongoDB-based distributed locking for partition assignment
Composable Processing: Registry pattern loads processors dynamically; Chain of Responsibility enables flexible pipeline composition
Backpressure Management: Internal TransferQueue buffers between pipeline stages to prevent overload
Reliability: Failed records route to Dead Letter Queue with replay capabilities via Control Plane APIs


Security Layers:
Authentication: JWT/OAuth2 tokens validated at API Gateway with scope-based authorization
Secrets Management: Kubernetes Secrets or HashiCorp Vault for credentials; never stored in config files
Encryption: TLS 1.3 for all service communication; MongoDB at-rest encryption for sensitive data
Network Isolation: Kubernetes Network Policies restrict pod-to-pod communication to required paths only
Audit Trail: Structured logs with correlation IDs + Prometheus metrics + OpenTelemetry traces for compliance


Deployment Strategy:
Local Development: Docker Compose with MongoDB replica set (required for Change Streams); mvn clean install for building
Kubernetes Production:
Control Plane: Stateful deployment with HPA based on CPU/memory + custom QPS metrics
Worker Nodes: Horizontally scalable deployment; DaemonSet for node-level observability
MongoDB: StatefulSet with 3-node replica set + persistent volumes for durability
GitOps Workflow: GitHub Actions for CI → Container Registry → ArgoCD/Flux for declarative CD
Observability Stack: Prometheus metrics + Grafana dashboards (pre-configured JSON templates) + OpenTelemetry tracing



Decision | Rationale | Impact
-- | -- | --
MongoDB as Single Coordination Backend | Eliminates need for separate Redis/Hazelcast; Change Streams enable real-time config propagation | ✅ Reduced operational overhead✅ Simplified failure domains
Java 21 Virtual Threads | Project Loom provides high-concurrency IO without reactive complexity | ✅ Simpler code (blocking I/O)✅ Better developer productivity
Component Registry + Reflection | Enables dynamic plugin loading without recompilation | ✅ Extensibility⚠️ Requires careful versioning
Chain of Responsibility Pipeline | Composable processors enable flexible flow definitions | ✅ Reusability✅ Testability of individual components
MongoDB-Based Distributed Locking | Atomic updates + TTL indexes handle leader election & partition assignment | ✅ No external coordination service⚠️ Requires MongoDB replica set

