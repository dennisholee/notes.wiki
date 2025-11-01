Score 1: No caching support

Results never cached
Every execution re-fetches or re-computes
No configuration options


Score 2: Hard-coded or basic in-memory caching

Fixed cache (e.g., global variable, in-process memory)
No TTL, no eviction policy
Same result for all users/runs until restart
No invalidation control


Score 3: Configurable per-step caching with basic controls

Consumer sets: cache key, TTL (e.g., 5m, 1h)
Local or shared in-memory store
Manual cache invalidation (e.g., via trigger)
Supports basic scope: per-user or global


Score 4: Advanced, requirement-driven caching with multiple backends

Declarative config: cache key (JSONPath/template), TTL, scope (user/session/global)
Supports multiple backends: Redis, Memcached, in-memory, file
Conditional caching (e.g., cache only on 200, skip on error)
Auto-invalidation via events or webhooks
Cache hit/miss metrics


Score 5: Enterprise-grade, policy-driven, observable caching

Full cache policy engine: sliding/absolute TTL, max size, priority
Dynamic key generation + fingerprinting (e.g., hash of input + auth)
Cache warming, pre-fetch, versioning
Distributed consistency (e.g., cache stampede protection)
Integration with external systems (CDN, message bus for invalidation)
Dashboard: hit ratio, latency savings, purge API, audit log