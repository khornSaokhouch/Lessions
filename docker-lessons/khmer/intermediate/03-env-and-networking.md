# កម្រិតមធ្យម ០៣: Environment Variables និង Networking

## ពន្យល់ឱ្យងាយយល់
1. **Environment Variables**: ការសរសេរលេខសម្ងាត់ ឬ API keys ផ្ទាល់ក្នុង Dockerfile គឺគ្រោះថ្នាក់ ព្រោះអ្នកណាមាន image ក៏អាចអានបានដែរ។ ជំនួសមកវិញ យើងបញ្ជូនការកំណត់នៅពេលរត់តាមរយៈ environment variables (`-e` ឬឯកសារ `.env`)។
2. **Docker Networking**: ពេល containers ប្រើ Docker network រួមគ្នា (ដែល Docker Compose បង្កើតឱ្យស្វ័យប្រវត្តិ) ពួកវាអាចទាក់ទងគ្នាដោយប្រើ **ឈ្មោះសេវាកម្ម (service name)** ដូចជា `postgres://db:5432` ជំនួសឱ្យការទាយលេខ IP។

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: ប្រើ Environment Variables តាមរយៈ `.env`
កុំដាក់លេខសម្ងាត់ពិតប្រាកដក្នុង Git។ រក្សាទុកវាក្នុង `.env` (ហើយដាក់ក្នុង `.gitignore`)៖

```env
# .env
DB_USER=myuser
DB_PASS=supersecret123
DB_NAME=myapp
```

ប្រើប្រាស់ក្នុង `compose.yml`៖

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

### ឧទាហរណ៍ទី ២: ការហៅឈ្មោះ Container លើ Custom Network
ជាមួយ `docker run` បណ្តាញលំនាំដើម (`bridge`) **មិន** គាំទ្រ DNS តាមឈ្មោះ container ទេ។ ដូច្នេះត្រូវបង្កើត network ផ្ទាល់ខ្លួន៖

```bash
# 1. បង្កើត custom bridge network
docker network create app-net

# 2. រត់ containers ពីរលើ 'app-net'
docker run -d --name backend --network app-net nginx:alpine
docker run -it --rm --network app-net alpine sh

# 3. នៅក្នុង alpine container សាកល្បងហៅឈ្មោះ 'backend'!
# apk add --no-cache curl
# curl http://backend
```

### ឧទាហរណ៍ទី ៣: ពិនិត្យ Networks
```bash
# មើលបញ្ជី Docker networks ទាំងអស់
docker network ls

# មើល containers ដែលភ្ជាប់ក្នុង 'app-net'
docker network inspect app-net
```

## តារាងសង្ខេបគំនិតសំខាន់ៗ

| មុខងារ | របៀបដំណើរការ |
| :--- | :--- |
| `-e KEY=VALUE` | បញ្ជូន env var មួយទៅ `docker run` |
| `--env-file .env` | ផ្ទុក env vars ច្រើនពីឯកសារ |
| `env_file:` ក្នុង Compose | បញ្ចូលអថេរពី `.env` ទៅក្នុង container |
| Service-name DNS | Containers លើ network តែមួយទាក់ទងគ្នាតាមឈ្មោះ (ឧ. `http://api:8000`) |
| `localhost` ក្នុង container | សំដៅលើ **container នោះផ្ទាល់** មិនមែនកុំព្យូទ័រអ្នក ឬ container ផ្សេងទេ |

## កំហុសទូទៅ និងគន្លឹះ

> **Tip:** នៅខាងក្នុង container ពាក្យ `localhost` សំដៅលើ *container ខ្លួនឯង* មិនមែនកុំព្យូទ័ររបស់អ្នក ឬ database container ទេ! បើ backend ព្យាយាមភ្ជាប់ទៅ `localhost:5432` វានឹងបរាជ័យ។ ត្រូវប្រើឈ្មោះ service ជំនួស (ឧ. `db:5432`)។

> **Tip:** ត្រូវបន្ថែម `.env` ទៅក្នុង `.gitignore` និង `.dockerignore` ជានិច្ច ដើម្បីកុំឱ្យបែកធ្លាយលេខសម្ងាត់។

## លំហាត់អនុវត្ត
1. បង្កើត network៖ `docker network create my-net`។
2. រត់ Nginx container លើ network នោះ៖ `docker run -d --name web-server --network my-net nginx:alpine`។
3. រត់ BusyBox container លើ network ដដែលហើយ ping ទៅ `web-server`៖
   `docker run --rm --network my-net busybox ping -c 3 web-server`
4. សង្កេតឃើញថា `web-server` ត្រូវបានស្គាល់ IP ដោយស្វ័យប្រវត្តិ!
5. សម្អាត៖ `docker rm -f web-server && docker network rm my-net`។
