# Intermediate 01: Branches & Merging

## 1. Why Use Branches?
A **branch** lets you build a new feature safely without breaking the working `main` branch.

```bash
git branch                     # List branches
git checkout -b feature/login  # Create & switch to a new branch
```
(Modern shortcut: `git switch -c feature/login`)

## 2. Merging Back into `main`
```bash
git switch main
git merge feature/login
git branch -d feature/login    # Delete the finished branch
```

## Mini Exercise
Create a branch `feature/about`, add a file, commit it, switch back to `main`, and merge it.
