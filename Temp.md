## 1. High-Level Topology

* Control Plane (The "Brain"): A centralized management service exposing REST APIs. It persists flow configurations in MongoDB (replacing PostgreSQL) and uses MongoDB Change Streams to broadcast lifecycle commands (start/stop) to worker nodes in real-time.
* Worker Nodes (The "Muscle"): Java-based engine instances that subscribe to the MongoDB Change Stream. They react dynamically to configuration changes and execute the Source-Pipeline-Sink logic.
* Coordination Layer: MongoDB (utilizing TTL indexes and atomic lookups) handles leader election and cluster-wide health monitoring, removing the need for Hazelcast/Redis.

## 2. Component Breakdown

* Ingestion Layer (Sources):
* Use Project Loom (Virtual Threads) for IO-bound polling (SQL/S3/REST).
   * For parallel ingestion, nodes use MongoDB-based Distributed Locking: a node "claims" a specific source partition or schedule by atomically updating a status field in a coordination collection.
* Transformation Engine (The Pipeline):
* Registry Pattern: A ComponentRegistry bean loads composable classes via reflection or Spring Context based on the YAML type.
   * Chain of Responsibility: The pipeline is a LinkedChain of Processor interfaces.
   * Async Enrichment: Use MongoDB as the enrichment source or external WebClients via CompletableFuture to prevent blocking threads.
* Delivery Layer (Sinks):
* Transactional Wrapper: Sinks implement commit() or rollback() logic.
   * Internal Buffer: An in-memory TransferQueue manages backpressure between the pipeline and sink.

## 3. Data Flow & Parallelism

   1. Distribution: Each node uses an internal Disruptor Pattern or Reactor Flux to process records across all available CPU cores.
   2. Reliability: Failed records after retries are routed by the ErrorDecorator to a Dead Letter Queue (DLQ) stored in a dedicated MongoDB collection or Kafka topic.

## 4. Tech Stack Recommendation

* Runtime: Java 21 (Virtual Threads for high-concurrency IO).
* Framework: Spring Boot 3 + Spring Integration.
* Cluster Coordination: MongoDB 6.0+ (using Change Streams for messaging and TTL indexes for node heartbeats).
* Observability: Micrometer for Prometheus metrics and OpenTelemetry Java Agent for tracing.