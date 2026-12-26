# Docker Homework (10 Problems)

Practice what you learned across all 10 lessons. Try solving each problem on your own before checking [ANSWERS.md](./ANSWERS.md).

---

## Beginner (4 Problems)

### Problem 1 (Lesson 01 — What is Docker?)
**Task:** Verify that Docker is installed and running on your machine, run the official `hello-world` test container, and list all containers (including stopped ones) to confirm it ran.

**Requirements:**
1. Print the Docker version.
2. Run the `hello-world` container.
3. List all containers (running and exited).

**Expected Output:**
- `Docker version ...` printed in the terminal.
- `Hello from Docker!` message displayed from the `hello-world` container.
- `docker ps -a` shows the `hello-world` container with status `Exited (0)`.

---

### Problem 2 (Lesson 02 — Images and Containers)
**Task:** Pull a lightweight Linux image, run a one-off container from it, inspect your local images, and clean up both the container and image.

**Requirements:**
1. Pull `alpine:latest` from Docker Hub.
2. Run a container named `greet-box` from `alpine:latest` that executes `echo "Learning Docker!"`.
3. Verify `alpine` appears in `docker images`.
4. Remove the `greet-box` container and then remove the `alpine:latest` image.

**Expected Output:**
- Terminal prints `Learning Docker!`.
- `docker images` lists `alpine` with tag `latest` (~7–8 MB) before removal.
- Both `greet-box` and `alpine:latest` are cleanly removed with no errors.

---

### Problem 3 (Lesson 03 — Running and Ports)
**Task:** Run an Nginx web server in the background, expose it on port `8080`, verify it serves HTTP traffic, inspect its logs, and stop/remove it.

**Requirements:**
1. Run `nginx:alpine` in detached mode (`-d`), named `my-web`, mapping host port `8080` to container port `80`.
2. Send an HTTP request to `http://localhost:8080` using `curl` (or a browser).
3. View the container logs to see the incoming request.
4. Stop and remove `my-web`.

**Expected Output:**
- `curl -I http://localhost:8080` returns `HTTP/1.1 200 OK`.
- `docker logs my-web` shows the `GET / HTTP/1.1` access log entry.
- `docker ps -a` no longer lists `my-web`.

---

### Problem 4 (Lesson 04 — Dockerfile Basics)
**Task:** Create a custom Docker image for a simple Python script.

**Requirements:**
1. Create a Python file `app.py` that prints `"Hello from custom Docker image!"`.
2. Create a `Dockerfile` using `python:3.12-slim`, set `WORKDIR /app`, copy `app.py`, and set the default command to `python app.py`.
3. Build the image tagged `my-hello-py:1.0`.
4. Run a container from `my-hello-py:1.0` with `--rm` so it auto-removes after exiting.

**Expected Output:**
- `docker build -t my-hello-py:1.0 .` completes without errors.
- Running the container prints `Hello from custom Docker image!` and exits cleanly.

---

## Intermediate (3 Problems)

### Problem 5 (Lesson 01 — Volumes and Persistence)
**Task:** Prove that a Docker named volume keeps database data even after the container is deleted.

**Requirements:**
1. Create a named volume called `pg_hw_data`.
2. Run a `postgres:16-alpine` container named `pg1` with `POSTGRES_PASSWORD=secret` and mount `pg_hw_data` to `/var/lib/postgresql/data`.
3. Create a database named `school` inside `pg1` using `docker exec`.
4. Stop and remove `pg1`.
5. Start a new container `pg2` using the same `pg_hw_data` volume and verify the `school` database still exists.

**Expected Output:**
- Listing databases in `pg2` (`\l`) shows `school` is still present.

---

### Problem 6 (Lesson 02 — Docker Compose)
**Task:** Define a two-service stack using Docker Compose for a PostgreSQL database and Adminer (a lightweight web database UI).

**Requirements:**
1. Create a `compose.yml` file with:
   - `db`: `postgres:16-alpine`, `POSTGRES_USER=dev`, `POSTGRES_PASSWORD=devpass`, `POSTGRES_DB=devdb`, and a named volume `db_data` mounted to `/var/lib/postgresql/data`.
   - `adminer`: `adminer:latest`, mapped to host port `8081:8080`, `depends_on: [db]`.
