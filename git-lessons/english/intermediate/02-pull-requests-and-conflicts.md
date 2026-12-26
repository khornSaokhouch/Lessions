# Intermediate 02: Pull Requests & Merge Conflicts

## In Simple Words
A **Pull Request (PR)** is how teams propose, review, and discuss code changes on GitHub before merging a branch into `main`. Instead of merging directly on your own, you open a PR so teammates can read your diff, leave comments, and approve it.

Sometimes two branches edit the **same lines** of the same file. Git cannot guess which version is right, so it pauses and asks you to resolve a **merge conflict**.

---

## 1. The Pull Request (PR) Workflow
```bash
# Step 1: Ensure local main is up to date
git switch main
git pull

# Step 2: Create a feature branch and commit your work
git switch -c fix/button-color
# ... edit files ...
git add .
git commit -m "Change primary button color to blue"

# Step 3: Push your branch to GitHub
git push -u origin fix/button-color

# Step 4: On GitHub, click "Compare & pull request", write a summary,
#         request a reviewer, and click "Merge pull request" once approved.
```

---

## 2. Understanding & Resolving a Merge Conflict
When a conflict happens during `git merge` or `git pull`, Git marks the conflicting section inside the file using `<<<<<<<`, `=======`, and `>>>>>>>`.

```text
<<<<<<< HEAD
const buttonColor = "green";   // Your current branch's version
=======
const buttonColor = "blue";    // The incoming branch's version
>>>>>>> feature/new-theme
```

To resolve it:
1. Open the file and choose which code to keep (or combine both).
2. **Delete** the `<<<<<<<`, `=======`, and `>>>>>>>` marker lines completely.
3. Save the file, stage it, and finish the merge commit:

```bash
# Check which files have conflicts
git status

# After editing and saving the conflicted file(s):
git add app.js

# Complete the merge commit
git commit -m "Resolve buttonColor conflict in app.js"
```

---

## 3. Aborting a Conflicted Merge
If a merge goes wrong and you want to back out to how things were before the merge started:

```bash
# Cancel the merge and restore everything to pre-merge state
git merge --abort
```

---

## Quick Reference: PR & Conflict Markers

| Marker / Command | Meaning |
| :--- | :--- |
| `<<<<<<< HEAD` | Start of **your current branch's** changes |
| `=======` | Divider between the two conflicting versions |
| `>>>>>>> <branch>` | End of the **incoming branch's** changes |
| `git status` | Lists files marked as `both modified` |
| `git merge --abort` | Cancels an in-progress conflicted merge |
| **Draft PR** | A PR opened early for feedback, not ready to merge yet |

---

## Common Mistakes & Tips

> **Tip:** Never leave `<<<<<<<`, `=======`, or `>>>>>>>` markers in your code! Your program will crash with syntax errors. Use VS Code's built-in *"Accept Current"*, *"Accept Incoming"*, or *"Accept Both"* buttons to resolve cleanly.

> **Tip:** Keep Pull Requests small (under ~300 lines when possible). Small PRs get reviewed faster and catch more bugs than giant 2,000-line PRs.

> **Tip:** Pull `main` into your feature branch regularly (`git switch feature/x && git merge main`) so conflicts stay small and easy to fix.

---

## Mini Exercise
1. On `main`, create `greeting.txt` with `"Hello World"` and commit it.
2. Create branch `branch-a` (`git switch -c branch-a`), change `greeting.txt` to `"Hello from Branch A"`, and commit.
3. Switch back to `main`, create `branch-b` (`git switch -c branch-b`), change `greeting.txt` to `"Hello from Branch B"`, and commit.
4. Run `git merge branch-a` while on `branch-b`—Git will report a conflict in `greeting.txt`.
5. Open `greeting.txt`, remove the conflict markers, keep `"Hello from Branch A & B"`, save, run `git add greeting.txt`, and `git commit -m "Resolve greeting conflict"`.
