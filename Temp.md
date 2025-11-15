```
@startuml
title JMS Channel - Enterprise Integration Pattern

actor Producer
participant "JMS Provider\n(Broker)" as Broker
participant "Message Channel\n(JMS Queue/Topic)" as Channel
participant Consumer

Producer -> Broker: send(message)
Broker -> Channel: route to channel
Channel --> Broker: acknowledge
note right of Channel
  Point-to-Point (Queue)
  or Publish-Subscribe (Topic)
end note

activate Consumer
Consumer -> Broker: consume(poll/receive)
Broker -> Channel: fetch message
Channel --> Broker: deliver
Broker --> Consumer: message
deactivate Consumer

note over Producer, Consumer
  JMS Channel enables
  asynchronous, reliable
  messaging between
  decoupled systems.
end note

@enduml
```