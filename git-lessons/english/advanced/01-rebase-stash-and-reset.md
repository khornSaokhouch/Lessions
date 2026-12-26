# Advanced 01: Rebase, Stash & Reset

## In Simple Words
As you work on real projects, you will need tools to temporarily set aside unfinished work (**stash**), keep your branch history clean and linear (**rebase**), or undo commits (**reset** / **revert**).

Think of `git stash` as putting your messy desk items into a drawer for a moment, `git rebase` as replaying your commits on top of the latest `main`, and `git reset` as rewinding your local timeline.

---

## 1. Saving Unfinished Work with `git stash`
If you are halfway through a feature and suddenly need to switch branches to fix an urgent bug, stash your uncommitted changes instead of making a messy `"WIP"` commit.

```bash
# Save uncommitted changes (including untracked files with -u)
git stash push -u -m "WIP: login validation"

# List all saved stashes
git stash list

# Switch to another branch, fix a bug, then come back...
git switch main

# Re-apply the latest stash AND remove it from the stash list
git stash pop

# Or apply without removing from the stash list
git stash apply stash@{0}
```

---

## 2. Keeping a Clean History with `git rebase`
`git rebase` moves your feature branch commits so they start from the latest tip of `main`, creating a straight, easy-to-read history without extra merge commits.

```bash
# Step 1: Update main first
git switch main
git pull

# Step 2: Switch to your private feature branch and replay it onto main
git switch feature/profile
git rebase main

# If a conflict happens during rebase:
# 1. Fix the conflicted file(s)
# 2. git add <file>
# 3. git rebase --continue   (or 'git rebase --abort' to cancel)
```

---

## 3. Undoing Commits: `reset` vs. `revert`
Use **`git reset`** only for local commits you haven't pushed yet. Use **`git revert`** for commits already pushed to a shared branch because it creates a new "undo" commit safely without rewriting shared history.

```bash
# Undo last commit, KEEP changes in Staging Area
git reset --soft HEAD~1

# Undo last commit, KEEP changes in Working Directory (unstaged)
git reset --mixed HEAD~1

# Undo last commit AND DELETE all changes permanently (DANGEROUS!)
git reset --hard HEAD~1

# Safe way to undo a pushed commit (creates a new reverse commit)
git revert <commit-hash>
```

---

## Quick Reference: Rebase, Stash & Reset

| Command | Effect | Safe on Shared Branches? |
| :--- | :--- | :--- |
| `git stash push -u -m "..."` | Temporarily hides uncommitted changes | Yes (local only) |
| `git stash pop` | Restores and deletes the latest stash | Yes (local only) |
| `git rebase main` | Replays current branch commits onto `main` | **No** (rewrites history) |
| `git reset --soft HEAD~1` | Undoes commit, keeps changes staged | **No** (rewrites history) |
| `git reset --hard HEAD~1` | Undoes commit and erases changes | **No** (destructive!) |
| `git revert <hash>` | Creates a new commit that undoes `<hash>` | **Yes** |

---

## Common Mistakes & Tips

> **Tip:** **Golden Rule of Rebasing:** Never rebase a branch that other teammates are also working on (like `main` or a shared `develop` branch). Only rebase your own local/personal feature branches.

> **Tip:** Before running `git reset --hard`, double-check `git status` and `git diff`—anything uncommitted will be permanently lost.

> **Tip:** If you pushed a rebased personal PR branch, you will need `git push --force-with-lease` (safer than `--force` because it checks you aren't overwriting someone else's commits).

---

## Mini Exercise
1. In your `git-practice` repo, edit `notes.txt` without committing it.
2. Run `git stash push -m "Halfway edit"` and check `git status` (your working tree is now clean!).
3. Run `git stash list`, then bring your edit back with `git stash pop`.
4. Commit the change, then practice `git reset --soft HEAD~1` to undo the commit while keeping your changes staged.
5. Re-commit it cleanly with `git commit -m "Practice reset and stash"`.
