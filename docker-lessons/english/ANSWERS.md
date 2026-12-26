# Docker Homework — Answers & Solutions

Complete solutions for all 10 problems in [HOMEWORK.md](./HOMEWORK.md).

---

## Beginner

### Answer 1 (Lesson 01 — What is Docker?)
```bash
# 1. Print Docker version
docker --version

# 2. Run the hello-world test container
docker run hello-world

# 3. List all containers (including exited)
docker ps -a
```
**Explanation:** `docker run hello-world` pulls the tiny test image if not cached locally, creates a container, prints `"Hello from Docker!"`, and exits. `docker ps -a` shows both running and stopped containers.

---

### Answer 2 (Lesson 02 — Images and Containers)
```bash
# 1. Pull alpine:latest
docker pull alpine:latest

# 2. Run a named container that prints a message and exits
docker run --name greet-box alpine:latest echo "Learning Docker!"

# 3. Verify alpine is in local images
docker images

# 4. Clean up container and image
docker rm greet-box
docker rmi alpine:latest
```
**Explanation:** An image (`alpine:latest`) is a read-only template, while `greet-box` is a container instance created from it. You must remove the container (`docker rm`) before removing the image (`docker rmi`).

---

### Answer 3 (Lesson 03 — Running and Ports)
```bash
# 1. Run Nginx in detached mode on port 8080
docker run -d -p 8080:80 --name my-web nginx:alpine

# 2. Test the web server
curl -I http://localhost:8080

# 3. Inspect access logs
docker logs my-web

# 4. Stop and remove the container
docker stop my-web
docker rm my-web
```
**Explanation:** `-d` runs the container in the background, `-p 8080:80` forwards host port `8080` to Nginx's port `80`, and `docker logs` reads `stdout`/`stderr` from the running container.

---

### Answer 4 (Lesson 04 — Dockerfile Basics)
`app.py`:
```python
print("Hello from custom Docker image!")
```

`Dockerfile`:
```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY app.py .

CMD ["python", "app.py"]
```

Build and run commands:
```bash
docker build -t my-hello-py:1.0 .
docker run --rm my-hello-py:1.0
```
**Explanation:** `FROM` sets the base Python image, `WORKDIR` sets `/app` as the active directory, `COPY` brings `app.py` into the image, and `CMD` defines the default executable command. `--rm` automatically deletes the container after it exits.

---

## Intermediate

### Answer 5 (Lesson 01 — Volumes and Persistence)
```bash
# 1. Create a named volume
docker volume create pg_hw_data

# 2. Start first Postgres container with the volume
docker run -d \
  --name pg1 \
  -e POSTGRES_PASSWORD=secret \
  -v pg_hw_data:/var/lib/postgresql/data \
  postgres:16-alpine

# Wait 3-5 seconds for Postgres to initialize, then create a database
docker exec -it pg1 psql -U postgres -c "CREATE DATABASE school;"

# 4. Stop and remove pg1
docker stop pg1 && docker rm pg1

# 5. Start a new container using the same volume and verify persistence
docker run -d \
  --name pg2 \
  -e POSTGRES_PASSWORD=secret \
  -v pg_hw_data:/var/lib/postgresql/data \
  postgres:16-alpine

docker exec -it pg2 psql -U postgres -c "\l"
```
**Explanation:** Named volumes (`pg_hw_data`) live outside the container lifecycle, so deleting `pg1` does not delete the database files. Mounting the same volume into `pg2` restores all data immediately.

---

### Answer 6 (Lesson 02 — Docker Compose)
`compose.yml`:
```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: dev
      POSTGRES_PASSWORD: devpass
      POSTGRES_DB: devdb
    volumes:
      - db_data:/var/lib/postgresql/data

  adminer:
    image: adminer:latest
    ports:
      - "8081:8080"
    depends_on:
      - db

volumes:
  db_data:
```

