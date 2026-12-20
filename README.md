# Conduit QA Full-Stack Project

End-to-end QA project on the [RealWorld "Conduit" API](https://github.com/gothinkster/realworld) (a Medium-like blogging platform), using the [FastAPI implementation](https://github.com/nsidnev/fastapi-realworld-example-app) with PostgreSQL, running in Docker.

The goal is to test the system across every layer — **UI → API → Database → Logs** — not just the UI.

## Project Status

| Week | Focus | Status |
| --- | --- | --- |
| 1 | Docker setup and running the system | ✅ Done |
| 2 | System exploration and exploratory testing | ⏳ Next |
| 3 | SQL and database validation | ⬜ |
| 4 | API automation (REST Assured + TestNG) | ⬜ |
| 5 | DB assertions inside API tests (JDBC) | ⬜ |
| 6 | Risk-based test strategy | ⬜ |
| 7 | Logs and monitoring (Grafana + Loki) | ⬜ |
| 8 | UI automation (Playwright Java) | ⬜ |
| 9 | AI QA agent review + CI (GitHub Actions) | ⬜ |
| 10 | Test summary report | ⬜ |

## Tech Stack

- **System under test:** FastAPI, PostgreSQL 11.5, Alembic migrations
- **Environment:** Docker, Docker Compose
- **Testing (planned):** Java, REST Assured, TestNG, Playwright, JDBC, Allure
- **Observability (planned):** Grafana, Loki

## How to Run

**Prerequisites:** Docker Desktop

```bash
# 1. Clone the app
git clone https://github.com/nsidnev/fastapi-realworld-example-app.git
cd fastapi-realworld-example-app

# 2. Create the env file
cp .env.example .env

# 3. Apply the Dockerfile fix (see Setup Issue #1 below)

# 4. Start the database, then the app
docker compose up -d db
docker compose up -d --build app

# 5. Check both containers are running
docker compose ps
```

- **Swagger UI:** http://localhost:8000/docs
- **Database:** `docker compose exec db psql -U postgres -d postgres`

### Smoke check

1. Register a user through `POST /api/users` in Swagger → expect `201` with a token.
2. Verify the user was saved in the database:

```bash
docker compose exec db psql -U postgres -d postgres -c "SELECT id, username, email FROM users;"
```

## Setup Issues I Fixed

The app did not run out of the box. Each issue below was diagnosed from logs and database inspection.

### 1. Docker build failed: dependency drift in Poetry

**Error:**
```
ModuleNotFoundError: No module named 'poetry.core.toml'
failed to solve: process "/bin/sh -c pip install poetry==1.1 ..." exit code: 1
```

**How I found the cause:** I ran the build without `-d` to see the full output. The build log showed that `pip install poetry==1.1` pulled in `poetry-core 1.9.1`, a much newer version. That newer version removed a module the old Poetry still imports.

**Fix:** Pinned compatible versions in the `Dockerfile`:
```dockerfile
RUN pip install "poetry==1.1.15" "poetry-core==1.0.8" "virtualenv==20.16.5" && \
```

**Lesson:** Unpinned transitive dependencies can break a build even when the project code has not changed.

### 2. `alembic` not found inside the container

**Error:**
```
exec: "alembic": executable file not found in $PATH
```

**How I found the cause:** The `Dockerfile` sets `poetry config virtualenvs.in-project true`, so all packages are installed in `/app/.venv`, not on the system `PATH`.

**Fix:** Call it by its full path, or through Poetry:
```bash
docker compose exec app /app/.venv/bin/alembic upgrade head
# or
docker compose exec app poetry run alembic upgrade head
```

### 3. Tables "missing": the app was connected to a different database

**Symptom:** `SELECT * FROM users` in database `rwdb` returned `relation "users" does not exist`, and `\dt` showed no tables, even after running migrations.

**How I found the cause:**
1. Alembic printed no `Running upgrade` lines and created no `alembic_version` table in `rwdb`. That meant it was connected somewhere else.
2. I checked the real value inside the container:
   ```bash
   docker compose exec app printenv DATABASE_URL
   # postgresql://postgres:postgres@db/postgres
   ```
3. I listed tables in the `postgres` database. All tables were there.

**Root cause:** `docker-compose.yml` sets `DATABASE_URL` in its `environment:` section, and that value overrides the one in `.env`.

**Fix:** Use the `postgres` database, which the app actually uses.

**Lesson:** When a config change has no effect, check the value the running process actually sees, not the value in the file.

## Notes for Testers

- The comments table is named `commentaries`, not `comments`. The API does not reveal this; you only see it in the database.