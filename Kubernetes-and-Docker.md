Docker## 
**Build Docker Image**
`docker build -t .`

**List Docker images**
`docker images`

**Publish Docker image**
`docker push`

Kubernetes##
**Deploy Docker image**
`kubectl run hello-web --image=gcr.io/${PROJECT_ID}/hello-app:v1 --port 8080`

**Docker instance**
`kubectl get pods`