```

@startuml
actor "Data Orchestration Layer" as DOL
participant "Channel Component" as CC
participant "Routing Engine" as RE
participant "Content and Dynamic Routing Component" as CDRC
participant "Schema Registry" as SR
participant "Rule Store" as RS
participant "Service Discovery" as SD
participant "Journal Component" as JC
participant "Tracing Agent" as TA
participant "Target Applications" as TA2
participant "Kafka Topic" as KT

DOL -> CC: Dispatch payload (type: order, country: DE, lineOfBusiness: retail, processName: order-fulfillment)
note right: Payload includes metadata and data
CC -> RE: Forward payload (Kafka or REST)
note right: Channel Component validates basic format
RE -> SR: Validate payload against enterprise data model schema
SR -> RE: Return validation result (valid)
note right: Schema ensures country, lineOfBusiness, processName compliance
RE -> CDRC: Delegate for dynamic routing
CDRC -> RS: Search for route in database
note right: Query rules for type: order, country: DE, processName: order-fulfillment
RS -> CDRC: Return rule (e.g., route to de-retail-fulfillment-service via HTTP)
CDRC -> SD: Resolve endpoint (de-retail-fulfillment-service)
SD -> CDRC: Return endpoint details (e.g., 10.0.0.1:8080, health: OK)
CDRC -> CDRC: Evaluate rule and select route (HTTP or Kafka)
note right: Based on rule, selects HTTP for de-retail-fulfillment-service
CDRC -> JC: Log routing decision
CDRC -> TA: Send trace/metric (routing_latency_by_process_name)
CDRC -> RE: Return routing decision (destination: de-retail-fulfillment-service, protocol: HTTP)
RE -> CC: Dispatch payload with routing decision
alt Protocol is HTTP
  CC -> TA2: Deliver payload to de-retail-fulfillment-service (HTTP)
  TA2 -> JC: Log delivery outcome (success/failure)
else Protocol is Kafka
  CC -> KT: Publish payload to Kafka topic (e.g., de-retail-fulfillment)
  KT -> JC: Log publication outcome
end alt
JC -> CDRC: Provide feedback (e.g., delivery latency)
CDRC -> RS: Update rule weights (if needed)
CDRC -> TA: Log feedback metric

@enduml

```