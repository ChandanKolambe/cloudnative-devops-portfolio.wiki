# 📄 Day 1 – FastAPI Basics

## 🎯 Goal
Set up initial FastAPI project with basic endpoints (/echo, /hello) and capture first working outputs.

## ⚙️ Setup & Commands
```bash
# Create requirements file
pip freeze > requirements.txt

# Git workflow
git status
git push
git push --set-upstream origin main
git fetch origin
git pull
git branch --set-upstream-to=origin/main main
git pull --rebase origin main
git log --oneline

# Tag milestone
git tag day1 5a6e953
git push origin day1
```

## 📸 Evidence
- Screenshot: FastAPI /echo endpoint response  
![echo Endpoint](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%201%20echo%20endpoint.png)
- Screenshot: FastAPI /hello endpoint response  
![FastAPI Hello World](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%201%20hello%20endpoint.png)

## 🛠️ Troubleshooting Logs
**Issue:** Initial endpoint not returning JSON.  
**Resolution:** Added `return {"msg": "Hello World"}` to FastAPI route.  
**Validation:** Browser + curl showed correct JSON response.

## ✅ Validation Checklist
- [x] FastAPI app runs locally
- [x] /echo endpoint returns expected output
- [x] /hello endpoint returns expected output
- [x] Repo tagged as day1

## 📝 Notes
Learned FastAPI basics and project setup.  
Established Git workflow with tags for milestones.  
Next step: Day 2 background tasks + dependency injection.

# 📄 Day 2 – Background Tasks & Endpoints

## 🎯 Goal
Implement FastAPI background tasks and additional endpoints (/items, /process) to demonstrate async processing and logging.

## ⚙️ Setup & Commands
```bash
# Git workflow
git tag day2 4dd6cdb
git push origin day2

# Verify branch status
git status
git log --oneline
git push
```

## 📸 Evidence
- Screenshot: Background task logs showing async execution  
![Terminal showing background task logs](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%202%20background%20task%20logs.png)
- Screenshot: /items endpoint response  
![items Endpoint](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%202%20items%20endpoint.png)
- Screenshot: /process endpoint response  
![process Endpoint](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%202%20process%20endpoint.png)

## 🛠️ Troubleshooting Logs
- **Issue:** Background task not executing after endpoint call.
  - **Resolution:** Added `BackgroundTasks` parameter to FastAPI route and ensured function signature matched.
  - **Validation:** Logs showed async task running after API response.
- **Issue:** /process endpoint returned empty response.
  - **Resolution:** Fixed return statement to include JSON payload.
  - **Validation:** Curl + browser confirmed correct output.

## ✅ Validation Checklist
- [x] Background task executes and logs output
- [x] /items endpoint returns expected data
- [x] /process endpoint returns expected data
- [x] Repo tagged as day2

## 📝 Notes
Learned how to use FastAPI background tasks for async operations.  
Practiced adding multiple endpoints with proper JSON responses.  
Established milestone tagging workflow (day2).  
Next step: Day 3 SQLAlchemy ORM + Alembic migrations.

# 📄 Day 3 – SQLAlchemy ORM + Alembic Migrations

## 🎯 Goal
Introduce SQLAlchemy ORM for database models and set up Alembic migrations to manage schema changes.

## ⚙️ Setup & Commands
```bash
# Create dev branch from main
git checkout main
git checkout -b dev
git push origin dev

# Create feature branch for SQLAlchemy
git checkout -b feature/sqlalchemy-db

# Work on code, commit changes
git add .
git commit -m "Day 3: Added SQLAlchemy ORM + Alembic"
git push -u origin feature/sqlalchemy-db

# Merge feature into dev
git checkout dev
git merge feature/sqlalchemy-db
git push origin dev

# Merge dev into main once stable
git checkout main
git merge dev
git push origin main

# Tag the milestone
git tag day3
git push origin day3
```

## 📸 Evidence
- Screenshot: Added `/users/` endpoint to fetch users
![users Endpoint](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%203%20users%20endpoint.png)

## 🛠️ Troubleshooting Logs
- **Issue:** Alembic migration failed with No module named 'sqlalchemy'.  
  **Resolution:** Installed SQLAlchemy via `pip install sqlalchemy` and updated `requirements.txt`.  
  **Validation:** Migration script generated successfully.
- **Issue:** Alembic upgrade head did not apply changes.  
  **Resolution:** Verified `alembic.ini` and `env.py` configuration to point to correct DB URL.  
  **Validation:** Database schema updated with new tables.

## ✅ Validation Checklist
- [x] SQLAlchemy models defined  
- [x] Alembic migration script generated  
- [x] Migration applied successfully to DB  
- [x] Repo tagged as day3

## 📝 Notes
Learned how to integrate ORM with FastAPI.  
Established migration workflow using Alembic.  
Confirmed Git branching strategy (feature → dev → main).  
Next step: Day 4 migration from SQLite to PostgreSQL.

# 📄 Day 4 – PostgreSQL Migration

## 🎯 Goal
Migrate the application database from SQLite to PostgreSQL, update ORM models, and validate migrations.

## ⚙️ Setup & Commands
```bash
# Create feature branch for Postgres migration
git checkout -b feature/postgres-migration

# Work, commit changes
git add .
git commit -m "Day 4: Migrated from SQLite to PostgreSQL"
git push origin feature/postgres-migration

# Merge into dev
git checkout dev
git merge feature/postgres-migration
git push origin dev

# Merge dev into main
git checkout main
git merge dev
git push origin main
```

### Example Postgres startup (Windows)
```bash
pg_ctl.exe start -D "C:\Users\ckolambe\Documents\pgdata" -l logfile
```

## 📸 Evidence
- Screenshot: Postgres DB running locally  
![Postgres DB](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%204%20postgres%20DB.png)
- Screenshot: FastAPI /users endpoint connected to Postgres  
![users Endpoint](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%204%20users%20endpoint.png)

## 🛠️ Troubleshooting Logs
**Issue:** Connection string errors (`psycopg2.OperationalError`).  
**Resolution:** Updated `DATABASE_URL` in `.env` to `postgresql://user:password@localhost:5432/dbname`.  
**Validation:** FastAPI connected successfully.
  
**Issue:** Alembic migration failed due to missing schema.  
**Resolution:** Ran `alembic upgrade head` after initializing Postgres DB.  
**Validation:** Tables created in Postgres.

## ✅ Validation Checklist
- [x] Postgres DB running locally  
- [x] FastAPI connected to Postgres  
- [x] Alembic migrations applied successfully  
- [x] Repo tagged as day4  

## 📝 Notes
Learned how to configure Postgres locally.  
Updated ORM models and migration scripts.  
Confirmed branching workflow (feature → dev → main).

# 📄 Day 5 – User CRUD Operations + Validation

## 🎯 Goal
Implement full CRUD functionality for User entity with validation (name, email), and confirm endpoints work correctly.

```bash
# Tag the milestone
git tag day5
git push origin day5
```

## 📸 Evidence
- Screenshot: `/users/create` endpoint creating user  
![create user](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%205%20create%20user.png)
- Screenshot: `/users/get` endpoint fetching user  
![get user](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%205%20get%20user.png)
- Screenshot: `/users/update` endpoint updating user  
![update user](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%205%20update%20user.png)
- Screenshot: `/users/delete` endpoint deleting user  
![delete user](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%205%20delete%20user.png)
- Screenshot: Validating All Users list  
![get all users](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%205%20get%20all%20users.png)
- Screenshot: Validating User after deletion  
![get user after delete](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%205%20get%20user%20after%20delete.png)
- Screenshot: Validation error for invalid email/name    
![email id validation](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%205%20email%20id%20validation.png)  
![name validation](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%205%20name%20validation.png)

## 🛠️ Troubleshooting Logs
- **Issue:** Email validation failed silently.
  - **Resolution:** Added `EmailStr` type from Pydantic to model.
  - **Validation:** Invalid email rejected with 422 error.
- **Issue:** Name field accepted empty string.
  - **Resolution:** Added `min_length=1` constraint in Pydantic schema.
  - **Validation:** Empty name rejected.
- **Issue:** Delete endpoint returned success even if user didn’t exist.
  - **Resolution:** Added existence check before deletion.
  - **Validation:** Correct 404 response returned.

## ✅ Validation Checklist
- [x] Create user works with valid data
- [x] Get user returns correct record
- [x] Update user modifies record correctly
- [x] Delete user removes record and handles non‑existent case
- [x] Validation errors returned for invalid inputs
- [x] Repo tagged as day5 
 
## 📝 Notes 
Learned how to implement full CRUD with FastAPI + Pydantic validation.  
Strengthened API reliability with proper error handling.  
Confirmed branching workflow (feature → dev → main).

# 📄 Day 6 – Pytest Unit Tests

## 🎯 Goal
Introduce automated testing discipline using Pytest to validate CRUD endpoints and ensure reliability.

## ⚙️ Setup & Commands
```bash
# Run tests locally
python -m pytest -v

# Run tests inside Docker with test environment
docker-compose run -e APP_ENV=test web alembic upgrade head
docker-compose run -e APP_ENV=test web pytest

# Git workflow
git tag day6
git push origin day6

# Tag creation
git tag day6
git push origin day6
```

## 📸 Evidence
- Screenshot: Pytest results showing CRUD tests passed
![pytest](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%206%20pytest%20unit%20tests.png)

