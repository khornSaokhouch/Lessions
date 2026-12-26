# Intermediate 02: Pull Requests & Merge Conflicts

## 1. Pull Requests (PR)
1. Push your feature branch: `git push -u origin feature/login`.
2. Open GitHub and click **Compare & pull request**.
3. Teammates review your code, then click **Merge pull request**.

## 2. Fixing Merge Conflicts
When two people edit the same line, Git marks the conflict:
```text
<<<<<<< HEAD
const title = "My App";
=======
const title = "Study App";
>>>>>>> feature/header
```
To fix it:
1. Choose the code you want to keep and remove `<<<<<<<`, `=======`, `>>>>>>>`.
2. Run `git add .` and `git commit -m "Resolve merge conflict"`.
