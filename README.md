# edge-service


Load docker image into local minikube:

```bash
docker save edge-service:latest | minikube -p polar image load -
minikube -p polar image ls | grep edge-service
```