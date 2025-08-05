```
@startuml
actor Client
participant "API Gateway" as Gateway
participant "API Service" as Service
participant "Inbox Storage" as Storage

Client -> Gateway: POST /resources\nIdempotency-Key: <key>, Payload: <data>
Gateway -> Service: Forward Request\nIdempotency-Key: <key>, Payload: <data>
Service -> Service: Validate Idempotency-Key
alt Invalid or Missing Key
    Service -> Gateway: 400 Bad Request\n"Missing or invalid idempotency key"
    Gateway -> Client: 400 Bad Request
else Valid Key
    Service -> Storage: Check Idempotency-Key: <key>
    alt Key Exists
        Storage -> Service: Return Stored Record\nStatus: <status>, Response: <data>
        alt Request In Progress
            Service -> Gateway: 409 Conflict\n"Request in progress"
            Gateway -> Client: 409 Conflict
        else Request Completed
            Service -> Gateway: Stored Response\nStatus: <status>, Body: <data>
            Gateway -> Client: Stored Response
        end
    else Key Does Not Exist
        Storage -> Service: Key Not Found
        Service -> Service: Compute Payload Hash
        Service -> Service: Process Request\n(Execute Business Logic)
        Service -> Storage: Store Idempotency-Key: <key>\nPayload Hash, Status, Response
        Storage -> Service: Storage Confirmation
        Service -> Gateway: Response\nStatus: <status>, Body: <data>
        Gateway -> Client: Response
    end
end

@enduml


```