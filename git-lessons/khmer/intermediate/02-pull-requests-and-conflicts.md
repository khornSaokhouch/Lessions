# កម្រិតមធ្យម ០២: Pull Requests និង Merge Conflicts

## 1. Pull Requests (PR)
1. Push branch របស់អ្នក៖ `git push -u origin feature/login`។
2. បើក GitHub ហើយចុច **Compare & pull request**។
3. មិត្តរួមក្រុមពិនិត្យកូដ រួចចុច **Merge pull request**។

## 2. ការដោះស្រាយ Merge Conflicts
ពេលមនុស្សពីរនាក់កែបន្ទាត់តែមួយ Git នឹងបង្ហាញ៖
```text
<<<<<<< HEAD
const title = "My App";
=======
const title = "Study App";
>>>>>>> feature/header
```
របៀបដោះស្រាយ៖
1. ជ្រើសរើសកូដដែលអ្នកចង់ទុក ហើយលុប `<<<<<<<`, `=======`, `>>>>>>>`។
2. ដំណើរការ `git add .` និង `git commit -m "Resolve merge conflict"`។
