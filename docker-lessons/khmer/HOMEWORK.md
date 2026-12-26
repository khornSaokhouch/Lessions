# លំហាត់ Docker (១០ លំហាត់)

អនុវត្តអ្វីដែលអ្នកបានរៀនពីមេរៀនទាំង ១០។ សូមសាកល្បងធ្វើដោយខ្លួនឯងជាមុន មុននឹងមើលចម្លើយនៅ [ANSWERS.md](./ANSWERS.md)។

---

## កម្រិតដំបូង (៤ លំហាត់)

### លំហាត់ទី ១ (មេរៀនទី ០១ — តើ Docker ជាអ្វី?)
**ភារកិច្ច៖** ផ្ទៀងផ្ទាត់ថា Docker ត្រូវបានដំឡើង និងកំពុងដំណើរការលើម៉ាស៊ីនរបស់អ្នក រត់ container សាកល្បង `hello-world` ហើយបង្ហាញបញ្ជី containers ទាំងអស់។

**តម្រូវការ៖**
1. បង្ហាញកំណែ (version) របស់ Docker។
2. រត់ container `hello-world`។
3. បង្ហាញបញ្ជី containers ទាំងអស់ (ទាំងកំពុងរត់ និងបានឈប់)។

**លទ្ធផលរំពឹងទុក៖**
- Terminal បង្ហាញ `Docker version ...`។
- បង្ហាញសារ `Hello from Docker!` ពី container `hello-world`។
- `docker ps -a` បង្ហាញ `hello-world` ក្នុងស្ថានភាព `Exited (0)`។

---

### លំហាត់ទី ២ (មេរៀនទី ០២ — Images និង Containers)
**ភារកិច្ច៖** ទាញយក image Linux តូចមួយ រត់ container មួយពីវា ពិនិត្យមើល images ក្នុងម៉ាស៊ីន ហើយសម្អាតទាំង container និង image ចោលវិញ។

**តម្រូវការ៖**
1. ទាញយក `alpine:latest` ពី Docker Hub។
2. រត់ container ឈ្មោះ `greet-box` ពី `alpine:latest` ដោយបញ្ជាឱ្យបោះពុម្ព `echo "Learning Docker!"`។
3. ពិនិត្យមើលថា `alpine` មាននៅក្នុង `docker images`។
4. លុប container `greet-box` ហើយបន្ទាប់មកលុប image `alpine:latest`។

**លទ្ធផលរំពឹងទុក៖**
- Terminal បង្ហាញ `Learning Docker!`។
- `docker images` បង្ហាញ `alpine` tag `latest` (~7–8 MB) មុនពេលលុប។
- ទាំង `greet-box` និង `alpine:latest` ត្រូវបានលុបដោយជោគជ័យ។

---

### លំហាត់ទី ៣ (មេរៀនទី ០៣ — Running និង Ports)
**ភារកិច្ច៖** រត់ម៉ាស៊ីនមេ Nginx នៅផ្ទៃខាងក្រោយ (background) បើក port `8080` សាកល្បងស្នើ HTTP មើល logs រួចបញ្ឈប់ និងលុបវាចោល។

**តម្រូវការ៖**
1. រត់ `nginx:alpine` ជា detached mode (`-d`) ដាក់ឈ្មោះ `my-web` និងភ្ជាប់ host port `8080` ទៅ container port `80`។
2. ផ្ញើសំណើ HTTP ទៅ `http://localhost:8080` ដោយប្រើ `curl` ឬ browser។
3. មើល logs របស់ container ដើម្បីឃើញកំណត់ត្រាសំណើ។
4. បញ្ឈប់ និងលុប `my-web`។

**លទ្ធផលរំពឹងទុក៖**
- `curl -I http://localhost:8080` ត្រឡប់ `HTTP/1.1 200 OK`។
- `docker logs my-web` បង្ហាញ `GET / HTTP/1.1`។
- `docker ps -a` លែងមាន `my-web` ទៀតហើយ។

---

### លំហាត់ទី ៤ (មេរៀនទី ០៤ — មូលដ្ឋាន Dockerfile)
**ភារកិច្ច៖** បង្កើត custom Docker image សម្រាប់កម្មវិធី Python សាមញ្ញមួយ។

**តម្រូវការ៖**
1. បង្កើតឯកសារ `app.py` ដែលបោះពុម្ព `"Hello from custom Docker image!"`។
2. បង្កើត `Dockerfile` ដោយប្រើ `python:3.12-slim` កំណត់ `WORKDIR /app` ចម្លង `app.py` និងកំណត់ពាក្យបញ្ជាចាប់ផ្តើម `python app.py`។
3. Build image ដោយដាក់ tag `my-hello-py:1.0`។
4. រត់ container ពី `my-hello-py:1.0` ដោយប្រើ `--rm` ដើម្បីឱ្យវាលុបខ្លួនឯងពេលចប់។

