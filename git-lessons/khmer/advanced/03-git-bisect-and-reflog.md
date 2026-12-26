# កម្រិតខ្ពស់ ០៣: ការសង្គ្រោះកូដ (`git reflog`) និងរក Bug (`git bisect`)

## 1. សង្គ្រោះ Commit ដែលបាត់ដោយ `git reflog`
```bash
git reflog
git checkout <commit-hash>
```

## 2. រក Commit ដែលធ្វើឱ្យខូច (`git bisect`)
```bash
git bisect start
git bisect bad                 # Commit បច្ចុប្បន្នមានបញ្ហា
git bisect good v1.0.0         # Tag ចាស់នេះដំណើរការល្អ
git bisect reset               # ចេញវិញពេលរកឃើញ
```
