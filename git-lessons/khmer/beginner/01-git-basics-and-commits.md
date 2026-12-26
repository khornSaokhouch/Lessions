# កម្រិតដំបូង ០១: មូលដ្ឋាន Git និង Commit

## ពន្យល់ឱ្យងាយយល់
**Git** គឺជាប្រព័ន្ធគ្រប់គ្រងកំណែ (Version Control) ដែលកត់ត្រារាល់ការផ្លាស់ប្តូរកូដរបស់អ្នកតាមពេលវេលា—ដូចជាការរក្សាទុក "Save point" ក្នុងហ្គេមអ៊ីចឹង។ ប្រសិនបើអ្នកកែកូដខុស ឬចង់មើលអ្វីដែលបានផ្លាស់ប្តូរពីម្សិលមិញ អ្នកអាចត្រឡប់ទៅរក Save point មុន (ហៅថា **Commit**) បានយ៉ាងងាយ។

Git ដំណើរការនៅលើកុំព្យូទ័ររបស់អ្នកផ្ទាល់ ដូច្នេះអ្នកមិនចាំបាច់មានអ៊ីនធឺណិតក៏អាចប្រើវាបានដែរ។

---

## ១. ការកំណត់ Git ជាលើកដំបូង
មុនពេលធ្វើ Commit ដំបូង អ្នកត្រូវប្រាប់ Git ពីឈ្មោះ និងអ៊ីមែលរបស់អ្នក ដើម្បីឱ្យរាល់ Commit មានកត់ត្រាឈ្មោះអ្នកជាម្ចាស់។

```bash
# កំណត់ឈ្មោះរបស់អ្នក (បង្ហាញក្នុងប្រវត្តិ Commit)
git config --global user.name "Your Name"

# កំណត់អ៊ីមែលរបស់អ្នក (គួរប្រើអ៊ីមែលដូចគណនី GitHub)
git config --global user.email "you@example.com"

# កំណត់ឈ្មោះ Branch លំនាំដើមជា 'main'
git config --global init.defaultBranch main

# ពិនិត្យមើលការកំណត់ទាំងអស់
git config --list
```

---

## ២. ការបង្កើត Repository និង Commit ដំបូង
Git ប្រើដំណើរការ **៣ ជំហាន**៖ កែប្រែឯកសារក្នុង **Working Directory**, រៀបចំទុកក្នុង **Staging Area** ដោយ `git add`, រួចរក្សាទុកជា Snapshot ដោយ `git commit`។

```bash
# ជំហានទី ១៖ បង្កើត Folder គម្រោង ហើយចូលទៅក្នុងវា
mkdir my-project
cd my-project

# ជំហានទី ២៖ ចាប់ផ្តើម Git Repository ថ្មី (បង្កើត Folder លាក់ .git)
git init

# ជំហានទី ៣៖ បង្កើតឯកសារ ហើយពិនិត្យស្ថានភាព
echo "# My Project" > README.md
git status                        # បង្ហាញថា README.md ជា "Untracked"

# ជំហានទី ៤៖ ដាក់ឯកសារចូល Staging Area
git add README.md                 # ឬប្រើ 'git add .' ដើម្បីដាក់ទាំងអស់

# ជំហានទី ៥៖ រក្សាទុក Commit ជាមួយសារបញ្ជាក់ច្បាស់លាស់
git commit -m "Add project README"
```

---

## ៣. ការមើលប្រវត្តិ Commit
បន្ទាប់ពីមាន Commit ខ្លះហើយ អ្នកអាចមើលប្រវត្តិការកែប្រែគម្រោងរបស់អ្នកបាន។

```bash
# បង្ហាញប្រវត្តិ Commit ខ្លីៗមួយជួរមួយ Commit
git log --oneline

# បង្ហាញប្រវត្តិលម្អិត (អ្នកសរសេរ កាលបរិច្ឆេទ និងសារពេញ)
git log

# បង្ហាញ ៣ Commit ចុងក្រោយ និងស្ថិតិឯកសារដែលបានកែ
git log -n 3 --stat
```

---

## តារាងសង្ខេប៖ ពាក្យបញ្ជា និងគោលគំនិតសំខាន់ៗ

| ពាក្យបញ្ជា / គោលគំនិត | មុខងារ |
| :--- | :--- |
| `git init` | បំប្លែង Folder បច្ចុប្បន្នទៅជា Git Repository |
| `git status` | បង្ហាញឯកសារដែលបានកែប្រែ Staged និង Untracked |
| `git add <file>` / `git add .` | បញ្ជូនការកែប្រែទៅ Staging Area |
| `git commit -m "message"` | រក្សាទុកការកែប្រែក្នុង Staging ជា Snapshot អចិន្ត្រៃយ៍ |
| `git log --oneline` | បង្ហាញបញ្ជី Commit ជាទម្រង់ខ្លីងាយអាន |
| **Working Directory** | ឯកសារគម្រោងជាក់ស្តែងលើកុំព្យូទ័ររបស់អ្នក |
| **Staging Area** | កន្លែងរង់ចាំសម្រាប់ការកែប្រែដែលនឹងបញ្ចូលក្នុង Commit បន្ទាប់ |

---

## កំហុសញឹកញាប់ និងគន្លឹះល្អៗ

> **Tip:** សរសេរសារ Commit ជាទម្រង់ពាក្យបញ្ជាបច្ចុប្បន្នកាល (ឧ. `"Add login form"` ជំនួសឱ្យ `"Added login form"` ឬ `"fixes"`) ដើម្បីងាយយល់ថា Commit នេះធ្វើអ្វី។

> **Tip:** កុំរង់ចាំដល់ចុងថ្ងៃទើប Commit។ គួរធ្វើ Commit តូចៗ និងផ្តោតលើរឿងមួយៗ ដើម្បីងាយស្រួលពិនិត្យ និងត្រឡប់ក្រោយពេលមានបញ្ហា។

> **Tip:** ប្រសិនបើអ្នកភ្លេចរត់ `git add` មុន `git commit` នោះ Git នឹងប្រាប់ថា `"nothing added to commit"`។ សូមពិនិត្យ `git status` ជានិច្ចពេលមិនប្រាកដ!

---

## លំហាត់អនុវត្ត
១. បង្កើត Folder ថ្មីឈ្មោះ `git-practice` ហើយ `cd` ចូលទៅក្នុងវា។
២. រត់ `git init` ដើម្បីចាប់ផ្តើម Git។
៣. បង្កើតឯកសារឈ្មោះ `notes.txt` ដែលមានអត្ថបទ ១ ជួរ។
៤. រត់ `git status` ដើម្បីមើលថា `notes.txt` ស្ថិតក្នុងស្ថានភាព untracked។
៥. ដាក់វាចូល Staging ដោយ `git add notes.txt` រួច Commit ដោយ `git commit -m "Add initial notes"`។
៦. បន្ថែមអត្ថបទ ១ ជួរទៀតក្នុង `notes.txt` រួច `git add` និង Commit ដោយសារ `"Update notes with second line"`។
៧. រត់ `git log --oneline` ដើម្បីផ្ទៀងផ្ទាត់ថា Commit ទាំងពីរត្រូវបានរក្សាទុក។
