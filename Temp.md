# Integration Hub — Evolving Architecture Specification

> **How to use this document**
> This is a living architecture document. Each section corresponds to one product phase from `FEATURES.md`. Read it top-to-bottom to understand how the system grows from a minimal single-process skeleton into a distributed, enterprise-grade integration platform. Each iteration section follows the same structure:
>
> - **What changed** — new components added or significantly altered
> - **Architecture diagram** — cumulative Mermaid view (prior components shown in muted style; new components highlighted)
> - **New capabilities** — user-facing and technical value unlocked
> - **Technical enablers** — libraries, infrastructure, or patterns introduced
> - **Gate criteria** — definition of done for the phase

Traceability note: items marked **(roadmap extension)** are intentionally additive and not explicitly listed in `FEATURES.md`.

---

## Baseline (Pre-Phase 1)

> Empty repository. CI skeleton, OpenAPI stub, Maven multi-module scaffold only.

```mermaid
flowchart TD
    subgraph repo["Repository Skeleton"]
        pom["pom.xml (parent)"]
        ci[".github/workflows/ci.yml"]
        spec["specs/openapi.yaml"]
    end
```

---

## Phase 1 — Atomic Core (MVP A)

### What Changed

| Component | Status | Notes |
|---|---|---|
| `common` module | ✅ New | `Record`, `Source`, `Sink`, `Transformer` interfaces |
| `worker` module | ✅ New | `PipelineRunner`, example connectors, metrics |
| `FileSource` / `FileSink` | ✅ New | Reads/writes one Record per line |
| `HttpSource` | ✅ New | HTTP GET → line-per-record; SSRF-safe (http/https only) |
| `JdbcSource` | ✅ New | Read-only SQL cursor → Records |
| `YamlFlowLoader` | ✅ New | Loads `FlowConfig` + `ConnectorConfig` from YAML |
| `PipelineMetrics` | ✅ New | Micrometer counters + timer per flow |
| Structured logging | ✅ New | SLF4J / Logback, `flow_id` tagged |
| Unit tests (13) | ✅ New | All connectors, runner, YAML loader |

### Architecture Diagram — Phase 1 State

```mermaid
flowchart TD
    subgraph worker["Worker Process (Single JVM)"]
        direction TB
        yaml["YamlFlowLoader\n📄 flow.yaml"] --> runner

        subgraph pipeline["PipelineRunner"]
            direction LR
            src["Source\n(File / HTTP / JDBC)"] --> tx["Transformer\n(0..n)"] --> snk["Sink\n(File / ...)"]
        end

        runner["PipelineRunner"] --- pipeline
        metrics["PipelineMetrics\n(Micrometer)"] -. instruments .-> runner
        logger["SLF4J / Logback\n(structured JSON)"] -. logs .-> runner
    end

    subgraph common["common module"]
        direction LR
        Record --- Source --- Sink --- Transformer --- FlowConfig --- ConnectorConfig
    end

    yaml -.reads.-> FlowConfig
    common --> worker

    style worker fill:#d4edda,stroke:#28a745
    style common fill:#cce5ff,stroke:#004085
    style pipeline fill:#fff3cd,stroke:#856404
```

### New Capabilities

- Single-node, single-threaded pipeline execution from YAML config
- File, HTTP, and JDBC data ingestion out of the box
- Per-flow record counters and run timer (Micrometer)
- Structured JSON log lines tagged with `flow_id`

### Technical Enablers Introduced

| Enabler | Library / Pattern |
|---|---|
| Data carrier | `Record` (id + payload POJO) |
| Connector SPI | `Source` / `Sink` / `Transformer` interfaces |
| Config model | `FlowConfig` + `ConnectorConfig` (Jackson-YAML) |
| Metrics | `micrometer-core` (SimpleMeterRegistry for tests) |
| YAML parsing | `jackson-dataformat-yaml` |
| SSRF protection | Scheme whitelist in `HttpSource` |

### Gate Criteria

- [ ] `./mvnw verify` → BUILD SUCCESS, 0 failures
- [ ] All new classes covered by unit tests
- [ ] Spectral lint: 0 errors

---

## Phase 2 — Persistent Control Plane (MVP B)

### What Changed

