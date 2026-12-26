# កម្រិតដំបូង ០៤: មូលដ្ឋានគ្រឹះ Dockerfile

## ពន្យល់ឱ្យងាយយល់
កន្លងមកយើងប្រើតែ image ដែលមានស្រាប់ពី Docker Hub ប៉ុណ្ណោះ។ **Dockerfile** គឺជាឯកសារអត្ថបទដែលបង្រៀន Docker ពីរបៀបបង្កើត **image ផ្ទាល់ខ្លួន** សម្រាប់កម្មវិធីរបស់អ្នក។ បន្ទាត់នីមួយៗក្នុង Dockerfile គឺជាជំហានមួយៗ ដូចជាការជ្រើសរើស OS ចាប់ផ្តើម កំណត់ថតឯកសារ ចម្លងកូដ ដំឡើងកញ្ចប់កម្មវិធី និងកំណត់ពាក្យបញ្ជាចាប់ផ្តើម។

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: Dockerfile សម្រាប់កម្មវិធី Python សាមញ្ញ
បង្កើតឯកសារ `app.py`៖

```python
# app.py
print("Hello from my custom Docker image!")
```

បង្កើតឯកសារឈ្មោះ `Dockerfile` (គ្មានកន្ទុយឯកសារ) ក្នុងថតជាមួយគ្នា៖

```dockerfile
# 1. ចាប់ផ្តើមពី Python image ផ្លូវការដែលស្រាល
FROM python:3.12-slim

# 2. កំណត់ថតការងារនៅក្នុង container
WORKDIR /app

# 3. ចម្លង app.py ចូលទៅ /app ក្នុង container
COPY app.py .

# 4. ពាក្យបញ្ជាដែលត្រូវរត់ពេល container ចាប់ផ្តើម
CMD ["python", "app.py"]
```

បង្កើត (Build) និងដំណើរការ (Run)៖

```bash
# បង្កើត image ហើយដាក់ឈ្មោះ (-t) ថា 'my-python-app'
docker build -t my-python-app .

# រត់ container ចេញពី image ថ្មីរបស់អ្នក
docker run --rm my-python-app
```

### ឧទាហរណ៍ទី ២: Node.js Server និងការប្រើ Layer Caching
ដើម្បីឱ្យការ build ឡើងវិញលឿន ត្រូវចម្លង `package.json` និងដំឡើង dependencies **មុនពេល** ចម្លងកូដផ្សេងទៀត។

```dockerfile
FROM node:20-alpine

WORKDIR /app

# ចម្លងតែ package*.json មុន ដើម្បីឱ្យ Docker cache 'npm install'
COPY package*.json ./
RUN npm install

# ចម្លងកូដកម្មវិធីទាំងអស់តាមក្រោយ
COPY . .

EXPOSE 3000

CMD ["node", "server.js"]
```

### ឧទាហរណ៍ទី ៣: មិនអើពើឯកសារមិនចាំបាច់ដោយ `.dockerignore`
ដូច `.gitignore` ដែរ `.dockerignore` ជួយការពារកុំឱ្យ Docker ចម្លងថតធំៗ ឬឯកសារសម្ងាត់ (ដូចជា `node_modules` ឬ `.env`) ចូលក្នុង image។

```text
# .dockerignore
node_modules
.git
.env
*.log
__pycache__
```

## តារាងសង្ខេបពាក្យបញ្ជា Dockerfile

| ពាក្យបញ្ជា | មុខងារ |
| :--- | :--- |
| `FROM <image>` | កំណត់ base image (តែងតែនៅបន្ទាត់ដំបូង) |
| `WORKDIR <path>` | កំណត់ថតបច្ចុប្បន្នក្នុង container |
| `COPY <src> <dest>` | ចម្លងឯកសារពីម៉ាស៊ីនអ្នកចូលក្នុង image |
| `RUN <command>` | រត់ពាក្យបញ្ជា **ពេលកំពុង build** (ឧ. `npm install`) |
| `EXPOSE <port>` | បញ្ជាក់ port ដែលកម្មវិធីប្រើ |
| `CMD ["exec", "arg"]` | ពាក្យបញ្ជាលំនាំដើម **ពេល container ចាប់ផ្តើម** |

## កំហុសទូទៅ និងគន្លឹះ

> **Tip:** កុំភ្លេចសញ្ញាចុច `.` នៅចុងបញ្ចប់នៃ `docker build -t my-app .`! សញ្ញាចុចនោះប្រាប់ Docker ឱ្យប្រើថតបច្ចុប្បន្នជាទីតាំង build។

> **Tip:** ដាក់អ្វីដែលកម្រផ្លាស់ប្តូរ (ដូចជា `FROM` និង `RUN npm install`) នៅ **ខាងលើ** ហើយដាក់ `COPY . .` នៅ **ខាងក្រោម** ដើម្បីទាញយកប្រយោជន៍ពី Docker cache។

## លំហាត់អនុវត្ត
1. បង្កើតថតថ្មីឈ្មោះ `my-first-image` ហើយ `cd` ចូល។
2. បង្កើត `hello.py` ដែលមាន `print("Built with Dockerfile!")`។
3. បង្កើត `Dockerfile` ដោយប្រើ `FROM python:3.12-slim`, `WORKDIR /app`, `COPY hello.py .`, និង `CMD ["python", "hello.py"]`។
4. Build image៖ `docker build -t hello-docker .`
5. រត់វា៖ `docker run --rm hello-docker` ហើយពិនិត្យលទ្ធផល!
