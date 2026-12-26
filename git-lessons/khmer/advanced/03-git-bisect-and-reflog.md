# កម្រិតខ្ពស់ ០៣: Git Bisect និង Reflog (ស្វែងរក Bug និងស្តារទិន្នន័យ)

## ពន្យល់ឱ្យងាយយល់
ស្រមៃមើលស្ថានភាពបន្ទាន់ពីរ៖
១. **Bug អាថ៌កំបាំង៖** កម្មវិធីរបស់អ្នកដំណើរការល្អកាលពីសប្តាហ៍មុន ប៉ុន្តែថ្ងៃនេះខូច—ហើយមាន ១០០ Commit នៅចន្លោះនោះ។ **`git bisect`** ប្រើ Binary Search ដើម្បីរក Commit ដែលបង្ក Bug ដោយស្វ័យប្រវត្តិក្នុងប្រហែល ៧ ជំហានប៉ុណ្ណោះ!
២. **ពេលវេលាភ័យស្លន់ស្លោ៖** អ្នករត់ `git reset --hard` ឬលុប Branch ដោយច្រឡំ ហើយគិតថា Commit បាត់អស់ហើយ។ **`git reflog`** គឺជាសំណាញ់សុវត្ថិភាពរបស់ Git—វាកត់ត្រាគ្រប់ចលនារបស់ `HEAD` លើកុំព្យូទ័រអ្នក ដើម្បីឱ្យអ្នកអាចស្តារ Commit ដែល "បាត់" មកវិញបាន។

---

## ១. ស្វែងរក Bug ឱ្យលឿនដោយ `git bisect`
`git bisect` ពិនិត្យ Commit កណ្តាលរវាង Commit ដែលដឹងថា **ល្អ (good)** និង Commit ដែល **ខូច (bad)** ដោយសួរអ្នកថាមួយណាដំណើរការឬអត់។

```bash
# ជំហានទី ១៖ ចាប់ផ្តើម Bisect
git bisect start

# ជំហានទី ២៖ សម្គាល់ Commit បច្ចុប្បន្នថាខូច (bad)
git bisect bad

# ជំហានទី ៣៖ សម្គាល់ Commit hash ចាស់ដែលអ្នកដឹងថាដំណើរការ (good)
git bisect good a1b2c3d

# Git នឹងបើក Commit កណ្តាល។ សាកល្បងកម្មវិធីរបស់អ្នក រួចប្រាប់ Git៖
git bisect good    # ប្រសិនបើវាដំណើរការល្អនៅទីនេះ
# ឬ
git bisect bad     # ប្រសិនបើវាខូចនៅទីនេះ

# ធ្វើដដែលៗរហូតដល់ Git បង្ហាញ៖ "<hash> is the first bad commit"

# ជំហានទី ៤៖ ចេញពី Bisect ហើយត្រឡប់ទៅ Branch ដើមវិញ
git bisect reset
```

---

## ២. ស្តារ Commit ដែល "បាត់" ដោយ `git reflog`
ទោះបីបន្ទាប់ពី `git reset --hard` ឬលុប Branch ក៏ដោយ Git នៅតែរក្សាទុក Commit ទាំងនោះប្រហែល ៣០ ថ្ងៃ។ `git reflog` បង្ហាញប្រវត្តិកន្លែងដែល `HEAD` ធ្លាប់ចង្អុល។

```bash
# មើល Reflog (បង្ហាញទីតាំង HEAD ថ្មីៗជាមួយ @{0}, @{1}, ...)
git reflog
# ឧទាហរណ៍លទ្ធផល៖
# d4e5f6a HEAD@{0}: reset: moving to HEAD~2
# b2c3d4e HEAD@{1}: commit: Add payment integration   <-- Commit ដែល "បាត់"!
# a1b2c3d HEAD@{2}: commit: Setup checkout page

# ស្តារ Commit ដែលបាត់ដោយបង្កើត Branch ថ្មីនៅ Hash នោះ
git switch -c recovered-work b2c3d4e

# ឬ Reset Branch បច្ចុប្បន្នត្រឡប់ទៅចំណុចនោះវិញ
git reset --hard HEAD@{1}
```

