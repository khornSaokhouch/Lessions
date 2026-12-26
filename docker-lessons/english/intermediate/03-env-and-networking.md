# Intermediate 03: Environment Variables & Container Networking

Inside `compose.yaml`, services can talk to each other by **service name** (e.g., `postgres://postgres:secret@db:5432/mydb`).
Use `env_file: .env` to pass secrets cleanly without hardcoding them.
