# API Response Field Control Design Decision

## Status
Proposed

## Context
As a REST API governance lead, we need to determine the optimal placement for a field that controls which data is included in API responses (e.g., field selection or partial response control). This decision impacts API usability, performance, cacheability, and adherence to REST principles. The options considered are query parameters, request body, headers, and path parameters.

## Decision
The field controlling what data should be included in the response (e.g., `fields` for selecting specific attributes) will be placed in the **query parameter** of the REST API request.

**Example**:

GET /api/users?fields=id,name,email


## Consequences
- **Pros**:
  - Aligns with REST conventions for GET requests, enhancing interoperability and adherence to standards.
  - Query parameters are visible in URLs, improving discoverability and ease of testing with standard tools (e.g., browsers, Postman).
  - Supports HTTP caching mechanisms, as query parameters are part of the cache key, improving performance with CDNs and proxies.
  - Allows flexible and dynamic field selection without altering the resource path or requiring API versioning.
  - Widely supported by HTTP clients, frameworks, and API gateways, ensuring broad compatibility.
  - Simplifies client-side implementation, as query parameters are straightforward to append and modify.
  - Enables easy documentation in API specifications (e.g., OpenAPI/Swagger) with clear examples.
- **Cons**:
  - Requires validation and sanitization to prevent injection attacks or unauthorized data exposure.
  - May increase URL length for complex field selections, potentially hitting URL length limits in some systems (e.g., 2000 characters in some browsers).
  - Overuse of query parameters can make URLs less readable if multiple parameters are combined.
  - May require additional server-side logic to parse and process field selections efficiently.

## Alternatives Considered
The following table compares the options for placing the field control:

| **Option**         | **Description**                                                                 | **Pros**                                                                                                           | **Cons**                                                                                                           | **Example**                                                                 |
|--------------------|--------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| **Query Parameter**| Field selection specified in the URL query string.                              | - Aligns with REST conventions for GET requests.<br>- Highly discoverable and testable.<br>- Cacheable by default.<br>- Flexible and dynamic.<br>- Broadly supported by tools.<br>- Easy to document and implement.<br>- Supports pagination and filtering synergy. | - Requires input validation for security.<br>- Long URLs for complex selections.<br>- Can clutter URLs with multiple parameters.<br>- Potential performance overhead for complex parsing. | `GET /api/users?fields=id,name,email`                                       |
| **Request Body**   | Field selection specified in the request body (typically for POST/PUT).        | - Suitable for complex or nested field selections.<br>- Supports expressive, GraphQL-like queries.<br>- Keeps URLs clean.<br>- Can handle large field lists without URL length issues.<br>- Allows structured data formats (e.g., JSON). | - Not suitable for GET requests (REST convention discourages bodies in GET).<br>- Reduces cacheability.<br>- Increases complexity for clients and servers.<br>- Less discoverable than URLs.<br>- May require additional content type handling. | `POST /api/users`<br>`{ "fields": ["id", "name", "email"] }`               |
| **Header**         | Field selection specified in a custom HTTP header.                              | - Keeps URLs clean and focused on resource.<br>- Useful for metadata or non-standard controls.<br>- Can be combined with other headers for additional control.<br>- Avoids URL length limitations.<br>- Potentially less intrusive for resource paths. | - Less discoverable; headers are not visible in URLs.<br>- Harder to test/debug without specialized tools.<br>- Not typical for response shaping.<br>- May not be included in cache keys.<br>- Requires custom header parsing logic.<br>- Less intuitive for developers. | `GET /api/users`<br>`X-Fields: id,name,email`                              |
| **Path Parameter** | Field selection embedded in the resource path.                                 | - Explicit and clean for predefined resource representations.<br>- Can be intuitive for static field sets.<br>- Avoids query parameter clutter.<br>- Cacheable as part of the URL.<br>- Simple for fixed or limited field selections. | - Less flexible for dynamic field selection.<br>- Pollutes resource path, potentially confusing resource hierarchy.<br>- Requires URL redesign for new fields.<br>- Not suitable for optional or complex selections.<br>- May lead to versioning issues.<br>- Can complicate routing logic. | `GET /api/users/fields/id,name,email`                                      |

## Rationale
- **REST Best Practices**: Query parameters are the standard for optional filtering in GET requests, aligning with conventions like JSON:API and widely adopted APIs.
- **Discoverability**: Visible in URLs, making them easy to test, debug, and share.
- **Cacheability**: Query parameters are included in cache keys, enabling efficient caching with HTTP infrastructure.
- **Flexibility**: Supports dynamic field selection without structural changes to the API.
- **Interoperability**: Broadly supported across HTTP clients, frameworks, and API gateways.
- **Simplicity**: Query parameters are straightforward for developers to implement and maintain.

## Implementation Notes
- **Standardization**: Use a consistent query parameter name (e.g., `fields`) and document it in the API specification (e.g., OpenAPI/Swagger).
- **Security**: Validate and sanitize inputs to prevent injection or unauthorized data exposure (e.g., restrict to a predefined set of fields).
- **Performance**: Optimize backend queries for partial responses to minimize database and processing overhead.
- **Versioning**: Clearly document field selection behavior to avoid breaking changes; consider versioning for significant response structure changes.
- **Length Limits**: Monitor and test for URL length limitations in clients and proxies; provide fallback mechanisms if needed (e.g., request body for POST).

## Date
2025-09-20