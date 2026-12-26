# Beginner 02: GitHub Push & Pull

## 1. Connecting to GitHub
```bash
git remote add origin https://github.com/username/my-repo.git
git branch -M main
git push -u origin main
```

## 2. Daily Sync Commands
- **Send your commits to GitHub**: `git push`
- **Download teammate commits**: `git pull`
- **Copy an existing repo**: `git clone https://github.com/username/my-repo.git`

## 3. `.gitignore`
Create a `.gitignore` file so you never push `node_modules/` or `.env` secrets:
```text
node_modules/
.env
.DS_Store
```
