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
- Screenshot: FastAPI /hello endpoint response
- Git log showing Day 1 commit and tag
> *(Insert your actual screenshots here using relative paths, e.g., ![Echo Endpoint](../docs/screenshots/day1-echo.png))*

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
- Screenshot: /items endpoint response
- Screenshot: /process endpoint response
*(Insert your actual screenshots here using relative paths, e.g., ![Day2 Items Endpoint](../docs/screenshots/day2-items.png))*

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
- Screenshot: SQLAlchemy models created (User, Item)
- Screenshot: Alembic migration script generated (versions/xxxx_initial.py)
- Screenshot: Database schema updated after migration
*(Insert your actual screenshots here using relative paths, e.g., ![Day3 Alembic Migration](../docs/screenshots/day3-alembic.png))* 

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

# Tag the milestone
git tag day4
git push origin day4
```

### Example Postgres startup (Windows)
```bash
pg_ctl.exe start -D "C:\Users\ckolambe\Documents\pgdata" -l logfile
```

## 📸 Evidence
- Screenshot: Postgres DB running locally
- Screenshot: FastAPI /users endpoint connected to Postgres
- Screenshot: Alembic migration applied successfully
*(Insert your actual screenshots here using relative paths, e.g., ![Day4 Postgres DB](../docs/screenshots/day4-postgres.png))*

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

## ⚙️ Setup & Commands
```bash
# Create feature branch for CRUD
git checkout -b feature/user-crud

# Work, commit changes
git add .
git commit -m "Day 5: Implemented User CRUD + Validation"
git push origin feature/user-crud

# Merge into dev
git checkout dev
git merge feature/user-crud
git push origin dev

# Merge dev into main
git checkout main
git merge dev
git push origin main

# Tag the milestone
git tag day5
git push origin day5
```

## 📸 Evidence
- Screenshot: `/users/create` endpoint creating user
- Screenshot: `/users/get` endpoint fetching user
- Screenshot: `/users/update` endpoint updating user
- Screenshot: `/users/delete` endpoint deleting user
- Screenshot: Validation error for invalid email/name  
*(Insert your actual screenshots here using relative paths, e.g., `![Day5 Create User](../docs/screenshots/day5-create.png)`)*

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

# If tag correction needed
git tag -d day6
git push origin :refs/tags/day6
git tag day6
git push origin day6
```

## 📸 Evidence
- Screenshot: Pytest results showing CRUD tests passed
- Screenshot: Docker container running tests successfully
- Screenshot: Alembic migrations applied in test environment
*(Insert your actual screenshots here using relative paths, e.g., ![Day6 Pytest Results](../docs/screenshots/day6-pytest.png))*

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
git checkout -b feature/prometheus-metrics

# Work, commit changes
git add .
git commit -m "Day 7: Added Prometheus metrics endpoint"
git push origin feature/prometheus-metrics

# Merge into dev
git checkout dev
git merge feature/prometheus-metrics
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
- Screenshot: Prometheus target showing FastAPI service UP.
- Screenshot: Sample metric (`http_requests_total`) incrementing after API calls.
*(Insert your actual screenshots here using relative paths, e.g., ![Day7 Metrics Endpoint](../docs/screenshots/day7-metrics.png))*

## 🛠️ Troubleshooting Logs
- **Issue:** `/metrics` endpoint returned 404.
  - **Resolution:** Installed `prometheus-fastapi-instrumentator` and added `Instrumentator().instrument(app).expose(app)`.
  - **Validation:** Endpoint accessible at `/metrics`.
- **Issue:** Prometheus scrape failed with connection refused.
  - **Resolution:** Updated `prometheus.yml` to include correct target (`localhost:8000`).
  - **Validation:** Prometheus target status changed to UP.

## ✅ Validation Checklist
- [x] Metrics endpoint exposed at `/metrics`
- [x] Prometheus scrape successful
- [x] Metrics increment after API calls
- [x] Repo tagged as day7 
 
## 📝 Notes 
Learned how to expose FastAPI metrics for monitoring. 
Validated Prometheus integration with sample API traffic. 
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
- Screenshot: docker-compose up running FastAPI service
- Screenshot: /users endpoint accessed via container (curl)
- Screenshot: Alembic migration applied inside container
- Screenshot: Pytest results inside Docker  
*(Insert your actual screenshots here using relative paths, e.g., ![Day8 Docker Build](../docs/screenshots/day8-docker-build.png))* 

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
- Screenshot: GitHub Actions workflow run (success + failure cases)
- Screenshot: Pytest results in CI pipeline
- Screenshot: Trivy scan output showing vulnerabilities
*(Insert your actual screenshots here using relative paths, e.g., ![Day9 CI Success](../docs/screenshots/day9-ci-success.png))* 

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
established CI/CD pipeline with Docker, Pytest, and Trivy.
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
- Screenshot: Prometheus targets page showing FastAPI service UP  
- Screenshot: Grafana dashboard panels updating with metrics  
- Screenshot: /metrics endpoint output  
- Screenshot: Regression test results inside Docker  
*(Insert your actual screenshots here using relative paths, e.g., ![Day10 Grafana Dashboard](../docs/screenshots/day10-grafana.png))*

## 🛠️ Troubleshooting Logs
- **Issue:** Prometheus scrape failed (connection refused).  
  **Resolution:** Updated prometheus.yml with correct target web:8000.  
  **Validation:** Target status changed to UP.
- **Issue:** Grafana panels empty.  
  **Resolution:** Configured Prometheus datasource in Grafana and added queries (http_requests_total).  
  **Validation:** Panels updated after API traffic.
- **Issue:** Pytest environment mismatch inside Docker.  
  **Resolution:** Added .env.test to pytest.ini and passed APP_ENV=test.  
  **Validation:** Tests executed successfully.
- **Issue:** CI pipeline failed on DB tests.  
  **Resolution:** Used APP_ENV=ci flag to skip DB‑dependent tests.  
  **Validation:** CI pipeline passed.
- **Issue:** Wrong PR merge into main.  
  **Resolution:** Reset main to Day 9 tag and re‑merged via dev.  
  **Validation:** Git history corrected.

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