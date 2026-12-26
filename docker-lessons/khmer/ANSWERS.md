# ចម្លើយលំហាត់ Docker (១០ លំហាត់)

ដំណោះស្រាយពេញលេញសម្រាប់លំហាត់ទាំង ១០ នៅក្នុង [HOMEWORK.md](./HOMEWORK.md)។

---

## កម្រិតដំបូង

### ចម្លើយទី ១ (មេរៀនទី ០១ — តើ Docker ជាអ្វី?)
```bash
# ១. បង្ហាញកំណែ Docker
docker --version

# ២. រត់ container សាកល្បង hello-world
docker run hello-world

# ៣. រាយបញ្ជី containers ទាំងអស់ (រួមទាំងដែលបានឈប់)
docker ps -a
```
**ការពន្យល់៖** `docker run hello-world` ទាញយក image សាកល្បងតូចមួយ បង្កើត container បង្ហាញ `"Hello from Docker!"` ហើយឈប់។ `docker ps -a` បង្ហាញទាំង containers ដែលកំពុងរត់ និងបានឈប់។

---

### ចម្លើយទី ២ (មេរៀនទី ០២ — Images និង Containers)
```bash
# ១. ទាញយក alpine:latest
docker pull alpine:latest

# ២. រត់ container ដាក់ឈ្មោះ greet-box ដើម្បីបោះពុម្ពសារ
docker run --name greet-box alpine:latest echo "Learning Docker!"

# ៣. ពិនិត្យមើល images ក្នុងម៉ាស៊ីន
docker images

# ៤. លុប container និង image
docker rm greet-box
docker rmi alpine:latest
```
**ការពន្យល់៖** Image (`alpine:latest`) គឺជាគំរូដើម (read-only) ចំណែក `greet-box` គឺជា container ដែលបង្កើតពីវា។ អ្នកត្រូវលុប container (`docker rm`) ជាមុនសិន មុននឹងអាចលុប image (`docker rmi`) បាន។

---

### ចម្លើយទី ៣ (មេរៀនទី ០៣ — Running និង Ports)
```bash
# ១. រត់ Nginx នៅផ្ទៃខាងក្រោយលើ port 8080
docker run -d -p 8080:80 --name my-web nginx:alpine

# ២. សាកល្បងម៉ាស៊ីនមេ
curl -I http://localhost:8080

# ៣. មើល access logs
docker logs my-web

# ៤. បញ្ឈប់ និងលុប container
docker stop my-web
docker rm my-web
```
**ការពន្យល់៖** `-d` រត់នៅផ្ទៃខាងក្រោយ `-p 8080:80` បញ្ជូនចរាចរណ៍ពី port `8080` លើកុំព្យូទ័រទៅ port `80` ក្នុង container ហើយ `docker logs` អានលទ្ធផលពី container។

---

### ចម្លើយទី ៤ (មេរៀនទី ០៤ — មូលដ្ឋាន Dockerfile)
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

ពាក្យបញ្ជា Build និង Run:
```bash
docker build -t my-hello-py:1.0 .
docker run --rm my-hello-py:1.0
```
**ការពន្យល់៖** `FROM` ជ្រើសរើស Python image `WORKDIR` កំណត់ថតការងារ `/app` `COPY` ចម្លង `app.py` ចូលក្នុង image ហើយ `CMD` កំណត់ពាក្យបញ្ជាចាប់ផ្តើម។ `--rm` លុប container ស្វ័យប្រវត្តិពេលរត់ចប់។

---

## កម្រិតមធ្យម

### ចម្លើយទី ៥ (មេរៀនទី ០១ — Volumes និង Persistence)
```bash
# ១. បង្កើត named volume
docker volume create pg_hw_data

# ២. ចាប់ផ្តើម container Postgres ទី ១ ជាមួយ volume
docker run -d \
  --name pg1 \
  -e POSTGRES_PASSWORD=secret \
  -v pg_hw_data:/var/lib/postgresql/data \
  postgres:16-alpine

# រង់ចាំ ៣-៥ វិនាទី រួចបង្កើត database
docker exec -it pg1 psql -U postgres -c "CREATE DATABASE school;"

# ៤. បញ្ឈប់ និងលុប pg1
docker stop pg1 && docker rm pg1

# ៥. បើក container ថ្មីជាមួយ volume ដដែល ហើយផ្ទៀងផ្ទាត់
docker run -d \
  --name pg2 \
  -e POSTGRES_PASSWORD=secret \
  -v pg_hw_data:/var/lib/postgresql/data \
  postgres:16-alpine

docker exec -it pg2 psql -U postgres -c "\l"
```
**ការពន្យល់៖** Named volume (`pg_hw_data`) រក្សាទុកទិន្នន័យក្រៅ container ដូច្នេះការលុប `pg1` មិនប៉ះពាល់ដល់ទិន្នន័យ database ឡើយ។ ការភ្ជាប់ volume ដដែលទៅ `pg2` នឹងនាំទិន្នន័យទាំងអស់ត្រឡប់មកវិញ។

