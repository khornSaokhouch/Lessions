# កម្រិតមធ្យម ០១: Volumes និងការរក្សាទុកទិន្នន័យ (Persistence)

## ពន្យល់ឱ្យងាយយល់
តាមលំនាំដើម ឯកសារដែលបង្កើតនៅក្នុង container ស្ថិតនៅក្នុងស្រទាប់បណ្តោះអាសន្ន។ បើអ្នកលុប container (`docker rm`) **ទិន្នន័យទាំងអស់នឹងបាត់បង់ជារៀងរហូត** — ដែលជាបញ្ហាធំសម្រាប់ Database!

**Volumes** ដោះស្រាយបញ្ហានេះដោយរក្សាទុកទិន្នន័យនៅខាងក្រៅ container៖
- **Named Volumes**: គ្រប់គ្រងដោយ Docker លើថាសរឹង។ ល្អបំផុតសម្រាប់ **Databases** (PostgreSQL, MySQL, MongoDB)។
- **Bind Mounts**: ភ្ជាប់ថតឯកសារជាក់លាក់លើកុំព្យូទ័ររបស់អ្នកផ្ទាល់ទៅក្នុង container។ ល្អបំផុតសម្រាប់ **ការសរសេរកូដផ្ទាល់** (កែកូដលើកុំព្យូទ័រ ឃើញលទ្ធផលភ្លាមៗក្នុង container)។

## ឧទាហរណ៍ជាជំហានៗ

### ឧទាហរណ៍ទី ១: Named Volume សម្រាប់ Database
ទោះបីអ្នកលុប container Postgres ហើយបង្កើតថ្មីក៏ដោយ ទិន្នន័យក្នុង database នៅតែរក្សាទុកក្នុង named volume ដដែល។

```bash
# បង្កើត named volume (ឬ docker run នឹងបង្កើតឱ្យស្វ័យប្រវត្តិ)
docker volume create pgdata

# រត់ Postgres ដោយភ្ជាប់ pgdata ទៅ /var/lib/postgresql/data
docker run -d \
  --name my-postgres \
  -e POSTGRES_PASSWORD=secret \
  -v pgdata:/var/lib/postgresql/data \
  postgres:16-alpine

# មើលបញ្ជី volumes ទាំងអស់
docker volume ls
```

### ឧទាហរណ៍ទី ២: Bind Mount សម្រាប់ការអភិវឌ្ឍកូដផ្ទាល់
ភ្ជាប់ថតបច្ចុប្បន្នលើម៉ាស៊ីនអ្នកទៅក្នុង Nginx container ដើម្បីកែ HTML ដោយមិនបាច់ build image ឡើងវិញ។

```bash
# បង្កើតថត ./site និងឯកសារ index.html
mkdir -p ./site
echo "<h1>Hello from my laptop!</h1>" > ./site/index.html

# ភ្ជាប់ ./site -> /usr/share/nginx/html ក្នុង container (:ro = read-only)
docker run -d \
  --name live-site \
  -p 8080:80 \
  -v "$(pwd)/site:/usr/share/nginx/html:ro" \
  nginx:alpine
```

### ឧទាហរណ៍ទី ៣: ពិនិត្យ និងសម្អាត Volumes
```bash
# មើលទីតាំងដែល Docker រក្សាទុក volume
docker volume inspect pgdata

# លុប volume ជាក់លាក់ (លុបបានលុះត្រាតែគ្មាន container ប្រើវា)
docker volume rm pgdata

# លុប volumes ទាំងអស់ដែលមិនប្រើប្រាស់
docker volume prune
```

## តារាងប្រៀបធៀប Named Volume និង Bind Mount

| លក្ខណៈ | Named Volume (`-v myvol:/data`) | Bind Mount (`-v /host/path:/data`) |
| :--- | :--- | :--- |
| **គ្រប់គ្រងដោយ** | Docker | អ្នកប្រើប្រាស់ (Host filesystem) |
| **សមស្របសម្រាប់** | Databases, ទិន្នន័យសំខាន់ៗ | កូដកម្មវិធីពេលកំពុងអភិវឌ្ឍ |
| **ភាពងាយស្រួលផ្លាស់ទី** | ដូចគ្នាទាំង Mac/Win/Linux | អាស្រ័យលើទីតាំងថតលើម៉ាស៊ីន |
| **បាត់ពេល `docker rm`?** | ទេ (នៅរហូតដល់ `docker volume rm`) | ទេ (ឯកសារនៅលើម៉ាស៊ីនដដែល) |

## កំហុសទូទៅ និងគន្លឹះ

> **Tip:** កុំប្រើ `docker volume prune` ដោយមិនបានពិនិត្យឱ្យច្បាស់ក្នុង production ព្រោះវាអាចលុប volume ដែលផ្ទុកទិន្នន័យសំខាន់ៗចោល។

> **Tip:** លើ Windows PowerShell សូមប្រើ `${PWD}` ជំនួសឱ្យ `$(pwd)`។ លើ macOS/Linux សូមដាក់សញ្ញា `"$(pwd)"` ជានិច្ច ក្រែងឈ្មោះថតមានដកឃ្លា។

## លំហាត់អនុវត្ត
1. បង្កើត named volume ឈ្មោះ `notes-vol`៖ `docker volume create notes-vol`។
2. រត់ Alpine container ដើម្បីសរសេរឯកសារ `/data/note.txt` ក្នុង volume នោះ៖
   `docker run --rm -v notes-vol:/data alpine sh -c 'echo "Saved forever!" > /data/note.txt'`
3. រត់ container **ថ្មីមួយទៀត** ដោយប្រើ volume ដដែលដើម្បីអានឯកសារ៖
   `docker run --rm -v notes-vol:/data alpine cat /data/note.txt`
4. ពិនិត្យឃើញពាក្យ `"Saved forever!"` រួចលុប volume ដោយ `docker volume rm notes-vol`។
