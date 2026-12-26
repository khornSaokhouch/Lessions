# កិច្ចការផ្ទះ Git & GitHub (១០ លំហាត់)

អនុវត្តអ្វីដែលអ្នកបានរៀនពីមេរៀនទាំង **១០**! សូមធ្វើតាមលំដាប់ពីលំហាត់ទី ១ ដល់ទី ១០ ហើយផ្ទៀងផ្ទាត់ចម្លើយនៅក្នុង [ANSWERS.md](./ANSWERS.md)។

---

## កម្រិតដំបូង (៤ លំហាត់)

### លំហាត់ទី ១: មូលដ្ឋាន Git និង Commit (មេរៀន៖ កម្រិតដំបូង ០១)
បង្កើត Local Git Repository ថ្មីមួយ និងរក្សាទុក Commit ដំបូងចំនួន ២៖
1. បង្កើត Folder ឈ្មោះ `git-practice` ហើយចាប់ផ្តើម Git repository ដោយកំណត់ `main` ជា Branch លំនាំដើម។
2. កំណត់ `user.name` និង `user.email` ក្នុង Git config របស់អ្នក។
3. បង្កើតឯកសារ `index.html` ដែលមាន `<h1>Hello Git</h1>` រួច stage និង commit ដោយប្រើសារ `"Initial commit: add index.html"`។
4. បង្កើតឯកសារ `README.md` ដែលមាន `# Git Practice` រួច stage និង commit ដោយប្រើសារ `"Add README.md"`។

**លទ្ធផលរំពឹងទុក៖**
- ពេលដំណើរការ `git log --oneline` នឹងបង្ហាញ Commit ចំនួន ២ នៅលើ Branch `main`។

---

### លំហាត់ទី ២: GitHub, Push & Pull (មេរៀន៖ កម្រិតដំបូង ០២)
ភ្ជាប់ Local repository `git-practice` ទៅកាន់ GitHub និងធ្វើសមកាលកម្មទិន្នន័យ៖
1. បន្ថែម Remote ឈ្មោះ `origin` ទៅកាន់ `https://github.com/your-username/git-practice.git`។
2. ពិនិត្យមើល Remote URL ដែលបានបន្ថែម។
3. Push Branch `main` ទៅកាន់ `origin` ដោយភ្ជាប់ជាមួយ upstream tracking (`-u`)។
4. Pull ការផ្លាស់ប្តូរចុងក្រោយពី `origin main` ដើម្បីបញ្ជាក់ថា Local repo របស់អ្នកទាន់សម័យ។

**លទ្ធផលរំពឹងទុក៖**
- `git remote -v` បង្ហាញ `origin` សម្រាប់ទាំង `(fetch)` និង `(push)`។
- `git push -u origin main` បញ្ជូន Commit ឡើង GitHub ហើយ `git pull` បង្ហាញ `Already up to date.`។

---

### លំហាត់ទី ៣: ពិនិត្យការផ្លាស់ប្តូរជាមួយ `git status` និង `git diff` (មេរៀន៖ កម្រិតដំបូង ០៣)
អនុវត្តការពិនិត្យកូដមុនពេល Stage និងក្រោយពេល Stage៖
1. កែប្រែ `index.html` ដោយបន្ថែម `<p>Learning Git diff</p>` (កុំទាន់ Stage)។
2. ពិនិត្យស្ថានភាពដោយប្រើ `git status -s` និងមើលការផ្លាស់ប្តូរតាមបន្ទាត់ជាមួយ `git diff`។
3. Stage ឯកសារ `index.html` ដោយប្រើ `git add index.html`។
4. ប្រើពាក្យបញ្ជាដើម្បីមើល diff សម្រាប់កូដដែលបាន **stage រួច**។
5. Commit ការផ្លាស់ប្តូរដោយប្រើសារ `"Add paragraph to index.html"`។

**លទ្ធផលរំពឹងទុក៖**
- `git status -s` បង្ហាញ ` M index.html` មុនពេល stage និង `M  index.html` ក្រោយពេល stage។
- `git diff` បង្ហាញ `+ <p>Learning Git diff</p>` មុនពេល stage និង `git diff --staged` បង្ហាញវាក្រោយពេល stage។

---

### លំហាត់ទី ៤: `.gitignore` និងការរក្សា Repo ឱ្យស្អាត (មេរៀន៖ កម្រិតដំបូង ០៤)
ការពារកុំឱ្យ Git តាមដានឯកសារដែលមិនចាំបាច់៖
1. បង្កើតឯកសារ `.gitignore` នៅក្នុង Root folder ដើម្បីមិនអើពើ៖
   - `.DS_Store`
   - `.env` និង `.env.local`
   - `node_modules/` និង `dist/`
   - ឯកសារ `*.log` ទាំងអស់
