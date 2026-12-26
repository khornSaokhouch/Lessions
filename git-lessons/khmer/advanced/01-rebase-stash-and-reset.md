# កម្រិតខ្ពស់ ០១: Rebase, Stash និង Reset

## ពន្យល់ឱ្យងាយយល់
នៅពេលធ្វើគម្រោងជាក់ស្តែង អ្នកនឹងត្រូវការឧបករណ៍ដើម្បីទុកការងារមិនទាន់រួចមួយឡែកសិន (**Stash**), រក្សាប្រវត្តិ Branch ឱ្យស្អាតជាបន្ទាត់ត្រង់ (**Rebase**) ឬត្រឡប់ក្រោយ Commit (**Reset** / **Revert**)។

គិតថា `git stash` ដូចជាការរៀបឥវ៉ាន់រញ៉េរញ៉ៃលើតុដាក់ក្នុងថតតុមួយភ្លែត, `git rebase` ដូចជាការចាក់ Commit របស់អ្នកឡើងវិញលើ `main` ថ្មីបំផុត ហើយ `git reset` ដូចជាការបង្វិលពេលវេលាក្នុងកុំព្យូទ័រថយក្រោយ។

---

## ១. ការរក្សាទុកការងារមិនទាន់រួចដោយ `git stash`
ប្រសិនបើអ្នកកំពុងធ្វើមុខងារពាក់កណ្តាល ហើយស្រាប់តែត្រូវប្តូរ Branch ទៅកែ Bug បន្ទាន់ សូម Stash ការកែប្រែមិនទាន់ Commit របស់អ្នក ជំនួសឱ្យការធ្វើ Commit `"WIP"` រញ៉េរញ៉ៃ។

```bash
# រក្សាទុកការកែប្រែមិនទាន់ Commit (រួមទាំងឯកសារថ្មីដោយ -u)
git stash push -u -m "WIP: login validation"

# បង្ហាញបញ្ជី Stash ដែលបានរក្សាទុក
git stash list

# ប្តូរទៅ Branch ផ្សេង កែ Bug រួចត្រឡប់មកវិញ...
git switch main

# យក Stash ចុងក្រោយមកប្រើវិញ ហើយលុបវាចេញពីបញ្ជី Stash
git stash pop

# ឬយកមកប្រើវិញដោយមិនលុបចេញពីបញ្ជី Stash
git stash apply stash@{0}
```

---

## ២. ការរក្សាប្រវត្តិឱ្យស្អាតដោយ `git rebase`
`git rebase` រំកិល Commit ក្នុង Feature Branch របស់អ្នកឱ្យចាប់ផ្តើមពីចុង `main` ថ្មីបំផុត ដែលបង្កើតប្រវត្តិត្រង់ស្អាតងាយអាន ដោយគ្មាន Merge Commit បន្ថែម។

```bash
# ជំហានទី ១៖ Update main ជាមុនសិន
git switch main
git pull

# ជំហានទី ២៖ ប្តូរទៅ Feature Branch ផ្ទាល់ខ្លួន ហើយ Rebase លើ main
git switch feature/profile
git rebase main

# ប្រសិនបើមាន Conflict កំឡុង Rebase៖
# ១. កែឯកសារដែលមាន Conflict
# ២. git add <file>
# ៣. git rebase --continue   (ឬ 'git rebase --abort' ដើម្បីបោះបង់)
```

---

## ៣. ការត្រឡប់ក្រោយ Commit: `reset` ធៀបនឹង `revert`
ប្រើ **`git reset`** សម្រាប់តែ Commit ក្នុងកុំព្យូទ័រដែលអ្នកមិនទាន់ Push ប៉ុណ្ណោះ។ ប្រើ **`git revert`** សម្រាប់ Commit ដែលបាន Push ទៅ Branch រួមហើយ ព្រោះវាបង្កើត Commit "Undo" ថ្មីដោយសុវត្ថិភាព។