## 🛠️ Troubleshooting Logs
- **Issue:** Tests failed due to missing environment variables.
  - **Resolution:** Added `.env.test` and configured `pytest.ini` to load it.
  - **Validation:** Tests ran successfully inside Docker.
- **Issue:** Alembic migrations not applied in test DB.
  - **Resolution:** Ran `docker-compose run -e APP_ENV=test web alembic upgrade head` before tests.
  - **Validation:** Schema applied correctly, tests passed.
- **Issue:** CI pipeline skipped DB tests, leaving no tests to run.
  - **Resolution:** Added placeholder test file to avoid Pytest exit code 5.
  - **Validation:** CI pipeline executed successfully.

## ✅ Validation Checklist
- [x] CRUD endpoints tested with Pytest
- [x] Tests run inside Docker with test DB
- [x] Alembic migrations applied in test environment
- [x] Repo tagged as day6

## 📝 Notes
Established automated testing discipline with Pytest.  
Ensured regression checks for CRUD endpoints.  
Confirmed branching + tagging workflow.  
Next step: Day 7 Prometheus metrics integration.

# 📄 Day 7 – Prometheus Metrics Integration

## 🎯 Goal
Expose FastAPI application metrics via Prometheus and validate monitoring setup.

## ⚙️ Setup & Commands
```bash
# Create feature branch for Prometheus metrics
git checkout -b feature/prometheus

# Work, commit changes
git add .
git commit -m "Day 7: Added Prometheus metrics endpoint"
git push origin feature/prometheus

# Merge into dev
git checkout dev
git merge feature/prometheus
git push origin dev

# Merge dev into main
git checkout main
git merge dev
git push origin main

# Tag the milestone
git tag day7
git push origin day7

# Run FastAPI app with metrics
uvicorn main:app --reload

# Access metrics endpoint
curl localhost:8000/metrics
```

## 📸 Evidence
- Screenshot: `/metrics` endpoint output with Prometheus format.
![prometheus](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%207%20prometheus%20metrics.png)

## 🛠️ Troubleshooting Logs
- **Issue:** Prometheus scrape failed with connection refused.
  - **Resolution:** Updated `prometheus.yml` to include correct target (`localhost:8000`).
  - **Validation:** Prometheus target status changed to UP.

## ✅ Validation Checklist
- [x] Metrics endpoint exposed at `/metrics`
- [x] Metrics increment after API calls
- [x] Repo tagged as day7 
 
## 📝 Notes 
Learned how to expose FastAPI metrics for monitoring.  
Confirmed branching + tagging workflow.  
Next step: Day 8 Dockerization with Alembic migrations.

# 📄 Day 8 – Dockerization + Alembic Migrations

## 🎯 Goal
Containerize the FastAPI application using Docker, integrate Alembic migrations inside containers, and validate endpoints.

## ⚙️ Setup & Commands
```bash
# Build Docker image
docker build -t portfolio-app:day8 .

# List images
docker images portfolio-app:day8

# Run containers with Compose
docker-compose up --build

# Apply Alembic migrations inside container
docker-compose run web alembic upgrade head

# Run tests inside container
docker-compose run -e APP_ENV=test web pytest

# Git workflow
git checkout -b feature/dockerization
git add .
git commit -m "Day 8: Dockerized FastAPI + Alembic migrations"
git push origin feature/dockerization

# Merge into dev → main
git checkout dev
git merge feature/dockerization
git push origin dev
git checkout main
git merge dev
git push origin main

# Tag milestone
git tag day8
git push origin day8
```

## 📸 Evidence
- Screenshot: Docker build output (portfolio-app:day8)  
![docker-compose](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%208%20docker%20compose%20up%20build.png)
- Screenshot: Verify CRUD endpoints with curl  
![docker-Swagger](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%208%20docker%20fastapi%20docs.png)
- Screenshot: /users endpoint accessed via container (curl)  
![docker-POST-endpoint](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%208%20docker%20curl%20post%20users.png)  
![docker-GET-endpoint](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%208%20docker%20curl%20get%20users.png)
- Screenshot: Alembic migration applied inside container  
![docker-alembic-migration](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%208%20docker%20alembic%20migration.png)
- Screenshot: Pytest results inside Docker  
![docker-pytest](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%208%20docker%20pytest%20results.png)

## 🛠️ Troubleshooting Logs
**Issue:** Container failed to start due to missing dependencies.
- **Resolution:** Updated requirements.txt and rebuilt image.
- **Validation:** Container started successfully.

**Issue:** Alembic migration not applied inside container.
- **Resolution:** Ran `docker-compose run web alembic upgrade head`.
- **Validation:** Database schema updated correctly.

**Issue:** Pytest failed inside container due to missing env vars.
- **Resolution:** Passed `APP_ENV=test` in `docker-compose run`.
- **Validation:** Tests executed successfully.

## ✅ Validation Checklist 
- [x] Docker image built successfully 
- [x] FastAPI app running inside container 
- [x] Alembic migrations applied inside container 
- [x] Pytest executed inside container 
- [x] Repo tagged as day8 

## 📝 Notes 
Learned how to containerize FastAPI with Docker.  
Integrated Alembic migrations into container workflow.  
Validated endpoints and tests inside Docker environment.

# 📄 Day 9 – CI/CD Pipeline Setup

## 🎯 Goal
Configure GitHub Actions to build Docker images, run Pytest, and perform Trivy security scans. Ensure pipeline stability with skip strategies for DB‑dependent tests.

## ⚙️ Setup & Commands
```bash
# Build Docker image
docker build -t portfolio-app:day9 .

# List images
docker images portfolio-app:day9

# Run containers with Compose
docker-compose up --build

# Apply Alembic migrations inside container
docker-compose run web alembic upgrade head

# Run tests inside container with test environment
docker-compose run -e APP_ENV=test web pytest

# Security scan
docker scan portfolio-app:day9
sudo apt-get install -y trivy
trivy image portfolio-app:day9
```

## Git workflow
```bash
git checkout -b feature/ci-cd
git add .
git commit -m "Day 9: CI/CD pipeline setup with Docker + Trivy"
ggit push origin feature/ci-cd
```
Merge into dev → main:
```bash
git checkout dev
git merge feature/ci-cd
git push origin dev
git checkout main
git merge dev
git push origin main
```
Tag milestone:
```bash
git tag day9
git push origin day9
```

## 📸 Evidence
- Screenshot: Docker build output (portfolio-app:day9)
  ![Docker build success](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%209%20docker%20build.png)
  ![Docker build success](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%209%20docker%20compose%20build.png)
  ![Swagger API /docs](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%209%20swagger%20api.png)
  ![Docker build before](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%209%20docker%20image%20before.png)
  ![Docker build after](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%209%20docker%20image%20after.png)
- Screenshot: GitHub Actions workflow run (success + failure cases)
  ![Error screenshot](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%209%20github%20actions%20failure.png)
  ![CI success screenshot](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%209%20ci%20success.png)
- Screenshot: Pytest results
  ![Codespaces terminal pytest](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%209%20pytest.png)

## 🛠️ Troubleshooting Logs
**Issue:** CI pipeline failed on DB‑dependent tests.
- **Resolution:** Added `APP_ENV=ci` flag to skip heavy DB tests.
- **Validation:** CI pipeline passed successfully.

**Issue:** Pytest exit code 5 (no tests found).
- **Resolution:** Added placeholder test file to ensure Pytest always runs.
- **Validation:** CI pipeline executed without error.

**Issue:** Trivy flagged unfixed vulnerabilities.
- **Resolution:** Configured Trivy with `ignore-unfixed: true` and severity filter (`HIGH`, `CRITICAL`).
- **Validation:** Pipeline continued while still reporting vulnerabilities.

**Issue:** Docker build errors in CI.
- **Resolution:** Refactored Dockerfile into multi‑stage build.
- **Validation:** Image built successfully in GitHub Actions.

## ✅ Validation Checklist 
- [x] Docker image built successfully in CI 
- [x] Pytest executed with skip strategy for DB tests 
- [x] Trivy scan integrated into pipeline 
- [x] Repo tagged as day9 

## 📝 Notes 
Established CI/CD pipeline with Docker, Pytest, and Trivy.  
Learned skip strategies for DB‑dependent tests in CI.  
Confirmed branching + tagging workflow.

# 📄 Day 10 – Monitoring & Regression Validation

## 🎯 Goal
Integrate Prometheus + Grafana monitoring stack, expose FastAPI metrics, and validate regression checks with DB + CI pipeline.

## ⚙️ Setup & Commands
```bash
# Build Docker image for monitoring milestone
docker build -t portfolio-app:day10 .

# Run monitoring stack
docker-compose -f monitoring-compose.yml up -d

# Verify FastAPI metrics endpoint
curl localhost:8000/metrics

# Insert test user into Postgres
psql -U postgres -d appdb -c "INSERT INTO users VALUES (1,'testuser');"

# Run tests inside Docker with test environment
docker-compose run -e APP_ENV=test web alembic upgrade head
docker-compose run -e APP_ENV=test web pytest

# Git workflow corrections
git reset --hard HEAD~1
git push origin feature/day10-monitoring --force

git checkout main
git reset --hard b7e21d4
git push origin main --force

# Tag milestone
git tag day10
git push origin day10
```

## 📸 Evidence
- Screenshot: docker-compose.monitoring.yml build  
  ![Docker Compose Monitoring](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2010%20docker%201.png)  
  ![Docker Compose Monitoring](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2010%20docker%202.png)