---

### ចម្លើយទី ៦ (មេរៀនទី ០២ — Docker Compose)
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

ពាក្យបញ្ជា:
```bash
# ចាប់ផ្តើមសេវាកម្មទាំងពីរនៅផ្ទៃខាងក្រោយ
docker compose up -d

# ពិនិត្យស្ថានភាព
docker compose ps

# បញ្ឈប់ និងលុប containers (រក្សាទុក volume db_data)
docker compose down
```
**ការពន្យល់៖** Docker Compose បើកសេវាកម្មទាំងពីរលើ network រួមគ្នា។ `adminer` អាចភ្ជាប់ទៅ host `db` លើ port `5432`។ `docker compose down` លុប containers និង networks ប៉ុន្តែរក្សាទុក named volumes។

---

### ចម្លើយទី ៧ (មេរៀនទី ០៣ — Environment Variables និង Networking)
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

ផ្ទៀងផ្ទាត់ DNS:
```bash
docker compose up -d
docker compose exec api ping -c 2 db
```
**ការពន្យល់៖** Compose អាន `.env` ដោយស្វ័យប្រវត្តិ និងជំនួសតម្លៃ `${VAR}` ក្នុង `compose.yml`។ ដោយសារសេវាកម្មទាំងពីរប្រើ `backend_net` រួមគ្នា DNS របស់ Docker បកប្រែ `db` ទៅជា IP របស់ container database។

---

## កម្រិតខ្ពស់

### ចម្លើយទី ៨ (មេរៀនទី ០១ — Multi-Stage Builds)
`Dockerfile`:
```dockerfile
# --- ដំណាក់កាលទី ១: Build ---
FROM node:20-alpine AS builder
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# --- ដំណាក់កាលទី ២: Production ---
FROM node:20-alpine
WORKDIR /app

ENV NODE_ENV=production

COPY package*.json ./
RUN npm ci --omit=dev

COPY --from=builder /app/dist ./dist

EXPOSE 4000
CMD ["node", "dist/index.js"]
```
**ការពន្យល់៖** ដំណាក់កាលទី ១ (`builder`) ដំឡើង dependencies ទាំងអស់ និង compile កូដទៅ `/app/dist`។ ដំណាក់កាលទី ២ ចាប់ផ្តើមថ្មី ដំឡើងតែ production dependencies (`--omit=dev`) ហើយចម្លងតែថត `dist` ដែលធ្វើឱ្យ image តូច និងមានសុវត្ថិភាព។

---

### ចម្លើយទី ៩ (មេរៀនទី ០២ — Dockerize Next.js និង Node.js)
`Dockerfile`:
```dockerfile
# --- ដំណាក់កាលទី ១: Dependencies ---
FROM node:20-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

# --- ដំណាក់កាលទី ២: Build ---
FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

# --- ដំណាក់កាលទី ៣: Production Runner ---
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
**ការពន្យល់៖** ការកំណត់ `output: "standalone"` ក្នុង Next.js បង្កើត `server.js` ដ៏តូចមួយនៅក្នុង `.next/standalone`។ ការរត់ក្រោម non-root user `nextjs` (`UID 1001`) គឺជាវិធីសាស្ត្រសុវត្ថិភាពល្អបំផុត។

---

### ចម្លើយទី ១០ (មេរៀនទី ០៣ — គម្រោងចុងក្រោយ៖ Full-Stack Docker Compose)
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
**ការពន្យល់៖** `db` មាន healthcheck `pg_isready` និងរក្សាទុកទិន្នន័យក្នុង `pg_data`។ `api` ប្រើ `condition: service_healthy` ដើម្បីរង់ចាំ `db` រួចរាល់សិន មុននឹងចាប់ផ្តើម។ សេវាកម្មទាំង ៣ ទាក់ទងគ្នាលើ `fullstack_net`។
