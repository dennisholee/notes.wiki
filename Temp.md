```
%% Add get scope attribute
%% AD group / scope
%% scope to Rules - MongoDB and Cache
sequenceDiagram
    autonumber
    participant Client as CDMS Consumer
    participant AF as <<Http Filter>> <br> AAF
    participant AG as <<System>> <br> Agora
    participant EF as <<Http Filter>> <br> EntitlementFilter : OncePerRequestFilter
    participant MS as <<DOM API>> <br> Organization DOM API : Service
    participant MV as PartyAggregateRepository : MongoRepository
    participant DB as MongoDB : Materialized View
    participant EC as EntitlementChecker : Composite Pattern

    note over MS: AKA Party Orchestration Service

    
    Client->>AF: HTTP Request <br> (Extract CIN from request body or header)
    activate AF
    AF ->> AG: Micro Entitlement Checks
    activate AG
    AG ->> AG: Execute Policy Evaluation
    AG -->> AF: Policy Decision
    deactivate AG
    
    AF ->> EF: Call next filter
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

    EF->>EF: findRule(HttpServletRequest, PartyAggregate) : RuleSet
    note right of EF: Rule set can be either be properties or MongoDB subject to time constraint.
    EF->>EC: isEntitled(PartyAggregate, Request)
    activate EC
    Note over EC: Executes Composable Rules<br/>(e.g., RegionalRule AND ProductRule)
    EC-->>EF: Access Granted/Denied
    deactivate EC

    EF->>AF: 200 OK / 403 Forbidden
    deactivate EF
    AF->>Client: 200 OK / 403 Forbidden
  
    deactivate AF
    
```