# Kubernetes Deployment

Demonstrates deploying a .NET microservice to Kubernetes with health checks, resource limits, autoscaling, and ConfigMaps/Secrets.

## Features

- Dockerfile with multi-stage build
- Kubernetes Deployment with health probes
- Service and Ingress definitions
- ConfigMap and Secrets for configuration
- Horizontal Pod Autoscaler (HPA)
- Readiness and liveness health checks

## Run Locally

```bash
dotnet run --project src/K8s.SampleApi
```

## Deploy to Kubernetes

```bash
# Build Docker image
docker build -t k8s-sample-api:latest -f src/K8s.SampleApi/Dockerfile .

# Apply K8s manifests
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/ingress.yaml
kubectl apply -f k8s/hpa.yaml
```

## Health Endpoints

| Path | Purpose |
|------|---------|
| /health/live | Liveness probe (is the app alive?) |
| /health/ready | Readiness probe (can it serve traffic?) |
| /health/startup | Startup probe (has it finished initializing?) |
