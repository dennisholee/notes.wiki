```
@startuml
actor Client
participant "Message Channel\n(API Gateway)" as Gateway
participant "Message Filter\n(API Service)" as Filter
participant "Content-Based Router\n(API Service)" as Router
participant "Message Store\n(Inbox Storage)" as Storage
participant "Business Logic\n(Processor)" as Processor

Client -> Gateway: Message: POST /resources\nIdempotency-Key: <key>, Payload: <data>
Gateway -> Filter: Forward Message\nIdempotency-Key: <key>, Payload: <data>
Filter -> Filter: Apply Filter\nValidate Idempotency-Key
alt Invalid or Missing Key
    Filter -> Gateway: Return Message\n400 Bad Request: "Invalid or missing idempotency key"
    Gateway -> Client: 400 Bad Request
else Valid Key
    Filter -> Router: Forward Valid Message\nIdempotency-Key: <key>, Payload: <data>
    Router -> Storage: Query Message Store\nIdempotency-Key: <key>
    alt Key Exists in Message Store
        Storage -> Router: Return Stored Message\nStatus: <status>, Response: <data>
        alt Message In Progress
            Router -> Gateway: Return Message\n409 Conflict: "Request in progress"
            Gateway -> Client: 409 Conflict
        else Message Completed
            Router -> Gateway: Return Stored Message\nStatus: <status>, Body: <data>
            Gateway -> Client: Stored Response
        end
    else Key Does Not Exist
        Storage -> Router: Key Not Found
        Router -> Processor: Route Message to Processor\nPayload: <data>
        Processor -> Processor: Compute Payload Hash
        Processor -> Processor: Execute Business Logic
        Processor -> Storage: Store Message\nIdempotency-Key: <key>, Payload Hash, Status, Response
        Storage -> Processor: Confirm Storage
        Processor -> Router: Processed Message\nStatus: <status>, Body: <data>
        Router -> Gateway: Forward Message\nStatus: <status>, Body: <data>
        Gateway -> Client: Response
    end
end

@enduml


```