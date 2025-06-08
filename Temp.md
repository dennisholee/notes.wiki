```

@startuml
actor "Data Orchestration Layer" as DOL
participant "Channel Component" as CC
participant "Routing Engine" as RE
participant "Content and Route Rule Engine" as CRRE
participant "Store and Forward Message Dispatcher" as SFMD
participant "Outbox Store" as OS
participant "Service Discovery" as SD
participant "Security Gateway" as SG
participant "Journal Component" as JC
participant "Tracing Agent" as TA
participant "Target Applications" as TA2
participant "Kafka Topic" as KT

DOL -> CC: Dispatch payload (type: order, country: DE, processName: order-fulfillment)
note right: Payload includes metadata and routingHints
CC -> RE: Forward payload (Kafka or REST)
RE -> CRRE: Delegate for routing decision
CRRE -> SD: Resolve endpoint (e.g., de-retail-fulfillment-service)
SD -> CRRE: Return endpoint details (e.g., 10.0.0.1:8080)
CRRE -> SG: Validate compliance (e.g., GDPR for country: DE)
SG -> CRRE: Return compliance result
CRRE -> RE: Return routing decision (destination: de-retail-fulfillment-service, protocol: HTTP)
RE -> SFMD: Send payload with routing decision
SFMD -> OS: Store payload in Outbox (transactional write)
note right: Outbox Pattern ensures persistence
OS -> SFMD: Confirm storage
SFMD -> CC: Attempt dispatch (HTTP)
CC -> TA2: Deliver to de-retail-fulfillment-service (HTTP)
TA2 --> CC: Failure (e.g., 503 Service Unavailable)
CC --> SFMD: Return failure
SFMD -> JC: Log failure event
SFMD -> TA: Send trace/metric (dispatch_failure)
SFMD -> SFMD: Schedule retry (exponential backoff, attempt 1)
note right: Retry Mechanism with max 3 attempts
SFMD -> SD: Check endpoint health
SD -> SFMD: Return health status (healthy)
SFMD -> CC: Retry dispatch (HTTP)
CC -> TA2: Deliver to de-retail-fulfillment-service (HTTP)
TA2 -> CC: Success
CC -> SFMD: Return success
SFMD -> OS: Mark payload as dispatched in Outbox
OS -> SFMD: Confirm update
SFMD -> JC: Log success event
SFMD -> TA: Send trace/metric (dispatch_success)
alt Alternative Protocol is Kafka
  SFMD -> CC: Dispatch to Kafka topic (e.g., de-retail-fulfillment)
  CC -> KT: Publish payload
  KT -> JC: Log publication outcome
end alt
@enduml

```