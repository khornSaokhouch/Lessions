# Intermediate 01: Volumes & Data Persistence

Containers lose data when deleted. Use **Volumes** to keep database files safe:
```bash
docker run -d --name pg -e POSTGRES_PASSWORD=secret -v pgdata:/var/lib/postgresql/data postgres:16
```
