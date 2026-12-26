# កម្រិតដំបូង ០២: GitHub Push & Pull

## 1. ការភ្ជាប់ទៅ GitHub
```bash
git remote add origin https://github.com/username/my-repo.git
git branch -M main
git push -u origin main
```

## 2. ការធ្វើសមកាលកម្មប្រចាំថ្ងៃ
- **ផ្ញើកូដទៅ GitHub**: `git push`
- **ទាញកូដថ្មីពីមិត្តរួមក្រុម**: `git pull`
- **ទាញយក Repo មកកុំព្យូទ័រ**: `git clone https://github.com/username/my-repo.git`

## 3. `.gitignore`
បង្កើត `.gitignore` ដើម្បីកុំឱ្យ Push `node_modules/` ឬ `.env` សម្ងាត់៖
```text
node_modules/
.env
.DS_Store
```
