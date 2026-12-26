# កម្រិតមធ្យម ០១: Branches និង Merging

## 1. ហេតុអ្វីត្រូវប្រើ Branch?
**Branch** អនុញ្ញាតឱ្យអ្នកសរសេរ Feature ថ្មីដោយសុវត្ថិភាព ដោយមិនប៉ះពាល់ដល់ `main` branch។

```bash
git branch                     # មើលបញ្ជី Branches
git checkout -b feature/login  # បង្កើត និងប្តូរទៅ Branch ថ្មី
```
(ពាក្យបញ្ជាខ្លីទំនើប៖ `git switch -c feature/login`)

## 2. ការបញ្ចូលគ្នា (Merge) ទៅ `main`
```bash
git switch main
git merge feature/login
git branch -d feature/login    # លុប Branch ដែលរួចរាល់
```

## លំហាត់អនុវត្ត
បង្កើត `feature/about`, បន្ថែមឯកសារ, commit, ប្តូរទៅ `main` វិញ រួច merge វា។
