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

```
ID,Component,Type,Description,Key Acceptance Criteria,Response/Error
FR-01,EntitlementFilter,Functional,Extract CIN from X-CIN-ID header,• Valid CIN extracted unchanged<br>• Missing header → reject<br>• Empty/invalid format → reject,400 MISSING_CIN_HEADER<br>400 INVALID_CIN_FORMAT
FR-02,PartyAggregateRepository,Functional,Retrieve hydrated PartyAggregate by CIN from materialized view,• Returns full aggregate (Party+Relationships+Contacts) in ≤50ms P95<br>• Missing CIN → empty Optional (no exception)<br>• DB failure → circuit breaker after 3 failures,503 on DB failure (fail-fast)
FR-03,EntitlementChecker,Functional,Evaluate composable rules (AND/OR) via Composite Pattern,• RegionalRule AND ProductRule grants/denies correctly<br>• New rules pluggable without core changes<br>• Denials include specific reason codes,200 OK<br>403 REGION_MISMATCH<br>403 PRODUCT_NOT_ENTITLED
FR-04,EntitlementFilter,Functional,Enforce decisions as OncePerRequestFilter before controller logic,• Granted requests proceed downstream<br>• Denied requests terminate filter chain immediately<br>• Executes exactly once per request (all dispatch types),403 blocks controller execution
SR-01,PartyAggregateRepository,Security,Prevent NoSQL injection via CIN sanitization,"• Malicious payloads (e.g., "$where) treated as literals<br>• Special characters handled safely without error leakage,400 on detected injection attempts
SR-02,EntitlementFilter,Security,Audit entitlement decisions without PII exposure,"• Logs: timestamp, CIN hash (SHA-256), endpoint, decision, correlation ID"<br>"• 403 responses show generic ""Access Denied"" (no rule details)",Structured audit logs emitted
PR-01,Data Pipeline,Performance,Materialized view freshness ≤5 minutes,• Entitlement reflects source changes within 5m SLA<br>• >5m staleness triggers alert,Alert on >5m data lag
PR-02,EntitlementFilter,Performance,Filter adds ≤25ms P95 latency at ≤1000 RPS,• Baseline + entitlement ≤65ms P95 at 500 RPS<br>• Circuit breaker activates within 5ms on DB failure,Latency metrics emitted to Prometheus
OR-01,EntitlementFilter,Observability,Emit decision metrics and alerts,• "entitlement_decisions_total{result, endpoint}" to Prometheus<br>• Alert on >5% 403 rate per endpoint (5m window),PagerDuty alert on denial spikes
DR-01,MongoDB,Data,PartyAggregate contains required entitlement fields,• Schema validation: cin", "region", "entitledProducts[]", "isActive<br>• Missing region → deny + alert to data team,403 INCOMPLETE_PARTY_DATA%
```