2. បង្កើតឯកសារសាកល្បង `.env`, `debug.log` និង `node_modules/test.js`។
3. ដំណើរការ `git status` ដើម្បីផ្ទៀងផ្ទាត់ថាមានតែ `.gitignore` ប៉ុណ្ណោះដែលត្រូវបានមើលឃើញ។
4. Stage និង Commit `.gitignore` ដោយប្រើសារ `"Add .gitignore"`។

**លទ្ធផលរំពឹងទុក៖**
- `git status` បង្ហាញតែ `.gitignore` ជា untracked (គ្មាន `.env`, `debug.log` ឬ `node_modules/` បង្ហាញឡើយ)។

---

## កម្រិតមធ្យម (៣ លំហាត់)

### លំហាត់ទី ៥: Branches និង Merging (មេរៀន៖ កម្រិតមធ្យម ០១)
បង្កើតមុខងារថ្មីនៅលើ Branch ដាច់ដោយឡែក រួចបញ្ចូល (Merge) ទៅក្នុង `main`៖
1. បង្កើត និងប្តូរទៅកាន់ Branch ថ្មីឈ្មោះ `feature/about-page`។
2. បង្កើត `about.html` ដែលមាន `<h1>About Us</h1>` រួច stage និង commit ដោយប្រើ `"Add about page"`។
3. ត្រឡប់ទៅ `main` វិញ ហើយ merge `feature/about-page` ចូលទៅក្នុង `main`។
4. លុប Branch `feature/about-page` ដែលបាន merge រួចចេញពី Local។

**លទ្ធផលរំពឹងទុក៖**
- ឯកសារ `about.html` មាននៅលើ Branch `main`។
- `git branch` បង្ហាញតែ `* main` ប៉ុណ្ណោះ។

---

### លំហាត់ទី ៦: Pull Requests និង Merge Conflicts (មេរៀន៖ កម្រិតមធ្យម ០២)
សាកល្បងបង្កើត និងដោះស្រាយ Merge Conflict រវាង Branch ពីរ៖
1. ត្រូវប្រាកដថា `index.html` មានបន្ទាត់ `<h1>Welcome</h1>` ដែលបាន commit លើ `main`។
2. បង្កើត Branch `feature/title-a` កែបន្ទាត់នោះទៅជា `<h1>Welcome to App A</h1>` រួច commit។
3. ត្រឡប់ទៅ `main` បង្កើត Branch `feature/title-b` កែបន្ទាត់ដដែលទៅជា `<h1>Welcome to App B</h1>` រួច commit។
4. ត្រឡប់ទៅ `main` ហើយ merge `feature/title-a` រួច merge `feature/title-b` ដើម្បីឱ្យកើត Conflict។
5. ដោះស្រាយ Conflict ក្នុង `index.html` ដោយរក្សាទុក `<h1>Welcome to App A & B</h1>` លុបសញ្ញា Conflict (`<<<<<<<`, `=======`, `>>>>>>>`) ចេញទាំងអស់ រួច stage និង commit ដើម្បីបញ្ចប់ការ Merge។

**លទ្ធផលរំពឹងទុក៖**
- `git status` បង្ហាញថា working tree ស្អាត និងគ្មាន Conflict សល់ឡើយ។
- `index.html` មាន `<h1>Welcome to App A & B</h1>` ដោយគ្មានសញ្ញា Conflict។

---

### លំហាត់ទី ៧: Tags និង Releases (មេរៀន៖ កម្រិតមធ្យម ០៣)
កំណត់លេខជំនាន់ (Version) ដោយប្រើ Annotated Git Tag៖
1. បង្កើត Annotated tag ឈ្មោះ `v1.0.0` លើ Commit បច្ចុប្បន្ន ដោយមានសារ `"First public release"`។
2. បង្ហាញបញ្ជី Tag ទាំងអស់ និងពិនិត្យព័ត៌មានលម្អិតរបស់ `v1.0.0`។
3. Push tag `v1.0.0` ទៅកាន់ `origin`។

**លទ្ធផលរំពឹងទុក៖**
- `git tag` បង្ហាញ `v1.0.0`។
- `git show v1.0.0` បង្ហាញឈ្មោះអ្នកបង្កើត កាលបរិច្ឆេទ សារ `"First public release"` និង Commit ដែលបានភ្ជាប់។

