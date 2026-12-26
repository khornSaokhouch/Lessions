# កម្រិតមធ្យម ០៣: Tags និង Releases

## ពន្យល់ឱ្យងាយយល់
**Git tag** គឺដូចជាចំណាំអចិន្ត្រៃយ៍មួយនៅលើ Commit ជាក់លាក់—ជាទូទៅប្រើសម្រាប់សម្គាល់លេខកំណែកម្មវិធីដូចជា `v1.0.0` ឬ `v2.1.3`។ ខុសពី Branch ត្រង់ថា Tag **មិនដែលផ្លាស់ទី** ទៅមុខទេពេលអ្នកធ្វើ Commit ថ្មីៗ។

នៅលើ GitHub អ្នកអាចបំប្លែង Tag ទៅជា **Release** ដែលមានកំណត់ត្រា Release Notes និងឯកសារទាញយក (ដូចជា `.apk`, `.zip` ឬ Installer)។

---

## ១. ការបង្កើត Lightweight និង Annotated Tags
មាន Tag ពីរប្រភេទ៖ **Lightweight** (គ្រាន់តែជាឈ្មោះ) និង **Annotated** (ណែនាំសម្រាប់ Release ព្រោះវាផ្ទុកឈ្មោះអ្នកបង្កើត កាលបរិច្ឆេទ និងសារ)។

```bash
# បង្កើត Annotated tag លើ Commit បច្ចុប្បន្ន (ណែនាំ)
git tag -a v1.0.0 -m "First public release"

# បង្កើត Lightweight tag (ចំណាំរហ័សក្នុងកុំព្យូទ័រ)
git tag v1.0.0-draft

# ដាក់ Tag លើ Commit ចាស់ដោយប្រើ Commit hash
git tag -a v0.9.0 a1b2c3d -m "Beta release"
```

---

## ២. ការមើល និង Push Tags ទៅ GitHub
តាមលំនាំដើម `git push` **មិន** ផ្ទុក Tags ទៅ GitHub ទេ។ អ្នកត្រូវ Push វាដោយបញ្ជាក់ផ្ទាល់។

```bash
# បង្ហាញបញ្ជី Tags ទាំងអស់
git tag

# ស្វែងរក Tags តាម Pattern
git tag -l "v1.*"

# មើលព័ត៌មានលម្អិតនៃ Annotated tag
git show v1.0.0

# Push Tag មួយទៅ GitHub
git push origin v1.0.0

# Push Tags ទាំងអស់ក្នុងពេលតែមួយ
git push --tags
```

---

## ៣. ការលុប Tag (Local និង Remote)
ប្រសិនបើអ្នកដាក់ Tag ច្រឡំ Commit អ្នកអាចលុបវាហើយបង្កើតម្តងទៀតបាន។

```bash
# លុប Tag ក្នុងកុំព្យូទ័រ
git tag -d v1.0.0

# លុប Tag នៅលើ GitHub
git push origin --delete v1.0.0
```

---

## តារាងសង្ខេប៖ Semantic Versioning (`MAJOR.MINOR.PATCH`)

| ផ្នែកនៃកំណែ | ពេលណាត្រូវបង្កើន | ឧទាហរណ៍ |
| :--- | :--- | :--- |
| **MAJOR** (`1.0.0` → `2.0.0`) | ការផ្លាស់ប្តូរធំដែលមិនត្រូវគ្នាជាមួយកំណែចាស់ | រចនា API ឡើងវិញ |
| **MINOR** (`1.0.0` → `1.1.0`) | បន្ថែមមុខងារថ្មីដោយនៅតែត្រូវគ្នាជាមួយកំណែចាស់ | បន្ថែម Dark Mode |
| **PATCH** (`1.0.0` → `1.0.1`) | កែ Bug តូចៗដែលត្រូវគ្នាជាមួយកំណែចាស់ | កែអក្ខរាវិរុទ្ធ Login |

---

## កំហុសញឹកញាប់ និងគន្លឹះល្អៗ

> **Tip:** ប្រើ **Annotated tags** (`git tag -a`) ជានិច្ចសម្រាប់ Release ផ្លូវការ។ ឧបករណ៍ CI/CD ជាច្រើនពឹងផ្អែកលើទិន្នន័យក្នុង Annotated tags។

> **Tip:** នៅពេល Tag ដូចជា `v1.0.0` ត្រូវបាន Push ហើយអ្នកប្រើប្រាស់ទាញយករួច សូមជៀសវាងការលុប និងប្រើលេខកំណែដដែលឡើងវិញ—គួរបង្កើត `v1.0.1` ជំនួសវិញ។

> **Tip:** បន្ទាប់ពី Push Tag ទៅ GitHub សូមចូលទៅផ្ទាំង **Releases** នៃ Repo របស់អ្នក ហើយចុច **"Draft a new release"** ដើម្បីភ្ជាប់ Release notes និងឯកសារ Build។

---

## លំហាត់អនុវត្ត
១. នៅក្នុង Repo `git-practice` របស់អ្នក រត់ `git log --oneline` ដើម្បីមើល Commit របស់អ្នក។
២. បង្កើត Annotated tag លើ Commit ចុងក្រោយ៖ `git tag -a v1.0.0 -m "Initial practice release"`។
៣. រត់ `git tag` និង `git show v1.0.0` ដើម្បីពិនិត្យព័ត៌មានលម្អិតនៃ Tag។
៤. Push Tag ទៅ GitHub ដោយ `git push origin v1.0.0`។
៥. ពិនិត្យមើលផ្នែក **Tags / Releases** ក្នុង GitHub Repository របស់អ្នកនៅលើ Browser។
