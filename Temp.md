```
sequenceDiagram
    autonumber
    participant Client as CDMS Consumer
    participant EF as EntitlementFilter : OncePerRequestFilter
    participant MS as Organization DOM API (Party Orchestration Service): Service
    participant MV as PartyAggregateRepository : MongoRepository
    participant DB as MongoDB : Materialized View
    participant EC as EntitlementChecker : Composite Pattern

    Client->>EF: HTTP Request (Header: X-CIN-ID)
    activate EF
    EF->>EF: extractCIN(HttpServletRequest)
    
    EF->>MS: getPartyByCin(cin)
    activate MS
    MS->>MV: findByCin(cin)
    activate MV
    MV->>DB: query { cin: "123" }
    DB-->>MV: PartyAggregate - Party, Relationship, Contact Point (e.g., "UAE")
    MV-->>MS: PartyAggregate
    deactivate MV
    MS-->>EF: PartyAggregate
    deactivate MS

    EF->>EC: isEntitled(PartyAggregate, Request)
    activate EC
    Note over EC: Executes Composable Rules<br/>(e.g., RegionalRule AND ProductRule)
    EC-->>EF: Access Granted/Denied
    deactivate EC

    EF->>Client: 200 OK / 403 Forbidden
    deactivate EF
```