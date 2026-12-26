# កម្រិតមធ្យម ០១: Branches និង Merging

## ពន្យល់ឱ្យងាយយល់
**Branch** គឺជាបន្ទាត់ពេលវេលាឯករាជ្យមួយនៃគម្រោងរបស់អ្នក។ ស្រមៃថាអ្នកកំពុងសរសេរសៀវភៅ៖ `main` គឺជាកំណែដែលបានបោះពុម្ព ហើយពេលអ្នកចង់សាកល្បងជំពូកថ្មី ឬកែកំហុសដោយមិនប៉ះពាល់សៀវភៅដើម អ្នកបង្កើត Branch ដាច់ដោយឡែកមួយ។

នៅពេលមុខងារថ្មីរបស់អ្នកត្រូវបានសាកល្បងរួចរាល់ អ្នកអាច **Merge** (បញ្ចូល) Branch នោះត្រឡប់ចូល `main` វិញ។

---

## ១. ការបង្កើត មើលបញ្ជី និងប្តូរ Branch
រក្សា `main` ឱ្យស្អាត និងដំណើរការជានិច្ច។ សូមធ្វើការងារថ្មីនៅលើ Feature Branch ដែលមានឈ្មោះច្បាស់លាស់។

```bash
# បង្ហាញបញ្ជី Branch ក្នុងកុំព្យូទ័រ (សញ្ញា * បង្ហាញ Branch បច្ចុប្បន្ន)
git branch

# បង្កើត Branch ថ្មី ហើយប្តូរទៅវាភ្លាមៗ
git switch -c feature/login

# (ពាក្យបញ្ជាចាស់ដែលអ្នកអាចឃើញក្នុងមេរៀនផ្សេងៗ)
git checkout -b feature/login

# ប្តូរត្រឡប់ទៅ Branch ដែលមានស្រាប់
git switch main
```

---

## ២. ការធ្វើការលើ Branch និង Merge ត្រឡប់មកវិញ
ខាងក្រោមនេះជាដំណើរការពេញលេញនៃការបង្កើតមុខងារលើ Branch និងបញ្ចូលវាទៅ `main`។

```bash
# ជំហានទី ១៖ បង្កើត និងប្តូរទៅ Feature Branch
git switch -c feature/navbar

# ជំហានទី ២៖ កែប្រែ និង Commit នៅលើ Feature Branch
echo "<nav>Home | About</nav>" > navbar.html
git add navbar.html
git commit -m "Add navigation bar"

# ជំហានទី ៣៖ ប្តូរត្រឡប់ទៅ main
git switch main

# ជំហានទី ៤៖ បញ្ចូល Feature Branch ទៅក្នុង main
git merge feature/navbar

# ជំហានទី ៥៖ លុប Feature Branch បន្ទាប់ពី Merge រួច
git branch -d feature/navbar
```

---

## ៣. ការ Push Branch ទៅកាន់ GitHub
Feature Branch ក៏អាច Push ទៅ GitHub ដើម្បីឱ្យមិត្តរួមក្រុមជួយពិនិត្យ ឬសាកល្បងបានដែរ។

```bash
# Push Branch ថ្មីទៅ GitHub ជាលើកដំបូង
git push -u origin feature/navbar

# លុប Branch នៅលើ GitHub បន្ទាប់ពី Merge រួច
git push origin --delete feature/navbar
```

---

## តារាងសង្ខេប៖ ពាក្យបញ្ជា Branch និង Merge

| ពាក្យបញ្ជា | មុខងារ |
| :--- | :--- |
| `git branch` | បង្ហាញបញ្ជី Branch ក្នុងកុំព្យូទ័រ |
| `git switch -c <name>` | បង្កើត និងប្តូរទៅ Branch ថ្មី |
| `git switch <name>` | ប្តូរទៅ Branch ដែលមានស្រាប់ |
| `git merge <name>` | បញ្ចូល `<name>` ទៅក្នុង Branch **បច្ចុប្បន្ន** របស់អ្នក |
| `git branch -d <name>` | លុប Branch ដែលបាន Merge រួចដោយសុវត្ថិភាព |
| `git branch -D <name>` | បង្ខំលុប Branch ដែលមិនទាន់ Merge (ប្រុងប្រយ័ត្ន!) |
| `git log --oneline --graph --all` | បង្ហាញប្រវត្តិ Branch ជាទម្រង់ដើមឈើ |

---

## កំហុសញឹកញាប់ និងគន្លឹះល្អៗ

> **Tip:** មុនពេលរត់ `git merge <feature>` សូមពិនិត្យជានិច្ចថាអ្នកកំពុងស្ថិតនៅលើ Branch ណាដោយ `git branch`។ អ្នកត្រូវតែនៅលើ Branch **ទទួល** (ជាធម្មតា `main`) មុនពេល Merge Feature Branch ចូលវា។

> **Tip:** ប្រើឈ្មោះ Branch ដែលមានរបៀបដូចជា `feature/user-auth`, `fix/header-alignment` ឬ `docs/update-readme` ដើម្បីឱ្យក្រុមការងារងាយយល់។

> **Tip:** ប្រសិនបើអ្នកមានការកែប្រែមិនទាន់ Commit លើ Branch មួយ ហើយព្យាយាម `git switch` Git អាចរារាំងអ្នកប្រសិនបើ Branch គោលដៅប៉ះឯកសារដូចគ្នា។ សូម Commit ឬ Stash ជាមុនសិន។

---

## លំហាត់អនុវត្ត
១. នៅក្នុង Repo `git-practice` របស់អ្នក ត្រូវប្រាកដថាអ្នកនៅលើ `main` (`git switch main`)។
២. បង្កើត និងប្តូរទៅ Branch ថ្មី៖ `git switch -c feature/about-page`។
៣. បង្កើត `about.txt` ដែលមានប្រយោគខ្លីមួយ រួច `git add about.txt` និង `git commit -m "Add about page"`។
៤. ប្តូរត្រឡប់ទៅ `main` (`git switch main`) ហើយពិនិត្យថា `about.txt` មិនទាន់មាននៅទីនេះទេ។
៥. រត់ `git merge feature/about-page` ហើយផ្ទៀងផ្ទាត់ថា `about.txt` បង្ហាញក្នុង `main` ហើយ។
៦. លុប Branch នោះចោលដោយ `git branch -d feature/about-page`។
