# កម្រិតដំបូង ០៤: .gitignore និងការរក្សា Repo ឱ្យស្អាត

## ពន្យល់ឱ្យងាយយល់
មិនមែនឯកសារទាំងអស់ក្នុង Folder គម្រោងសុទ្ធតែត្រូវដាក់ចូល Git នោះទេ។ ឯកសារ Build, កញ្ចប់ដែលទាញយក (`node_modules/`, `.dart_tool/`), ឯកសារប្រព័ន្ធ (`.DS_Store`) និងឯកសារកំណត់សម្ងាត់ (`.env`) ច្រើនតែមានទំហំធំ បង្កើតដោយស្វ័យប្រវត្តិ ឬជាព័ត៌មានសម្ងាត់។

ឯកសារ **`.gitignore`** គឺជាបញ្ជីអត្ថបទសាមញ្ញមួយដែលប្រាប់ Git ថា៖ *"ធ្វើជាមិនឃើញឯកសារ និង Folder ទាំងនេះទៅ។"*

---

## ១. ការបង្កើត `.gitignore` ដែលប្រើបានជាក់ស្តែង
បង្កើតឯកសារឈ្មោះ `.gitignore` (មានសញ្ញាចុចនៅខាងមុខ) នៅក្នុង Folder ដើមនៃ Repository របស់អ្នក។

```gitignore
# ឯកសារប្រព័ន្ធប្រតិបត្តិការ
.DS_Store
Thumbs.db

# ឯកសារ Environment និងព័ត៌មានសម្ងាត់ (កុំ Commit ដាច់ខាត!)
.env
.env.local

# Dependencies និង Folder Build
node_modules/
build/
dist/

# ឯកសារ Log និងឯកសារបណ្តោះអាសន្ន
*.log
*.tmp

# ករណីលើកលែង៖ មិនអើពើ *.log ទាំងអស់ លើកលែងតែ important.log
!important.log
```

---

## ២. ការពិនិត្យមើលថា `.gitignore` ដំណើរការឬអត់
អ្នកអាចពិនិត្យមើលថាតើឯកសារមួយត្រូវបានមិនអើពើដោយច្បាប់ណាមួយក្នុង `.gitignore` មុនពេល Commit។

```bash
# ពិនិត្យមូលហេតុដែលឯកសារមួយត្រូវបានមិនអើពើ
git check-ignore -v .env
# ឧទាហរណ៍លទ្ធផល៖ .gitignore:6:.env    .env

# បង្ហាញឯកសារ Untracked និងឯកសារដែលត្រូវបានមិនអើពើទាំងអស់
git status --ignored
```

---

## ៣. ការដកឯកសារដែលច្រឡំ Commit រួចហើយចេញពី Git
`.gitignore` មិនអើពើតែឯកសារ **Untracked** ប៉ុណ្ណោះ។ ប្រសិនបើអ្នកធ្លាប់ច្រឡំ Commit `.env` ឬ `node_modules/` ពីមុនមក អ្នកត្រូវឈប់តាមដានវាដោយ `git rm --cached`។

```bash
# ឈប់តាមដាន .env ក្នុង Git ប៉ុន្តែរក្សាឯកសារទុកលើកុំព្យូទ័រដដែល
git rm --cached .env

# ឈប់តាមដាន Folder ទាំងមូល (ដូចជា build/) ដោយមិនលុបលើកុំព្យូទ័រ
git rm -r --cached build/

# Commit ការដកចេញ ដើម្បីឱ្យ GitHub ឈប់តាមដានដែរ
git commit -m "Stop tracking .env and build folder"
```

---

## តារាងសង្ខេប៖ ច្បាប់ Pattern ក្នុង `.gitignore`

| Pattern | អ្វីដែលវាមិនអើពើ |
| :--- | :--- |
| `secret.txt` | ឯកសារឈ្មោះ `secret.txt` គ្រប់ទីកន្លែងក្នុង Repo |
| `/secret.txt` | តែ `secret.txt` នៅក្នុង Folder ដើមប៉ុណ្ណោះ |
| `build/` | Folder ឈ្មោះ `build` និងអ្វីៗទាំងអស់ខាងក្នុងវា |
| `*.log` | រាល់ឯកសារដែលបញ្ចប់ដោយ `.log` |
| `!keep.log` | លើកលែង (រក្សា `keep.log` ទោះបី `*.log` ត្រូវបានមិនអើពើ) |
| `# comment` | ជួរមតិយោបល់ (Git មិនអើពើ) |

---

## កំហុសញឹកញាប់ និងគន្លឹះល្អៗ

> **Tip:** បង្កើត `.gitignore` **មុនពេល** រត់ `git add .` លើកដំបូង! ការមិនអើពើឯកសារតាំងពីដំបូងងាយស្រួលជាងការសម្អាតវាចេញពីប្រវត្តិ Git នៅពេលក្រោយ។

> **Tip:** ប្រើគេហទំព័រ [gitignore.io](https://www.toptal.com/developers/gitignore) ឬ Template របស់ GitHub (ដូចជាសម្រាប់ Flutter, Node, Python) ដើម្បីកុំឱ្យពិបាកសរសេរច្បាប់ `.gitignore` ពីដំបូង។

> **Tip:** ចងចាំថា `git rm --cached` ដកឯកសារចេញតែពី Commit អនាគតប៉ុណ្ណោះ **មិនមែន** ពី Commit អតីតកាលទេ។ ប្រសិនបើអ្នកច្រឡំ Push API Key ពិតទៅ GitHub សូមប្តូរ/លុប Key នោះភ្លាម!

---

## លំហាត់អនុវត្ត
១. នៅក្នុង Repo `git-practice` របស់អ្នក បង្កើតឯកសារ `.gitignore`។
២. បន្ថែម `*.log` និង `.env` ចូលក្នុង `.gitignore`។
៣. បង្កើតឯកសារសាកល្បងពីរ៖ `debug.log` និង `.env`។
៤. រត់ `git status` ហើយផ្ទៀងផ្ទាត់ថាទាំង `debug.log` និង `.env` មិនបង្ហាញជា untracked ទេ។
៥. រត់ `git check-ignore -v debug.log` ដើម្បីមើលច្បាប់ដែលចាប់វា។
៦. Stage និង Commit `.gitignore` ដោយ `git commit -m "Add .gitignore rules"`។
