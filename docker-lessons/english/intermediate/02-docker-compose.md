# Intermediate 02: Docker Compose

## In Simple Words
Running a single container with `docker run` is easy. But real apps usually need multiple services working together—for example, a **backend API**, a **PostgreSQL database**, and a **Redis cache**. Typing three long `docker run` commands every morning is painful and error-prone.

**Docker Compose** lets you define all your containers, networks, ports, and volumes in one clean YAML file called `compose.yml` (or `docker-compose.yml`), and start or stop the entire stack with a single command.

## Step-by-Step Examples

### Example 1: A Two-Service `compose.yml` (Web App + Database)
Create a `compose.yml` file:

```yaml
services:
  # Service 1: PostgreSQL Database
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: appdb
    volumes:
      - db_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  # Service 2: Adminer (a lightweight web UI to view your database)
  adminer:
    image: adminer:latest
    ports:
      - "8080:8080"
    depends_on:
      - db

volumes:
  db_data:
```

### Example 2: Essential Docker Compose Lifecycle Commands
Run these commands in the same folder as your `compose.yml`:

```bash
# Start all services in the background (-d = detached)
docker compose up -d

# Check the status of all services in this project
docker compose ps

# View combined logs from all services (or a specific one like 'db')
docker compose logs -f
docker compose logs -f db

# Stop and remove containers & networks (keeps volumes safe!)
docker compose down
```

### Example 3: Building a Local Dockerfile Inside Compose
Instead of `image:`, you can tell Compose to build your own Dockerfile:

```yaml
services:
  api:
    build: .              # Build using ./Dockerfile
    ports:
      - "8000:8000"
    volumes:
      - .:/app            # Mount local code for development
```

Rebuild and start:

```bash
docker compose up -d --build
```

## Key Docker Compose Commands Quick Reference

| Command | What It Does |
| :--- | :--- |
| `docker compose up -d` | Start all services in the background |
| `docker compose up -d --build` | Rebuild images and start services |
| `docker compose ps` | List running services for this project |
| `docker compose logs -f` | Stream logs from all services |
| `docker compose exec <service> sh` | Open a shell inside a running service |
| `docker compose down` | Stop and remove containers + networks |
| `docker compose down -v` | Stop and remove containers + networks + **volumes** (wipes DB!) |

## Common Mistakes / Tips

> **Tip:** Be careful with `docker compose down -v`! The `-v` flag deletes your named volumes, which wipes your database data. Use plain `docker compose down` for normal stops.

> **Tip:** `depends_on` ensures the `db` container **starts** before `adminer`, but it doesn't wait for Postgres to finish booting unless you add a `healthcheck`. Always handle database connection retries in your app code.

## Mini Exercise
1. Create a folder `compose-demo` and save the **Example 1** `compose.yml` inside it.
2. Run `docker compose up -d`.
3. Open `http://localhost:8080` in your browser to see Adminer. Log in with System: `PostgreSQL`, Server: `db`, Username: `appuser`, Password: `secret`, Database: `appdb`.
4. Run `docker compose ps` and `docker compose logs db`.
5. Run `docker compose down` to stop everything cleanly.
