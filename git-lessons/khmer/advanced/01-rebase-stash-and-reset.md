# កម្រិតខ្ពស់ ០១: Stash, Reset និង Rebase

## 1. `git stash` (ទុកការងារបណ្តោះអាសន្ន)
```bash
git stash          # រក្សាទុកការកែប្រែដែលមិនទាន់ commit បណ្តោះអាសន្ន
git stash pop      # យកវាមកវិញពេលក្រោយ
```

## 2. ការត្រឡប់ក្រោយ (`git reset`)
```bash
git restore file.txt       # បោះបង់ការកែប្រែក្នុងឯកសារមួយ
git reset --soft HEAD~1    # ដក commit ចុងក្រោយ តែរក្សាទុកការកែប្រែ
git reset --hard HEAD~1    # ដក commit ចុងក្រោយ និងលុបការកែប្រែ (ប្រយ័ត្ន!)
```

## 3. `git rebase`
```bash
git switch feature/login
git rebase main
```
