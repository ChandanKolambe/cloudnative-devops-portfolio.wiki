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

**Validation:**
- Curl requests to `https://<codespace-id>-8000.app.github.dev/send-task/?msg=hello` returned JSON success:
  ```json
  {"status":"queued","message":"hello"}
  ```
- `/messages/` endpoint showed persisted Redis messages.
---