- Screenshot: Prometheus targets page showing FastAPI service UP  
  ![Prometheus](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2010%20prometheus.png)
- Screenshot: Grafana dashboard panels updating with metrics  
  ![Grafana Dashboard](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2010%20grafana.png)
- Screenshot: /metrics endpoint output  
  ![Metrics Endpoint](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2010%20metrics%20api.png)

## 🛠️ Troubleshooting Logs
**Issue:** Prometheus scrape failed (connection refused).  
- **Resolution:** Updated prometheus.yml with correct target web:8000.  
- **Validation:** Target status changed to UP.  

**Issue:** Grafana panels empty.  
- **Resolution:** Configured Prometheus datasource in Grafana and added queries (http_requests_total).  
- **Validation:** Panels updated after API traffic.  

**Issue:** Pytest environment mismatch inside Docker.  
- **Resolution:** Added .env.test to pytest.ini and passed APP_ENV=test.  
- **Validation:** Tests executed successfully.  

**Issue:** CI pipeline failed on DB tests.  
- **Resolution:** Used APP_ENV=ci flag to skip DB‑dependent tests.  
- **Validation:** CI pipeline passed.  

**Issue:** Wrong PR merge into main.  
- **Resolution:** Reset main to Day 9 tag and re‑merged via dev.  
- **Validation:** Git history corrected.

## ✅ Validation Checklist
- [x] FastAPI metrics endpoint exposed   
- [x] Prometheus targets healthy   
- [x] Grafana dashboard panels updating   
- [x] Regression checks validated with DB + API   
- [x] CI pipeline stable with skip strategy   
- [x] Repo tagged as day10

## 📝 Notes
Learned how to integrate monitoring stack with FastAPI.
Validated regression checks across app, DB, and CI.
Corrected Git workflow to maintain milestone history.

# 📄 Day 11 – Redis Integration & Stability Fixes

## 🎯 Goal
Integrate Redis with FastAPI background tasks (`/send-task/`, `/messages/`) and apply stability fixes to Dockerfile, docker‑compose, and devcontainer for Codespaces.

## ⚙️ Setup & Commands
```bash
# Feature branch workflow
git checkout -b feature/day11-redis
git add .
git commit -m "Day 11: Redis integration + stability fixes"
git push origin feature/day11-redis

# Merge into dev → main
git checkout dev
git merge feature/day11-redis
git push origin dev
git checkout main
git merge dev
git push origin main

# Tag milestone
git tag day11
git push origin day11

# Run stack
docker-compose up --build

# Test Redis endpoints
curl -i -X POST "http://localhost:8000/send-task/?msg=hello"
curl -i "http://localhost:8000/messages/"
```

## 📸 Evidence  
  ![Docker Compose Down](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2011%20docker%20compose%20down.png)  
  ![Docker Compose Up](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2011%20docker%20compose%20up.png)  
  ![Docker logs](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2011%20docker%20logs.png)  
- Screenshot: `/send-task` endpoint response → `{"status":"queued","message":"hello"}`  & `/messages` endpoint response → `{"messages":["hello"]}`  
  ![Redis Endpoint Test Fail](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2011%20redis%20test%20endpoints%20fail.jpg)  
  ![Redis Endpoint Test Success](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2011%20redis%20test%20endpoints.jpg)  
- Screenshot: Codespaces Ports tab (FastAPI port 8000 set Public)  
  ![Private 8000 port to Public](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2011%20port%20public.png)  

## 🛠️ Troubleshooting Logs
- **Issue:** FastAPI container failed to start with Redis dependency.  
  - **Resolution:** Added Redis service + healthcheck in `docker-compose.yml`.  
- **Issue:** Codespaces port 8000 defaulted to Private.  
  - **Resolution:** Added `.devcontainer/devcontainer.json` with port visibility config.  
- **Issue:** Dockerfile path issues for Python/Redis client.  
  - **Resolution:** Installed dependencies system‑wide in Dockerfile.  

## ✅ Validation Checklist
- [x] Redis service healthy in Docker Compose  
- [x] FastAPI background tasks working (`/send-task`, `/messages`)  
- [x] Dockerfile updated with stability fixes  
- [x] Devcontainer config applied (port visibility)  
- [x] README updated with Redis milestone  
- [x] Repo tagged as day11  

## 📝 Notes
Learned how to integrate Redis with FastAPI background tasks.   
Applied stability fixes across Dockerfile, docker‑compose, and devcontainer.   
Confirmed milestone workflow (feature → dev → main → tag → release).   

# 📄 Day 12 – Docker Packaging & Registry

## 🎯 Goal
Package the FastAPI app into a production‑ready Docker image, ensure both `docker run` and `docker compose up` workflows work seamlessly, and publish the image to Docker Hub for.

## ⚙️ Setup & Commands
```bash
# Feature branch workflow
git checkout -b feature/day12-packaging
git add .
git commit -m "Day 12: Docker packaging + registry push"
git push origin feature/day12-packaging

# Merge into dev → main
git checkout dev
git merge feature/day12-packaging
git push origin dev
git checkout main
git merge dev
git push origin main

# Tag milestone
git tag day12
git push origin day12

# Build multi-stage image
docker build -t chandankolambe/fastapi-app:day12 .

# Run with Compose
docker compose up --build

# Run standalone with custom network
docker network create mynet
docker run -d --name db --network=mynet \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=portfolio_db \
  postgres:15
docker run -d --name web --network=mynet -p 8000:8000 \
  -e DATABASE_URL=postgresql://postgres:postgres@db:5432/portfolio_db \
  chandankolambe/fastapi-app:day12
```

## 📸 Evidence
- Screenshot: docker build multi‑stage logs showing successful build  
  ![Docker Compose Up Build](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2012%20Docker%20compose%20up%20full%20stack%20healthy.png)  
- Screenshot: docker run with custom network resolving db hostname  
  ![Docker Network Fix](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2012%20docker%20rm%20fix.png)  
  ![Docker ps](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2012%20docker%20ps.png)  
- Screenshot: `/health` endpoint → `{"status":"ok"}` & `/users` POST + GET responses showing persisted data  
  ![API Endpoint Test](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2012%20curl%20health%20users%20endpoint.png)  
- Screenshot: Docker Hub repo with pushed image `chandankolambe/fastapi-app:day12`  
  ![Docker Image Push](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2012%20docker%20image%20push.png)  
  ![Docker Hub](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2012%20docker%20hub%20repo.png)  

## 🛠️ Troubleshooting Logs
- **Issue:** OperationalError: could not translate host name "db"  
  **Resolution:** Created `mynet` and attached both `db` + `web` containers.

## ✅ Validation Checklist
- [x] Multi‑stage Dockerfile builds successfully
- [x] FastAPI app runs via docker run and docker compose
- [x] PostgreSQL + FastAPI connected on custom network
- [x] Image pushed to Docker Hub

## 📝 Notes
Learned how to debug container networking (`db` hostname resolution).  
Ensured portability by supporting both Compose and standalone Docker runs.  
published image to Docker Hub.

# 📄 Day 13 – Git Enhancements & CI Stability

## 🎯 Goal
Strengthen repository discipline with branch protection, semantic versioning, and contributor/security guidelines. Integrate GitHub Container Registry (GHCR) alongside Docker Hub, and stabilize CI/CD pipeline with pinned Trivy versions.

## ⚙️ Setup & Commands
```bash
# Feature branch workflow
git checkout -b feature/day13-git-enhancements
git add .
git commit -m "Day 13: Git discipline + CI stability"
git push origin feature/day13-git-enhancements

# Merge into dev → main
git checkout dev
git merge feature/day13-git-enhancements
git push origin dev
git checkout main
git merge dev
git push origin main

# Tag milestone with semantic versioning
git tag v0.13.0
git push origin v0.13.0
```

## 📸 Evidence
- Screenshot: Branch protection settings in GitHub (main requires CI pass)

- Screenshot: GHCR image push with lowercase repository name
  ![GHCR image](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2013%20ghcr%20image.png)
  ![GHCR image CI push](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2013%20image%20push%20ghcr%20ci.png)

## 🛠️ Troubleshooting Logs
- **Issue:** GHCR image scan failed due to uppercase repo name.
  **Resolution:** Enforced lowercase ${{ github.repository }} in workflow.

- **Issue:** Push to main rejected by branch protection.
  **Resolution:** Adopted workflow: commit → dev → PR → main after CI success.

## ✅ Validation Checklist
- [x] Branch protection rules applied (main requires CI pass)
- [x] Semantic versioning adopted (v0.13.0)
- [x] GHCR integration successful with lowercase image names
- [x] CI pipeline stabilized with pinned Trivy versions
- [x] Repo hygiene files added (CODEOWNERS, CONTRIBUTING.md, SECURITY.md)

## 📝 Notes
Learned how to enforce Git discipline with branch protection and semantic versioning.
Stabilized CI/CD pipeline by fixing GHCR naming issues.
Improved repo hygiene with contributor and security guidelines.

---

# 📄 Day 14 – Kubernetes Local Deployment

## 🎯 Goal
Deploy FastAPI + PostgreSQL on a local Kubernetes cluster (Kind), validate pods and services, and ensure application endpoints are accessible via Kubernetes networking.

