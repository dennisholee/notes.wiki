```
@startuml
title Spring Integration JMS Channel with IBM MQ\n(Sequence Diagram)

actor Producer
participant "Spring App\n(Inbound Adapter)" as AppIn
participant "JMS Provider\n(IBM MQ)" as MQ
participant "Spring Integration\nChannel (jmsInputChannel)" as ChannelIn
participant "ServiceActivator\n(MyMessageProcessor)" as Processor
participant "Spring Integration\nChannel (jmsOutputChannel)" as ChannelOut
participant "JMS Provider\n(IBM MQ)" as MQOut
participant "Consumer" as Consumer

== Message Ingestion ==

Producer -> MQ: PUT message on\nMY.INPUT.QUEUE
MQ --> AppIn: Poll (inboundAdapter)

AppIn -> ChannelIn: send(Message)
ChannelIn -> Processor: @ServiceActivator

Processor -> Processor: process(payload)
Processor -> ChannelOut: send(reply)

== Message Egress ==

ChannelOut -> MQOut: JMS outboundAdapter\n→ MY.OUTPUT.QUEUE
MQOut --> Consumer: GET message

note right of Processor
  Business logic runs here.
  Can enrich, transform,
  or route message.
end note

note over AppIn, MQOut
  Uses CachingConnectionFactory\nwith MQQueueConnectionFactory
end note

@enduml
```