🛠️ Day 10 – Troubleshooting Logs
---------------------------------

### 1\. Prometheus Scraping Failure

**Log Snippet:**

Code

```
level=error msg="Error scraping target" err="connection refused"
```

**Cause:** Prometheus prometheus.yml did not include FastAPI service correctly.

**Resolution:** Updated scrape config:
```
scrape_configs:
    - job_name: 'fastapi'
      static_configs:
        - targets: ['web:8000']
```

**Validation:** Prometheus targets page showed UP.

### 2\. Grafana Panels Empty

**Log Snippet:**
```
query_result: no data points found
```

**Cause:** Prometheus datasource not configured in Grafana.

**Resolution:** Added Prometheus datasource in Grafana UI → created panels with queries (http\_requests\_total).

**Validation:** After hitting /users/ endpoint, panels updated.

### 3\. DB Regression Check

**Log Snippet:**
```
psql: INSERT INTO users VALUES (1,'testuser');
```

**Cause:** Needed to confirm DB + monitoring integration.

**Resolution:** Inserted test user into Postgres, verified via FastAPI endpoint.

**Validation:** Prometheus metrics incremented (http\_requests\_total).

### 4\. Pytest Environment Mismatch

**Log Snippet:**
```
pytest: error - APP_ENV not set
```

**Cause:** .env.test not loaded inside Docker.

**Resolution:** Added to pytest.ini:
```
[pytest]
  env_files =
      .env.test
```

**Validation:** Tests ran successfully inside container.

### 5\. CI Pipeline DB Failures

**Log Snippet:**
```
OperationalError: could not connect to server: Connection refused
```

**Cause:** GitHub Actions runner had no Postgres service.

**Resolution:** Used APP\_ENV=ci flag to skip DB‑dependent tests.

**Validation:** CI pipeline passed with green check.

### 6\. README Clutter

**Observation:** README overloaded with logs/screenshots.

**Resolution:** Moved detailed evidence into Wiki. README kept concise with badges + roadmap.

**Validation:** README recruiter‑friendly, Wiki evidence‑heavy.

### 7\. Accidental PR Workflow

**Log Snippet:**

Code

```
Merge pull request #7 from feature/day10-monitoring into main
```

**Cause:** PR raised directly to main instead of dev.

**Resolution:** Reset main back to Day 9 tag (git reset --hard b7e21d4 + force push). Re‑merged feature → dev → main.

**Validation:** Git history aligned with milestone flow.

---

# 🛠️ Day 11 – Troubleshooting Logs

### 1. Codespaces Port 8000 Private
**Log Snippet:**
```bash
curl -i -X POST "https://<codespace-id>-8000.app.github.dev/send-task/?msg=hello"
HTTP/1.1 401 Unauthorized
```

![Docker redis endpoint 401 error](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2011%20redis%20test%20endpoints%20fail.jpg)

**Cause:** In GitHub Codespaces, port 8000 was marked **Private** by default, so external requests through the `app.github.dev` tunnel failed.

**Resolution:**
- Opened **Ports tab** in Codespaces.
- Changed port 8000 visibility from **Private → Public**.
- Alternatively, updated `.devcontainer/devcontainer.json` with:
  ```json
  "portsAttributes": {
    "8000": { "label": "FastAPI", "visibility": "public" }
  }
  ```
- Rebuilt container to apply settings.

![private to public port](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2011%20port%20public.png)

**Validation:**
- Curl requests to `https://<codespace-id>-8000.app.github.dev/send-task/?msg=hello` returned JSON success:
  ```json
  {"status":"queued","message":"hello"}
  ```
- `/messages/` endpoint showed persisted Redis messages.
---

# 🛠️ Day 12 – Troubleshooting Logs

## 1. Initial DB Connection Error
**Command:**
```bash
docker run -d -p 8000:8000 \
  chandankolambe/fastapi-app:day12
docker logs <web-container-id>
```
**Log Snippet:**
```sql
sqlalchemy.exc.OperationalError: could not translate host name "db" to address: Name or service not known
```
**Cause:** The web container could not resolve hostname `db` because both were running without a shared network.

![Docker logs db error](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2012%20Docker%20logs%20db%20error%201.png)
![Docker logs db error](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2012%20Docker%20logs%20db%20error%202.png)
---

## 2. Network Created but Misconfigured
**Command:**
```bash
docker run -d --name db \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=portfolio_db \
  postgres:15
docker network create mynet
docker run -d --name web --network=mynet -p 8000:8000 \
  -e DATABASE_URL=postgresql://postgres:postgres@db:5432/portfolio_db \
  chandankolambe/fastapi-app:day12
```
**Log Snippet:**
```plaintext
OperationalError: could not translate host name "db"
```
**Cause:** Only the web container was attached to `mynet`. The db container was still on the default bridge network, so hostname resolution failed.

