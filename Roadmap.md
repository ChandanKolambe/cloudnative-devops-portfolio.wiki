This roadmap outlines the day‑by‑day progress of the CloudNative DevOps Portfolio project.  

---

## Day 1 – FastAPI Basics
- Setup Python 3.12 virtual environment
- Installed FastAPI + Uvicorn
- Created Hello World and echo endpoints
- Verified app running locally

## Day 2 – Dependency Injection & Background Tasks
- Implemented `Depends` for fake DB connection
- Added Background Tasks for async logging
- Verified endpoints `/items/` and `/process/`

## Day 3 – SQLAlchemy ORM & Alembic
- Integrated SQLAlchemy ORM with SQLite
- Defined `User` model
- Added `/users/` endpoint
- Setup Alembic migrations for schema evolution

## Day 4 – PostgreSQL Migration
- Migrated database from SQLite → PostgreSQL
- Applied Alembic migrations to create tables
- Seeded sample users in Postgres
- Verified `/users/` endpoint returns real data

## Day 5 – CRUD APIs with Validation
- Implemented full CRUD APIs for `/users/`
- Added Pydantic validations for name and email
- Error handling with proper HTTP status codes

## Day 6 – Pytest Integration
- Configured test environment (`.env.test`, `pytest.ini`, `conftest.py`)
- Wrote unit tests for User CRUD APIs
- Verified error handling for invalid inputs
- All tests passed successfully

## Day 7 – Prometheus Metrics
- Integrated `prometheus-client` into FastAPI
- Added middleware to track request counts and latency
- Exposed `/metrics` endpoint for Prometheus scraping

## Day 8 – Dockerization
- Created `Dockerfile`, `docker-compose.yml`, `.dockerignore`
- Built and ran containers for FastAPI + PostgreSQL
- Applied Alembic migrations inside containers
- Ran pytest in Docker against test DB
- Verified endpoints via curl and Swagger

## Day 9 – CI/CD Milestone
- Built multi‑stage Dockerfile for optimized images
- Added GitHub Actions pipeline: Docker build, Trivy scan, pytest
- Encountered CI failures (Postgres not available)
- Resolved by skipping DB‑dependent tests in CI
- Pipeline stabilized: Docker build ✅, Trivy scan ✅, pytest ✅

## Day 10 – Monitoring Stack
- Added Prometheus configuration file
- Extended Docker Compose with Prometheus, Grafana, PostgreSQL
- Validated scraping targets and Grafana dashboards
- Tagged release Day 10 – Monitoring Milestone

## Day 11 – Redis Integration & Background Tasks
- Added Redis service to Docker Compose stack
- Integrated FastAPI background tasks with Redis publish/subscribe
- Verified message persistence and retrieval via /send-task and /messages endpoints
- Updated Dockerfile and devcontainer for stability (requirements + service dependencies)

## Day 12 – Docker Packaging & Registry
- Built production-ready multi-stage Docker image inside Codespaces
- Verified `docker run` and `docker compose up` workflows with custom network
- Added non-root user and environment defaults for portability
- Pushed image to Docker Hub (`chandankolambe/cloudnative-devops-portfolio`)

## Day 13 – Git Enhancements & CI Fixes
- Implemented semantic versioning strategy (v0.13.0 release)
- Added branch protection rules (main branch requires passing CI before merge)
- Introduced repo hygiene files (CODEOWNERS, CONTRIBUTING.md, SECURITY.md)
- Integrated GitHub Container Registry (GHCR) alongside Docker Hub for CI/CD pipeline

## Day 14 – Kubernetes Local Deployment
- Installed Minikube and kubectl for local Kubernetes environment
- Created Kubernetes manifests (`deployment.yaml`, `service.yaml`) for FastAPI app and PostgreSQL DB
- Verified pods running and services

## Day 15 – Kubernetes Advanced Services & Monitoring
- Created new Kind cluster (day15-cluster) and verified node/system pod health
- Applied Kubernetes manifests for ConfigMap, Secret, FastAPI Deployment + Service
- Integrated PostgreSQL with PVC for persistent storage and verified DB service readiness
- Added Redis deployment + service, confirmed REDIS_URL environment variable in FastAPI pods
- Deployed Prometheus and Grafana monitoring stack, verified dashboards via port‑forward
- Tested FastAPI endpoints (/users, /send-task, /messages, /health, /metrics) with curl
- Troubleshot secret updates and rollout restarts for FastAPI deployment until pods recovered successfully

## Day 16 – Kubernetes Namespace & RBAC
- Created new Kubernetes namespace (portfolio-ns) to isolate application resources
- Applied Role and RoleBinding manifests to enforce RBAC for FastAPI and Postgres services
- Deployed FastAPI + Postgres into the namespace, confirmed pods and services scoped correctly
- Ensured monitoring stack (Prometheus + Grafana) also deployed under namespace with correct RBAC permissions

## Day 17 – Kubernetes Ingress & TLS
- Deployed NGINX ingress controller to manage external routing into the cluster
- Created TLS secret with self‑signed certificate for FastAPI service
- Applied Ingress resource to expose FastAPI endpoints securely over HTTPS
- Verified Ingress routing and TLS termination with curl -k https://fastapi.local
- Tested FastAPI endpoints (/users, /send-task, /messages, /health, /metrics) via HTTPS
- Troubleshot TLS handshake failures and resolved by routing external port 443 to internal 8443 on ingress controller

