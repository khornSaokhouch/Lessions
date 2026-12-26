# កម្រិតខ្ពស់ ០២: ដំណើរការក្រុម និងការអនុវត្តល្អបំផុត

## ពន្យល់ឱ្យងាយយល់
នៅពេលមនុស្សម្នាក់សរសេរកូដ ទម្លាប់ Git បែបណាក៏ដំណើរការដែរ។ ប៉ុន្តែពេលមនុស្ស ៥ ឬ ៥០ នាក់ធ្វើការលើ Repository តែមួយ ក្រុមត្រូវការច្បាប់រួមដើម្បីកុំឱ្យសរសេរជាន់លើគ្នា `main` មិនដែលខូច និងប្រវត្តិ Commit ងាយអាន។

ក្រុមការងារទំនើបភាគច្រើនប្រើ **GitHub Flow**៖ `main` តែងតែអាច Deploy បាន គ្រប់កិច្ចការមាន Branch រយៈពេលខ្លីមួយ ហើយគ្រប់ការកែប្រែចូល `main` តាមរយៈ Pull Request ដែលបានពិនិត្យ។

---

## ១. វដ្តការងារ GitHub Flow ប្រចាំថ្ងៃ
អនុវត្តតាម ៥ ជំហានដដែលៗនេះសម្រាប់រាល់មុខងារថ្មី ឬការកែ Bug។

```bash
# ១. ចាប់ផ្តើមពី Branch main ដែលទាន់សម័យ
git switch main
git pull origin main

# ២. បង្កើត Branch រយៈពេលខ្លីដែលមានឈ្មោះច្បាស់លាស់
git switch -c feat/user-profile-avatar

# ៣. ធ្វើ Commit តូចៗដោយប្រើ Conventional Commits
git add src/avatar.js
git commit -m "feat: add avatar upload component"

# ៤. Push និងបើក Pull Request នៅលើ GitHub
git push -u origin feat/user-profile-avatar

# ៥. បន្ទាប់ពី PR ត្រូវបានអនុម័ត និង Merge សូមសម្អាតក្នុងកុំព្យូទ័រ
git switch main
git pull origin main
git branch -d feat/user-profile-avatar
```

---

## ២. ការសរសេរ Conventional Commits
**Conventional Commits** ផ្តល់បុព្វបទច្បាស់លាស់ដល់រាល់ Commit ដើម្បីឱ្យមិត្តរួមក្រុមដឹងភ្លាមថាមានការផ្លាស់ប្តូរអ្វី។

```bash
# ទម្រង់៖ <type>(scope ជាជម្រើស): <ការពិពណ៌នាខ្លី>

git commit -m "feat(auth): add Google sign-in button"
git commit -m "fix(cart): prevent negative item quantity"
git commit -m "docs: update API setup instructions"
git commit -m "refactor(api): extract token helper function"
git commit -m "test(auth): add unit tests for login"
```

---

## ៣. ការកំណត់ Branch Protection Rules (GitHub)
ដើម្បីការពារការ Push ផ្ទាល់ទៅ `main` ដោយច្រឡំ ក្រុមការងារបើក **Branch Protection** ក្នុង GitHub (`Settings → Branches → Add branch protection rule`)៖
- **Require a pull request before merging** (រារាំង `git push` ផ្ទាល់ទៅ `main`)។
- **Require approvals** (ឧ. ត្រូវការមិត្តរួមក្រុមយ៉ាងតិច ១ នាក់អនុម័ត)។
- **Require status checks to pass** (តេស្តស្វ័យប្រវត្តិ និង Linter ត្រូវតែឆ្លងកាត់មុន Merge)។

---

## តារាងសង្ខេប៖ ប្រភេទ Commit និងបុព្វបទ

| បុព្វបទ / ប្រភេទ | ពេលណាត្រូវប្រើ | ឧទាហរណ៍ |
| :--- | :--- | :--- |
| `feat:` | មុខងារថ្មីសម្រាប់អ្នកប្រើប្រាស់ | `feat: add dark mode toggle` |
| `fix:` | ការកែ Bug | `fix: resolve crash on empty cart` |
| `docs:` | ការកែប្រែឯកសារប៉ុណ្ណោះ | `docs: add setup steps to README` |
| `refactor:` | រៀបចំកូដឡើងវិញដោយមិនប្តូរមុខងារ | `refactor: simplify date formatter` |
| `test:` | បន្ថែម ឬកែប្រែ Test | `test: add checkout validation tests` |
| `chore:` | Dependencies, ការកំណត់ Build, ឧបករណ៍ | `chore: upgrade flutter_lints` |

---

## កំហុសញឹកញាប់ និងគន្លឹះល្អៗ

> **Tip:** កុំ Commit ផ្ទាល់ទៅ `main` ក្នុងគម្រោងក្រុមឱ្យសោះ—សូម្បីតែ "កែមួយជួរតូច"។ កំហុសតូចតាចធ្លាប់ធ្វើឱ្យ Production គាំង! ត្រូវឆ្លងកាត់ Branch + PR ជានិច្ច។

> **Tip:** រក្សា Feature Branch ឱ្យមានអាយុខ្លី (១–៣ ថ្ងៃ)។ Branch ដែលទុកយូរពេកនឹងឃ្លាតឆ្ងាយពី `main` ហើយបង្កឱ្យមាន Merge Conflict ពិបាកដោះស្រាយ។

> **Tip:** សរសេរការពិពណ៌នា Pull Request ឱ្យបានល្អ៖ ពន្យល់ **អ្វី** ដែលបានកែ **ហេតុអ្វី** បានកែ និង **របៀប** ដែលអ្នកបានសាកល្បង (ដាក់ Screenshot សម្រាប់ការកែ UI!)។

---

## លំហាត់អនុវត្ត
១. នៅក្នុង Repo `git-practice` ប្តូរទៅ `main` ហើយរត់ `git pull`។
២. បង្កើត Branch ឈ្មោះ `feat/team-checklist`។
៣. បង្កើតឯកសារ `CHECKLIST.md` ដែលមានច្បាប់ក្រុម ៣ ចំណុច (ឧ. "Pull មុនបង្កើត Branch", "ប្រើ Conventional Commits", "ពិនិត្យ PR ក្នុង ២៤ ម៉ោង")។
៤. Commit វាដោយប្រើ Conventional Commit៖ `git commit -m "docs: add team git checklist"`។
៥. Push Branch (`git push -u origin feat/team-checklist`), បើក Pull Request លើ GitHub, Merge វា រួច Pull `main` ក្នុងកុំព្យូទ័រ និងលុប Branch ចោល។