| Component | Status | Notes |
|---|---|---|
| `control-plane` Spring Boot app | 🔄 Enhanced | Flow CRUD REST API added |
| `FlowDocument` | ✅ New | MongoDB document entity |
| `FlowRepository` | ✅ New | Spring Data MongoDB repository |
| `FlowService` | ✅ New | Business logic + lifecycle state machine |
| `FlowController` | ✅ New | `GET/POST /flows`, `PUT/DELETE /flows/{id}`, `POST /flows/{id}/start|stop|pause` |
| `ComponentRegistry` | ✅ New | Maps YAML `type` strings to Source/Sink/Transformer beans |
| MongoDB | ✅ New | Config store; Docker Compose service |
| OpenAPI spec | 🔄 Enhanced | Flow CRUD + lifecycle endpoints added |
| Virtual-thread friendly model | 🔄 Enhanced | Runtime/model compatibility established in Phase 2; full IO adoption deferred to Phase 4 |

### Architecture Diagram — Phase 2 State

```mermaid
flowchart TD
    subgraph client["Clients"]
        ui["Admin UI / curl"]
    end

    subgraph control_plane["Control Plane (Spring Boot)"]
        direction TB
        fc["FlowController\nREST API"] --> fs["FlowService\n(lifecycle state machine)"]
        fs --> repo["FlowRepository"]
        fs --> reg["ComponentRegistry\n(type → bean)"]
        health["GET /health"]
        auth_ep["POST /auth/register\nPOST /auth/login"]
    end

    subgraph worker_process["Worker Process"]
        direction TB
        runner2["PipelineRunner"] --> pipeline2["Source → Tx → Sink"]
        vt2["Virtual-thread friendly model\n(design/runtime compatible)"]
        metrics2["PipelineMetrics"]
        logger2["Structured Logging"]
    end

    subgraph infra["Infrastructure"]
        mongo[("MongoDB\nFlow Configs")]
    end

    ui --> fc
    ui --> health
    ui --> auth_ep
    repo --> mongo
    fs -- "start/stop/pause commands" --> runner2
    vt2 -. guides execution model .-> runner2

    style control_plane fill:#d4edda,stroke:#28a745
    style worker_process fill:#fff3cd,stroke:#856404
    style infra fill:#f8d7da,stroke:#721c24
    style client fill:#cce5ff,stroke:#004085
```

### New Capabilities

- Persist, update, and delete flow definitions via REST
- Start/stop/pause flows dynamically at runtime
- Component registry maps YAML `type` → Spring bean (extensible connector loading)
- MongoDB as durable configuration store
- Java 21 virtual-thread friendly runtime model for control operations; full IO adoption follows in Phase 4

### Technical Enablers Introduced

| Enabler | Library / Pattern |
|---|---|
| Persistence | `spring-boot-starter-data-mongodb` |
| REST layer | `spring-boot-starter-web` + Jackson |
| Lifecycle FSM | State enum `CREATED → RUNNING → STOPPED → FAILED` |
| Component wiring | `ComponentRegistry` (Spring `@Bean` map) |
| Contract-first API | OpenAPI 3.0 → Spring scaffold via `openapi-generator` |

### Migration Strategy (Phase 2)

Tooling:
- MongoDB migration runner (e.g., Mongock) executed during control-plane startup/CI
- Versioned migration scripts tracked in source control

Versioning approach:
- Monotonic migration IDs (e.g., `V001__create_flows`, `V002__add_lifecycle_state`)
- Forward-only schema changes; additive-first strategy to avoid runtime incompatibilities
- Backward compatibility window for one prior minor release when introducing new flow fields

Migration gate checks:
- [ ] Fresh environment applies all migrations cleanly
- [ ] Re-running migrations is idempotent (no-op on already applied versions)
- [ ] Startup fails fast on checksum/version drift
- [ ] Roll-forward migration path validated in CI

### Gate Criteria

- [ ] Flow CRUD endpoints return correct HTTP status codes
- [ ] `/start`, `/stop`, and `/pause` lifecycle endpoints return correct HTTP status codes
- [ ] Lifecycle transitions enforced (cannot update a RUNNING flow)
- [ ] `FlowDocument` stored and retrieved from MongoDB (Testcontainers L1 test)
- [ ] Migration runner applies latest schema version and records migration history
- [ ] Spectral lint: 0 errors on expanded spec

---

## Phase 3 — Distributed Coordination

### What Changed

