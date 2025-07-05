```
@startuml
actor "External System" as ES
participant "Channel" as CH
participant "Routing Engine" as RE
participant "Configuration File" as CF
participant "Target App A" as AppA
participant "Target App B" as AppB
participant "Target App C" as AppC

== Bootstrap Phase ==
RE -> CF: Read Routing Expressions
CF --> RE: Return Routing Rules
RE -> RE: Initialize with Rules

== Message Processing ==
ES -> CH: Send Message
CH -> RE: Forward Message
RE -> RE: Evaluate Message Against Rules

alt Rule matches App A
    RE -> AppA: Route Message
    AppA --> RE: Acknowledge/Response
else Rule matches App B
    RE -> AppB: Route Message
    AppB --> RE: Acknowledge/Response
else Rule matches App C
    RE -> AppC: Route Message
    AppC --> RE: Acknowledge/Response
end alt

RE --> CH: Response (if needed)
CH --> ES: Response (if needed)

@enduml

```