**លទ្ធផលរំពឹងទុក៖**
- `docker build -t my-hello-py:1.0 .` ជោគជ័យដោយគ្មានកំហុស។
- ពេលរត់ container វាបង្ហាញ `Hello from custom Docker image!` ហើយបិទដោយស្វ័យប្រវត្តិ។

---

## កម្រិតមធ្យម (៣ លំហាត់)

### លំហាត់ទី ៥ (មេរៀនទី ០១ — Volumes និង Persistence)
**ភារកិច្ច៖** បញ្ជាក់ថា Docker named volume រក្សាទុកទិន្នន័យ database បាន ទោះបី container ត្រូវបានលុបចោលក៏ដោយ។

**តម្រូវការ៖**
1. បង្កើត named volume ឈ្មោះ `pg_hw_data`។
2. រត់ container `postgres:16-alpine` ឈ្មោះ `pg1` ដោយកំណត់ `POSTGRES_PASSWORD=secret` និងភ្ជាប់ `pg_hw_data` ទៅ `/var/lib/postgresql/data`។
3. បង្កើត database ឈ្មោះ `school` នៅក្នុង `pg1` ដោយប្រើ `docker exec`។
4. បញ្ឈប់ និងលុប `pg1`។
5. បើក container ថ្មីឈ្មោះ `pg2` ដោយប្រើ volume `pg_hw_data` ដដែល ហើយផ្ទៀងផ្ទាត់ថា database `school` នៅតែមាន។

**លទ្ធផលរំពឹងទុក៖**
- ការរាយបញ្ជី database ក្នុង `pg2` (`\l`) បង្ហាញថា `school` នៅតែមាន។

---

### លំហាត់ទី ៦ (មេរៀនទី ០២ — Docker Compose)
**ភារកិច្ច៖** កំណត់ប្រព័ន្ធ ២ សេវាកម្មដោយប្រើ Docker Compose សម្រាប់ PostgreSQL database និង Adminer (គេហទំព័រគ្រប់គ្រង database)។

**តម្រូវការ៖**
1. បង្កើតឯកសារ `compose.yml` ដែលមាន៖
   - `db`: `postgres:16-alpine`, `POSTGRES_USER=dev`, `POSTGRES_PASSWORD=devpass`, `POSTGRES_DB=devdb` និង named volume `db_data` ភ្ជាប់ទៅ `/var/lib/postgresql/data`។
   - `adminer`: `adminer:latest` ភ្ជាប់ port `8081:8080`, `depends_on: [db]`។
2. ចាប់ផ្តើមប្រព័ន្ធជា detached mode និងពិនិត្យថា containers ទាំងពីរកំពុងរត់។
3. បញ្ឈប់ និងលុបប្រព័ន្ធ (ដោយរក្សាទុក volume)។

**លទ្ធផលរំពឹងទុក៖**
- `docker compose ps` បង្ហាញទាំង `db` និង `adminer` ក្នុងស្ថានភាព `Up` / `running`។
- ការបើក `http://localhost:8081` បង្ហាញទំព័រចូលប្រើ Adminer។

---

### លំហាត់ទី ៧ (មេរៀនទី ០៣ — Environment Variables និង Networking)
**ភារកិច្ច៖** ញែកការកំណត់ទៅក្នុងឯកសារ `.env` និងភ្ជាប់សេវាកម្មពីរលើ Docker Compose network ផ្ទាល់ខ្លួនដោយប្រើឈ្មោះសេវាកម្ម។

**តម្រូវការ៖**
1. បង្កើតឯកសារ `.env` កំណត់ `DB_USER=appuser`, `DB_PASS=supersecret`, `DB_NAME=appdb`។
2. បង្កើត `compose.yml` ដែលមាន custom bridge network ឈ្មោះ `backend_net`៖
   - `db` (`postgres:16-alpine`) អាន `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` ពី `.env` ហើយភ្ជាប់ទៅ `backend_net`។
   - `api` (`node:20-alpine` រត់ពាក្យបញ្ជាឱ្យនៅរស់) ទទួល `DATABASE_URL=postgres://${DB_USER}:${DB_PASS}@db:5432/${DB_NAME}` ហើយភ្ជាប់ទៅ `backend_net`។
3. ផ្ទៀងផ្ទាត់ថា `api` អាចស្គាល់ hostname `db` លើ `backend_net`។

