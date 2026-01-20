```
@startuml
title Enterprise Integration Pattern: Kafka Outbound Gateway

autonumber
skinparam ParticipantPadding 20
skinparam BoxPadding 10

box "Enterprise Application" #F8F9FA
    participant "Integration Flow" as Flow
    participant "Outbound Gateway" as Gateway
    participant "Reply Channel" as ReplyChan
end box

box "Kafka Infrastructure" #FFF4E5
    participant "Request Topic" as ReqTopic
    participant "Reply Topic" as RespTopic
end box

participant "External System" as External

== Request Phase ==

Flow -> Gateway : send(Message)
activate Gateway

Gateway -> Gateway : Create Correlation ID
Gateway -> Gateway : Enrich Headers (reply-to, correlation-id)

Gateway -> ReqTopic : Produce Record (Async)
ReqTopic --[#green]> Gateway : Acknowledge (ACK)

== Processing Phase ==

ReqTopic -> External : Consume Request
activate External
External -> External : Execute Business Logic
External -> RespTopic : Produce Response (with Correlation ID)
deactivate External

== Reply Phase ==

Gateway -> RespTopic : Poll/Listen for Response
RespTopic -> Gateway : Receive Record

Gateway -> Gateway : Match Correlation ID
Gateway -> Gateway : Map Kafka Headers to EIP Headers

Gateway -> ReplyChan : send(ResponseMessage)
deactivate Gateway

== Timeout Scenario ==

Gateway -> Gateway : Start Timeout Timer
... (Timer Expires) ...
Gateway -> Flow : throw MessageTimeoutException / Error Channel

@enduml
```