# Docker and Deployment Guide

This guide describes the repository's current Docker Compose setup. It runs one FastAPI container and one PostgreSQL 16 container.

## Requirements

- Docker Engine with the Compose v2 plugin, or Docker Desktop.
- A host port of `8000` available for the API.
- A host port of `5432` available only if you want to connect to PostgreSQL from the host. Compose binds it to `127.0.0.1`, not to public interfaces.

## 1. Configure the environment

From the repository root, copy the example file:

### Windows PowerShell

```powershell
Copy-Item .env.example .env
```

### Linux / macOS

```bash
cp .env.example .env
```

Edit `.env` before starting the containers:

1. Generate a unique application secret:

   ```bash
   python -c "import secrets; print(secrets.token_urlsafe(48))"
   ```

   Put the result in `SECRET_KEY`. It must be at least 32 characters.

2. Replace `POSTGRES_PASSWORD` with a strong, unique URL-safe password. Use letters, numbers, hyphens, and underscores to avoid URL-encoding issues in the Compose-generated database URL.

3. Set `CORS_ORIGINS` to the exact frontend origins that will call this API. Separate multiple origins with commas and do not add a trailing slash.

The Compose file injects the database connection strings into the API container using the PostgreSQL service name `db`. You normally do not need to edit `DATABASE_URL` or `DATABASE_URL_SYNC` for the Compose deployment.

Do not commit `.env`.

## 2. Validate and start

Validate the resolved Compose configuration:

```bash
docker compose config --quiet
```

Build and start the API and database:

```bash
docker compose up --build -d
```

Check container status:

```bash
docker compose ps
```

The API service waits for PostgreSQL's health check, runs `alembic upgrade head`, and then starts Uvicorn on `0.0.0.0:8000` inside the container.

## 3. Verify the API

Health endpoint:

```text
http://localhost:8000/health
```

Windows PowerShell:

```powershell
Invoke-RestMethod http://localhost:8000/health
```

Linux / macOS:

```bash
curl -fsS http://localhost:8000/health
```

Authentication routes are under `/api/v1`, for example:

- `POST /api/v1/auth/register`
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/refresh`
- `GET /api/v1/users/me`

Swagger UI and ReDoc are available at `/docs` and `/redoc` when `APP_ENV` is not `production`. They are disabled when `APP_ENV=production`.

## 4. Logs and lifecycle

Follow API logs:

```bash
docker compose logs -f api
```

Follow database logs:

```bash
docker compose logs -f db
```

Stop the containers without deleting the database:

```bash
docker compose down
```

Start them again:

```bash
docker compose up -d
```

**Data warning:** `docker compose down -v` removes the named PostgreSQL volume and permanently deletes the database data. Only use it when you intentionally want to reset the local database.

## 5. Database access from the host

PostgreSQL is published on `127.0.0.1:5432` for local development tools. It is not published on all network interfaces. Within the Compose network, the API connects to `db:5432`; do not change that hostname to `localhost` inside the API container.

The named volume `postgres_data` persists database files when the containers are recreated.

## 6. Production deployment checklist

The Compose file is a convenient container setup, but it does not by itself make the service production-ready. Before exposing the API to the public internet:

- Set `APP_ENV=production` and `DEBUG=false`.
- Generate and store a unique `SECRET_KEY` in your deployment secret manager. Never reuse the sample value.
- Set `COOKIE_SECURE=true` when serving over HTTPS.
- Set `CORS_ORIGINS` to the exact trusted frontend origins.
- Put the API behind a reverse proxy or load balancer that terminates HTTPS. Do not expose PostgreSQL publicly.
- Configure a real email provider. The current `ConsoleEmailProvider` logs verification and password-reset content; it does not deliver messages to users. The `SMTP_*` environment variables are not currently implemented.
- Configure trusted host restrictions. The current production middleware uses a wildcard host allowlist, which must be tightened before public deployment.
- Keep the rate limiter's deployment model in mind: its state is process-local. Multiple workers or API replicas need a shared rate-limit backend such as Redis.
- Set up database backups, monitoring, log retention, and a tested restore procedure.
- Keep the API worker count at one while using the current in-memory rate limiter, or replace it with a shared store before scaling out.

## 7. Troubleshooting

### API container exits during startup

Check the logs:

```bash
docker compose logs --tail=200 api
```

The API runs migrations on startup. A database connection issue or migration error will prevent Uvicorn from starting.

### PostgreSQL is not healthy

```bash
docker compose ps
docker compose logs --tail=200 db
```

Confirm that the database container has finished initialization and that the host port `5432` is not already occupied.

### Changing the database password after first startup

PostgreSQL only applies `POSTGRES_USER`, `POSTGRES_PASSWORD`, and `POSTGRES_DB` when its data directory is first initialized. Changing those values in `.env` does not automatically change credentials inside an existing persistent volume. Update the PostgreSQL role deliberately, or recreate the volume only when its data can safely be discarded.

### Port 8000 is already in use

Change the host side of the API port mapping in `docker-compose.yml`, for example from `8000:8000` to `8080:8000`, then use `http://localhost:8080`.