**លទ្ធផលរំពឹងទុក៖**
- `docker compose exec api ping -c 2 db` ជោគជ័យ (0% packet loss) បង្ហាញថា DNS តាមឈ្មោះសេវាកម្មដំណើរការ។

---

## កម្រិតខ្ពស់ (៣ លំហាត់)

### លំហាត់ទី ៨ (មេរៀនទី ០១ — Multi-Stage Builds)
**ភារកិច្ច៖** សរសេរ `Dockerfile` បែប multi-stage សម្រាប់កម្មវិធី TypeScript Node.js ដើម្បីឱ្យ image ចុងក្រោយមានតែ production dependencies និងកូដ JavaScript ដែល compile រួច។

**តម្រូវការ៖**
1. ដំណាក់កាលទី ១ (`builder`): `FROM node:20-alpine AS builder`, `WORKDIR /app` ចម្លង `package*.json` រត់ `npm ci` ចម្លងកូដ ហើយរត់ `npm run build` (បង្កើត `/app/dist`)។
2. ដំណាក់កាលទី ២ (final): `FROM node:20-alpine`, `WORKDIR /app` កំណត់ `NODE_ENV=production` ចម្លង `package*.json` រត់ `npm ci --omit=dev` ចម្លង `/app/dist` ពី `builder` បើក port `4000` ហើយរត់ `["node", "dist/index.js"]`។

**លទ្ធផលរំពឹងទុក៖**
- `Dockerfile` បែប multi-stage ត្រឹមត្រូវ ដែលមិនរួមបញ្ចូលកូដ TypeScript និង `devDependencies` ក្នុង image ចុងក្រោយ។

---

### លំហាត់ទី ៩ (មេរៀនទី ០២ — Dockerize Next.js និង Node.js)
**ភារកិច្ច៖** សរសេរ `Dockerfile` សម្រាប់ production នៃកម្មវិធី Next.js ដែលបើក `output: "standalone"`។

**តម្រូវការ៖**
1. ប្រើ ៣ ដំណាក់កាល៖ `deps` (ដំឡើង `node_modules` ដោយ `npm ci`), `builder` (ចម្លង `node_modules` និងកូដ រួចរត់ `npm run build`), និង `runner` (`node:20-alpine`)។
2. ក្នុង `runner` បង្កើត និងប្តូរទៅប្រើ non-root user ឈ្មោះ `nextjs` (UID `1001`)។
3. ចម្លង `.next/standalone`, `.next/static` និង `public` ពី `builder` ដោយកំណត់ម្ចាស់ឯកសារត្រឹមត្រូវ។
4. បើក port `3000` និងចាប់ផ្តើមម៉ាស៊ីនមេដោយ `CMD ["node", "server.js"]`។

**លទ្ធផលរំពឹងទុក៖**
- `Dockerfile` Next.js ៣ ដំណាក់កាលដែលមានសុវត្ថិភាព ទំហំតូច និងរត់ជា non-root user `nextjs`។

---

### លំហាត់ទី ១០ (មេរៀនទី ០៣ — គម្រោងចុងក្រោយ៖ Full-Stack Docker Compose)
**ភារកិច្ច៖** បង្កើត `compose.yml` + `.env` ពេញលេញសម្រាប់ប្រព័ន្ធ Full-Stack ដែលរួមបញ្ចូល PostgreSQL (មាន healthcheck), Node.js API និង Next.js Frontend។

**តម្រូវការ៖**
1. `.env` ដែលមាន `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `API_PORT=4000`, `WEB_PORT=3000`។
2. សេវាកម្ម `db` (`postgres:16-alpine`): មាន persistent named volume `pg_data` និង healthcheck `pg_isready` (`interval: 5s`, `timeout: 5s`, `retries: 5`)។
3. សេវាកម្ម `api`: build ពី `./api`, `depends_on` `db` ជាមួយ `condition: service_healthy`, ទទួល `DATABASE_URL` និងបើក port `4000:4000`។
4. សេវាកម្ម `web`: build ពី `./web`, `depends_on: [api]`, ទទួល `NEXT_PUBLIC_API_URL=http://localhost:4000` និងបើក port `3000:3000`។
5. សេវាកម្មទាំងអស់ភ្ជាប់លើ bridge network ឈ្មោះ `fullstack_net`។

**លទ្ធផលរំពឹងទុក៖**
- `.env` និង `compose.yml` ពេញលេញ ដែល `api` រង់ចាំរហូតដល់ `db` មានសុខភាពល្អមុននឹងចាប់ផ្តើម ហើយ `web` ចាប់ផ្តើមបន្ទាប់ពី `api`។
