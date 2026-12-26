# ចម្លើយកិច្ចការផ្ទះ Git & GitHub

ដំណោះស្រាយពេញលេញ និងការពន្យល់សង្ខេបសម្រាប់លំហាត់ទាំង ១០ នៅក្នុង [HOMEWORK.md](./HOMEWORK.md)។

---

## កម្រិតដំបូង

### ចម្លើយទី ១: មូលដ្ឋាន Git និង Commit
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
**ការពន្យល់៖** `git init -b main` បង្កើត repository ថ្មីលើ Branch `main`។ `git add` បញ្ជូនឯកសារទៅ Staging area ហើយ `git commit -m` រក្សាទុកវាទៅក្នុងប្រវត្តិ។

---

### ចម្លើយទី ២: GitHub, Push & Pull
```bash
git remote add origin https://github.com/your-username/git-practice.git
git remote -v
git push -u origin main
git pull origin main
```
**ការពន្យល់៖** `git remote add origin <url>` ភ្ជាប់ Local repo ទៅ GitHub។ `-u` កំណត់ `origin/main` ជា upstream ដើម្បីឱ្យលើកក្រោយប្រើ `git push` ឬ `git pull` បានខ្លីៗ។

---

### ចម្លើយទី ៣: ពិនិត្យការផ្លាស់ប្តូរជាមួយ `git status` និង `git diff`
```bash
echo "<p>Learning Git diff</p>" >> index.html

# មើលស្ថានភាពសង្ខេប និងការផ្លាស់ប្តូរដែលមិនទាន់ Stage
git status -s
git diff

# Stage ឯកសារ និងមើលការផ្លាស់ប្តូរដែលបាន Stage រួច
git add index.html
git status -s
git diff --staged

git commit -m "Add paragraph to index.html"
```
**ការពន្យល់៖** `git diff` បង្ហាញការផ្លាស់ប្តូរដែលមិនទាន់ Stage ចំណែក `git diff --staged` បង្ហាញការផ្លាស់ប្តូរដែលស្ថិតក្នុង Staging area រង់ចាំ Commit។

---

### ចម្លើយទី ៤: `.gitignore` និងការរក្សា Repo ឱ្យស្អាត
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
**ការពន្យល់៖** ឈ្មោះឯកសារ និង Folder ក្នុង `.gitignore` នឹងត្រូវបាន Git មិនអើពើ។ មានតែ `.gitignore` ខ្លួនឯងប៉ុណ្ណោះដែលបង្ហាញក្នុង `git status`។

---

## កម្រិតមធ្យម

### ចម្លើយទី ៥: Branches និង Merging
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
**ការពន្យល់៖** `git switch -c` បង្កើត និងប្តូរទៅ Branch ថ្មីភ្លាមៗ។ បន្ទាប់ពី Merge ចូល `main` រួច `git branch -d` លុប Branch ចាស់ចេញដោយសុវត្ថិភាព។

---

### ចម្លើយទី ៦: Pull Requests និង Merge Conflicts
```bash
# រៀបចំនៅលើ main
echo "<h1>Welcome</h1>" > index.html
git add index.html
git commit -m "Add welcome heading"

# Branch A
git switch -c feature/title-a
echo "<h1>Welcome to App A</h1>" > index.html
git add index.html
git commit -m "Update heading for App A"

# Branch B ចេញពី main
git switch main
git switch -c feature/title-b
echo "<h1>Welcome to App B</h1>" > index.html
git add index.html
git commit -m "Update heading for App B"

# Merge A រួច Merge B ចូល main
git switch main
git merge feature/title-a
git merge feature/title-b
# កើតមាន Conflict ក្នុង index.html

# ដោះស្រាយ Conflict ដោយកែទៅជាខ្លឹមសារចុងក្រោយ
echo "<h1>Welcome to App A & B</h1>" > index.html
git add index.html
git commit -m "Merge feature/title-b and resolve heading conflict"
```
**ការពន្យល់៖** ពេល Branch ពីរកែបន្ទាត់ដូចគ្នាខុសពីគ្នា Git នឹងផ្អាកការ Merge។ បន្ទាប់ពីកែឯកសារ និងលុបសញ្ញា Conflict ចេញ សូម `git add` និង `git commit` ដើម្បីបញ្ចប់។

