# កម្រិតមធ្យម ០២: Pull Requests និង Merge Conflicts

## ពន្យល់ឱ្យងាយយល់
**Pull Request (PR)** គឺជាវិធីដែលក្រុមការងារស្នើ ពិនិត្យ និងពិភាក្សាលើការកែប្រែកូដនៅលើ GitHub មុនពេលបញ្ចូល Branch ទៅក្នុង `main`។ ជំនួសឱ្យការ Merge ដោយខ្លួនឯង អ្នកបើក PR ដើម្បីឱ្យមិត្តរួមក្រុមអាន diff ផ្តល់មតិ និងអនុម័ត។

ជួនកាល Branch ពីរបានកែប្រែ **ជួរដូចគ្នា** ក្នុងឯកសារតែមួយ។ Git មិនអាចទាយថាកំណែណាត្រឹមត្រូវទេ ដូច្នេះវាផ្អាកហើយសុំឱ្យអ្នកដោះស្រាយ **Merge Conflict**។

---

## ១. ដំណើរការ Pull Request (PR)
```bash
# ជំហានទី ១៖ ត្រូវប្រាកដថា main ក្នុងកុំព្យូទ័រទាន់សម័យ
git switch main
git pull

# ជំហានទី ២៖ បង្កើត Feature Branch និង Commit ការងាររបស់អ្នក
git switch -c fix/button-color
# ... កែប្រែឯកសារ ...
git add .
git commit -m "Change primary button color to blue"

# ជំហានទី ៣៖ Push Branch របស់អ្នកទៅ GitHub
git push -u origin fix/button-color

# ជំហានទី ៤៖ នៅលើ GitHub ចុច "Compare & pull request", សរសេរសេចក្តីសង្ខេប,
#             សុំអ្នកពិនិត្យ (Reviewer) ហើយចុច "Merge pull request" ពេលបានអនុម័ត។
```

---

## ២. ការយល់ដឹង និងដោះស្រាយ Merge Conflict
ពេលមាន Conflict កំឡុង `git merge` ឬ `git pull` Git នឹងដាក់សញ្ញាសម្គាល់ផ្នែកដែលប៉ះទង្គិចគ្នាក្នុងឯកសារដោយប្រើ `<<<<<<<`, `=======` និង `>>>>>>>`។

```text
<<<<<<< HEAD
const buttonColor = "green";   // កំណែរបស់ Branch បច្ចុប្បន្នរបស់អ្នក
=======
const buttonColor = "blue";    // កំណែរបស់ Branch ដែលចូលមក
>>>>>>> feature/new-theme
```

ដើម្បីដោះស្រាយ៖
១. បើកឯកសារ ហើយជ្រើសរើសកូដដែលត្រូវរក្សាទុក (ឬបញ្ចូលទាំងពីរ)។
២. **លុប** ជួរសញ្ញាសម្គាល់ `<<<<<<<`, `=======` និង `>>>>>>>` ចោលឱ្យអស់។
៣. រក្សាទុកឯកសារ Stage វា ហើយបញ្ចប់ Merge Commit៖

```bash
# ពិនិត្យមើលថាឯកសារណាខ្លះមាន Conflict
git status

# បន្ទាប់ពីកែ និងរក្សាទុកឯកសារដែលមាន Conflict រួច៖
git add app.js

# បញ្ចប់ Merge Commit
git commit -m "Resolve buttonColor conflict in app.js"
```

---

## ៣. ការបោះបង់ Merge ដែលមាន Conflict
ប្រសិនបើ Merge មានបញ្ហាហើយអ្នកចង់ត្រឡប់ទៅស្ថានភាពមុនពេល Merge ចាប់ផ្តើម៖

```bash
# បោះបង់ Merge ហើយស្តារអ្វីៗទាំងអស់ទៅស្ថានភាពដើមវិញ
git merge --abort
```

---

## តារាងសង្ខេប៖ សញ្ញាសម្គាល់ Conflict និងពាក្យបញ្ជា

| សញ្ញាសម្គាល់ / ពាក្យបញ្ជា | អត្ថន័យ |
| :--- | :--- |
| `<<<<<<< HEAD` | ចំណុចចាប់ផ្តើមនៃការកែប្រែ **Branch បច្ចុប្បន្ន** របស់អ្នក |
| `=======` | បន្ទាត់ខណ្ឌចែករវាងកំណែទាំងពីរ |
| `>>>>>>> <branch>` | ចំណុចបញ្ចប់នៃការកែប្រែ **Branch ដែលចូលមក** |
| `git status` | បង្ហាញឯកសារដែលមានស្ថានភាព `both modified` |
| `git merge --abort` | បោះបង់ Merge ដែលកំពុងមាន Conflict |
| **Draft PR** | PR ដែលបើកមុនដើម្បីសុំមតិ មិនទាន់រួចរាល់សម្រាប់ Merge ទេ |

---

## កំហុសញឹកញាប់ និងគន្លឹះល្អៗ

> **Tip:** កុំទុកសញ្ញាសម្គាល់ `<<<<<<<`, `=======` ឬ `>>>>>>>` នៅក្នុងកូដឱ្យសោះ! កម្មវិធីរបស់អ្នកនឹង Error។ ប្រើប៊ូតុង *"Accept Current"*, *"Accept Incoming"* ឬ *"Accept Both"* ក្នុង VS Code ដើម្បីដោះស្រាយឱ្យបានស្អាត។

> **Tip:** រក្សា Pull Request ឱ្យតូច (ក្រោម ~300 ជួរពេលអាចធ្វើបាន)។ PR តូចៗត្រូវបានពិនិត្យលឿន និងចាប់បាន Bug ច្រើនជាង PR ធំ 2,000 ជួរ។

> **Tip:** Pull `main` ចូលក្នុង Feature Branch របស់អ្នកឱ្យបានទៀងទាត់ (`git switch feature/x && git merge main`) ដើម្បីឱ្យ Conflict នៅតូច និងងាយដោះស្រាយ។

---

## លំហាត់អនុវត្ត
១. នៅលើ `main` បង្កើត `greeting.txt` ដែលមាន `"Hello World"` រួច Commit។
២. បង្កើត Branch `branch-a` (`git switch -c branch-a`) កែ `greeting.txt` ទៅ `"Hello from Branch A"` រួច Commit។
៣. ប្តូរទៅ `main` វិញ រួចបង្កើត `branch-b` (`git switch -c branch-b`) កែ `greeting.txt` ទៅ `"Hello from Branch B"` រួច Commit។
៤. រត់ `git merge branch-a` ខណៈពេលនៅលើ `branch-b`—Git នឹងរាយការណ៍ Conflict ក្នុង `greeting.txt`។
៥. បើក `greeting.txt` លុបសញ្ញាសម្គាល់ Conflict ទុក `"Hello from Branch A & B"` រក្សាទុក រួចរត់ `git add greeting.txt` និង `git commit -m "Resolve greeting conflict"`។