## ⚙️ Setup & Commands
```bash
# Feature branch workflow
git checkout -b feature/day14-k8s-baseline
git add .
git commit -m "Day 14: Kubernetes local deployment"
git push origin feature/day14-k8s-baseline

# Merge into dev → main
git checkout dev
git merge feature/day14-k8s-baseline
git push origin dev
git checkout main
git merge dev
git push origin main

# Tag milestone
git tag v0.14.0
git push origin v0.14.0

# Create Kind cluster
kind create cluster --name day14-cluster
kubectl get nodes
kubectl cluster-info

# Apply Postgres manifests
kubectl apply -f k8s/postgres-deployment.yaml
kubectl apply -f k8s/postgres-service.yaml

# Apply FastAPI manifests
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/pod.yaml

# Verify pods and logs
kubectl get pods -o wide
kubectl logs <fastapi-pod>
kubectl logs <postgres-pod>
```

## 📸 Evidence 
- Screenshot: Kind cluster creation and node readiness (`kubectl get nodes`)
  ![Kind Cluster Creation.png](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2014%20Kind%20Cluster%20Creation.png)
- Screenshot: Postgres deployment + service applied, pod running healthy 
  ![Healthy pods startup](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2014%20FastAPI%20Logs%20(Healthy%20Startup).png)
- Screenshot: FastAPI deployment initially failing (`CrashLoopBackOff`) until DB created 
  ![FastAPI Pods Recovering to Running](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2014%20FastAPI%20Pods%20Recovering%20to%20Running.png)
- Screenshot: FastAPI deployment, two pods running successfully 
  ![Initial FastAPI Pod + Deployment Apply](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2014%20Initial%20FastAPI%20Pod%20%2B%20Deployment%20Apply.png)
- Screenshot: Standalone FastAPI pod recreated with `DATABASE_URL` env var, logs showing Uvicorn startup 
  ![FastAPI Deployment Patched with DATABASE_URL](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2014%20FastAPI%20Deployment%20Patched%20with%20DATABASE_URL.png)
- Screenshot: `kubectl describe deployment fastapi-deployment` showing replicas and GHCR image reference 
  ![ReplicaSet Verification](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2014%20ReplicaSet%20Verification.png)
- Screenshot: `kubectl logs` for FastAPI pods → Application startup complete 
  ![Node & System Pods Health](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2014%20Node%20%26%20System%20Pods%20Health.png)
- Screenshot: `kubectl logs` for Postgres pod → DB initialized and ready 
  ![Postgres Logs (Initialization & Ready State)](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2014%20Postgres%20Logs%20(Initialization%20%26%20Ready%20State).png)

## 🛠️ Troubleshooting Logs 
**Issue:** FastAPI pods failed with CrashLoopBackOff because Postgres service was missing.
**Resolution:** Applied `postgres-deployment.yaml` and `postgres-service.yaml`.

**Issue:** Standalone FastAPI pod update rejected (immutable spec).
**Resolution:** Deleted pod and re‑applied manifest with `DATABASE_URL` env var.

## ✅ Validation Checklist 
- [x] Kind cluster created and node Ready 
- [x] Postgres deployment + service healthy 
- [x] FastAPI deployment scaled to 2 pods, both Running 
- [x] Standalone FastAPI pod recreated with correct env vars 
- [x] Logs confirmed FastAPI + Postgres connected successfully 

## 📝 Notes 
Learned how to manage Kubernetes manifests for both deployments and standalone pods.  
Debugged CrashLoopBackOff by ensuring DB service readiness.  
Handled immutable pod spec errors by deleting and re‑applying manifests.  
Validated FastAPI endpoints running inside Kubernetes cluster.  
Tagged release Day 14 – Kubernetes Deployment milestone.  

---

# 📄 Day 15 – Kubernetes Advanced Services & Monitoring

## 🎯 Goal
Integrate Redis, persistent Postgres storage, and monitoring stack (Prometheus + Grafana) into the Kubernetes cluster, validate FastAPI endpoints, and ensure observability of the application.

## ⚙️ Setup & Commands

```bash
# Feature branch workflow
git checkout -b feature/day15-k8s-services-monitoring
git add .
git commit -m "Day 15: Kubernetes advanced services + monitoring"
git push origin feature/day15-k8s-services-monitoring

# Merge into dev → main
git checkout dev
git merge feature/day15-k8s-services-monitoring
git push origin dev
git checkout main
git merge dev
git push origin main

# Tag milestone
git tag v0.15.0
git push origin v0.15.0

# Create Kind cluster
kind create cluster --name day15-cluster
kubectl config use-context kind-day15-cluster
kubectl get nodes
kubectl cluster-info
```

## Apply Configurations and Deployments
- Apply ConfigMap, Secret, FastAPI Deployment + Service:
  ```bash
  kubectl apply -f k8s/configmap.yaml
  kubectl apply -f k8s/secret.yaml
  kubectl apply -f k8s/deployment.yaml
  kubectl apply -f k8s/fastapi-service.yaml
  ```
- Apply Postgres manifests with PVC:
  ```bash
  kubectl apply -f k8s/postgres-pvc.yaml
  kubectl apply -f k8s/postgres-deployment.yaml)
  kubectl apply -f k8s/postgres-service.yaml)
  ```
- Apply Redis manifests:
  ```bash
  kubectl apply -f k8s/redis-deployment.yaml)
  kubectl apply -f k8s/redis-service.yaml)
  ```
- Apply monitoring stack:
  ```bash
  kubectl apply -f monitoring/prometheus-configmap.yaml)
  kubectl apply -f monitoring/prometheus-deployment.yaml)
  kubectl apply -f monitoring/prometheus-service.yaml)
  kubectl apply -f monitoring/grafana-deployment.yaml)
  kubectl apply -f monitoring/grafana-service.yaml)
  ```
 
## Verification and Testing Steps:
- Verify pods, services, and logs:
```bash 
kubectl get pods 
kubectl get svc 
kubectl logs -l app=fastapi 
kubectl exec -it fastapi-deployment-<pod> -- printenv | grep REDIS_URL 
```
- Port-forward dashboards:
```bash 
kubectl port-forward svc/prometheus 9090:9090 
kubectl port-forward svc/grafana 3000:3000 
```
- Test FastAPI endpoints:
```bash 
curl -X POST "http://<nodeIP>:30080/send-task/?msg=hello" 
curl http://<nodeIP>:30080/messages/ 
curl -X POST http://<nodeIP>:30080/users/ -H "Content-Type: application/json" -d '{"name":"Chandan","email":"chandan@example.com"}' 
curl http://<nodeIP>:30080/users/ 
curl http://<nodeIP>:30080/health 
curl http://<nodeIP>:30080/metrics 
```

## Evidence

- **Screenshot:** Kind cluster creation and node readiness (`kubectl get nodes`)
  ![Clusters Pods Services](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/feature/day15-services-configs-secrets/docs/screenshots/day%2015/Cluster%20Pods%20Services.png)
- **Screenshot:** Postgres pod running with PVC mounted
  ![Persistence](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/feature/day15-services-configs-secrets/docs/screenshots/day%2015/Persistence.png)
- **Screenshot:** Prometheus UI via port-forward (`localhost:9090`)
  ![Prometheus](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/feature/day15-services-configs-secrets/docs/screenshots/day%2015/Prometheus.png)
- **Screenshot:** Grafana dashboard accessible (`localhost:3000`)
  ![Grafana](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/feature/day15-services-configs-secrets/docs/screenshots/day%2015/Grafana.png)
- **Screenshot:** Successful FastAPI CRUD operations via curl
  ![FastAPI Endpoints CRUD](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/feature/day15-services-configs-secrets/docs/screenshots/day%2015/FastAPI%20Endpoints%20CRUD.png)

## Troubleshooting Logs

**Issue:** FastAPI pods failed due to incorrect DB secret encoding.
**Resolution:** Re-applied `secret.yaml` with base64‑encoded `DATABASE_URL`, restarted deployment.
```
echo -n "postgresql://postgres:postgres@db:5432/portfolio_db" | base64
```

## Validation Checklist

- [x] Kind cluster created and node Ready
- [x] ConfigMap + Secret applied successfully
- [x] FastAPI deployment running with DB + Redis connectivity
- [x] Postgres PVC mounted and DB service healthy
- [x] Prometheus and Grafana deployed and accessible via port-forward
- [x] FastAPI endpoints tested with CRUD + background tasks
- [x] `/metrics` endpoint exposing Prometheus metrics

## Notes
* Learned how to integrate multiple services (Postgres, Redis, Prometheus, Grafana) into Kubernetes.
* Debugged secret encoding issues and rollout restarts.
* Validated persistence with PVC and observability with monitoring stack.
* Tagged release v0.15.0 – Kubernetes Advanced Services & Monitoring milestone.

---

# 📄 Day 16 – Kubernetes Namespace & RBAC

## 🎯 Goal
Isolate workloads into a dedicated namespace, configure RBAC with ServiceAccount, Role, and RoleBinding for FastAPI, and ensure secure access to ConfigMaps and Secrets.

## ⚙️ Setup & Commands

```bash
# Feature branch workflow
git checkout -b feature/day16-k8s-namespace-rbac
git add .
git commit -m "Day 16: Kubernetes namespace + RBAC"
git push origin feature/day16-k8s-namespace-rbac

# Merge into dev → main
git checkout dev
git merge feature/day16-k8s-namespace-rbac
git push origin dev
git checkout main
git merge dev
git push origin main

# Tag milestone
git tag v0.16.0
git push origin v0.16.0

# Reset Kind cluster
kind delete cluster --name cloudnative-cluster
kubectl config delete-cluster kind-cloudnative-cluster
kubectl config unset contexts.kind-cloudnative-cluster
kind create cluster --name cloudnative-cluster
kubectl cluster-info
```

