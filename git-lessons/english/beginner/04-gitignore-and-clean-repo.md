# Beginner 04: `.gitignore` & Keeping Your Repo Clean

## 1. Common `.gitignore` Rules
```text
node_modules/
.next/
.env
.env.local
.DS_Store
```

## 2. Removing a File Already Committed by Mistake
```bash
git rm --cached .env
git commit -m "Stop tracking .env"
```
This removes `.env` from Git while keeping it on your computer.
