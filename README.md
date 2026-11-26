
# End-to-End DevOps Automation & Monitoring

A hands-on DevOps project demonstrating automated CI/CD, Docker containerization, Kubernetes deployment, and monitoring with Prometheus and Grafana.

## Technology Stack

- Git and GitHub
- GitHub Actions (CI/CD)
- Docker and Nginx
- GitHub Container Registry (GHCR)
- Kubernetes (Kind)
- Helm
- Prometheus and Grafana

## Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions
    |-- Validate website
    |-- Build Docker image
    |-- Test running container
    |-- Publish Docker image
    |
    v
GitHub Container Registry
    |
    v
Kubernetes (Kind)
    |-- Deployment (3 replicas)
    |-- ClusterIP Service
    |-- Readiness and liveness probes
    |
    v
Prometheus + Grafana
    |
    v
Kubernetes Monitoring Dashboards
```

## Features

- Automated Docker build and website testing using GitHub Actions
- Docker image publishing to GitHub Container Registry
- Kubernetes deployment with three replicas
- Kubernetes scaling from three to five replicas
- Kubernetes Pod self-healing demonstration
- Rolling update from application Version 1.0 to Version 2.0
- Kubernetes monitoring with Prometheus and Grafana
- CPU, memory, and Pod health dashboards

## CI/CD Workflow

1. Push application changes to GitHub.
2. GitHub Actions validates the website files.
3. GitHub Actions builds the Docker image.
4. The workflow runs the container and tests the website.
5. The image is published to GHCR with latest and commit-SHA tags.
6. Kubernetes is updated manually using the published image.

**Note:** Kubernetes deployment is currently manual. Automated deployment is a future enhancement.

## Kubernetes Commands

```powershell
kubectl apply -f k8s/
kubectl get deployments
kubectl get pods -l app=devops-web
kubectl get services
kubectl port-forward service/devops-web-service 8082:80
```

## Monitoring

Prometheus collects Kubernetes metrics, and Grafana provides dashboards for cluster resources and application Pod health.

## Screenshots
## Project Screenshots

### 1. GitHub Actions CI/CD Pipeline
![GitHub Actions Success](screenshots/github-actions-success.png)

### 2. Kubernetes Deployment
![Kubernetes Deployment](screenshots/kubernetes-deployment.png)

### 3. Grafana Cluster Monitoring
![Grafana Cluster Monitoring](screenshots/grafana-cluster-monitoring.png)

### 4. Grafana Pod Monitoring
![Grafana Pod Monitoring](screenshots/grafana-pod-monitoring.png)
Screenshots of the CI/CD pipeline, Kubernetes deployment, scaling, self-healing, and monitoring will be added here.

## Future Improvements

- Automate Kubernetes deployment
- Add application health and availability alerts
- Practice and document a verified rollback
- Improve deployment version management

## Project Status

Application Version 2.0 deployed successfully to a local Kubernetes Kind cluster.
  