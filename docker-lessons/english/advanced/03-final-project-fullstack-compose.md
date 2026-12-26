# Advanced 03: Final Project — Full-Stack Docker Compose

## In Simple Words
In this final project, you will bring together everything you learned—**Dockerfiles**, **Volumes**, **Environment Variables**, **Healthchecks**, **Networking**, and **Docker Compose**—to run a complete full-stack architecture:
- **`db`**: PostgreSQL database with persistent volume and healthcheck
- **`api`**: Backend service that waits until `db` is healthy before starting
- **`web`**: Frontend service that talks to `api`

## Step-by-Step Examples

### Example 1: Project Structure & `.env`
```text
fullstack-app/
├── .env
├── compose.yml
├── api/
│   └── Dockerfile
└── web/
    └── Dockerfile
```

Create `.env`:

```env
POSTGRES_USER=appuser
POSTGRES_PASSWORD=strongpassword
POSTGRES_DB=todo_db
API_PORT=8000
WEB_PORT=3000
```

### Example 2: Full-Stack `compose.yml` with Healthchecks
```yaml
services:
  db:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 5

  api:
    build: ./api
    restart: unless-stopped
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
    ports:
      - "${API_PORT}:8000"
    depends_on:
      db:
        condition: service_healthy

  web:
    build: ./web
    restart: unless-stopped
    environment:
      API_URL: http://api:8000
    ports:
      - "${WEB_PORT}:3000"
    depends_on:
      - api

volumes:
  pgdata:
```

### Example 3: Running & Debugging the Full Stack
```bash
# Build and start all 3 services in the background
docker compose up -d --build

# Check service status & health
docker compose ps

# Watch logs from api and db together
docker compose logs -f api db

# Run a database shell inside the db container
docker compose exec db psql -U appuser -d todo_db
```

## Architecture Quick Reference

| Service | Role | Key Features Used |
| :--- | :--- | :--- |
| `db` | PostgreSQL Database | Named volume (`pgdata`), `healthcheck` |
| `api` | Backend API | `build: ./api`, `condition: service_healthy`, `db:5432` DNS |
| `web` | Frontend App | `build: ./web`, `depends_on: api`, `http://api:8000` DNS |

## Common Mistakes / Tips

> **Tip:** Using `depends_on` with `condition: service_healthy` prevents your API from crashing on startup while PostgreSQL is still initializing.

> **Tip:** Remember that **browser-side** JavaScript running in the user's browser cannot resolve Docker's internal `http://api:8000` hostname—only **server-side** code inside the `web` container can! Browser requests must go to `http://localhost:8000` (or a reverse proxy like Nginx).

## Mini Exercise
1. Create the `fullstack-app` folder structure with `compose.yml` and `.env` from Examples 1 & 2.
2. For quick testing without writing full apps, you can temporarily use `image: kennethreitz/httpbin` for `api` (removing `build: ./api`) and `image: nginx:alpine` for `web` (removing `build: ./web`, mapping `${WEB_PORT}:80`).
3. Run `docker compose up -d` and check `docker compose ps` until `db` shows `(healthy)`.
4. Verify `http://localhost:3000` and `http://localhost:8000` respond, then run `docker compose down`.
