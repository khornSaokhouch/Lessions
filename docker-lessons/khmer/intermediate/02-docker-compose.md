# កម្រិតមធ្យម ០២: Docker Compose

## ពន្យល់ឱ្យងាយយល់
ការរត់ container តែមួយដោយ `docker run` គឺងាយស្រួល។ ប៉ុន្តែកម្មវិធីពិតប្រាកដតែងតែត្រូវការសេវាកម្មច្រើនធ្វើការជាមួយគ្នា ដូចជា **Backend API**, **PostgreSQL Database**, និង **Redis Cache**។ ការវាយពាក្យបញ្ជា `docker run` វែងៗរៀងរាល់ថ្ងៃគឺពិបាក និងងាយខុស។

**Docker Compose** អនុញ្ញាតឱ្យអ្នកកំណត់ containers, networks, ports, និង volumes ទាំងអស់នៅក្នុងឯកសារ YAML តែមួយឈ្មោះ `compose.yml` (ឬ `docker-compose.yml`) ហើយបើក ឬបិទប្រព័ន្ធទាំងមូលដោយពាក្យបញ្ជាតែមួយគត់។

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: `compose.yml` ដែលមាន ២ សេវាកម្ម (Database + Adminer)
បង្កើតឯកសារ `compose.yml`៖

```yaml
services:
  # សេវាកម្មទី ១: PostgreSQL Database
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

  # សេវាកម្មទី ២: Adminer (Web UI សម្រាប់មើល Database)
  adminer:
    image: adminer:latest
    ports:
      - "8080:8080"
    depends_on:
      - db

volumes:
  db_data:
```

### ឧទាហរណ៍ទី ២: ពាក្យបញ្ជាសំខាន់ៗរបស់ Docker Compose
រត់ពាក្យបញ្ជាទាំងនេះក្នុងថតដែលមាន `compose.yml`៖

```bash
# ចាប់ផ្តើមសេវាកម្មទាំងអស់នៅផ្ទៃខាងក្រោយ (-d)
docker compose up -d

# ពិនិត្យស្ថានភាពសេវាកម្មទាំងអស់
docker compose ps

# មើល logs រួមគ្នា (ឬសម្រាប់តែ 'db')
docker compose logs -f
docker compose logs -f db

# បញ្ឈប់ និងលុប containers & networks (រក្សាទុក volumes!)
docker compose down
```

### ឧទាហរណ៍ទី ៣: Build Dockerfile ក្នុងម៉ាស៊ីនជាមួយ Compose
ជំនួសឱ្យ `image:` អ្នកអាចឱ្យ Compose build Dockerfile ផ្ទាល់ខ្លួនរបស់អ្នក៖

```yaml
services:
  api:
    build: .              # Build ដោយប្រើ ./Dockerfile
    ports:
      - "8000:8000"
    volumes:
      - .:/app            # ភ្ជាប់កូដក្នុងម៉ាស៊ីនសម្រាប់ការអភិវឌ្ឍ
```

Build ឡើងវិញ និងដំណើរការ៖

```bash
docker compose up -d --build
```

## តារាងសង្ខេបពាក្យបញ្ជា Docker Compose

| ពាក្យបញ្ជា | មុខងារ |
| :--- | :--- |
| `docker compose up -d` | ចាប់ផ្តើមសេវាកម្មទាំងអស់នៅផ្ទៃខាងក្រោយ |
| `docker compose up -d --build` | Build images ឡើងវិញ រួចចាប់ផ្តើមសេវាកម្ម |
| `docker compose ps` | បង្ហាញបញ្ជីសេវាកម្មក្នុងគម្រោង |
| `docker compose logs -f` | មើល logs ផ្ទាល់ពីសេវាកម្មទាំងអស់ |
| `docker compose exec <service> sh` | បើក shell ក្នុងសេវាកម្មដែលកំពុងរត់ |
| `docker compose down` | បញ្ឈប់ និងលុប containers + networks |
| `docker compose down -v` | បញ្ឈប់ និងលុប containers + networks + **volumes** (លុប DB!) |

## កំហុសទូទៅ និងគន្លឹះ

> **Tip:** ប្រយ័ត្នពេលប្រើ `docker compose down -v`! Flag `-v` នឹងលុប named volumes របស់អ្នកចោល ដែលធ្វើឱ្យទិន្នន័យ database បាត់បង់។ សម្រាប់ការបិទធម្មតា សូមប្រើ `docker compose down`។

> **Tip:** `depends_on` គ្រាន់តែធានាថា `db` container **ចាប់ផ្តើម** មុន `adminer` ប៉ុណ្ណោះ ប៉ុន្តែវាមិនរង់ចាំឱ្យ Postgres រៀបចំខ្លួនរួចរាល់ទេ លុះត្រាតែអ្នកបន្ថែម `healthcheck`។

## លំហាត់អនុវត្ត
1. បង្កើតថត `compose-demo` ហើយរក្សាទុក `compose.yml` ពី **ឧទាហរណ៍ទី ១**។
2. រត់ `docker compose up -d`។
3. បើក `http://localhost:8080` ក្នុង browser ដើម្បីចូល Adminer ដោយប្រើ Server: `db`, Username: `appuser`, Password: `secret`, Database: `appdb`។
4. រត់ `docker compose ps` និង `docker compose logs db`។
5. រត់ `docker compose down` ដើម្បីបញ្ឈប់សេវាកម្មទាំងអស់។