## Day 18 – Kubernetes Probes & Resource Limits
- Added liveness and readiness probes to FastAPI deployment for health checks and traffic gating
- Defined CPU/memory requests and limits to ensure resource guarantees and prevent noisy‑neighbor issues
- Applied updated deployment manifests and verified pod restart behavior under simulated failures
- Observed Kubernetes automatically restarting unhealthy pods via liveness probe
- Confirmed readiness probe prevented traffic routing until pods were stable

## Day 19 – Kubernetes Service Types & Networking
- Explored different Kubernetes service types (ClusterIP, NodePort, LoadBalancer) for FastAPI and Postgres
- Configured FastAPI service as NodePort to enable external access from Kind cluster
- Verified service endpoints with kubectl get svc and confirmed NodePort routing
- Tested FastAPI endpoints (/users, /send-task, /messages, /health, /metrics) via NodePort IP:Port mapping
- Validated Postgres service connectivity internally using ClusterIP

## Day 20 – Helm Chart Basics
- Created initial Helm chart (helm/fastapi) for FastAPI application
- Parameterized image repository/tag, replicas, resource requests/limits, and probes in values.yaml
- Added Chart.yaml, values.yaml, and templates for Deployment + Service manifests
- Tested chart installation with helm install fastapi helm/fastapi -n cloudnative-devops
- Verified pods running successfully and health endpoint accessible after install
- Performed upgrade test with helm upgrade fastapi helm/fastapi -n cloudnative-devops to validate chart changes

## Day 21 – Helm Chart Enhancements
- Extended Helm chart to include ConfigMaps and Secrets for application configuration and sensitive data
- Parameterized environment variables (database URL, Redis host, API keys) in values.yaml
- Mounted ConfigMaps and Secrets into FastAPI pods via Helm templates
- Verified pods consumed updated configuration values correctly after helm upgrade
- Confirmed FastAPI endpoints (/users, /send-task, /messages, /health, /metrics) remained functional with injected values

## Day 22 – Observability & Security (Helm Monitoring)
- Migrated Kubernetes manifests fully into Helm charts under root `charts/`
- Deployed Prometheus and Grafana via Helm in `cloudnative-devops` namespace
- Configured RBAC with ServiceAccount, Role, and RoleBinding for monitoring stack
- Automated port‑forwarding for FastAPI (8000), Prometheus (9090), Grafana (3000), and HTTPS ingress (8443)
- Verified Prometheus targets scraping FastAPI `/metrics`

## Day 23 – Kubernetes Storage (PVs, PVCs, StatefulSets)
- Created PersistentVolumes (PVs) and PersistentVolumeClaims (PVCs) to provide durable storage for FastAPI and Postgres
- Implemented StatefulSets for Postgres to ensure stable pod identity and persistent data across restarts
- Tested storage persistence using kubectl delete pod and verified data remained intact after pod recreation
- Validated PVC binding to PVs and confirmed volume mounts inside pods

## Day 24 – Security Hardening (PSS, SecurityContexts & NetworkPolicies)
- Enforced Kubernetes Baseline PodSecurityStandard profile on the namespace via labels to restrict privileged container execution.
- Hardened workloads with strict unprivileged securityContext settings, forcing containers to execute as non-root users and drop ALL capabilities.
- Applied RuntimeDefault seccompProfiles across core application pod specifications to safely filter Linux system calls.
- Resolved PostgreSQL root initialization permission errors (Operation not permitted) under non-root profiles using the custom PGDATA environment variable.
- Implemented a default-deny-ingress NetworkPolicy to establish a zero-trust network posture inside the namespace.
- Configured dedicated allow-ingress NetworkPolicy resources to explicitly authorize path traffic from the Ingress Controller and the FastAPI application layer.
- Streamlined storage architecture by removing conflicting standalone PVC manifests and routing storage explicitly through unique PersistentVolume matching label selectors.
- Validated microsegmentation rules via network scanner pods (unauthorized pods timeout, frontend routes traffic cleanly via 200 OK).

## Day 25 – Terraform Introduction & Infrastructure as Code
- Created the `terraform/` directory with Terraform version and provider constraints.
- Configured the local provider for safe local validation and added an AWS provider placeholder for future cloud infrastructure.
- Ran `terraform init` and committed `.terraform.lock.hcl` for reproducible provider installation.
- Verified Terraform formatting, configuration validation, provider requirements, and a no-change plan.
- Documented Terraform prerequisites, local-versus-AWS scope, commands, and evidence screenshots.
- Fixed the Docker publishing workflow so the image is pushed before the Trivy security scan runs.
- Released the milestone as `v0.26.0`.

## Day 26 – Manage the local namespace
- Configured the Kubernetes Terraform provider for the local KinD cluster.
- Managed the `cloudnative-devops` namespace with Terraform and variable-driven labels.
- Added namespace variables and outputs for kubeconfig, context, name, and labels.
- Updated Codespaces setup to validate, plan, and apply the namespace before Helm deployment.
- Fixed CI by installing Terraform explicitly before validation runs.
- Validated app tests and Terraform configuration together.
- Released the milestone as `v0.27.0`.
