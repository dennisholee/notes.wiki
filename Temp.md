Problem
We need a consistent way to expose operations that do not map cleanly to standard REST semantics (e.g., GET, POST, PUT, DELETE). These might be highly specific actions like "reindex database," "transfer funds," or "validate session state," which resemble Remote Procedure Calls (RPC).
The current lack of guidance results in teams implementing these operations inconsistently (e.g., some use POST /resource/action, others use query parameters on GET), making the API unpredictable and hard to document effectively within the OpenAPI contract.
Background
While our API generally adheres to REST principles, specific functional requirements necessitate RPC-style interactions where the "operation" is more important than the "resource."
This decision addresses how to integrate these necessary deviations into our API standard cleanly, specifically focusing on how the invocation mechanism is defined and captured in the API contract.
Constraints
The chosen solution must leverage features available within the OpenAPI Specification (OAS) 3.x for clear documentation and code generation.
The mechanism should balance REST principles with practicality, favoring clarity over strict ideological purity when needed for non-CRUD operations.
The solution must provide immediate, synchronous responses as per previous constraints.