---

## ៣. ស្វែងរកអ្នកកែប្រែជួរកូដដោយ `git blame`
ពេលអ្នកឃើញជួរកូដដែលគួរឱ្យឆ្ងល់ ហើយចង់ដឹង *ហេតុអ្វី* វាត្រូវបានសរសេរបែបនោះ សូមប្រើ `git blame` (ឬ `git log -S`)។

```bash
# បង្ហាញអ្នកដែលបានកែប្រែជួរនីមួយៗនៃ app.js ចុងក្រោយ និង Commit ណា
git blame app.js

# ស្វែងរកក្នុងប្រវត្តិ Commit ថាពេលណា Function ឬអត្ថបទជាក់លាក់ត្រូវបានបន្ថែម/លុប
git log -S "calculateTax" --oneline
```

---

## តារាងសង្ខេប៖ ឧបករណ៍ស្តារទិន្នន័យ និងស៊ើបអង្កេត

| ពាក្យបញ្ជា | មុខងារ |
| :--- | :--- |
| `git bisect start` | ចាប់ផ្តើមស្វែងរក Binary Search រក Commit ដែលបង្ក Bug |
| `git bisect bad` / `good` | សម្គាល់ Commit បច្ចុប្បន្នថាខូច ឬដំណើរការ |
| `git bisect reset` | បញ្ចប់ Bisect ហើយត្រឡប់ទៅ Branch ដើម |
| `git reflog` | បង្ហាញប្រវត្តិចលនា `HEAD` ក្នុងកុំព្យូទ័រ (រួមទាំង Reset) |
| `git blame <file>` | បង្ហាញ Commit hash និងអ្នកសរសេរសម្រាប់ជួរនីមួយៗក្នុង `<file>` |
| `git log -S "<text>"` | ស្វែងរក Commit ដែលបានបន្ថែម ឬលុប `<text>` |

---

## កំហុសញឹកញាប់ និងគន្លឹះល្អៗ

> **Tip:** កុំភ័យស្លន់ស្លោប្រសិនបើអ្នកច្រឡំរត់ `git reset --hard` លើការងារដែលបាន Commit រួច! ដរាបណាអ្នកបាន Commit វាយ៉ាងតិចម្តង `git reflog` ស្ទើរតែតែងតែអាចយកវាមកវិញបាន។ (ចំណាំ៖ ការកែប្រែដែល **មិនទាន់ Commit** មិនអាចស្តារដោយ `reflog` ទេ។)

> **Tip:** ត្រូវរត់ `git bisect reset` ជានិច្ចពេលអ្នកបញ្ចប់ Bisect—បើមិនដូច្នេះទេ អ្នកនឹងនៅជាប់ក្នុងស្ថានភាព "detached HEAD"។

> **Tip:** អ្នកក៏អាចឱ្យ `git bisect` រត់តេស្តស្វ័យប្រវត្តិដោយប្រើ `git bisect run npm test` ឬ `git bisect run flutter test`—Git នឹងរក Commit ខូចដោយមិនបាច់ធ្វើដោយដៃ!

---

## លំហាត់អនុវត្ត
១. នៅក្នុង Repo `git-practice` ធ្វើ Commit លឿនៗពីរលើ `main` (ឧ. `"Temp commit 1"` និង `"Temp commit 2"`)។
២. រត់ `git reset --hard HEAD~2` ដើម្បីធ្វើជាច្រឡំលុប Commit ទាំងពីរនោះ។
៣. រត់ `git log --oneline` ហើយផ្ទៀងផ្ទាត់ថា Commit ទាំងពីរបានបាត់ពីប្រវត្តិធម្មតា។
៤. ឥឡូវរត់ `git reflog` ហើយស្វែងរក Hash នៃ `"Temp commit 2"`។
៥. ស្តារវាវិញដោយរត់ `git reset --hard <hash-of-temp-commit-2>` រួចផ្ទៀងផ្ទាត់ដោយ `git log --oneline` ថា Commit ទាំងពីរបានត្រឡប់មកវិញហើយ!
