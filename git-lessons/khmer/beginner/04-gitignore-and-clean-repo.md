# កម្រិតដំបូង ០៤: `.gitignore` និងការរក្សា Repo ឱ្យស្អាត

## 1. `.gitignore` សំខាន់ៗ
```text
node_modules/
.next/
.env
.env.local
.DS_Store
```

## 2. ដកឯកសារដែលច្រឡំ Commit ចេញពី Git
```bash
git rm --cached .env
git commit -m "Stop tracking .env"
```
វានឹងលុប `.env` ចេញពី Git តែនៅរក្សាទុកក្នុងកុំព្យូទ័ររបស់អ្នកដដែល។