| Component | Status | Notes |
|---|---|---|
| `ChangeStreamListener` | ✅ New | Watches MongoDB for config mutations; triggers worker reload |
| `LeaderElectionService` | ✅ New | Atomic MongoDB findAndModify claim; releases on shutdown |
| `NodeHeartbeatService` | ✅ New | Writes TTL-indexed doc every N seconds; stale = dead |
| `ClusterStatusService` | ✅ New | Aggregates live heartbeats → cluster view API |
| `GET /cluster/status` | ✅ New | Returns active nodes, owner assignments (**roadmap extension**) |
| Multi-node Docker Compose | ✅ New | ≥2 worker containers sharing one MongoDB |

### Architecture Diagram — Phase 3 State

```mermaid
flowchart TD
    subgraph nodes["Worker Cluster (N nodes)"]
        direction TB
        n1["Worker Node 1\n(PipelineRunner)"]
        n2["Worker Node 2\n(PipelineRunner)"]
        n3["Worker Node N\n..."]
    end

    subgraph coordination["Coordination Layer (MongoDB)"]
        direction TB
        change_stream["Change Stream\n(flow config mutations)"]
        leader_lock[("leader_locks\ncollection\n(atomic claim)")]
        heartbeats[("node_heartbeats\ncollection\n(TTL index)")]
    end

    subgraph control_plane2["Control Plane"]
        fc2["FlowController"] --> fs2["FlowService"]
        cs["ClusterStatusService"]
        fs2 --> repo2["FlowRepository"]
    end

    n1 & n2 & n3 -- "heartbeat write\nevery 5s" --> heartbeats
    n1 -- "claims leader" --> leader_lock
    change_stream -- "push config delta" --> n1 & n2 & n3
    repo2 --> change_stream
    cs --> heartbeats

    style nodes fill:#d4edda,stroke:#28a745
    style coordination fill:#f8d7da,stroke:#721c24
    style control_plane2 fill:#cce5ff,stroke:#004085
```

### New Capabilities

- Workers self-configure from MongoDB change stream (zero-downtime config push)
- Only the elected leader runs non-parallelisable sources (e.g., ordered JDBC polling)
- Stale nodes automatically evicted via TTL expiry (no manual cleanup)
- Cluster topology visible via `GET /cluster/status` (**roadmap extension**)

### Technical Enablers Introduced

| Enabler | Library / Pattern |
|---|---|
| Config push | MongoDB Change Streams (`MongoChangeStreamCursor`) |
| Leader election | `findAndModify` with `$setOnInsert` + TTL |
| Node health | TTL-indexed `node_heartbeats` collection |
| Graceful shutdown | `@PreDestroy` releasing leader lock |

### Gate Criteria

- [ ] Config change propagates to all workers within 2 s
- [ ] Leader election is exclusive (only one node claims a source)
- [ ] Node marked dead ≤ 15 s after heartbeat stops
- [ ] `GET /cluster/status` reflects real topology

---

## Phase 4 — High-Performance Processing

### What Changed

| Component | Status | Notes |
|---|---|---|
| `DisruptorPipeline` | ✅ New | LMAX Disruptor RingBuffer replaces sequential loop |
| `KafkaSource` / `KafkaSink` | ✅ New | Partitioned Kafka topic connectors |
| `ParallelismController` | ✅ New | Dynamic thread/partition count via control-plane API |
| `EnrichmentTransformer` | ✅ New | Async Redis/WebClient enrichment (CompletableFuture) |
| `PATCH /flows/{id}/parallelism` | ✅ New | Live parallelism tuning |
| Virtual threads | 🔄 Enhanced | Full IO adoption in Phase 4: all IO-bound Sources switched to `Thread.ofVirtual()` |

### Architecture Diagram — Phase 4 State

```mermaid
flowchart TD
    subgraph ingestion["Ingestion Layer"]
        kafka_src["KafkaSource\n(partitioned)"]
        file_src2["FileSource"]
        http_src2["HttpSource"]
        jdbc_src2["JdbcSource (leader only)"]
    end

    subgraph processing["Processing Engine"]
        direction TB
        vt["Virtual Thread Pool\n(Project Loom)"]
        disruptor["Disruptor RingBuffer\n(single-writer, multi-consumer)"]
        tx_chain["Transformer Chain\n(sync + async enrichment)"]
        enrichment["EnrichmentTransformer\n(Redis / WebClient)"]
    end

    subgraph delivery["Delivery Layer"]
        kafka_snk["KafkaSink"]
        file_snk2["FileSink"]
        jdbc_snk["JdbcSink"]
    end

    subgraph external["External Systems"]
        redis[("Redis\n(enrichment cache)")]
        kafka[("Kafka Cluster")]
    end

    ingestion --> vt --> disruptor --> tx_chain
    tx_chain --> enrichment --> delivery
    enrichment --> redis
    kafka_src & kafka_snk --- kafka

    style processing fill:#d4edda,stroke:#28a745
    style ingestion fill:#cce5ff,stroke:#004085
    style delivery fill:#fff3cd,stroke:#856404
    style external fill:#f8d7da,stroke:#721c24
```