---

## កម្រិតខ្ពស់ (៣ លំហាត់)

### លំហាត់ទី ៨: Rebase, Stash និង Reset (មេរៀន៖ កម្រិតខ្ពស់ ០១)
រក្សាទុកការងារដែលមិនទាន់រួចរាល់ជាបណ្តោះអាសន្ន ប្តូរការងារ ហើយទាញយកមកវិញ៖
1. កែប្រែ `README.md` ដោយបន្ថែម `Work in progress...` ដោយមិនទាន់ commit។
2. ទុកការផ្លាស់ប្តូរនោះក្នុង Stash ដោយភ្ជាប់សារ `"WIP: update README"`។
3. ផ្ទៀងផ្ទាត់ថា `git status` ស្អាត រួចមើលបញ្ជី Stash របស់អ្នក។
4. ទាញយកការងារពី Stash មកវិញ និងលុបវាចេញពីបញ្ជី Stash ក្នុងពាក្យបញ្ជាតែមួយ។
5. សរសេរពាក្យបញ្ជាដើម្បីដក Commit ចុងក្រោយវិញ ដោយរក្សាការផ្លាស់ប្តូរទុកក្នុង Staging (`--soft`)។

**លទ្ធផលរំពឹងទុក៖**
- `git stash list` បង្ហាញ `stash@{0}: ... WIP: update README` មុនពេល pop។
- ក្រោយ `git stash pop` ឯកសារ `README.md` មាន `Work in progress...` មកវិញ ហើយបញ្ជី Stash ទទេ។

---

### លំហាត់ទី ៩: ការងារជាក្រុម និងទម្លាប់ល្អ (មេរៀន៖ កម្រិតខ្ពស់ ០២)
អនុវត្តវដ្ត GitHub Flow ដោយប្រើ Conventional Commits៖
1. ធ្វើសមកាលកម្ម Branch `main` របស់អ្នកជាមួយ `origin/main`។
2. បង្កើត Branch ថ្មី `feat/user-avatar`។
3. បង្កើត `avatar.js` ដែលមាន `export const avatar = "default.png";` រួច stage និង commit តាមទម្រង់ Conventional Commits (`feat: ...`)។
4. Push `feat/user-avatar` ទៅកាន់ `origin`។
5. ក្រោយពេល PR ត្រូវបាន Merge នៅលើ GitHub សរសេរពាក្យបញ្ជាសម្អាតដើម្បីធ្វើបច្ចុប្បន្នភាព `main` និងលុប Branch `feat/user-avatar` នៅ Local។

**លទ្ធផលរំពឹងទុក៖**
- ប្រវត្តិ Commit មាន `feat: add default user avatar`។
- `main` នៅ Local ទាន់សម័យ ហើយ `feat/user-avatar` ត្រូវបានលុបក្រោយ Merge។

---

### លំហាត់ទី ១០: `git bisect` និង `git reflog` (មេរៀន៖ កម្រិតខ្ពស់ ០៣)
ប្រើឧបករណ៍ស្វែងរកកំហុស និងសង្គ្រោះ Commit របស់ Git៖
1. **ផ្នែក ក (`git bisect`)៖** ឧបមាថា Commit បច្ចុប្បន្ន (`HEAD`) មានបញ្ហា (bad) ហើយ Commit ចាស់ `a1b2c3d` ធ្លាប់ដំណើរការល្អ (good)។ សរសេរពាក្យបញ្ជាតាមលំដាប់ដើម្បីចាប់ផ្តើម bisect, កំណត់ `HEAD` ជា bad, កំណត់ `a1b2c3d` ជា good, កំណត់ Commit កណ្តាលមួយជា good និងចាកចេញពី bisect mode ក្រោយរកឃើញ។
2. **ផ្នែក ខ (`git reflog`)៖** ឧបមាថាអ្នកបានដំណើរការ `git reset --hard HEAD~2` ដោយចៃដន្យ ហើយបាត់បង់ Commit ចំនួន ២។ សរសេរពាក្យបញ្ជាដើម្បីមើល reflog និងសង្គ្រោះ Commit ដែលបាត់មកវិញ។

**លទ្ធផលរំពឹងទុក៖**
- `git bisect reset` ត្រឡប់អ្នកមក Branch ដើមវិញដោយសុវត្ថិភាព។
- `git reflog` បង្ហាញ Hash មុនពេល reset ហើយ `git reset --hard <hash>` ទាញយក Commit ទាំងនោះមកវិញ។
