# Git & GitHub Homework Answers

Complete solutions and brief explanations for all 10 problems in [HOMEWORK.md](./HOMEWORK.md).

---

## Beginner

### Answer 1: Git Basics & Commits
```bash
mkdir git-practice
cd git-practice
git init -b main

git config --local user.name "Your Name"
git config --local user.email "you@example.com"

echo "<h1>Hello Git</h1>" > index.html
git add index.html
git commit -m "Initial commit: add index.html"

echo "# Git Practice" > README.md
git add README.md
git commit -m "Add README.md"

git log --oneline
```
**Explanation:** `git init -b main` initializes the repository on branch `main`. `git add` moves files to the staging area, and `git commit -m` saves each snapshot to history.

---

### Answer 2: GitHub, Push & Pull
```bash
git remote add origin https://github.com/your-username/git-practice.git
git remote -v
git push -u origin main
git pull origin main
```
**Explanation:** `git remote add origin <url>` links your local repo to GitHub. `-u` sets `origin/main` as the upstream tracking branch so future `git push` and `git pull` commands need no extra arguments.

---

### Answer 3: Inspecting Changes with `git status` & `git diff`
```bash
echo "<p>Learning Git diff</p>" >> index.html

# Check compact status and unstaged changes
git status -s
git diff

# Stage the file and inspect staged changes
git add index.html
git status -s
git diff --staged

git commit -m "Add paragraph to index.html"
```
**Explanation:** `git diff` shows unstaged changes in the working directory, while `git diff --staged` shows changes already added to the staging area waiting to be committed.

---

### Answer 4: `.gitignore` & Keeping a Clean Repo
```bash
cat << 'EOF' > .gitignore
.DS_Store
.env
.env.local
node_modules/
dist/
*.log
EOF

mkdir -p node_modules
touch .env debug.log node_modules/test.js

git status
git add .gitignore
git commit -m "Add .gitignore"
```
**Explanation:** Patterns in `.gitignore` prevent Git from tracking matching untracked files and folders. Only `.gitignore` itself appears in `git status` and gets committed.

---

## Intermediate

### Answer 5: Branches & Merging
```bash
git switch -c feature/about-page
echo "<h1>About Us</h1>" > about.html
git add about.html
git commit -m "Add about page"

git switch main
git merge feature/about-page
git branch -d feature/about-page
git branch
```
**Explanation:** `git switch -c` creates and switches to a new branch in one step. After merging into `main`, `git branch -d` safely deletes the merged branch.

---

### Answer 6: Pull Requests & Merge Conflicts
```bash
# Setup on main
echo "<h1>Welcome</h1>" > index.html
git add index.html
git commit -m "Add welcome heading"

# Branch A
git switch -c feature/title-a
echo "<h1>Welcome to App A</h1>" > index.html
git add index.html
git commit -m "Update heading for App A"

# Branch B from main
git switch main
git switch -c feature/title-b
echo "<h1>Welcome to App B</h1>" > index.html
git add index.html
git commit -m "Update heading for App B"

# Merge A then B into main
git switch main
git merge feature/title-a
git merge feature/title-b
# Conflict occurs in index.html!

# Resolve conflict manually by writing the final content
echo "<h1>Welcome to App A & B</h1>" > index.html
git add index.html
git commit -m "Merge feature/title-b and resolve heading conflict"
```
**Explanation:** When two branches modify the same line differently, Git pauses the merge and adds conflict markers. Editing the file to the desired result, staging it with `git add`, and committing completes the merge.

---

### Answer 7: Tags & Releases
```bash
git tag -a v1.0.0 -m "First public release"
git tag
git show v1.0.0
git push origin v1.0.0
```
**Explanation:** `git tag -a` creates an annotated tag with metadata and a release message. Tags are not pushed automatically by `git push`, so `git push origin v1.0.0` is required.

---

## Advanced

### Answer 8: Rebase, Stash & Reset
```bash
echo "Work in progress..." >> README.md
git stash push -m "WIP: update README"
git status
git stash list

# Restore and remove from stash list
git stash pop

# Undo last commit while keeping changes staged
git reset --soft HEAD~1
```
**Explanation:** `git stash push -m` saves uncommitted modifications to a stack so you can switch tasks cleanly. `git stash pop` reapplies the top stash and removes it. `git reset --soft HEAD~1` moves `HEAD` back one commit without discarding your staged changes.

---

### Answer 9: Team Workflow & Best Practices
```bash
# 1. Sync main
git switch main
git pull origin main

# 2. Create short-lived feature branch
git switch -c feat/user-avatar

# 3. Commit with Conventional Commits
echo 'export const avatar = "default.png";' > avatar.js
git add avatar.js
git commit -m "feat: add default user avatar"

# 4. Push for Pull Request
git push -u origin feat/user-avatar

# 5. Cleanup after PR is merged on GitHub
git switch main
git pull origin main
git branch -d feat/user-avatar
```
**Explanation:** GitHub Flow keeps `main` always deployable by isolating each task in a short-lived branch, using clear Conventional Commit messages, merging via PR, and deleting the branch afterward.

---

### Answer 10: `git bisect` & `git reflog`
```bash
# Part A: Binary search for a bug with git bisect
git bisect start
git bisect bad
git bisect good a1b2c3d
# After testing the checked-out middle commit and seeing it works:
git bisect good
# ...repeat good/bad until Git identifies the first bad commit...
git bisect reset

# Part B: Recover lost commits with git reflog
git reflog
# Example output shows: e4f5g6h HEAD@{1}: commit: Important work
git reset --hard e4f5g6h
```
**Explanation:** `git bisect` performs a binary search between a known good commit and a bad commit, and `git bisect reset` returns you to your original branch. `git reflog` records every local `HEAD` movement so you can reset back to a commit hash that seemed lost.