![Docker Network db error](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2012%20docker%20network%20db%20error%201.png)
![Docker Network db error](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2012%20docker%20network%20db%20error%202.png)
---

## 3. Fix: Remove and Re‑Add Containers to Network
**Command:**
```bash
docker rm -f web db
docker network create mynet   # already existed, error ignored
docker run -d --name db --network=mynet \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=portfolio_db \
  postgres:15
docker run -d --name web --network=mynet -p 8000:8000 \
  -e DATABASE_URL=postgresql://postgres:postgres@db:5432/portfolio_db \
  chandankolambe/fastapi-app:day12
docker logs <web-container-id>
```
**Log Snippet:**
```plaintext
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000
```
'test' commands:
```
curl localhost:8000/health
{"status":"ok"}
curl -X POST localhost:8000/users/ -H "Content-Type: application/json" \   -d '{"name":"Test","email":"test@example.com"}'
curl localhost:8000/users/
[{"name":"Test","email":"test@example.com","id":1}]
```
Both containers now shared the `mynet` network, hostname `db` resolved correctly, and FastAPI connected to Postgres.

![Docker Network fix](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2012%20docker%20rm%20fix.png)
---

## Outcome
- **Identified root cause:** DB container not on same network.
- **Fixed by removing containers and re‑running both on `mynet`.**

---

# 🛠️ Day 26 – Troubleshooting Logs

### 1. Terraform Context Mismatch
**Log Snippet:**
```bash
Error: Kubernetes cluster unreachable
```

**Cause:** The Kubernetes provider used the default kube context, but the local Kind context was not active or not exported correctly in the shell.

**Resolution:**
- Verified the active cluster with `kubectl config current-context`
- Confirmed the context was `kind-cloudnative-cluster`
- Kept the context and kubeconfig path configurable via Terraform variables

**Validation:** `terraform plan` and `terraform apply` completed successfully against the local cluster.

### 2. CI Validation Failed Before Terraform Installed
**Log Snippet:**
```bash
terraform: command not found
```

**Cause:** The GitHub Actions runner image did not include Terraform by default.

**Resolution:** Added the official Terraform setup action before validation:
```yaml
- name: Set up Terraform
  uses: hashicorp/setup-terraform@v3
```

**Validation:** `terraform init`, `fmt -check`, and `validate` passed in CI.

### 3. Namespace Drift During Re-Apply
**Log Snippet:**
```bash
~ metadata {
  ~ labels = {
      - "name" = "cloudnative-devops" -> null
```

**Cause:** The namespace already existed, and Terraform needed to reconcile the managed labels without losing the namespace state.

**Resolution:** Applied the namespace resource with the configured labels and validated the state with `kubectl get namespace cloudnative-devops --show-labels`.

**Validation:** Plan showed only in-place changes, and the namespace remained stable after apply.

## Outcome
- **Identified root cause:** local cluster context and CI runner environment drift.
- **Fixed by stabilizing Terraform provider setup and namespace label management.**
- Verified API endpoints worked end‑to‑end.
---

# 🛠️ Day 13 – Troubleshooting Logs

## 1. GHCR Image Scan Failure
**Log Snippet:**

```plaintext
Error: invalid reference format: repository name must be lowercase
```

**Cause:** GitHub Container Registry image name used uppercase letters (ChandanKolambe).

**Resolution:** Updated workflow to lowercase ${{ github.repository }} before running Trivy scan.

**Validation:**Trivy scan succeeded on GHCR image.

## 2. Branch Protection Merge Block
**Log Snippet:**

```plaintext
! [remote rejected] main -> main (protected branch hook declined)
```

**Cause:** Attempted to push directly to main while branch protection required passing CI.

**Resolution:** Fixed workflow: commit → dev → PR → main after CI success.

**Validation:** Merge allowed once CI passed.

![Main branch push declined](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2013%20main%20branch%20ruleset%20check.png)

## Outcome
- **Identified root cause:** GHCR uppercase naming + branch protection enforcement.
- **Fixed by Lowercasing GHCR image names in workflow and adopting dev → PR → main merge flow.**
- CI pipeline stabilized and branch protection rules enforced successfully.
---

# 🛠️ Day 14 – Troubleshooting Logs

## 1. FastAPI Deployment Failing (DB Not Created)
**Command:**
```bash
kubectl apply -f k8s/deployment.yaml
kubectl get pods
kubectl logs <fastapi-pod>
```
**Log Snippet:**
```plaintext
CrashLoopBackOff
```
**Cause:**
FastAPI pods failed because the PostgreSQL service was missing — DB YAML files had not been applied.

**Resolution:**
Created and applied `postgres-deployment.yaml` and `postgres-service.yaml` to provision the database.