## Apply Namespace & RBAC
```bash
kubectl apply -f k8s/namespace.yaml --validate=false
kubectl apply -f k8s/fastapi-serviceaccount.yaml
kubectl apply -f k8s/fastapi-role.yaml
kubectl apply -f k8s/fastapi-rolebinding.yaml
kubectl get ns
kubectl get sa -n cloudnative-devops
kubectl get role,rolebinding -n cloudnative-devops
```

## Apply Configurations and Deployments

```bash
# Configs
kubectl apply -f k8s/configmap.yaml -n cloudnative-devops
kubectl apply -f k8s/secret.yaml -n cloudnative-devops

# Postgres
kubectl apply -f k8s/postgres-pvc.yaml -n cloudnative-devops
kubectl apply -f k8s/postgres-deployment.yaml -n cloudnative-devops
kubectl apply -f k8s/postgres-service.yaml -n cloudnative-devops

# Redis
kubectl apply -f k8s/redis-deployment.yaml -n cloudnative-devops
kubectl apply -f k8s/redis-service.yaml -n cloudnative-devops

# FastAPI
kubectl apply -f k8s/deployment.yaml -n cloudnative-devops
kubectl apply -f k8s/fastapi-service.yaml -n cloudnative-devops

# Monitoring stack
kubectl apply -f monitoring/prometheus-configmap.yaml -n cloudnative-devops
kubectl apply -f monitoring/prometheus-deployment.yaml -n cloudnative-devops
kubectl apply -f monitoring/prometheus-service.yaml -n cloudnative-devops
kubectl apply -f monitoring/grafana-deployment.yaml -n cloudnative-devops
kubectl apply -f monitoring/grafana-service.yaml -n cloudnative-devops
```

## Verification and Testing Steps
```bash
kubectl get pods -n cloudnative-devops
kubectl describe pod fastapi-deployment-<pod-id> -n cloudnative-devops
kubectl logs fastapi-deployment-<pod-id> -n cloudnative-devops
kubectl get sa -n cloudnative-devops
kubectl get role,rolebinding -n cloudnative-devops
```
*Verified FastAPI pods bound to fastapi-sa.*
*Confirmed ConfigMap and Secret values injected correctly.*
*Checked monitoring stack pods running in namespace.*

