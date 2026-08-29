# Architecture

## Current Stack (Day 26)

- FastAPI app (API + background tasks)
- PostgreSQL DB (persistent storage)
- Redis (message queue / caching for background tasks)
- Prometheus (metrics scraping)
- Grafana (monitoring dashboards)
- Docker Hub registry (image distribution)
- GitHub Container Registry (GHCR)
- GitHub Actions pipeline
- Kubernetes (Kind) cluster
- NGINX Ingress Controller (external routing + TLS)
- Metrics Server (resource metrics for autoscaling)
- Helm (chart packaging & deployment)
- Terraform (local Kubernetes namespace management for Kind, plus AWS placeholder for future cloud resources)
- Kubernetes provider for namespace lifecycle and labels
- cert-manager (certificate management for TLS)
- RBAC (ServiceAccount, Role, RoleBinding for monitoring stack)
