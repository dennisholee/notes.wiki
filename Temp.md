```

@startuml
actor "Data Orchestration Layer" as DOL
participant "Channel Component" as CC
participant "Inbox Processor" as IP
participant "Inbox Store" as IS
participant "Routing Engine" as RE
participant "Content and Route Rule Engine" as CRRE
participant "Journal Component" as JC
participant "Tracing Agent" as TA
participant "Service Discovery" as SD
participant "Security Gateway" as SG

DOL -> CC: Send request (type: order, country: DE, processName: order-fulfillment, payloadId)
note right: Payload includes metadata and routingHints
CC -> IP: Forward request
note right: Channel Component validates basic format
IP -> IS: Check for duplicate (payloadId)
IS -> IP: Return duplicate status (not found)
IP -> IS: Store request in Inbox (transactional write)
note right: Inbox Pattern ensures idempotency, resiliency
IS -> IP: Confirm storage
IP -> TA: Log storage metric (inbox_store_latency)
IP -> RE: Forward request to Routing Engine
note right: At-most-once delivery ensured
RE -> IS: Validate schema (optional)
IS -> RE: Return schema validation result
RE -> CRRE: Delegate for routing decision
CRRE -> SD: Resolve endpoint (e.g., de-retail-fulfillment-service)
SD -> CRRE: Return endpoint details (e.g., 10.0.0.1:8080)
CRRE -> SG: Validate compliance (e.g., GDPR for country: DE)
SG -> CRRE: Return compliance result
CRRE -> RE: Return routing decision (destination: de-retail-fulfillment-service, protocol: HTTP)
RE -> JC: Log routing decision
RE -> TA: Send trace/metric (routing_latency)
RE -> CC: Dispatch routed request
CC -> DOL: Acknowledge successful processing
note right: Optional acknowledgment to Orchestration Layer
JC -> IP: Provide feedback (e.g., processing outcome)
IP -> IS: Mark request as processed in Inbox
IS -> IP: Confirm update
IP -> TA: Log completion metric (inbox_process_latency)

alt Duplicate request detected
  IP -> IS: Check for duplicate (payloadId)
  IS -> IP: Return duplicate status (found)
  IP -> CC: Reject request (idempotent response)
  CC -> DOL: Return duplicate acknowledgment
end alt

@enduml

```