### New Capabilities

- Kafka as both source and sink (partitioned, consumer-group aware)
- Sub-millisecond inter-stage handoff via LMAX Disruptor
- Async enrichment without blocking virtual threads
- Live parallelism tuning without restart

### Technical Enablers Introduced

| Enabler | Library / Pattern |
|---|---|
| High-throughput queue | `com.lmax:disruptor` |
| Kafka | `spring-kafka` |
| Async enrichment | `CompletableFuture` + `spring-boot-starter-data-redis` |
| Virtual threads | Java 21 `Thread.ofVirtual().start()` |

### Gate Criteria

- [ ] Disruptor-based pipeline processes ≥ 50k records/s (single node benchmark)
- [ ] Kafka consumer group rebalance handled without data loss
- [ ] Async enrichment p99 ≤ 5 ms (Redis hit)

---

## Phase 5 — Resilience & Governance

### What Changed

| Component | Status | Notes |
|---|---|---|
| `DlqRouter` | ✅ New | Routes failed records to DLQ collection after max retries |
| `RetryDecorator` | ✅ New | Exponential backoff wrapper around any `Sink` |
| `JsonSchemaValidator` | ✅ New | Per-record validation transformer |
| `BackpressureSignal` | ✅ New | Signals `Source` to pause when `Sink` is saturated |
| `GET /dlq/{flowId}` | ✅ New | Browse DLQ entries |
| `POST /dlq/{flowId}/replay` | ✅ New | Re-inject DLQ records into the pipeline |
| Delivery mode config | ✅ New | `at-least-once` / `exactly-once` per flow YAML |

### Architecture Diagram — Phase 5 State

```mermaid
flowchart TD
    subgraph pipeline_p5["Pipeline (with resilience)"]
        direction LR
        src5["Source"] --> bp["BackpressureSignal"] --> validate["JsonSchemaValidator"]
        validate --> retry["RetryDecorator\n(exp backoff)"]
        retry -- success --> snk5["Sink"]
        retry -- max retries exceeded --> dlq_router["DlqRouter"]
    end

    subgraph dlq_store["DLQ Store (MongoDB)"]
        dlq_col[("dlq_records\ncollection")]
    end

    subgraph dlq_api["DLQ API"]
        browse["GET /dlq/{flowId}"]
        replay["POST /dlq/{flowId}/replay"]
    end

    dlq_router --> dlq_col
    browse & replay --> dlq_col
    replay -- re-inject --> src5

    style pipeline_p5 fill:#d4edda,stroke:#28a745
    style dlq_store fill:#f8d7da,stroke:#721c24
    style dlq_api fill:#cce5ff,stroke:#004085
```

### New Capabilities

- Failed records preserved in DLQ instead of silently dropped
- Operator can browse and replay DLQ entries via REST
- JSON Schema validation rejects malformed records before they reach the sink
- Backpressure prevents sink overload causing cascading failures

### Technical Enablers Introduced

| Enabler | Library / Pattern |
|---|---|
| Retry | `resilience4j-retry` or custom `RetryDecorator` |
| Schema validation | `com.networknt:json-schema-validator` |
| DLQ | MongoDB `dlq_records` collection with `flowId`, `errorMessage`, `originalPayload` |
| Backpressure | `java.util.concurrent.TransferQueue` |

### Gate Criteria

- [ ] Record failing all retries appears in DLQ within 1 s
- [ ] Replay re-processes DLQ record successfully
- [ ] Invalid JSON rejected before reaching Sink (schema test)
- [ ] Backpressure test: Sink saturation does not cause OOM

---

## Phase 6 — Enterprise Observability

### What Changed