---

### ចម្លើយទី ៧: Tags និង Releases
```bash
git tag -a v1.0.0 -m "First public release"
git tag
git show v1.0.0
git push origin v1.0.0
```
**ការពន្យល់៖** `git tag -a` បង្កើត Annotated tag ដែលមានសារ និងព័ត៌មានអ្នកបង្កើត។ ដោយសារ `git push` ធម្មតាមិនបញ្ជូន Tag ឡើងទេ យើងត្រូវបញ្ជាក់ `git push origin v1.0.0`។

---

## កម្រិតខ្ពស់

### ចម្លើយទី ៨: Rebase, Stash និង Reset
```bash
echo "Work in progress..." >> README.md
git stash push -m "WIP: update README"
git status
git stash list

# ទាញយកមកវិញ និងលុបចេញពីបញ្ជី Stash
git stash pop

# ដក Commit ចុងក្រោយវិញដោយរក្សាការផ្លាស់ប្តូរទុកក្នុង Staging
git reset --soft HEAD~1
```
**ការពន្យល់៖** `git stash push -m` រក្សាទុកកូដដែលមិនទាន់ Commit ជាបណ្តោះអាសន្ន។ `git stash pop` យកវាមកប្រើវិញ និងលុបចេញពី Stash។ `git reset --soft HEAD~1` បង្វិល Commit ថយក្រោយមួយជំហានដោយរក្សាកូដក្នុង Staging។

---

### ចម្លើយទី ៩: ការងារជាក្រុម និងទម្លាប់ល្អ
```bash
# ១. ធ្វើបច្ចុប្បន្នភាព main
git switch main
git pull origin main

# ២. បង្កើត Branch ថ្មី
git switch -c feat/user-avatar

# ៣. Commit តាម Conventional Commits
echo 'export const avatar = "default.png";' > avatar.js
git add avatar.js
git commit -m "feat: add default user avatar"

# ៤. Push ដើម្បីបើក Pull Request
git push -u origin feat/user-avatar

# ៥. សម្អាតក្រោយ PR ត្រូវបាន Merge លើ GitHub
git switch main
git pull origin main
git branch -d feat/user-avatar
```
**ការពន្យល់៖** GitHub Flow ជួយឱ្យ `main` ដំណើរការល្អជានិច្ច ដោយបំបែកការងារទៅតាម Branch ខ្លីៗ ប្រើសារ Commit ច្បាស់លាស់ និងលុប Branch ក្រោយ Merge។

---

### ចម្លើយទី ១០: `git bisect` និង `git reflog`
```bash
# ផ្នែក ក: ស្វែងរកកំហុសដោយប្រើ git bisect
git bisect start
git bisect bad
git bisect good a1b2c3d
# ក្រោយសាកល្បង Commit កណ្តាលឃើញថាដំណើរការល្អ៖
git bisect good
# ...ធ្វើដដែលរហូតរកឃើញ Commit ដែលខូច...
git bisect reset

# ផ្នែក ខ: សង្គ្រោះ Commit ដែលបាត់ដោយប្រើ git reflog
git reflog
# ឧទាហរណ៍ឃើញ: e4f5g6h HEAD@{1}: commit: Important work
git reset --hard e4f5g6h
```
**ការពន្យល់៖** `git bisect` ប្រើ Binary search ដើម្បីរក Commit ដែលបង្កកំហុសបានលឿន ហើយ `git bisect reset` នាំអ្នកត្រឡប់មក Branch ដើមវិញ។ `git reflog` កត់ត្រារាល់ចលនារបស់ `HEAD` នៅលើម៉ាស៊ីនអ្នកដើម្បីឱ្យអ្នកអាចសង្គ្រោះ Commit ដែលបាត់មកវិញបាន។