```bash
# លុប Commit ចុងក្រោយ ប៉ុន្តែរក្សាការកែប្រែក្នុង Staging Area
git reset --soft HEAD~1

# លុប Commit ចុងក្រោយ ប៉ុន្តែរក្សាការកែប្រែក្នុង Working Directory (unstaged)
git reset --mixed HEAD~1

# លុប Commit ចុងក្រោយ និងលុបការកែប្រែទាំងអស់ជាអចិន្ត្រៃយ៍ (គ្រោះថ្នាក់!)
git reset --hard HEAD~1

# វិធីសុវត្ថិភាពដើម្បី Undo Commit ដែលបាន Push រួច (បង្កើត Commit បញ្ច្រាសថ្មី)
git revert <commit-hash>
```

---

## តារាងសង្ខេប៖ Rebase, Stash និង Reset

| ពាក្យបញ្ជា | ផលប៉ះពាល់ | សុវត្ថិភាពលើ Branch រួម? |
| :--- | :--- | :--- |
| `git stash push -u -m "..."` | លាក់ការកែប្រែមិនទាន់ Commit បណ្តោះអាសន្ន | បាទ/ចាស (តែក្នុងកុំព្យូទ័រ) |
| `git stash pop` | យក Stash ចុងក្រោយមកវិញ និងលុបចេញ | បាទ/ចាស (តែក្នុងកុំព្យូទ័រ) |
| `git rebase main` | ចាក់ Commit Branch បច្ចុប្បន្នលើ `main` | **ទេ** (សរសេរប្រវត្តិឡើងវិញ) |
| `git reset --soft HEAD~1` | Undo Commit ដោយទុកការកែប្រែក្នុង Stage | **ទេ** (សរសេរប្រវត្តិឡើងវិញ) |
| `git reset --hard HEAD~1` | Undo Commit និងលុបការកែប្រែចោល | **ទេ** (បាត់បង់ទិន្នន័យ!) |
| `git revert <hash>` | បង្កើត Commit ថ្មីដែល Undo `<hash>` | **បាទ/ចាស** |

---

## កំហុសញឹកញាប់ និងគន្លឹះល្អៗ

> **Tip:** **ច្បាប់មាសនៃ Rebase៖** កុំ Rebase Branch ដែលមិត្តរួមក្រុមកំពុងប្រើរួមគ្នា (ដូចជា `main` ឬ `develop`)។ សូម Rebase តែ Feature Branch ផ្ទាល់ខ្លួនរបស់អ្នកប៉ុណ្ណោះ។

> **Tip:** មុនពេលរត់ `git reset --hard` សូមពិនិត្យ `git status` និង `git diff` ឱ្យច្បាស់—អ្វីៗដែលមិនទាន់ Commit នឹងបាត់បង់ជារៀងរហូត។

> **Tip:** ប្រសិនបើអ្នកបាន Push Branch ផ្ទាល់ខ្លួនដែល Rebase រួច អ្នកត្រូវប្រើ `git push --force-with-lease` (មានសុវត្ថិភាពជាង `--force` ព្រោះវាពិនិត្យមិនឱ្យជាន់លើ Commit អ្នកដទៃ)។

---

## លំហាត់អនុវត្ត
១. នៅក្នុង Repo `git-practice` កែប្រែ `notes.txt` ដោយមិនបាច់ Commit។
២. រត់ `git stash push -m "Halfway edit"` ហើយពិនិត្យ `git status` (Working tree ឥឡូវស្អាត!)។
៣. រត់ `git stash list` បន្ទាប់មកយកការកែប្រែមកវិញដោយ `git stash pop`។
៤. Commit ការកែប្រែ រួចសាកល្បង `git reset --soft HEAD~1` ដើម្បី Undo Commit ដោយទុកការកែប្រែក្នុង Staging។
៥. Commit វាឡើងវិញដោយ `git commit -m "Practice reset and stash"`។