Commands:
```bash
# Start both services in the background
docker compose up -d

# Check status
docker compose ps

# Stop and remove containers (preserves db_data volume)
docker compose down
```
**Explanation:** Docker Compose starts both services on a shared default network. `adminer` can connect to host `db` using port `5432`. `docker compose down` removes containers and networks while keeping named volumes intact.

---

### Answer 7 (Lesson 03 — Environment Variables & Networking)
`.env`:
```env
DB_USER=appuser
DB_PASS=supersecret
DB_NAME=appdb
```

`compose.yml`:
```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASS}
      POSTGRES_DB: ${DB_NAME}
    networks:
      - backend_net

  api:
    image: node:20-alpine
    command: ["sh", "-c", "sleep infinity"]
    environment:
      DATABASE_URL: postgres://${DB_USER}:${DB_PASS}@db:5432/${DB_NAME}
    depends_on:
      - db
    networks:
      - backend_net

networks:
  backend_net:
    driver: bridge
```

Verify DNS resolution:
```bash
docker compose up -d
docker compose exec api ping -c 2 db
```
**Explanation:** Compose automatically loads `.env` and substitutes `${VAR}` values into `compose.yml`. Because both services share `backend_net`, Docker's embedded DNS resolves `db` to the database container's IP.

---

## Advanced

### Answer 8 (Lesson 01 — Multi-Stage Builds)
`Dockerfile`:
```dockerfile
# --- Stage 1: Build ---
FROM node:20-alpine AS builder
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# --- Stage 2: Production ---
FROM node:20-alpine
WORKDIR /app

ENV NODE_ENV=production

COPY package*.json ./
RUN npm ci --omit=dev

COPY --from=builder /app/dist ./dist

EXPOSE 4000
CMD ["node", "dist/index.js"]
```
**Explanation:** Stage 1 (`builder`) installs all dependencies (including TypeScript compiler) and compiles the code into `/app/dist`. Stage 2 starts clean, installs only production dependencies (`--omit=dev`), and copies only the compiled `dist` folder—keeping the final image small and secure.

---

### Answer 9 (Lesson 02 — Dockerize Next.js and Node.js)
`Dockerfile`:
```dockerfile
# --- Stage 1: Dependencies ---
FROM node:20-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

# --- Stage 2: Build ---
FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

# --- Stage 3: Production Runner ---
FROM node:20-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production

RUN addgroup --system --gid 1001 nodejs && \
    adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000
ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

CMD ["node", "server.js"]
```
**Explanation:** Next.js `output: "standalone"` generates a minimal `server.js` bundle inside `.next/standalone`. Running as the non-root `nextjs` user (`UID 1001`) follows container security best practices.

---

### Answer 10 (Lesson 03 — Final Project: Full-Stack Docker Compose)
`.env`:
```env
POSTGRES_USER=appuser
POSTGRES_PASSWORD=supersecret
POSTGRES_DB=fullstackdb
API_PORT=4000
WEB_PORT=3000
```

`compose.yml`:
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
      - pg_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - fullstack_net

  api:
    build:
      context: ./api
    restart: unless-stopped
    environment:
      PORT: ${API_PORT}
      DATABASE_URL: postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
    ports:
      - "${API_PORT}:4000"
    depends_on:
      db:
        condition: service_healthy
    networks:
      - fullstack_net

  web:
    build:
      context: ./web
    restart: unless-stopped
    environment:
      NEXT_PUBLIC_API_URL: http://localhost:${API_PORT}
    ports:
      - "${WEB_PORT}:3000"
    depends_on:
      - api
    networks:
      - fullstack_net

volumes:
  pg_data:

networks:
  fullstack_net:
    driver: bridge
```
**Explanation:** `db` includes a `pg_isready` healthcheck and persists data in `pg_data`. `api` uses `condition: service_healthy` so it never crashes on startup waiting for Postgres. All three services communicate over `fullstack_net`.
