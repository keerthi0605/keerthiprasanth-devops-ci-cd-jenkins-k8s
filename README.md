# CI/CD to Kubernetes with Jenkins + Helm

This repo demonstrates a production-style CI/CD pipeline:
- Jenkins builds a Docker image
- Pushes to a container registry
- Deploys to **EKS** using **Helm** with **RollingUpdate**

## Pipeline
1. Build → Test → Dockerize
2. Push image to registry (ECR/DockerHub)
3. Helm upgrade to EKS

## Quickstart
```bash
# 1) Build and run locally
docker build -t demo-app:local ./docker
docker run -p 8080:8080 demo-app:local

# 2) Helm deploy (example)
helm upgrade --install demo-app ./helm -n demo --create-namespace   --set image.repository=YOUR_REPO/demo-app   --set image.tag=1.0.0
```

## Stack
Jenkins, Docker, Helm, Kubernetes (EKS), Python (Flask)