2. Start the stack in detached mode and verify both containers are running.
3. Stop and remove the stack (keeping the volume).

**Expected Output:**
- `docker compose ps` shows both `db` and `adminer` in `Up` / `running` state.
- Opening `http://localhost:8081` loads the Adminer login page.

---

### Problem 7 (Lesson 03 — Environment Variables & Networking)
**Task:** Externalize configuration into a `.env` file and connect two services over a custom Docker Compose network using service names.

**Requirements:**
1. Create a `.env` file defining `DB_USER=appuser`, `DB_PASS=supersecret`, `DB_NAME=appdb`.
2. Create a `compose.yml` with a custom bridge network `backend_net`:
   - `db` (`postgres:16-alpine`) reading `POSTGRES_USER`, `POSTGRES_PASSWORD`, and `POSTGRES_DB` from `.env`, attached to `backend_net`.
   - `api` (`node:20-alpine`, running a command that keeps it alive or checks `DATABASE_URL=postgres://${DB_USER}:${DB_PASS}@db:5432/${DB_NAME}`), attached to `backend_net`.
3. Verify `api` can resolve the hostname `db` over `backend_net`.

**Expected Output:**
- `docker compose exec api ping -c 2 db` succeeds with 0% packet loss, proving DNS resolution by service name works.

---

## Advanced (3 Problems)

### Problem 8 (Lesson 01 — Multi-Stage Builds)
**Task:** Write a multi-stage `Dockerfile` for a TypeScript Node.js application so the final image contains only production dependencies and compiled JavaScript.

**Requirements:**
1. Stage 1 (`builder`): `FROM node:20-alpine AS builder`, `WORKDIR /app`, copy `package*.json`, run `npm ci`, copy source files, and run `npm run build` (outputs to `/app/dist`).
2. Stage 2 (final): `FROM node:20-alpine`, `WORKDIR /app`, set `NODE_ENV=production`, copy `package*.json`, run `npm ci --omit=dev`, copy `/app/dist` from `builder`, expose port `4000`, and run `["node", "dist/index.js"]`.

**Expected Output:**
- A valid multi-stage `Dockerfile` where TypeScript source files and `devDependencies` are excluded from the final image.

---

### Problem 9 (Lesson 02 — Dockerize Next.js and Node.js)
**Task:** Write a production-ready `Dockerfile` for a Next.js application configured with `output: "standalone"`.

**Requirements:**
1. Use 3 stages: `deps` (installs `node_modules` with `npm ci`), `builder` (copies `node_modules` and source, runs `npm run build`), and `runner` (`node:20-alpine`).
2. In `runner`, create and switch to a non-root user `nextjs` (UID `1001`).
3. Copy `.next/standalone`, `.next/static`, and `public` from `builder` with proper ownership.
4. Expose port `3000` and start the server with `CMD ["node", "server.js"]`.

**Expected Output:**
- A secure, minimal 3-stage Next.js `Dockerfile` running as non-root user `nextjs`.

---

### Problem 10 (Lesson 03 — Final Project: Full-Stack Docker Compose)
**Task:** Build a complete full-stack `compose.yml` + `.env` combining a PostgreSQL database with a healthcheck, a Node.js API, and a Next.js frontend.

**Requirements:**
1. `.env` with `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `API_PORT=4000`, `WEB_PORT=3000`.
2. `db` service (`postgres:16-alpine`): persistent named volume `pg_data`, `pg_isready` healthcheck (`interval: 5s`, `timeout: 5s`, `retries: 5`).
3. `api` service: built from `./api`, `depends_on` `db` with `condition: service_healthy`, receives `DATABASE_URL`, exposes `4000:4000`.
4. `web` service: built from `./web`, `depends_on: [api]`, receives `NEXT_PUBLIC_API_URL=http://localhost:4000`, exposes `3000:3000`.
5. All services connected on a shared bridge network `fullstack_net`.

**Expected Output:**
- Complete `.env` and `compose.yml` where `api` waits until `db` is healthy before starting, and `web` starts after `api`.
