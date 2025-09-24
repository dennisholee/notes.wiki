Overview
The REST API Content Enricher pattern, part of Enterprise Integration Patterns, enhances messages with additional data to meet the needs of downstream processing. In this sequence diagram, a REST Client sends an HTTP request to a REST API Gateway, which forwards the message through a Request Channel to a Content Enricher. The enricher retrieves supplementary data from an External Resource, appends it to the original message, and sends the enriched message to a Backend Service. The service processes the message and returns a response via a Response Channel, which the gateway converts into an HTTP response for the client. This pattern ensures that messages are augmented with necessary context or data before processing, enabling seamless integration between REST-based clients and internal systems.
Description
The sequence diagram illustrates the flow of the REST API Content Enricher pattern as follows:

REST Client initiates an HTTP request to the REST API Gateway.
The REST API Gateway translates the request into a message and sends it to the Request Channel.
The Request Channel delivers the message to the Content Enricher.
The Content Enricher queries an External Resource to fetch additional data required to enhance the message.
The External Resource returns the requested data to the Content Enricher.
The Content Enricher appends the additional data to the original message and forwards the enriched message to the Backend Service.
The Backend Service processes the enriched message and sends a response to the Response Channel.
The Response Channel delivers the response to the REST API Gateway.
The REST API Gateway converts the response into an HTTP response and sends it back to the REST Client.

This pattern is critical for scenarios where the initial message lacks sufficient data for processing, ensuring the Backend Service receives a complete and enriched message for accurate handling.
```
@startuml
!includeurl https://raw.githubusercontent.com/plantuml-stdlib/EIP-PlantUML/main/dist/EIP-PlantUML.puml

actor "REST Client" as client
participant "REST API Gateway" as gateway
participant "Request Channel" as reqChannel
participant "Content Enricher" as enricher
participant "External Resource" as resource
participant "Response Channel" as resChannel
participant "Backend Service" as backend

client -> gateway: HTTP Request
gateway -> reqChannel: Send Message
reqChannel -> enricher: Deliver Message
enricher -> resource: Fetch Additional Data
resource --> enricher: Return Data
enricher -> backend: Enriched Message
backend -> resChannel: Send Response
resChannel -> gateway: Deliver Response
gateway -> client: HTTP Response

@enduml
```