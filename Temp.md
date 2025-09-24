# Common HTTP Status Codes

| Status Code | Name | Description | When to Use |
|-------------|------|-------------|-------------|
| 200 | OK | The request was successful, and the server returned the requested resource. | Use when the client's request is successfully processed (e.g., retrieving data, successful form submission). |
| 201 | Created | The request was successful, and a new resource was created. | Use when a resource is successfully created (e.g., after a POST request to create a user). |
| 204 | No Content | The request was successful, but there is no content to return. | Use for successful requests that don’t need a response body (e.g., DELETE or PATCH with no return data). |
| 400 | Bad Request | The server cannot process the request due to client error (e.g., invalid syntax or parameters). | Use when the client sends malformed or invalid data (e.g., missing required fields in a form). |
| 401 | Unauthorized | The request requires authentication, and the client is not authenticated. | Use when the client needs to log in or provide valid credentials (e.g., missing or invalid token). |
| 403 | Forbidden | The client is authenticated but lacks permission to access the resource. | Use when the client is authenticated but not authorized to perform the action (e.g., accessing restricted data). |
| 404 | Not Found | The requested resource could not be found on the server. | Use when the requested resource doesn’t exist (e.g., invalid URL or deleted record). |
| 429 | Too Many Requests | The client has sent too many requests in a given time frame (rate limiting). | Use when enforcing rate limits to prevent abuse or overloading the server. |
| 500 | Internal Server Error | The server encountered an unexpected error and cannot fulfill the request. | Use for generic server-side errors (e.g., database failure, unhandled exceptions). |
| 502 | Bad Gateway | The server, acting as a gateway, received an invalid response from a downstream server. | Use when a downstream API or service fails or is unreachable (e.g., external API error). |
| 503 | Service Unavailable | The server is temporarily unable to handle the request due to maintenance or overloading. | Use when the server is down for maintenance or temporarily overwhelmed (e.g., database overload). |