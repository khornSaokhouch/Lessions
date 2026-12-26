# កម្រិតដំបូង ០២: GitHub, Push និង Pull

## ពន្យល់ឱ្យងាយយល់
**Git** ដំណើរការលើកុំព្យូទ័ររបស់អ្នក ចំណែក **GitHub** គឺជាគេហទំព័រដែលផ្ទុក Git Repository របស់អ្នកនៅលើ Cloud។ អ្នកអាចគិតថា Git ដូចជាសៀវភៅកត់ត្រាផ្ទាល់ខ្លួន ហើយ GitHub ដូចជា Google Drive សម្រាប់កូដ៖ វាជួយរក្សាទុកកូដឱ្យមានសុវត្ថិភាព និងងាយស្រួលសហការជាមួយក្រុមការងារ។

ការភ្ជាប់ Repo ក្នុងកុំព្យូទ័រទៅ GitHub អនុញ្ញាតឱ្យអ្នក **Push** (ផ្ទុកឡើង) Commit របស់អ្នក និង **Pull** (ទាញយក) ការកែប្រែរបស់អ្នកដទៃ។

---

## ១. ការភ្ជាប់ Local Repo ទៅកាន់ GitHub
ជាដំបូង សូមបង្កើត Repository ទទេមួយលើ GitHub (កុំទាន់បង្កើត README) បន្ទាប់មកភ្ជាប់វាដោយប្រើ `git remote add`។

```bash
# ភ្ជាប់ Local Repo ទៅ GitHub Repository (ដាក់ឈ្មោះថា 'origin')
git remote add origin https://github.com/username/my-project.git

# ពិនិត្យមើល URL ដែលបានភ្ជាប់
git remote -v

# ប្តូរឈ្មោះ Branch បច្ចុប្បន្នទៅជា 'main'
git branch -M main

# Push កូដទៅ GitHub និងកំណត់ 'origin main' ជាលំនាំដើម
git push -u origin main
```

---

## ២. ការប្រើប្រាស់ប្រចាំថ្ងៃ៖ Push និង Pull
បន្ទាប់ពីភ្ជាប់ជាមួយ `-u` ម្តងរួចហើយ ការងារប្រចាំថ្ងៃរបស់អ្នកកាន់តែខ្លី និងងាយស្រួល។

```bash
# មុនចាប់ផ្តើមសរសេរកូដ សូមទាញយកកូដថ្មីបំផុតពី GitHub
git pull

# កែប្រែឯកសារក្នុងកុំព្យូទ័រ រួច Stage និង Commit
git add .
git commit -m "Update homepage layout"

# ផ្ទុក Commit ថ្មីៗរបស់អ្នកឡើងទៅ GitHub
git push
```

---

## ៣. ការ Clone គម្រោងដែលមានស្រាប់
ប្រសិនបើគម្រោងមាននៅលើ GitHub រួចហើយ អ្នកមិនចាំបាច់រត់ `git init` ទេ—គ្រាន់តែ **Clone** វាមកកុំព្យូទ័ររបស់អ្នក នោះ `origin` នឹងត្រូវបានកំណត់ដោយស្វ័យប្រវត្តិ។

```bash
# ទាញយក Repository ពី GitHub មកបង្កើតជា Folder ថ្មី
git clone https://github.com/username/awesome-app.git

# ចូលទៅក្នុង Folder ដែលទើប Clone
cd awesome-app

# ពិនិត្យមើលថា 'origin' ត្រូវបានភ្ជាប់រួចរាល់
git remote -v
```

---

## តារាងសង្ខេប៖ ពាក្យបញ្ជា Remote

| ពាក្យបញ្ជា | មុខងារ |
| :--- | :--- |
| `git remote add origin <url>` | ភ្ជាប់ Local Repo ទៅកាន់ GitHub URL |
| `git remote -v` | បង្ហាញបញ្ជី Remote URL ដែលបានភ្ជាប់ |
| `git push -u origin main` | Push លើកដំបូង ហើយចងចាំ `origin main` |
| `git push` | ផ្ទុក Commit ពីកុំព្យូទ័រឡើងទៅ GitHub |
| `git pull` | ទាញយក និងបញ្ចូលការកែប្រែពី GitHub មក Branch បច្ចុប្បន្ន |
| `git clone <url>` | ចម្លង GitHub Repo ដែលមានស្រាប់មកកុំព្យូទ័រ |

---

## កំហុសញឹកញាប់ និងគន្លឹះល្អៗ

> **Tip:** សូមរត់ `git pull` ជានិច្ចមុនពេលចាប់ផ្តើមការងារ និងមុនពេល `git push` នៅពេលធ្វើការជាក្រុម។ ការ Push ដោយមិនបាន Pull មុន អាចជួបកំហុស `"rejected - fetch first"` ប្រសិនបើមិត្តរួមក្រុមទើបតែ Push កូដថ្មី។

> **Tip:** កុំដាក់ពាក្យសម្ងាត់ API Keys ឬ Token សម្ងាត់នៅក្នុងឯកសារដែល Push ទៅ Public GitHub Repo ឱ្យសោះ—អ្នកណាក៏អាចមើលឃើញដែរ ទោះបីអ្នកលុបវានៅ Commit ក្រោយក៏ដោយ!

> **Tip:** ប្រសិនបើ HTTPS សួរពាក្យសម្ងាត់ក្នុង Terminal សូមប្រើ **Personal Access Token (PAT)** របស់ GitHub ជំនួសពាក្យសម្ងាត់គណនី—ឬកំណត់ **SSH Keys** ដើម្បី Push ដោយមិនបាច់វាយពាក្យសម្ងាត់។

---

## លំហាត់អនុវត្ត
១. បង្កើត Repository **ទទេ** ថ្មីមួយលើ GitHub ដាក់ឈ្មោះថា `hello-git`។
២. នៅក្នុង Folder `git-practice` ពីមេរៀនទី ០១ ចម្លង HTTPS URL ពី GitHub ហើយរត់ `git remote add origin <URL>`។
៣. រត់ `git branch -M main` និង `git push -u origin main`។
៤. Refresh ទំព័រ GitHub ក្នុង Browser ដើម្បីពិនិត្យថា `notes.txt` បង្ហាញនៅទីនោះ។
៥. កែប្រែ `notes.txt` ផ្ទាល់នៅលើគេហទំព័រ GitHub រួច Commit នៅលើវេបសាយ បន្ទាប់មករត់ `git pull` ក្នុង Terminal ដើម្បីទាញយកការកែប្រែនោះមកកុំព្យូទ័រ។
