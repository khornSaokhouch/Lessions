# Beginner 03: Git Diff & Status

## In Simple Words
Before you save a commit, it is smart to double-check what you actually changed—just like proofreading an email before hitting Send. `git status` tells you **which files** changed, while `git diff` shows you **line by line** what was added or removed.

In `git diff` output, lines starting with `+` (green) were **added**, and lines starting with `-` (red) were **removed**.

---

## 1. Checking File States with `git status`
`git status` is the safest command in Git—it never changes anything and always tells you what to do next.

```bash
# Full status output with helpful hints
git status

# Compact status output (great when many files changed)
git status -s
# Output meanings:
#  ?? = Untracked file (new file Git isn't tracking yet)
#  M  = Modified and staged
#   M = Modified but not staged yet
#  A  = Newly added to staging
```

---

## 2. Inspecting Line-by-Line Changes with `git diff`
`git diff` compares different states of your project so you can catch typos, debug logs, or accidental edits before committing.

```bash
# Compare Working Directory vs. Staging Area (unstaged changes)
git diff

# Compare Staging Area vs. Last Commit (what will be in your next commit)
git diff --staged

# Compare changes in a single specific file
git diff index.html

# Show only the names of changed files (no line details)
git diff --name-only
```

---

## 3. Undoing Unstaged Mistakes Safely
If `git diff` shows an accidental change you haven't committed yet, you can discard it cleanly.

```bash
# Discard unstaged changes in a single file (restores it to last commit)
git restore app.js

# Unstage a file without losing your edits in the file
git restore --staged app.js
```

---

## Quick Reference: Inspection Commands

| Command | Compares / Shows |
| :--- | :--- |
| `git status` | Summary of untracked, modified, and staged files |
| `git status -s` | Short two-column status view |
| `git diff` | Unstaged changes (Working Directory vs. Staging) |
| `git diff --staged` | Staged changes (Staging vs. Last Commit) |
| `git diff <commit1> <commit2>` | Differences between two specific commits |
| `git restore <file>` | Discards unstaged changes in `<file>` |
| `git restore --staged <file>` | Removes `<file>` from Staging Area, keeping edits |

---

## Common Mistakes & Tips

> **Tip:** Run `git diff --staged` right before `git commit`! Many developers accidentally commit `console.log()` or `print()` debug statements because they ran `git add .` without checking what was staged.

> **Tip:** If `git diff` opens a pager view (showing `:` at the bottom) and you want to exit, press the `q` key on your keyboard.

> **Tip:** Be careful with `git restore <file>`—it permanently discards your uncommitted edits in that file. Make sure you really want to throw them away!

---

## Mini Exercise
1. Open `notes.txt` in your `git-practice` repo and add two new lines, then delete one old line.
2. Run `git status -s` and observe the `M` indicator.
3. Run `git diff` to see the red `-` and green `+` lines.
4. Run `git add notes.txt`, then run `git diff` (notice it's empty now!) and `git diff --staged` (notice your changes appear here).
5. Commit your changes with `git commit -m "Practice inspecting diffs"`.
