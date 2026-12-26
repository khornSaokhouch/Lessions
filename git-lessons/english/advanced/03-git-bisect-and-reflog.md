# Advanced 03: Git Bisect & Reflog (Debugging & Recovery)

## In Simple Words
Imagine two real-world emergencies:
1. **A mysterious bug:** Your app worked last week, but today it's broken—and there are 100 commits in between. **`git bisect`** uses binary search to automatically pinpoint the exact commit that introduced the bug in just ~7 steps!
2. **An "oh no!" moment:** You ran `git reset --hard` or deleted a branch by mistake and think your commits are gone forever. **`git reflog`** is Git's safety net—it records every movement of `HEAD` on your machine so you can recover "lost" commits.

---

## 1. Finding a Bug Fast with `git bisect`
`git bisect` checks out the middle commit between a known **good** commit and a **bad** commit, asking you whether each one works or not.

```bash
# Step 1: Start bisect mode
git bisect start

# Step 2: Mark the current commit as broken (bad)
git bisect bad

# Step 3: Mark an older commit hash where you know it worked (good)
git bisect good a1b2c3d

# Git checks out a middle commit. Test your app, then tell Git:
git bisect good    # if it works here
# OR
git bisect bad     # if it's broken here

# Repeat until Git prints: "<hash> is the first bad commit"

# Step 4: Exit bisect mode and return to your branch
git bisect reset
```

---

## 2. Recovering "Lost" Commits with `git reflog`
Even after a `git reset --hard` or deleting a branch, Git keeps those commits around for ~30 days. `git reflog` shows the history of where `HEAD` pointed.

```bash
# View the reflog (shows recent HEAD positions with@{0}, @{1}, ...)
git reflog
# Example output:
# d4e5f6a HEAD@{0}: reset: moving to HEAD~2
# b2c3d4e HEAD@{1}: commit: Add payment integration   <-- "lost" commit!
# a1b2c3d HEAD@{2}: commit: Setup checkout page

# Recover the lost commit by creating a new branch at that hash
git switch -c recovered-work b2c3d4e

# OR reset your current branch back to that exact point
git reset --hard HEAD@{1}
```

---

## 3. Finding Who Changed a Line with `git blame`
When you see a confusing line of code and want to know *why* it was written that way, use `git blame` (or `git log -S`).

```bash
# Show who last modified each line of app.js and in which commit
git blame app.js

# Search commit history for when a specific function or text was added/removed
git log -S "calculateTax" --oneline
```

---

## Quick Reference: Recovery & Investigation Tools

| Command | Purpose |
| :--- | :--- |
| `git bisect start` | Begins binary search for a bug-introducing commit |
| `git bisect bad` / `good` | Marks current commit as broken or working |
| `git bisect reset` | Ends bisect and returns to your original branch |
| `git reflog` | Shows local history of `HEAD` movements (even resets) |
| `git blame <file>` | Shows commit hash and author for each line in `<file>` |
| `git log -S "<text>"` | Finds commits that added or removed `<text>` |

---

## Common Mistakes & Tips

> **Tip:** Don't panic if you accidentally run `git reset --hard` on committed work! As long as you committed it at least once, `git reflog` can almost always bring it back. (Note: **uncommitted** changes cannot be recovered by `reflog`.)

> **Tip:** Always run `git bisect reset` when you finish bisecting—otherwise you remain in a "detached HEAD" state.

> **Tip:** You can even automate `git bisect` with a test command using `git bisect run npm test` or `git bisect run flutter test`—Git will find the bad commit with zero manual steps!

---

## Mini Exercise
1. In your `git-practice` repo, make two quick commits on `main` (e.g., `"Temp commit 1"` and `"Temp commit 2"`).
2. Run `git reset --hard HEAD~2` to simulate accidentally wiping those two commits.
3. Run `git log --oneline` and confirm the two commits disappeared from normal history.
4. Now run `git reflog` and locate the hash of `"Temp commit 2"`.
5. Recover it by running `git reset --hard <hash-of-temp-commit-2>`, then verify with `git log --oneline` that both commits are back!
