# Intermediate 02: Docker Compose (`compose.yaml`)

Start multiple services (API + Database) with one command:
```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: secret
    ports:
      - "5432:5432"
```
Run with `docker compose up -d` and stop with `docker compose down`.
