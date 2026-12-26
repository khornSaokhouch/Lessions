# កម្រិតដំបូង ០១: មូលដ្ឋាន Git និង Commit

## 1. តើ Git ជាអ្វី?
**Git** គឺជាប្រព័ន្ធគ្រប់គ្រងកំណែ (Version Control) ដែលកត់ត្រារាល់ការផ្លាស់ប្តូរកូដរបស់អ្នក—ដូចជា "Save point" ក្នុងហ្គេម។

## 2. ការកំណត់ដំបូង
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## 3. ពាក្យបញ្ជាប្រចាំថ្ងៃសំខាន់ៗ
```bash
git init                          # ចាប់ផ្តើម Git ក្នុង Folder បច្ចុប្បន្ន
git status                        # ពិនិត្យឯកសារដែលបានកែប្រែ
git add .                         # ជ្រើសរើសការកែប្រែទាំងអស់
git commit -m "Add home page"     # រក្សាទុក Snapshot ជាមួយសារ
git log --oneline                 # មើលប្រវត្តិ Commit
```

## លំហាត់អនុវត្ត
ចាប់ផ្តើម Folder ដោយ `git init`, បង្កើត `notes.txt`, រួច `git add .` និង `git commit`។
