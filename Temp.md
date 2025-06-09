```

@startuml
actor "Data Orchestration Layer" as DOL
actor "Operations Team" as OT
participant "Channel Component" as CC
participant "Inbox Processor" as IP
participant "Inbox Store" as IS
participant "Routing Engine" as RE
participant "Content and Route Rule Engine" as CRRE
participant "Configuration Manager" as CM
participant "Rule Store" as RS
participant "Schema Registry" as SR
participant "Service Discovery" as SD
participant "Security Gateway" as SG
participant "Journal Component" as JC
participant "Tracing Agent" as TA
participant "New Target Application" as NTA

OT -> CM: Register new service (us-retail-payment-service)
note right: Specify endpoint, schema, policies
CM -> SD: Register endpoint (us-retail-payment-service, US cluster)
SD -> CM: Confirm registration
CM -> SR: Update schema for type: payment
SR -> CM: Confirm schema update
CM -> RS: Add routing rule (type: payment, country: US to us-retail-payment-service)
RS -> CM: Confirm rule update
CM -> SG: Update security policies (e.g., PCI DSS)
SG -> CM: Confirm policy update
CM -> JC: Log configuration change
CM -> TA: Send trace/metric (integration_config_time)
DOL -> CC: Send request (type: payment, country: US, processName: payment-processing)
note right: Payload includes metadata and routingHints
CC -> IP: Forward request
IP -> IS: Check for duplicate (payloadId)
IS -> IP: Return duplicate status (not found)
IP -> IS: Store request in Inbox (transactional write)
note right: Inbox Pattern ensures idempotency
IS -> IP: Confirm storage
IP -> TA: Log storage metric (inbox_store_latency)
IP -> RE: Forward request to US cluster Routing Engine
note right: Cluster selected via routingHints.region: US
RE -> SR: Validate payload against schema
SR -> RE: Return validation result (valid)
RE -> CRRE: Delegate for routing decision
CRRE -> RS: Fetch routing rule for type: payment, country: US
RS -> CRRE: Return rule (us-retail-payment-service, HTTP)
CRRE -> SD: Resolve endpoint (us-retail-payment-service)
SD -> CRRE: Return endpoint details (e.g., 10.0.0.2:8080, US cluster)
CRRE -> SG: Validate compliance (e.g., PCI DSS for processName: payment-processing)
SG -> CRRE: Return compliance result (approved)
CRRE -> RE: Return routing decision (destination: us-retail-payment-service, protocol: HTTP)
RE -> CC: Dispatch request to new service
CC -> NTA: Deliver request to us-retail-payment-service (HTTP)
NTA -> CC: Return success (200 OK)
CC -> RE: Confirm delivery
RE -> JC: Log routing and delivery outcome
RE -> TA: Send trace/metric (routing_latency_by_cluster)
JC -> IP: Provide feedback (e.g., processing outcome)
IP -> IS: Mark request as processed in Inbox
IS -> IP: Confirm update
IP -> TA: Log completion metric (inbox_process_latency)

@enduml


```