**Validation:**
Postgres pod and service came up healthy, FastAPI deployment re-applied, and pods transitioned to **Running** state.

![Pod Crash Error](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2014%20CrashLoopBackOff%20Error%20Logs%20(FastAPI).png)

---

## 2. Standalone Pod Still Crashing

**Resolution:**
Deleted the old standalone pod (`kubectl delete pod fastapi-pod`) and re-applied the updated manifest with env vars.

**Validation:**
Standalone FastAPI pod recreated successfully, logs showed Uvicorn startup, and `/health` endpoint returned `{"status":"ok"}`.

![Pod Update Error](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2014%20Postgres%20Deployment%20%2B%20Service%20Apply.png)

---

### 📌 Outcome
- **Identified root causes:** Missing DB manifests.
- **Fixed by:** Creating Postgres deployment/service and deleting/re-applying FastAPI pod with correct env vars.
- Verified both Deployment pods and standalone pod running cleanly, connected to Postgres, and serving endpoints.
---

# 🛠️ Day 17 – Troubleshooting Logs

## 1. Ingress TLS Connection Failure

### Command:
```bash
kubectl get ingress -n portfolio-ns
kubectl describe ingress fastapi-ingress -n portfolio-ns
kubectl get certificate -n portfolio-ns
kubectl describe certificate fastapi-tls -n portfolio-ns
curl -k https://fastapi.local
```

### Log Snippet:
```
curl: (7) Failed to connect to fastapi.local port 443: Connection refused
```

![Error connecting Endpoint first.png](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2017/Error%20connecting%20Endpoint%20first.png)

**Cause:**  
Ingress controller was listening on port 8443 internally, but external requests were routed to 443. This mismatch caused TLS handshake failures.

### Resolution:
Forwarded ingress controller service from 443 to 8443 and re-tested endpoints:
```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 443:443
def kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8443:443
curl -vk https://fastapi.local:8443/health
curl -vk https://fastapi.local:8443/metrics
curl -vk "https://fastapi.local:8443/send-task/?msg=hello"
```

