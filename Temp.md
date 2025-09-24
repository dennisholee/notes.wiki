
```
@startuml
!includeurl https://raw.githubusercontent.com/plantuml-stdlib/EIP-PlantUML/main/dist/EIP-PlantUML.puml

actor "Client" as client
participant "Gateway" as gateway
participant "Request Channel" as reqChannel
participant "Scatterer" as scatterer
participant "Service A" as serviceA
participant "Service B" as serviceB
participant "Gatherer" as gatherer
participant "Response Channel" as resChannel

client -> gateway: Request
gateway -> reqChannel: Send Message
reqChannel -> scatterer: Deliver Message
scatterer -> serviceA: Sub-Request A
scatterer -> serviceB: Sub-Request B
serviceA --> gatherer: Response A
serviceB --> gatherer: Response B
gatherer -> resChannel: Aggregated Response
resChannel -> gateway: Deliver Response
gateway -> client: Response

@enduml
```