| Component | Status | Notes |
|---|---|---|
| Prometheus scrape endpoint | ✅ New | `/actuator/prometheus` via Micrometer |
| OpenTelemetry agent | ✅ New | Trace spans per pipeline run, per record batch |
| Log correlation | 🔄 Enhanced | `trace_id` + `span_id` added to all log lines |
| Grafana dashboards | ✅ New | Pre-built JSON: EPS, latency p50/p99, error rates, DLQ depth |
| `GET /metrics/flows/{id}` | ✅ New | Per-flow snapshot (records/s, errors, lag) (**roadmap extension**) |
| Docker Compose observability stack | ✅ New | Prometheus + Grafana + Tempo |

### Architecture Diagram — Phase 6 State

```mermaid
flowchart TD
    subgraph app["Application Tier"]
        cp6["Control Plane"] & wk6["Worker Nodes"]
        otel_agent["OpenTelemetry Java Agent\n(auto-instrumentation)"]
        prom_ep["/actuator/prometheus"]
    end

    subgraph obs["Observability Stack (Docker)"]
        prometheus[("Prometheus\n(scrape every 15s)")]
        grafana["Grafana\n(pre-built dashboards)"]
        tempo[("Tempo\n(trace storage)")]
    end

    app --> otel_agent
    otel_agent --> tempo
    prom_ep --> prometheus
    prometheus --> grafana
    tempo --> grafana

    style app fill:#d4edda,stroke:#28a745
    style obs fill:#fff3cd,stroke:#856404
```

### New Capabilities

- Real-time EPS, latency, and error dashboards in Grafana
- Distributed traces link HTTP requests → pipeline spans → sink writes
- Log lines carry `trace_id` for exact correlation between logs and traces
- SLA alerting via Prometheus alerting rules

### Technical Enablers Introduced

| Enabler | Library / Pattern |
|---|---|
| Metrics exposition | `micrometer-registry-prometheus` + Spring Actuator |
| Distributed tracing | `opentelemetry-javaagent` (OTLP → Tempo) |
| Log correlation | `logback-opentelemetry` MDC bridge |
| Dashboard templates | Grafana JSON provisioning |

### Gate Criteria

- [ ] Grafana shows live EPS for a running flow
- [ ] Trace visible in Tempo end-to-end (request → sink)
- [ ] Log line contains `trace_id` matching Tempo span

---

## Phase 7 — Advanced Intelligence

### What Changed

| Component | Status | Notes |
|---|---|---|
| `ScriptTransformer` | ✅ New | Groovy / GraalVM JS sandboxed script execution |
| `ContentRouter` | ✅ New | Routes records to different sinks by predicate |
| `WindowedAggregator` | ✅ New | Tumbling/sliding windows backed by MongoDB state store |
| `DlqReplayTooling` | 🔄 Enhanced | Filter, partial replay, poison-pill skip |
| `POST /flows/{id}/route` | ✅ New | Define routing rules (**roadmap extension**) |

### Architecture Diagram — Phase 7 State

```mermaid
flowchart TD
    subgraph advanced_pipeline["Advanced Pipeline"]
        direction LR
        src7["Source"] --> script_tx["ScriptTransformer\n(Groovy / JS sandbox)"]
        script_tx --> router["ContentRouter\n(predicate-based)"]
        router -- "route A" --> agg["WindowedAggregator\n(state: MongoDB)"]
        router -- "route B" --> snk7a["Sink A"]
        agg --> snk7b["Sink B (aggregated)"]
    end

    subgraph state_store["State Store"]
        mongo_state[("MongoDB\nwindow_state collection")]
    end

    agg --> mongo_state

    style advanced_pipeline fill:#d4edda,stroke:#28a745
    style state_store fill:#f8d7da,stroke:#721c24
```

### New Capabilities

- Custom business logic in Groovy or JavaScript without a JVM deploy
- Content-based routing to different downstream systems
- Time-windowed aggregation (e.g., sum events per minute)
- Surgical DLQ replay (skip known-bad records, replay range by timestamp)

### Technical Enablers Introduced

| Enabler | Library / Pattern |
|---|---|
| Script execution | GraalVM Polyglot or `groovy-jsr223` (sandboxed) |
| Routing | Predicate chain + `ContentRouter` |
| Windowed state | MongoDB `window_state` with composite index on `(flowId, windowStart)` |

### Gate Criteria

- [ ] Groovy script transformer processes 10k records without security escape
- [ ] Content router sends records to correct sink per rule
- [ ] Window emits correct aggregate at boundary