## Evidence 
- Screenshot: Namespace creation and ServiceAccount listing (`kubectl get ns`, `kubectl get sa`). 
  ![Namespace & RBAC Validation.png](https://github.com/ChandanKolambe/cloudnative-devops-portfolio/blob/main/docs/screenshots/day%2016/Namespace%20%26%20RBAC%20Validation.png)
- Screenshot: Role + RoleBinding applied (`kubectl get role,rolebinding`). 
  ![Cluster Setup & Namespace Creation.png](https://github.com/ChandanKolambe/cloudnative-devops-portfolio/blob/main/docs/screenshots/day%2016/Cluster%20Setup%20%26%20Namespace%20Creation.png)
- Screenshot: Application & Monitoring Deployment
  ![Application & Monitoring Deployment.png](https://github.com/ChandanKolambe/cloudnative-devops-portfolio/blob/main/docs/screenshots/day%2016/Application%20%26%20Monitoring%20Deployment.png)

## Troubleshooting Logs 
**Issue:** FastAPI pods failed due to missing Secrets.  
**Resolution:** Applied secret.yaml before deployment.
  
**Issue:** RoleBinding misconfigured.  
**Resolution:** Corrected roleRef to match fastapi-role.

**Issue:** Image mismatch.  
**Resolution:** Retagged and pushed Docker image to GHCR + Docker Hub.
```bash
docker build -t ghcr.io/chandankolambe/cloudnative-devops-portfolio/app:0.16.0 .
docker push ghcr.io/chandankolambe/cloudnative-devops-portfolio/app:0.16.0
docker tag ghcr.io/chandankolambe/cloudnative-devops-portfolio/app:0.16.0 chandankolambe/fastapi-app:0.16.0
docker push chandankolambe/fastapi-app:0.16.0
kubectl rollout restart deployment fastapi-deployment -n cloudnative-devops
```

## Validation Checklist  
- [x] Namespace `cloudnative-devops` created  
- [x] ServiceAccount `fastapi-sa` applied  
- [x] Role + RoleBinding applied successfully  
- [x] ConfigMap + Secret injected into pods  
- [x] FastAPI deployment bound to ServiceAccount  
- [x] Postgres + Redis pods running in namespace  
- [x] Monitoring stack deployed in namespace   

## Notes
* Learn how to isolate workloads using namespaces.
* Implement RBAC with least privilege for FastAPI.
* Debugged RoleBinding and Secret application order.
* Tagged release v0.16.0 – Kubernetes Namespace & RBAC milestone.

---

# 📄 Day 17 – Kubernetes Ingress & TLS

## 🎯 Goal
Expose FastAPI service externally using Kubernetes Ingress, configure TLS for secure communication, and validate endpoints over HTTPS.

## ⚙️ Setup & Commands

```bash
# Feature branch workflow
git checkout -b feature/day17-ingress-tls
git add .
git commit -m "Day 17: Kubernetes ingress + TLS"
git push origin feature/day17-ingress-tls

# Merge into dev → main
git checkout dev
git merge feature/day17-ingress-tls
git push origin dev
git checkout main
git merge dev
git push origin main

# Tag milestone
git tag v0.17.0
git push origin v0.17.0
```

## Apply Ingress & TLS
```bash
# NGINX ingress controller
kubectl apply -f k8s/ingress-nginx.yaml

# TLS secret (self-signed cert)
kubectl create secret tls fastapi-tls \
  --cert=certs/tls.crt \
  --key=certs/tls.key -n cloudnative-devops

# Ingress resource
yaml file: k8s/fastapi-ingress.yaml (apply below)
kubectl apply -f k8s/fastapi-ingress.yaml -n cloudnative-devops
```

## Verify ingress and routing status:
```bash
kubectl get ingress -n cloudnative-devops
default describe ingress fastapi-ingress -n cloudnative-devops # detailed info about ingress resource.
```
Verify with:
- `kubectl get pods -n cloudnative-devops`
- `kubectl get svc -n cloudnative-devops`
- `curl -k https://fastapi.local/users/`
- `curl -k https://fastapi.local/health`
- `curl -k https://fastapi.local/metrics`
Verified ingress routing to FastAPI service.
Confirmed TLS termination with self-signed certificate.
Endpoints accessible securely over HTTPS.

## 📸 Evidence:
- Screenshot: Ingress resource created and listed (`kubectl get ingress`)  
  ![Ingress Resource Created with TLS Rule.png](https://github.com/ChandanKolambe/cloudnative-devops-portfolio/blob/main/docs/screenshots/day%2017/Ingress%20Resource%20Created%20with%20TLS%20Rule.png)
  ![Ingress Controller Pod Running.png](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2017/Ingress%20Controller%20Pod%20Running.png)
- Screenshot: TLS secret applied (`kubectl get secret fastapi-tls`)  
  ![TLS Certificate.png](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2017/TLS%20Certificate.png)
- Screenshot: FastAPI endpoints accessible via HTTPS (`curl -k https://fastapi.local/health`)  
  ![HTTPS Health Endpoint Verified via Curl 1.png](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2017/HTTPS%20Health%20Endpoint%20Verified%20via%20Curl%201.png)
  ![HTTPS Health Endpoint Verified via Curl 2.png](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2017/HTTPS%20Health%20Endpoint%20Verified%20via%20Curl%202.png)

## 🛠️ Troubleshooting Logs:
- Issue: Ingress TLS Connection Failure
  Resolution: Forwarded ingress controller service from `443` to `8443`.
 
## ✅ Validation Checklist:
- [x] NGINX ingress controller deployed 
- [x] TLS secret created and applied 
- [x] FastAPI ingress resource applied successfully 
- [x] Endpoints accessible via HTTPS (/users, /health, /metrics) 
- [x] Verified secure communication with TLS termination 

## 📝 Notes:
* learned how to configure Kubernetes Ingress for external access.
* Implemented TLS with self-signed certificates for secure communication.
* Debugged routing and certificate issues to ensure FastAPI endpoints are accessible over HTTPS.
* Tagged release v0.17.0 – Kubernetes Ingress & TLS milestone.

---

# 📄 Day 18 – Kubernetes Probes & Resource Limits

## 🎯 Goal
Add liveness and readiness probes to FastAPI deployment, define CPU/memory requests & limits, and validate pod restart behavior under failure scenarios.

## ⚙️ Setup & Commands

### Bash Commands
```bash
# Feature branch workflow
git checkout -b feature/day18-probes-resources
git add .
git commit -m "Day 18: Kubernetes probes + resource limits"
git push origin feature/day18-probes-resources

# Merge into dev → main
git checkout dev
git merge feature/day18-probes-resources
git push origin dev
git checkout main
git merge dev
git push origin main

# Tag milestone
git tag v0.18.0
git push origin v0.18.0
```

### Apply Probes & Resource Limits
```bash
# FastAPI deployment with probes and resource limits
kubectl apply -f k8s/deployment.yaml -n cloudnative-devops

# Verify probes
kubectl describe deployment fastapi-deployment -n cloudnative-devops | grep -A5 Liveness
kubectl describe deployment fastapi-deployment -n cloudnative-devops | grep -A5 Readiness

# Verify resource requests/limits
kubectl describe pod fastapi-deployment-<pod-id> -n cloudnative-devops | grep -A5 "Limits"
```

### Verification and Testing Steps
```bash
# Watch pod status
kubectl get pods -n cloudnative-devops -w
```
 
## 📸 Evidence 
- Screenshot: Deployment manifest showing liveness/readiness probes  
  ![Pod Probe Configuration & Events.png](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/feature/day18-probes-resources/docs/screenshots/day%2018/Pod%20Probe%20Configuration%20%26%20Events.png)
- Screenshot: Endpoint Tested  
  ![Health Endpoint Validation Post‑Recovery.png](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/feature/day18-probes-resources/docs/screenshots/day%2018/Health%20Endpoint%20Validation%20Post%E2%80%91Recovery.png)
 
## 🛠️ Troubleshooting Logs 
**Issue:** Pod failed to restart after simulated crash.  
**Resolution:** Corrected liveness probe path to /health and re-applied deployment.  
  ![Deployment YAML with Invalid Probe Paths.png](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/feature/day18-probes-resources/docs/screenshots/day%2018/Deployment%20YAML%20with%20Invalid%20Probe%20Paths.png)  
  ![FastAPI Pod Restart Evidence (Liveness Probe Failure).png](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/feature/day18-probes-resources/docs/screenshots/day%2018/FastAPI%20Pod%20Restart%20Evidence%20(Liveness%20Probe%20Failure).png)
 
## ✅ Validation Checklist 
- [x] Liveness probe applied and verified  
- [x] Readiness probe applied and verified  
- [x] Pod restart triggered successfully under failure  
- [x] Resource requests and limits enforced  
- [x] FastAPI endpoints responsive after probe validation  

## 📝 Notes  
l learned how to configure probes for resilience and resource limits for stability. Validated automatic pod restart behavior and readiness gating. Adjusted probe thresholds and resource values to balance reliability and performance. Tagged release v0.18.0 – Kubernetes Probes & Resource Limits milestone.

---

# 📄 Day 19 – Kubernetes Metrics Server & HPA

## 🎯 Goal
Deploy Metrics Server to enable resource monitoring, configure Horizontal Pod Autoscaler (HPA) for FastAPI, and validate autoscaling behavior under load.

## ⚙️ Setup & Commands
### Bash Commands
```bash
# Feature branch workflow
git checkout -b feature/day19-hpa
git add .
git commit -m "Day 19: Kubernetes metrics-server + HPA"
git push origin feature/day19-hpa

# Merge into dev → main
git checkout dev
git merge feature/day19-hpa
git push origin dev
git checkout main
git merge dev
git push origin main

# Tag milestone
git tag v0.19.0
git push origin v0.19.0
```
### Deploy Metrics Server
```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl get deployment metrics-server -n kube-system
kubectl logs -n kube-system deploy/metrics-server
```
### Patch Metrics Server for TLS
```bash
kubectl -n kube-system patch deployment metrics-server \
  --type='json' -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl rollout restart deployment metrics-server -n kube-system
kubectl top nodes
kubectl top pods -n cloudnative-devops
```
### Apply HPA and Verify
```bash
kubectl apply -f k8s/hpa.yaml
kubectl get hpa -n cloudnative-devops
kubectl describe hpa fastapi-hpa -n cloudnative-devops
```
### Load Testing & Verification Steps:
```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8443:443
def test with hey:
hay -z 60s -c 50 https://fastapi.local:8443/health
kubectl get hpa fastapi-hpa -n cloudnative-devops --watch 
kubectl get pods -n cloudnative-devops --watch 
```
> Verified Metrics Server patched with `--kubelet-insecure-tls`.
> Confirmed `kubectl top` commands returned metrics.
> Observed HPA scaling FastAPI pods up under load and scaling down when idle.

## 📸 Evidence
- **Screenshot:** Metrics Server patched with insecure TLS argument [View Image](https://github.com/ChandanKolambe/cloudnative-devops-portfolio/blob/feature/day19-hpa/docs/screenshots/day%2019/Patching%20Metrics%20Server%20for%20Insecure%20TLS.png)
  ![Metrics Server Deployment Attempt](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/feature/day19-hpa/docs/screenshots/day%2019/Metrics%20Server%20Deployment%20Attempt.png)
  ![Patching Metrics Server for Insecure TLS](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/feature/day19-hpa/docs/screenshots/day%2019/Patching%20Metrics%20Server%20for%20Insecure%20TLS.png)
- **Screenshot:** HPA resource created and scaling events visible.
  ![HPA Created for FastAPI Deployment](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/feature/day19-hpa/docs/screenshots/day%2019/HPA%20Created%20for%20FastAPI%20Deployment.png)
  ![HPA details after scale up](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/feature/day19-hpa/docs/screenshots/day%2019/HPA%20details%20after%20scale%20up.png)
  ![HPA Scale‑Down Recovery](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/feature/day19-hpa/docs/screenshots/day%2019/HPA%20Scale%E2%80%91Down%20Recovery.png)
- **Screenshot:** Load test results (hey) showing increased CPU usage and pod scaling.
  ![Load test hey pushes FastAPI pods to high CPU](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/feature/day19-hpa/docs/screenshots/day%2019/Load%20test%20hey%20pushes%20FastAPI%20pods%20to%20high%20CPU.png)
  ![Port Forwarding Setup](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/feature/day19-hpa/docs/screenshots/day%2019/Port%20Forwarding%20Setup.png)

## 🛠️ Troubleshooting Logs
- **Issue:** Metrics Server failed to provide metrics due to TLS handshake errors.
  **Resolution:** Patched deployment with `--kubelet-insecure-tls` and restarted rollout.

## ✅ Validation Checklist 
- [x] Metrics Server deployed and patched with insecure TLS 
- [x] kubectl top nodes/pods returned metrics successfully 
- [x] HPA applied and observed scaling events under load 
- [x] FastAPI endpoints responsive during scaling 
- [x] Ingress routing corrected via port‑forward 8443:443 

## 📝 Notes
Learned how to configure Metrics Server for monitoring, patch TLS issues, and validate HPA scaling under real load. Debugged ingress routing mismatch and confirmed autoscaling behavior. Tagged release v0.19.0 – Kubernetes Metrics Server & HPA milestone.

---

# 📄 Day 20 – Helm Chart Basics

## 🎯 Goal
Create a Helm chart for the FastAPI app, parameterize key values (image, replicas, resources, probes), test `helm install` and `helm upgrade`, and commit chart to repository.

## ⚙️ Setup & Commands

### Bash Commands
```bash
# Feature branch workflow
git checkout -b feature/day20-helm-chart
git add .
git commit -m "Day 20: Helm chart basics"
git push origin feature/day20-helm-chart

# Merge into dev → main
git checkout dev
git merge feature/day20-helm-chart
git push origin dev
git checkout main
git merge dev
git push origin main

# Tag milestone
git tag v0.20.0
git push origin v0.20.0
```

### Build & Push Image
```bash
docker build -t ghcr.io/chandankolambe/cloudnative-devops-portfolio/app:0.20.0 .
docker push ghcr.io/chandankolambe/cloudnative-devops-portfolio/app:0.20.0
```

### Helm Chart Lint & Install
```bash
helm lint helm/fastapi
helm install fastapi helm/fastapi -n cloudnative-devops --create-namespace
kubectl get pods -n cloudnative-devops
kubectl describe deployment fastapi-fastapi-deployment -n cloudnative-devops
```

### Uninstall & Cleanup
```bash
helm uninstall fastapi -n cloudnative-devops
helm list -n cloudnative-devops
kubectl delete deploy fastapi-deployment -n cloudnative-devops
kubectl delete svc fastapi-service -n cloudnative-devops 
kubectl get all -n cloudnative-devops 
```

### Re‑install & Verify 
```bash 
helm install fastapi helm/fastapi -n cloudnative-devops --create-namespace 
helm lint helm/fastapi 
kubectl get pods -n cloudnative-devops 
```
 
### Upgrade Workflow 
```bash 
# Edited values.yaml → changed replicaCount: 3 
helm upgrade fastapi helm/fastapi - n cloudnative‑devops 
kubectl get pods ‑ n cloudnative‑devops 
```
 
### Verify Service 
bash kubectl port-forward svc/fastapi-fastapi-service 8000:8000 ‑ n cloudnative‑devops curl http://localhost:8000/health 
```
 
### Final Cleanup 
bash helm uninstall fastapi ‑ n cloudnative‑devops 
```

## 📸 Evidence
- Screenshot: Helm chart lint & install successful
  ![Helm Chart Deployment FastAPI Install](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2020/Helm%20Chart%20Deployment%20FastAPI%20Install.png)
- Screenshot: Pods running after helm install.
  ![Helm Chart Verification](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2020/Helm%20Chart%20Verification.png)
- Screenshot: Upgrade applied with replicaCount change.
  ![Helm Upgrade & Cleanup](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2020/Helm%20Upgrade%20%26%20Cleanup.png)

## 🛠️ Troubleshooting Logs
Issue: None major encountered during chart creation, install, upgrade, and cleanup.
tested Helm chart worked as expected after lint, install, upgrade, and uninstall cycles.

## ✅ Validation Checklist  
- [x] Helm chart created for FastAPI app  
- [x] Image built and pushed to GHCR  
- [x] Chart linted successfully  
- [x] Installed chart and verified pods running  
- [x] Upgrade tested with replicaCount change  
- [x] Service verified via port-forward and /health endpoint  
- [x] Chart committed to repository   

## 📝 Notes
Learned Helm chart basics: parameterization of values, install/upgrade workflow, and cleanup. Validated chart functionality end-end tagged release v0.20.0 – Helm Chart Basics milestone.

---

# 📄 Day 21 – Helm Chart Enhancements (ConfigMaps & Secrets)

## 🎯 Goal
Enhance the Helm chart by adding ConfigMaps and Secrets for application configuration and sensitive data, parameterize values in `values.yaml`, and validate pod behavior after upgrades.

## ⚙️ Setup & Commands
### Bash Commands
```bash
# Feature branch workflow
git checkout -b feature/day21-helm-config-secrets
git add .
git commit -m "Day 21: Helm chart enhancements with ConfigMaps & Secrets"
git push origin feature/day21-helm-config-secrets

# Merge into dev → main
git checkout dev
git merge feature/day21-helm-config-secrets
git push origin dev
git checkout main
git merge dev
git push origin main

# Tag milestone
git tag v0.21.0
git push origin v0.21.0
```
### Helm Chart Updates
```bash
# Added ConfigMap and Secret templates
helm lint helm/fastapi

# Install chart with ConfigMaps & Secrets
helm install fastapi helm/fastapi -n cloudnative-devops --create-namespace
kubectl get pods -n cloudnative-devops
kubectl describe pod <fastapi-pod> -n cloudnative-devops

# Upgrade workflow after editing values.yaml
helm upgrade fastapi helm/fastapi -n cloudnative-devops
kubectl get pods -n cloudnative-devops
```
### Verify Service
```bash
kubectl port-forward svc/fastapi-fastapi-service 8000:8000 -n cloudnative-devops
curl http://localhost:8000/health```
### Final Cleanup
```bash
helm uninstall fastapi -n cloudnative-devops```
```
## 📸 Evidence 
- Screenshot: Pod description showing injected environment variables from ConfigMap/Secret 
  ![Helm RBAC Deployment Verification](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2021/Helm%20RBAC%20Deployment%20Verification.png)
  ![RBAC and Namespace Validation](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2021/RBAC%20and%20Namespace%20Validation.png)
- Screenshot: Upgrade applied with updated values.yaml 
  ![Helm Upgrade & Replica Scaling Test](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2021/Helm%20Upgrade%20%26%20Replica%20Scaling%20Test.png)
- Screenshot: Health endpoint accessible after upgrade  
  ![FastAPI Swagger UI Verification](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2021/FastAPI%20Swagger%20UI%20Verification.png)

## ✅ Validation Checklist 
- [x] ConfigMaps added and applied via Helm chart 
- [x] Secrets created and injected into pods securely 
- [x] Chart linted successfully 
- [x] Installed chart and verified pods running with configuration values 
- [x] Upgrade tested with updated values.yaml 
- [x] Service verified via port‑forward and /health endpoint  

## 📝 Notes 
Learned how to manage application configuration and sensitive data using Helm templates for ConfigMaps and Secrets. Validated pod behavior after upgrades and ensured secure injection of environment variables.

---

# 📄 Day 22 – Observability & Security Hardening

## 🎯 Goal
Strengthen the portfolio project by introducing observability and security-focused improvements across the deployment workflow. This milestone focuses on monitoring via Prometheus and Grafana, secure health-check validation, and a more structured Helm-based deployment flow for the FastAPI application.

## ⚙️ Setup & Commands

### Bash Commands
```bash
# Feature branch workflow
git checkout -b feature/day22-observability-security
git add .
git commit -m "Day 22: observability and security hardening"
git push origin feature/day22-observability-security

# Merge into dev → main
git checkout dev
git merge feature/day22-observability-security
git push origin dev

git checkout main
git merge dev
git push origin main

# Tag milestone
git tag -a v0.22.0 -m "Day 22 – Observability & Security Hardening"
git push origin v0.22.0
```

### Helm & Kubernetes Setup
```bash
# Bootstrap cluster and install dependencies
setup.sh

# Deploy app, infra, and monitoring charts
helm lint charts/fastapi charts/infra charts/monitoring

helm upgrade --install fastapi charts/fastapi \
  -n cloudnative-devops --create-namespace

helm upgrade --install infra charts/infra \
  -n cloudnative-devops --create-namespace

helm upgrade --install monitoring charts/monitoring \
  -n cloudnative-devops --create-namespace
```

### Verify Pods & Services
```bash
kubectl get pods -n cloudnative-devops
kubectl get svc -n cloudnative-devops
kubectl get sa,role,rolebinding -n cloudnative-devops
kubectl get ingress -n cloudnative-devops
```

### Verify Application Endpoints
```bash
kubectl port-forward svc/fastapi-service 8000:8000 -n cloudnative-devops

curl http://localhost:8000/health
curl http://localhost:8000/metrics
curl http://localhost:8000/users/

curl -vk https://fastapi.local:8443/health
```

### Final Cleanup
```bash
helm uninstall fastapi -n cloudnative-devops
helm uninstall infra -n cloudnative-devops
helm uninstall monitoring -n cloudnative-devops
```

## 📸 Evidence

- Screenshot: FastAPI health, users, and metrics endpoints validated successfully  
  ![FastAPI Health, Users, and Metrics Endpoints](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2022/FastAPI%20Health,%20Users,%20and%20Metrics%20Endpoints.png)

- Screenshot: Automated tests and secure health-check validation  
  ![FastAPI Tests & Secure Health Check](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2022/FastAPI%20Tests%20%26%20Secure%20Health%20Check.png)

- Screenshot: Monitoring stack deployed successfully via Helm  
  ![Monitoring Stack Deployed with Helm](https://raw.githubusercontent.com/ChandanKolambe/cloudnative-devops-portfolio/refs/heads/main/docs/screenshots/day%2022/Monitoring%20Stack%20Deployed%20with%20Helm.png)

## ✅ Validation Checklist
- [x] Prometheus and Grafana monitoring stack deployed via Helm
- [x] FastAPI health endpoint validated successfully
- [x] Metrics endpoint exposed and reachable
- [x] Test flow and secure health-check behavior validated
- [x] Helm deployment workflow tested for app, infra, and monitoring charts

## 📝 Notes
This milestone improved the project’s operational visibility and deployment hardening. Key lessons included setting up observability with Prometheus/Grafana, validating service health through endpoints, and organizing the Kubernetes deployment workflow using Helm charts more cleanly.

---

# 📄 Day 23 – Kubernetes Storage (PVs, PVCs, StatefulSets)

## 🎯 Goal
Introduce persistent storage into the portfolio project by creating PersistentVolumes (PVs) and PersistentVolumeClaims (PVCs), and deploying Postgres with StatefulSets to ensure durable data across pod restarts.

## ⚙️ Setup & Commands

### Bash Commands
```bash
# Feature branch workflow
git checkout -b feature/day23-storage
git add .
git commit -m "Day 23: Kubernetes storage with PVs, PVCs, StatefulSets"
git push origin feature/day23-storage

# Merge into dev → main
git checkout dev
git merge feature/day23-storage
git push origin dev

git checkout main
git merge dev
git push origin main

# Tag milestone
git tag -a v0.23.0 -m "Day 23 – Kubernetes Storage"
git push origin v0.23.0
```

### Helm & Kubernetes Setup
```bash
# Lint updated Helm charts with storage templates
helm lint charts/fastapi charts/postgres

# Install Postgres StatefulSet with PVCs
helm upgrade --install postgres charts/postgres \
  -n cloudnative-devops --create-namespace

# Verify pods and PVCs
kubectl get pods -n cloudnative-devops
kubectl get pvc -n cloudnative-devops
kubectl get pv
```

### Test Persistence
```bash
# Insert sample data into Postgres
kubectl exec -it <postgres-pod> -n cloudnative-devops -- psql -U postgres -d appdb -c "INSERT INTO test VALUES (1, 'Day23');"

# Delete pod to simulate restart
kubectl delete pod <postgres-pod> -n cloudnative-devops</kubeclt>
 
# Verify data persists after pod recreation 
kubectl exec -it <new-postgres-pod> -n cloudnative-devops -- psql -U postgres -d appdb -c "SELECT * FROM test;"
```
 
### Final Cleanup 
```bash 
helm uninstall postgres -n cloudnative-devops 
kubectl get pvc -n cloudnative-devops 
kubectl get pv 
```
 
## 📸 Evidence 
- Screenshot: PVC bound to PV and mounted in Postgres pod  
  ![PVPVC Binding Status.png](https://github.com/ChandanKolambe/cloudnative-devops-portfolio/blob/main/docs/screenshots/day%2023/PVPVC%20Binding%20Status.png)
- Screenshot: Pod restart with StatefulSet maintaining identity  
  ![PVC Lifecycle After Helm Uninstall.png](https://github.com/ChandanKolambe/cloudnative-devops-portfolio/blob/main/docs/screenshots/day%2023/PVC%20Lifecycle%20After%20Helm%20Uninstall.png)
- Screenshot: Data persisted after pod deletion and recreation 
  ![Redis PVC Persistence Test.png](https://github.com/ChandanKolambe/cloudnative-devops-portfolio/blob/main/docs/screenshots/day%2023/Redis%20PVC%20Persistence%20Test.png)
  ![Postgres PVC Persistence Verified.png](https://github.com/ChandanKolambe/cloudnative-devops-portfolio/blob/main/docs/screenshots/day%2023/Postgres%20PVC%20Persistence%20Verified.png)
 
## ✅ Validation Checklist 
[x] PVs and PVCs created successfully  
[x] StatefulSet deployed for Postgres  
[x] PVC bound to PV and mounted in pod  
[x] Data persisted across pod restarts  
[x] Helm chart updated with storage templates  
[x] Changes committed and tagged release v0.23.0  

## 📝 Notes
This milestone introduced Kubernetes storage primitives to ensure durability of application data. Learned how to configure PVs, PVCs, and StatefulSets, validate persistence across pod restarts, and integrate storage into Helm charts.

---

# 📄 Day 24 – Security Hardening (PSS, SecurityContexts & NetworkPolicies)

## 🎯 Goal
Implement a Zero-Trust security posture within the local cluster by enforcing the Kubernetes Baseline Pod Security Standard (PSS), locking container permissions via unprivileged SecurityContext definitions, and microsegmenting network traffic utilizing native NetworkPolicies.

## ⚙️ Setup & Commands

### Bash Commands
```bash
# Feature branch workflow
git checkout -b feature/day24-security-labs
git add .
git commit -m "feat(security): implement PSS, securityContexts, and network policies"
git push origin feature/day24-security-labs

# Merge into dev (Using merge commit)
git checkout dev
git merge feature/day24-security-labs
git push origin dev

# Merge into main (Using rebase and merge flow)
git checkout main
git pull origin main

# Sync local dev after server-side rebase
git checkout dev
git reset --hard main
git push origin dev --force

# Tag milestone release
git tag -a v0.24.0 -m "Release v0.24.0: Day 24 – Security Hardening Labs"
git push origin v0.24.0
```

### Namespace Security & Verification
```bash
# Verify Pod Security Standard labels applied to the workspace namespace
kubectl get ns cloudnative-devops -o jsonpath='{.metadata.labels}' | jq .

# Verify dropping of capabilities and non-root execution structures
kubectl get deployments,statefulsets -n cloudnative-devops -o custom-columns="NAME:.metadata.name,USER:.spec.template.spec.securityContext.runAsUser,NON_ROOT:.spec.template.spec.securityContext.runAsNonRoot"
```

### Network Policy Isolation Testing
```bash
# Test 1: Deploy unauthorized scanner pod (Expected: HANGS / TIMEOUT due to default-deny)
kubectl run network-tester --image=busybox -n cloudnative-devops --rm -it --restart=Never -- nc -zvw3 db 5432

# Test 2: Verify authorized path routing via FastAPI application proxy
curl -i http://localhost:8000/health
```

## 📸 Evidence
- **Screenshot: Cluster Security Configuration State**  
  *Shows namespace labels verifying Baseline PSS enforcement alongside all pods running cleanly.*  
  ![Active Security Posture and Running Pods](https://github.com/ChandanKolambe/cloudnative-devops-portfolio/blob/main/docs/screenshots/day%2024/Pod%20Security%20Standards%20%26%20Workload%20State.png)

- **Screenshot: Workload Non-Root Configuration Matrix**  
  *Displays custom-column layout documenting running users 999/10001 with true non-root status.*  
  ![Workload Security Context Settings](https://github.com/ChandanKolambe/cloudnative-devops-portfolio/blob/main/docs/screenshots/day%2024/Workload%20Non-Root%20Verification.png)

- **Screenshot: Least-Privilege Network Isolation Proof**  
  *Captures side-by-side terminal verification of a timed-out unauthorized pod next to a successful HTTP 200 OK from FastAPI.*  
  ![Network Policy Isolation](https://github.com/ChandanKolambe/cloudnative-devops-portfolio/blob/main/docs/screenshots/day%2024/Network%20Policy%20Isolation%20Proof.png)
  ![Health Check Verification](https://github.com/ChandanKolambe/cloudnative-devops-portfolio/blob/main/docs/screenshots/day%2024/Valid%20Application%20Traffic%20Validation.png)

## ✅ Validation Checklist
- [x] Applied dynamic Baseline PSS policy configuration onto the target namespace  
- [x] Configured non-root run profiles (999/10001) and dropped ALL capabilities across workloads  
- [x] Stabilized container systems by establishing RuntimeDefault seccompProfiles  
- [x] Patched PostgreSQL root authorization validation crashes using explicit PGDATA variables  
- [x] Microsegmented cluster with default-deny-ingress and matching application-allow rules  
- [x] Removed redundant standalone PVC templates to solve storage allocation starvation  
- [x] Formally integrated documentation milestones across README, Changelog, and Tags  

## 📝 Notes
This lab focused on implementing hardening frameworks over local workloads. Encountered permission blockages (`chmod: Operation not permitted`) when combining unprivileged users with filesystem volumes, which was circumvented using strategic PostgreSQL container configuration paths. Confirmed that Kind's default CNI engine successfully reads and drops unmapped internal traffic arrays.

---

# 📄 Day 25 – Terraform Introduction & Infrastructure as Code

## 🎯 Goal
Introduce Terraform as the infrastructure-as-code foundation for the portfolio while keeping this milestone local-only and safe to validate.

## ⚙️ Setup & Commands
```bash
terraform version
terraform -chdir=terraform init
terraform -chdir=terraform fmt -check
terraform -chdir=terraform validate
terraform -chdir=terraform providers
terraform -chdir=terraform plan
tree -a terraform
```

## 📸 Evidence
- Screenshot: `terraform init` completed with AWS and local providers selected
- Screenshot: `terraform validate` passed and `terraform plan` reported no changes
- Screenshot: `tree -a terraform` showing the Terraform files and `.terraform.lock.hcl`
- Screenshot: Terraform README showing local scope and the AWS placeholder

## 🛠️ Implementation
- Added Terraform version constraints (`>= 1.6.0, < 2.0.0`).
- Added AWS provider constraint (`~> 5.0`) as a placeholder for future cloud resources.
- Added local provider constraint (`~> 2.5`) for local validation exercises.
- Generated and committed `.terraform.lock.hcl` for reproducible provider installation.
- No AWS resources were created and no AWS credentials were required.

## ✅ Validation Checklist
- [x] Terraform initialized successfully
- [x] Provider lock file generated
- [x] Terraform formatting check passed
- [x] Terraform configuration validated successfully
- [x] Required providers listed
- [x] Terraform plan reported no changes
- [x] Milestone released as `v0.26.0`

## 📝 Notes
Day 25 establishes the Terraform structure before introducing real cloud resources. The local provider supports safe learning and validation, while the AWS provider is reserved for a future infrastructure milestone.

---

# 📄 Day 26 – Local Kubernetes Namespace Management

## 🎯 Goal
Manage the `cloudnative-devops` namespace as code with Terraform, keep the local KinD cluster state consistent, and make the CI workflow reliable by installing Terraform explicitly before validation.

## ⚙️ Setup & Commands
```bash
terraform -chdir=terraform init
terraform -chdir=terraform fmt -check
terraform -chdir=terraform validate
terraform -chdir=terraform plan
terraform -chdir=terraform apply
kubectl get namespace cloudnative-devops --show-labels
terraform -chdir=terraform destroy
terraform -chdir=terraform apply
```

### CI Workflow Update
```yaml
- name: Setup Terraform
  uses: hashicorp/setup-terraform@v3

- name: Validate Terraform
  run: |
    terraform -chdir=terraform fmt -check
    terraform -chdir=terraform validate
```

## 📸 Evidence
- Screenshot: Terraform plan showing `kubernetes_namespace_v1.cloudnative_devops` and the namespace labels
- Screenshot: `terraform apply` output showing `namespace_name`, `namespace_labels`, and `namespace_uid`
- Screenshot: `kubectl get namespace cloudnative-devops --show-labels` confirming the namespace is `Active` and labeled correctly
- Screenshot: Terraform destroy followed by the recreate apply validating the full namespace lifecycle

## 🛠️ Troubleshooting Logs
- **Issue:** GitHub Actions validation failed because Terraform was not installed on the runner.
  **Resolution:** Added `hashicorp/setup-terraform@v3` before format and validation steps.
- **Issue:** Local cluster context drift caused inconsistent namespace behavior during setup.
  **Resolution:** Standardized the provider configuration to use the KinD kubeconfig path and explicit context, then re-ran the Terraform apply cycle.

## ✅ Validation Checklist
- [x] Terraform initialized successfully
- [x] Namespace resource created or updated through Terraform
- [x] Namespace name, labels, and UID exposed as outputs
- [x] CI workflow installs Terraform before validation runs
- [x] `kubectl get namespace cloudnative-devops --show-labels` confirmed expected labels
- [x] Destroy and reapply sequence validated the namespace lifecycle
- [x] Release tagged as `v0.27.0`

## 📝 Notes
This milestone moved the project’s local Kubernetes namespace from a manual step into Terraform-managed infrastructure as code. The namespace lifecycle is now reproducible, easier to validate, and better aligned with the Codespaces bootstrap and CI pipeline.

---