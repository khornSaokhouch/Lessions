# កម្រិតខ្ពស់ ០៣: គម្រោងចុងក្រោយ — Full-Stack Docker Compose

## ពន្យល់ឱ្យងាយយល់
នៅក្នុងគម្រោងចុងក្រោយនេះ អ្នកនឹងបញ្ចូលគ្នានូវអ្វីៗទាំងអស់ដែលបានរៀន — **Dockerfiles**, **Volumes**, **Environment Variables**, **Healthchecks**, **Networking**, និង **Docker Compose** — ដើម្បីដំណើរការប្រព័ន្ធ Full-Stack ពេញលេញមួយ៖
- **`db`**: PostgreSQL database ដែលមាន persistent volume និង healthcheck
- **`api`**: Backend service ដែលរង់ចាំរហូតដល់ `db` មានសុខភាពល្អ (`healthy`) មុននឹងចាប់ផ្តើម
- **`web`**: Frontend service ដែលទាក់ទងទៅ `api`

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: រចនាសម្ព័ន្ធគម្រោង និង `.env`
```text
fullstack-app/
├── .env
├── compose.yml
├── api/
│   └── Dockerfile
└── web/
    └── Dockerfile
```

បង្កើត `.env`៖

```env
POSTGRES_USER=appuser
POSTGRES_PASSWORD=strongpassword
POSTGRES_DB=todo_db
API_PORT=8000
WEB_PORT=3000
```

### ឧទាហរណ៍ទី ២: `compose.yml` ពេញលេញជាមួយ Healthchecks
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

### ឧទាហរណ៍ទី ៣: ការដំណើរការ និងពិនិត្យកំហុស Full Stack
```bash
# Build និងចាប់ផ្តើមសេវាកម្មទាំង ៣ នៅផ្ទៃខាងក្រោយ
docker compose up -d --build

# ពិនិត្យស្ថានភាព និងសុខភាព (health) របស់សេវាកម្ម
docker compose ps

# មើល logs របស់ api និង db រួមគ្នា
docker compose logs -f api db

# បើក database shell នៅក្នុង db container
docker compose exec db psql -U appuser -d todo_db
```

## តារាងសង្ខេបស្ថាបត្យកម្មប្រព័ន្ធ

| សេវាកម្ម | តួនាទី | មុខងារសំខាន់ៗដែលប្រើ |
| :--- | :--- | :--- |
| `db` | PostgreSQL Database | Named volume (`pgdata`), `healthcheck` |
| `api` | Backend API | `build: ./api`, `condition: service_healthy`, `db:5432` DNS |
| `web` | Frontend App | `build: ./web`, `depends_on: api`, `http://api:8000` DNS |

## កំហុសទូទៅ និងគន្លឹះ

> **Tip:** ការប្រើ `depends_on` ជាមួយ `condition: service_healthy` ជួយការពារកុំឱ្យ API របស់អ្នកគាំងពេលចាប់ផ្តើម ខណៈ PostgreSQL កំពុងរៀបចំខ្លួន។

> **Tip:** ចងចាំថា JavaScript ដែលរត់ក្នុង **Browser** របស់អ្នកប្រើប្រាស់មិនអាចស្គាល់ឈ្មោះខាងក្នុង `http://api:8000` របស់ Docker បានទេ! មានតែកូដ **server-side** ក្នុង `web` container ប៉ុណ្ណោះដែលស្គាល់។ Browser ត្រូវហៅទៅ `http://localhost:8000` (ឬប្រើ Reverse Proxy ដូចជា Nginx)។

## លំហាត់អនុវត្ត
1. បង្កើតថត `fullstack-app` ដែលមាន `compose.yml` និង `.env` ពីឧទាហរណ៍ទី ១ និង ២។
2. ដើម្បីសាកល្បងរហ័សដោយមិនបាច់សរសេរកូដពេញ អ្នកអាចប្រើ `image: kennethreitz/httpbin` សម្រាប់ `api` (ដក `build: ./api` ចេញ) និង `image: nginx:alpine` សម្រាប់ `web` (ដក `build: ./web` ចេញ ហើយភ្ជាប់ `${WEB_PORT}:80`)។
3. រត់ `docker compose up -d` ហើយពិនិត្យ `docker compose ps` រហូតដល់ `db` បង្ហាញ `(healthy)`។
4. សាកល្បងបើក `http://localhost:3000` និង `http://localhost:8000` រួចបិទដោយ `docker compose down`។