---

## Phase 8 — Automation & Ops

### What Changed

| Component | Status | Notes |
|---|---|---|
| Config versioning | ✅ New | Immutable `FlowRevision` documents; instant rollback API |
| Kubernetes Operator | ✅ New | `FlowDefinition` CRD → operator reconciles worker replicas |
| HPA integration | ✅ New | Custom metric (`integration_hub_records_queued`) drives HPA |
| Secret management | ✅ New | Vault + Kubernetes Secret injection (no plaintext in YAML) |
| `POST /flows/{id}/rollback/{revision}` | ✅ New | Revert to a prior revision |
| Helm chart | ✅ New | Single-command cluster deployment (**roadmap extension**) |

### Architecture Diagram — Phase 8 — Full Production System

```mermaid
flowchart TD
    subgraph k8s["Kubernetes Cluster"]
        subgraph control["Control Plane Deployment"]
            cp8["Control Plane Pod(s)\n(HPA)"]
        end
        subgraph workers["Worker StatefulSet"]
            w8a["Worker Pod 1"] & w8b["Worker Pod 2"] & w8c["Worker Pod N"]
        end
        operator["Integration Hub Operator\n(watches FlowDefinition CRDs)"]
        hpa["HPA\n(custom metric: records_queued)"]
    end

    subgraph data["Data Tier"]
        mongo8[("MongoDB\n(configs, DLQ, state)")]
        kafka8[("Kafka")]
        redis8[("Redis")]
    end

    subgraph secrets["Secrets"]
        vault["HashiCorp Vault\n/ k8s Secrets"]
    end

    subgraph obs8["Observability"]
        prometheus8["Prometheus"] --> grafana8["Grafana"]
        tempo8["Tempo"]
    end

    cp8 --> mongo8 & kafka8
    w8a & w8b & w8c --> mongo8 & kafka8 & redis8
    operator -- reconciles --> workers
    hpa --> workers
    vault --> cp8 & workers
    workers --> prometheus8 & tempo8

    style k8s fill:#d4edda,stroke:#28a745
    style data fill:#f8d7da,stroke:#721c24
    style secrets fill:#fff3cd,stroke:#856404
    style obs8 fill:#cce5ff,stroke:#004085
```

### New Capabilities

- Zero-touch Kubernetes deployment via Helm chart
- Instant rollback to any prior flow version via API
- Auto-scaling driven by actual pipeline queue depth
- All credentials injected at runtime; no secrets in YAML/Git

### Technical Enablers Introduced

| Enabler | Library / Pattern |
|---|---|
| Config versioning | `FlowRevision` collection + `POST /flows/{id}/rollback/{rev}` |
| Kubernetes Operator | Java Operator SDK (`io.javaoperatorsdk`) |
| HPA custom metric | Prometheus Adapter → `integration_hub_records_queued` metric |
| Secret management | Vault Agent Injector / K8s `secretKeyRef` |
| Packaging | Helm chart + `values.yaml` |

### Gate Criteria

- [ ] Helm install succeeds on local Kind cluster
- [ ] Rollback restores previous flow and resumes without data loss
- [ ] HPA scales workers up when queue depth > threshold
- [ ] No plaintext credentials in any deployed manifest or log line

---

## Cumulative Capability Matrix

| Capability | Ph 1 | Ph 2 | Ph 3 | Ph 4 | Ph 5 | Ph 6 | Ph 7 | Ph 8 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| File / HTTP / JDBC connectors | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| YAML flow config | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Per-flow metrics | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| REST CRUD APIs | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Lifecycle APIs (`/start`, `/stop`, `/pause`) | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| MongoDB persistence | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Distributed coordination | — | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Kafka + Disruptor | — | — | — | ✅ | ✅ | ✅ | ✅ | ✅ |
| DLQ + retry | — | — | — | — | ✅ | ✅ | ✅ | ✅ |
| Schema validation | — | — | — | — | ✅ | ✅ | ✅ | ✅ |
| Prometheus + OTel tracing | — | — | — | — | — | ✅ | ✅ | ✅ |
| Scriptable transformers | — | — | — | — | — | — | ✅ | ✅ |
| Content-based routing | — | — | — | — | — | — | ✅ | ✅ |
| K8s Operator + HPA | — | — | — | — | — | — | — | ✅ |
| Config versioning + rollback | — | — | — | — | — | — | — | ✅ |

