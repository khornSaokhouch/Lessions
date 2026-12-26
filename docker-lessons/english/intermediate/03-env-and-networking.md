# Intermediate 03: Environment Variables & Networking

## In Simple Words
1. **Environment Variables**: Hardcoding passwords or API keys inside a Dockerfile is dangerous because anyone with the image can read them. Instead, pass configuration at runtime using environment variables (`-e` or `.env` files).
2. **Docker Networking**: When containers share a custom Docker network (which Docker Compose creates automatically!), they can talk to each other using their **service name** as a hostname—like `postgres://db:5432` instead of guessing IP addresses like `172.17.0.2`.

## Step-by-Step Examples

### Example 1: Passing Environment Variables via `.env`
Never commit real secrets to Git. Store them in a `.env` file (listed in `.gitignore`):

```env
# .env
DB_USER=myuser
DB_PASS=supersecret123
DB_NAME=myapp
```

Reference them in `compose.yml`:

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASS}
      POSTGRES_DB: ${DB_NAME}

  api:
    image: python:3.12-slim
    env_file:
      - .env
    environment:
      DATABASE_URL: postgresql://${DB_USER}:${DB_PASS}@db:5432/${DB_NAME}
    command: ["sleep", "infinity"]
```

### Example 2: Container-to-Container DNS on a Custom Network
With `docker run`, the default `bridge` network does **not** support container name DNS. Create your own network instead:

```bash
# 1. Create a custom bridge network
docker network create app-net

# 2. Start two containers on 'app-net'
docker run -d --name backend --network app-net nginx:alpine
docker run -it --rm --network app-net alpine sh

# 3. Inside the alpine container, test DNS by name!
# apk add --no-cache curl
# curl http://backend
```

### Example 3: Inspecting Networks
```bash
# List all Docker networks
docker network ls

# See which containers are connected to 'app-net'
docker network inspect app-net
```

## Key Concepts Quick Reference

| Feature | How It Works |
| :--- | :--- |
| `-e KEY=VALUE` | Pass a single env var to `docker run` |
| `--env-file .env` | Load multiple env vars from a file |
| `env_file:` in Compose | Inject `.env` variables into a container |
| Service-name DNS | Containers on the same custom/Compose network reach each other by name (e.g. `http://api:8000`) |
| `localhost` inside a container | Refers to **that container itself**, NOT your laptop or another container |

## Common Mistakes / Tips

> **Tip:** Inside a container, `localhost` means *that container*, not your laptop and not your database container! If your backend container tries to connect to `localhost:5432`, it will fail. Use the database service name instead (e.g. `db:5432`).

> **Tip:** Always add `.env` to both `.gitignore` and `.dockerignore` so you don't accidentally leak secrets into Git or bake them into a Docker image.

## Mini Exercise
1. Create a network: `docker network create my-net`.
2. Start an Nginx container on it: `docker run -d --name web-server --network my-net nginx:alpine`.
3. Run a temporary BusyBox container on the same network and ping `web-server`:
   `docker run --rm --network my-net busybox ping -c 3 web-server`
4. Notice that `web-server` resolves to an internal IP automatically!
5. Clean up: `docker rm -f web-server && docker network rm my-net`.
