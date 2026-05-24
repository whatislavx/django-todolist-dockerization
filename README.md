# Django Todo App — Dockerized

A Django-based todo/task manager with AJAX updates and a REST API via DRF. Backed by MySQL 8.0 and fully containerized.

## Stack

- Python 3.8 / Django
- Django REST Framework
- MySQL 8.0
- Docker Compose v3.8

## Infrastructure

### Multi-stage Docker build

The `Dockerfile` uses two stages: a builder stage that compiles Python dependencies into wheels, and a slim runner stage that only installs those pre-built wheels. No build tools end up in the final image.

### Non-root user

The container runs as a dedicated `appuser:appgroup` system user, not root. All app files and directories are chowned accordingly.

### Startup ordering

MySQL runs a `mysqladmin ping` healthcheck inside its container. The Django service has `depends_on: condition: service_healthy`, so it won't start until the DB is actually ready — not just "up".

### Entrypoint

`entrypoint.sh` handles first-boot tasks before Gunicorn starts: creates `/app/static` and `/app/media` with `755` permissions, runs `migrate`, and runs `collectstatic`.

## Getting started

```bash
git clone <repo-url>
cd django-todolist-dockerization
cp env.example .env
docker compose up -d --build
```

After the stack is up:

| | URL |
|---|---|
| App | http://localhost:8080 |
| API | http://localhost:8080/api/ |
| Admin | http://localhost:8080/admin/ |

## Teardown

```bash
# Stop containers
docker compose down

# Stop and delete volumes
docker compose down -v
```