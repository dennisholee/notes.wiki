Entitlement Support Scorecard (1–5)
Ability to perform entitlement checks on incoming requests (e.g., user/role/feature/access control) before allowing execution

Score 1: No entitlement check

All requests execute without validation
No user, role, or permission context
Open to anyone/anything


Score 2: Hard-coded or basic static check

Fixed rule in code (e.g., if api_key == "abc")
Single global allow/deny
No user identity, roles, or dynamic rules
No integration with auth systems


Score 3: Configurable rule-based entitlement

Consumer defines rules (e.g., JSON/YAML): user.role == "admin"
Supports basic identity (JWT, API key, user ID)
Static allow/deny per workflow/step
Manual mapping of roles/permissions


Score 4: Dynamic, policy-driven entitlement with external integration

Declarative policies (e.g., Rego/OPA, CEL, JSON rules)
Integrates with IdP (OAuth2, OIDC, SAML), RBAC/ABAC systems
Context-aware: user, tenant, feature flags, quota, time
Fine-grained: per-step, per-API, per-field access
Audit log of entitlement decisions


Score 5: Enterprise-grade, real-time, adaptive entitlement engine

Centralized policy as code with version control & testing
Real-time sync with PDP (e.g., OPA, Styra, Permify)
Supports complex models: RBAC + ABAC + ReBAC + risk signals
Dynamic scoping: org, project, environment, data classification
Entitlement caching with invalidation (e.g., on role change)
Observability: decision latency, denial rate, policy drift alerts
Fallback & circuit-breaker for PDP downtime