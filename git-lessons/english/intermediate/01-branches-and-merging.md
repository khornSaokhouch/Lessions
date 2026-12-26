# Intermediate 01: Branches & Merging

## In Simple Words
A **branch** is an independent timeline of your project. Imagine writing a book: `main` is the published edition, and when you want to try a new chapter or fix a typo without risking the published book, you create a separate branch.

When your new feature is tested and ready, you **merge** that branch back into `main`.

---

## 1. Creating, Listing & Switching Branches
Always keep `main` clean and working. Do your new work on a descriptive feature branch.

```bash
# List all local branches (* marks your current branch)
git branch

# Create a new branch AND switch to it immediately
git switch -c feature/login

# (Older equivalent syntax you may see in tutorials)
git checkout -b feature/login

# Switch back to an existing branch
git switch main
```

---

## 2. Working on a Branch & Merging Back
Here is the complete lifecycle of building a feature on a branch and merging it into `main`.

```bash
# Step 1: Create and switch to a feature branch
git switch -c feature/navbar

# Step 2: Make changes and commit them on the feature branch
echo "<nav>Home | About</nav>" > navbar.html
git add navbar.html
git commit -m "Add navigation bar"

# Step 3: Switch back to main
git switch main

# Step 4: Merge the feature branch into main
git merge feature/navbar

# Step 5: Delete the feature branch now that it's merged
git branch -d feature/navbar
```

---

## 3. Pushing a Branch to GitHub
Feature branches can also be pushed to GitHub so teammates can review or test your work.

```bash
# Push a new local branch to GitHub for the first time
git push -u origin feature/navbar

# Delete a branch on GitHub after merging
git push origin --delete feature/navbar
```

---

## Quick Reference: Branch & Merge Commands

| Command | Action |
| :--- | :--- |
| `git branch` | Lists local branches |
| `git switch -c <name>` | Creates and switches to a new branch |
| `git switch <name>` | Switches to an existing branch |
| `git merge <name>` | Merges `<name>` into your **current** branch |
| `git branch -d <name>` | Safely deletes a merged branch |
| `git branch -D <name>` | Force-deletes an unmerged branch (careful!) |
| `git log --oneline --graph --all` | Visualizes branch history as a tree |

---

## Common Mistakes & Tips

> **Tip:** Before running `git merge <feature>`, always check which branch you are currently on with `git branch`. You must be on the **receiving** branch (usually `main`) before merging the feature branch into it.

> **Tip:** Use clear branch naming conventions like `feature/user-auth`, `fix/header-alignment`, or `docs/update-readme`. It makes team collaboration much easier to follow.

> **Tip:** If you have uncommitted changes on a branch and try to `git switch`, Git might block you if the target branch touches the same files. Commit or stash your changes first.

---

## Mini Exercise
1. In your `git-practice` repo, make sure you are on `main` (`git switch main`).
2. Create and switch to a new branch: `git switch -c feature/about-page`.
3. Create `about.txt` with a short sentence, then `git add about.txt` and `git commit -m "Add about page"`.
4. Switch back to `main` (`git switch main`) and check that `about.txt` is not there yet.
5. Run `git merge feature/about-page` and verify `about.txt` now appears in `main`.
6. Clean up by deleting the branch with `git branch -d feature/about-page`.
