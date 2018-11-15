Configuration is based on NodeJS application.

1. Configure 'app.yaml' similar to below:
```
runtime: nodejs
env: flex

manual_scaling:
  instances: 1
resources:
  cpu: 1
  memory_gb: 0.5
  disk_size_gb: 10

endpoints_api_service:
  name: bookself-project-211503.appspot.com
  rollout_strategy: managed
```

2. Define API definition (based on OpenAPI standards)
```
swagger: "2.0"
info:
  description: "A simple Google Cloud Endpoints API example."
  title: "Mobile App PoC"
  version: "1.0.0"
paths: 
  /api:
    get:
      summary: Hello world message 
      responses:
        "200":
          description: OK
      operationId: get_api
      security:
        - api_key: []
#        - firebase: []

host: "bookself-project-211503.appspot.com"

securityDefinitions:
  api_key:
    type: "apiKey"
    name: "key"
    in: "query"
    
```

3. Register API endpoint
`gcloud endpoints services deploy openapi-appengine.yaml`

4. Generate API key
![](https://github.com/dennisholee/notes/blob/master/Register%20API%20Key.png)
Set API restrictions by selecting project name

5. Query API with API key
![](https://github.com/dennisholee/notes/blob/master/API%20query%20with%20API%20Key.png)