---

## Consolidated Layered Architecture (Cross-Phase View)

```mermaid
flowchart TD
    subgraph user_layer["User Layer"]
        web["Web Admin UI"]
        ops["Ops / SRE Console"]
        api_clients["API Clients / Automation"]
    end

    subgraph app_layer["Application Layer"]
        lb["Ingress / Load Balancer"]
        cp_app["Control Plane Instances"]
        worker_app["Worker Cluster"]
    end

    subgraph service_layer["Service Layer"]
        flow_api["Flow CRUD + Lifecycle APIs"]
        registry["Component Registry"]
        coord["Coordination Services\n(Change Streams / Leader Election / Heartbeats)"]
        pipeline_svc["Pipeline Runtime\n(Source → Transformer → Sink)"]
        obs_svc["Observability Services\n(Metrics / Traces / Logs)"]
    end

    subgraph data_layer["Data Layer"]
        mongo_data[("MongoDB\nconfigs, state, DLQ")]
        kafka_data[("Kafka")]
        redis_data[("Redis")]
        grafana_data[("Grafana/Tempo/Prometheus")]
    end

    subgraph infra_layer["Infrastructure Layer"]
        docker["Docker / Compose"]
        k8s["Kubernetes + HPA + Operator"]
        vault["Vault / Secret Store"]
        ci["CI/CD Pipelines"]
    end

    web --> lb
    ops --> lb
    api_clients --> lb
    lb --> cp_app
    cp_app --> flow_api --> mongo_data
    cp_app --> registry
    cp_app --> coord --> mongo_data
    cp_app --> worker_app
    worker_app --> pipeline_svc --> kafka_data
    pipeline_svc --> redis_data
    worker_app --> obs_svc --> grafana_data
    docker --> cp_app
    docker --> worker_app
    k8s --> cp_app
    k8s --> worker_app
    vault --> cp_app
    vault --> worker_app
    ci --> docker
    ci --> k8s

    style user_layer fill:#cce5ff,stroke:#004085
    style app_layer fill:#d4edda,stroke:#28a745
    style service_layer fill:#fff3cd,stroke:#856404
    style data_layer fill:#f8d7da,stroke:#721c24
    style infra_layer fill:#e2e3e5,stroke:#383d41
```

---

## Technology Stack

- Runtime and Framework: Java 21, Spring Boot 3, Spring Data MongoDB, Spring Web
- Data and Messaging: MongoDB, Kafka, Redis
- Observability: Micrometer, Prometheus, OpenTelemetry, Grafana, Tempo
- Reliability and Governance: JSON Schema validation, retry/backoff patterns, DLQ storage/replay
- Performance and Concurrency: Virtual threads (Project Loom), Disruptor/RingBuffer patterns
- Platform and Operations: Docker/Compose, Kubernetes, HPA, Operator pattern, Vault
- Delivery Tooling: Maven multi-module builds, OpenAPI + Spectral gates, CI workflows

## Technical Value

**High**

Justification:
- Delivers a phased path from single-node MVP to distributed, auto-scaled platform without architectural rewrites
- Aligns operational reliability (DLQ, retry, backpressure, migrations) with performance scaling (parallelism, Kafka, virtual threads)
- Bakes in observability and governance as first-class capabilities, reducing production risk and mean time to recovery
- Maintains roadmap traceability while allowing clearly-labeled roadmap extensions for future-ready architecture

---

## T-Shirt Size Summary

| Phase | Size | Rationale |
|---|---|---|
| 1 — Atomic Core | S | Interfaces + 3 connectors + unit tests; no external infra |
| 2 — Control Plane | M | Spring Boot REST + MongoDB + lifecycle FSM |
| 3 — Distributed Coord | M | Change streams + leader election + heartbeats |
| 4 — High-Performance | L | Disruptor + Kafka + virtual threads + async enrichment |
| 5 — Resilience | M | DLQ + retry + schema validation + backpressure |
| 6 — Observability | S | Micrometer + OTel agent + Grafana dashboards |
| 7 — Intelligence | L | Script sandbox + windowed aggregates + routing |
| 8 — Automation/Ops | XL | K8s Operator + HPA + Vault + Helm + versioning |

**Overall Epic: XL**

---

*Generated from `FEATURES.md` and `ARCHITECTURE.md` — update this document at the start of each phase.*
