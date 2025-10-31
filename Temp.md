Score 1: No transactional support

Fire-and-forget API calls
No failure detection or rollback
Failures silently ignored or crash the flow


Score 2: Best-effort with manual cleanup

Sequential calls with try/catch
Manual rollback via code (e.g., delete created resource)
No atomicity; partial state persists on failure


Score 3: Compensating actions (SAGA pattern)

Configurable forward + reverse (compensation) steps
Consumer defines rollback actions per API
No distributed transaction; eventual consistency
Manual trigger on failure


Score 4: Automated transactional orchestration with consumer-defined policies

Declarative config (JSON/YAML) for success/failure paths
Auto-execute compensation on partial failure
Consumer sets: all-or-nothing, continue-on-fail, custom rollback
Idempotency & retry built-in
Audit trail of forward/compensating actions


Score 5: Enterprise-grade ACID-like or distributed transaction orchestration

Full two-phase commit (2PC) or SAGA with coordination engine
Consumer defines transaction boundaries, isolation levels, compensation scripts
Automatic rollback with guaranteed consistency
Timeout, deadlock detection, versioning
Observability: transaction ID, status dashboard, replay
Integration with external TX managers (e.g., XA, DTC)