![Port forward.png](https://github.com/ChandanKolambe/cloudnative-devops-portfolio/blob/main/docs/screenshots/day%2017/Port%20forward.png)

### Validation:
- HTTPS requests succeeded on port 8443.
- FastAPI endpoints (/health, /metrics, /send-task) returned expected responses.
- TLS certificate verified by `kubectl describe secret fastapi-tls`.

## 📌 Outcome
- **Root cause:** Ingress controller port mismatch (443 vs 8443).
- **Fix:** Routed traffic explicitly to 8443 for TLS termination.
- **Result:** FastAPI service accessible securely via HTTPS on port 8443, with health and metrics endpoints validated.

---

# 🛠️ Day 19 – Troubleshooting Logs

## 1. Metrics Server Not Providing Metrics

### Command:
```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl get deployment metrics-server -n kube-system
kubectl top pods -n cloudnative-devops
```

### Log Snippet:
```
error: Metrics API not available
```
**Cause:**  
Metrics Server pods were running but failing TLS handshake with kubelets, so the Metrics API was unavailable.

**Resolution:**  
Patched the deployment to add `--kubelet-insecure-tls` argument and restarted rollout:
```bash
kubectl -n kube-system patch deployment metrics-server \
  --type='json' -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl rollout restart deployment metrics-server -n kube-system
```

![Patching Metrics Server for Insecure TLS.png](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/feature/day19-hpa/docs/screenshots/day%2019/Patching%20Metrics%20Server%20for%20Insecure%20TLS.png)

### Validation:
`kubectl top nodes` and `kubectl top pods -n cloudnative-devops` returned metrics successfully.

---

## 📌 Outcome
- **Root causes identified:** Metrics Server TLS handshake failure.
- **Fixes applied:** Patched Metrics Server with `--kubelet-insecure-tls`.
- **Result:** Metrics available.

---

# 🛠️ Day 24 – Troubleshooting Logs

## 1. Storage Claims Stalled in Pending State (Volume Starvation)

### Command:
```bash
kubectl get pvc -n cloudnative-devops
kubectl get pods -n cloudnative-devops
```

### Log Snippet:
```text
NAME                                    STATUS    VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   AGE
persistentvolumeclaim/data-postgres-0   Pending                                                     33m

Events:
  Type     Reason        Age   From                         Message
  ----     ------        ----  ----                         -------
  Warning  FailedBinding 93s   persistentvolume-controller  no persistent volumes available for this claim and no storage class is set
```

**Cause:**  
Redundant standalone manifests (`postgres-pvc.yaml` and `redis-pvc.yaml`) were deploying first and accidentally binding to your hostPath PersistentVolumes. This starved the `postgres` StatefulSet's internal claim (`data-postgres-0`), freezing the database pod creation process.

**Resolution:**  
1. Purged the rogue files: `rm -f charts.infra.templates.postgres-pvc.yaml charts.infra.templates.redis-pvc.yaml`.
2. Applied explicit target label selectors (`storage-target: postgres`) onto the Persistent Volume manifests.
3. Updated the StatefulSet `volumeClaimTemplates` to explicitly query the new labels, avoiding volume competition.

---

## 2. PostgreSQL Runtime Permissions Failure (`Operation not permitted`)

### Command:
```bash
kubectl logs deployment/postgres-test -n cloudnative-devops
```

### Log Snippet:
```text
chmod: changing permissions of '/var/lib/postgresql/data': Operation not permitted
The files belonging to this database system will be owned by user "postgres".
initdb: error: could not change permissions of directory "/var/lib/postgresql/data": Operation not permitted
This user must also own the server process.
```

**Cause:**  
Official PostgreSQL Docker images invoke an internal system initialization shell script that runs a `chmod` block on the root storage mount directory. Because we established a strict unprivileged security posture (`runAsNonRoot: true`, `runAsUser: 999`), the container didn't have system clearance to change access levels on an standard root-owned filesystem folder.

**Resolution:**  
Injected the `PGDATA` environment variable into the core container specs, routing the internal initialization sequence straight to a dedicated subdirectory path instead:
```yaml
env:
- name: PGDATA
  value: /var/lib/postgresql/data/pgdata
```

---

## 3. Forbidden Immutable StatefulSet Structure Updates

### Command:
```bash
bash .devcontainer/setup.sh
```

### Log Snippet:
```text
Error: UPGRADE FAILED: server-side apply failed for object cloudnative-devops/postgres apps/v1, Kind=StatefulSet: StatefulSet.apps "postgres" is invalid: spec: Forbidden: updates to statefulset spec for fields other than 'replicas', 'ordinals', 'template', 'updateStrategy', 'revisionHistoryLimit', 'persistentVolumeClaimRetentionPolicy' and 'minReadySeconds' are forbidden
```

**Cause:**  
Modifying a StatefulSet's volume layout metadata maps into an **immutable** property framework inside the Kubernetes API server. When Helm tried to apply the new label configuration over the old, pre-existing object layout from a previous failed run, the update query was immediately blocked.

**Resolution:**  
Executed manual, zero-grace-period force purges over the localized environment cache to reset metadata layers before executing the boot sequence script:
```bash
helm uninstall infra -n cloudnative-devops || true
kubectl delete statefulset postgres -n cloudnative-devops --force --grace-period=0 || true
kubectl delete pvc --all -n cloudnative-devops
```

---

## 📌 Outcome
- **Root causes identified:** Volume storage allocation conflicts, unprivileged filesystem directory restrictions, and immutable API architecture constraints.
- **Fixes applied:** Dropped duplicate PVC files, isolated volume structures using target selectors, injected `PGDATA` subdirectory environment paths, and cleared cluster cache layouts.
- **Result:** Complete cluster stack deploys completely green in a clean, isolated non-root configuration.

---

# 🛠️ Day 25 – Terraform & CI Troubleshooting

## 1. Terraform Command Not Found

**Log Snippet:**
```text
bash: terraform: command not found
```

**Cause:** Terraform was not installed in the development container or host shell.

**Resolution:** Installed Terraform 1.9.8 in the user-local bin directory and added it to `PATH`:
```bash
mkdir -p ~/.local/bin
curl -fsSL -o /tmp/terraform.zip https://releases.hashicorp.com/terraform/1.9.8/terraform_1.9.8_linux_amd64.zip
unzip -o /tmp/terraform.zip -d ~/.local/bin
export PATH="$HOME/.local/bin:$PATH"
```

**Validation:** `terraform version`, `init`, `fmt -check`, `validate`, `providers`, and `plan` completed successfully.

## 2. Trivy Ran Before Docker Image Push

**Log Snippet:**
```text
 image not found: ghcr.io/chandankolambe/cloudnative-devops-portfolio/app:latest
```

**Cause:** The Docker publishing workflow attempted to scan the GHCR image before pushing it.

**Resolution:** Reordered the workflow so both `latest` and commit-SHA image tags are pushed before the Trivy scan runs.

**Validation:** The CI build-and-test check passed, and inspection of the publish workflow confirmed that Trivy now runs after image publication.

## 📌 Outcome
- **Root causes identified:** Terraform was unavailable locally, and Trivy was scanning before image publication.
- **Fixes applied:** Installed Terraform locally and reordered the Docker publishing steps.
- **Result:** Terraform evidence commands pass, and the Day 25 workflow scans the published image.

---
