# កម្រិតមធ្យម ០១: Volumes និងការរក្សាទុកទិន្នន័យ

Container នឹងបាត់ទិន្នន័យពេលលុប។ ប្រើ **Volumes** ដើម្បីរក្សាទុក Database ឱ្យមានសុវត្ថិភាព៖
```bash
docker run -d --name pg -e POSTGRES_PASSWORD=secret -v pgdata:/var/lib/postgresql/data postgres:16
```
