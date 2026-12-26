# Beginner 04: .gitignore & Keeping a Clean Repo

## In Simple Words
Not everything in your project folder belongs in Git. Build outputs, downloaded packages (`node_modules/`, `.dart_tool/`), OS junk files (`.DS_Store`), and secret environment files (`.env`) are either huge, auto-generated, or private.

A **`.gitignore`** file is a simple text list that tells Git: *"Pretend these files and folders don't exist."*

---

## 1. Creating a Practical `.gitignore`
Create a file named `.gitignore` (note the leading dot) in the root folder of your repository.

```gitignore
# Operating System files
.DS_Store
Thumbs.db

# Environment & Secret files (NEVER commit these!)
.env
.env.local

# Dependencies & Build folders
node_modules/
build/
dist/

# Logs and temporary files
*.log
*.tmp

# Exception: ignore all .log files EXCEPT important.log
!important.log
```

---

## 2. Testing What `.gitignore` Matches
You can check if a file is being ignored—and which `.gitignore` rule is ignoring it—before committing.

```bash
# Check why a specific file is ignored
git check-ignore -v .env
# Output example: .gitignore:6:.env    .env

# List all untracked AND ignored files
git status --ignored
```

---

## 3. Removing an Already-Committed File from Git
`.gitignore` only ignores **untracked** files. If you accidentally committed `.env` or `node_modules/` earlier, adding it to `.gitignore` won't remove it until you untrack it with `git rm --cached`.

```bash
# Stop tracking .env in Git, but KEEP the file on your computer
git rm --cached .env

# Stop tracking an entire folder (like build/) without deleting it locally
git rm -r --cached build/

# Commit the removal so GitHub also stops tracking it
git commit -m "Stop tracking .env and build folder"
```

---

## Quick Reference: `.gitignore` Pattern Rules

| Pattern | What It Ignores |
| :--- | :--- |
| `secret.txt` | Any file named `secret.txt` anywhere in the repo |
| `/secret.txt` | Only `secret.txt` in the root folder |
| `build/` | Any folder named `build` and everything inside it |
| `*.log` | Every file ending in `.log` |
| `!keep.log` | Negates a rule (keeps `keep.log` even if `*.log` is ignored) |
| `# comment` | A comment line (ignored by Git) |

---

## Common Mistakes & Tips

> **Tip:** Create your `.gitignore` **before** your very first `git add .`! It is much easier to ignore files from the start than to clean them out of Git history later.

> **Tip:** Use [gitignore.io](https://www.toptal.com/developers/gitignore) or GitHub's built-in templates (e.g., for Flutter, Node, Python) so you don't have to write `.gitignore` rules from scratch.

> **Tip:** Remember that `git rm --cached` removes the file from future commits, **not** from past commits. If you pushed a real API key to GitHub, rotate/revoke that key immediately!

---

## Mini Exercise
1. In your `git-practice` repo, create a `.gitignore` file.
2. Add `*.log` and `.env` inside `.gitignore`.
3. Create two dummy files: `debug.log` and `.env`.
4. Run `git status` and confirm neither `debug.log` nor `.env` shows up as untracked.
5. Run `git check-ignore -v debug.log` to see the exact rule matching it.
6. Stage and commit `.gitignore` with `git commit -m "Add .gitignore rules"`.
