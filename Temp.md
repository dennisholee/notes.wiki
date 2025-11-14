```
# =============================================================================
# SERVICE LIFECYCLE
# =============================================================================
I_SVC_START_SERVICE=[I_SVC_START_SERVICE] Service {0} starting on port {1}
I_SVC_STOP_SERVICE=[I_SVC_STOP_SERVICE] Service {0} shutting down gracefully
I_SVC_HEALTHY=[I_SVC_HEALTHY] Health check passed for service {0}
W_SVC_UNHEALTHY=[W_SVC_UNHEALTHY] Health check failed for {0}: {1}
E_SVC_STARTUP_FAILED=[E_SVC_STARTUP_FAILED] Failed to start service {0}: {1}

# =============================================================================
# HTTP / API
# =============================================================================
I_HTTP_INCOMING_REQUEST=[I_HTTP_INCOMING_REQUEST] Received {0} request to {1} from {2}
I_HTTP_OUTGOING_CALL=[I_HTTP_OUTGOING_CALL] Calling external service {0} at {1}
I_HTTP_RESPONSE_SENT=[I_HTTP_RESPONSE_SENT] Sent {0} response for {1} in {2}ms
W_HTTP_SLOW_REQUEST=[W_HTTP_SLOW_REQUEST] {0} request to {1} took {2}ms
W_HTTP_CLIENT_TIMEOUT=[W_HTTP_CLIENT_TIMEOUT] Timeout calling {0} after {1}ms
E_HTTP_CLIENT_ERROR=[E_HTTP_CLIENT_ERROR] External call to {0} failed with status {1}: {2}
E_HTTP_INVALID_INPUT=[E_HTTP_INVALID_INPUT] Invalid request input for {0}: {1}

# =============================================================================
# AUTHENTICATION & AUTHORIZATION
# =============================================================================
I_AUTH_LOGIN_SUCCESS=[I_AUTH_LOGIN_SUCCESS] User {0} logged in successfully from {1}
I_AUTH_TOKEN_ISSUED=[I_AUTH_TOKEN_ISSUED] JWT issued for user {0}, expires in {1} minutes
W_AUTH_LOGIN_FAILED=[W_AUTH_LOGIN_FAILED] Failed login attempt for user {0} from {1}
W_AUTH_TOKEN_EXPIRED=[W_AUTH_TOKEN_EXPIRED] Expired token rejected for user {0}
E_AUTH_UNAUTHORIZED=[E_AUTH_UNAUTHORIZED] Unauthorized access attempt to {0} by {1}
E_AUTH_INVALID_TOKEN=[E_AUTH_INVALID_TOKEN] Invalid JWT token: {0}

# =============================================================================
# DATABASE
# =============================================================================
I_DB_CONNECT_SUCCESS=[I_DB_CONNECT_SUCCESS] Connected to database {0} at {1}
I_DB_QUERY_EXEC=[I_DB_QUERY_EXEC] Executed query [{0}] in {1}ms
W_DB_SLOW_QUERY=[W_DB_SLOW_QUERY] Query took {1}ms: {0}
W_DB_RECONNECT=[W_DB_RECONNECT] Reconnecting to database {0} after failure
E_DB_CONNECT_FAIL=[E_DB_CONNECT_FAIL] Failed to connect to database {0}: {1}
E_DB_QUERY_FAIL=[E_DB_QUERY_FAIL] Database query failed: {0} | Error: {1}

# =============================================================================
```