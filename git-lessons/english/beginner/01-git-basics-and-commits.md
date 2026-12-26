# Beginner 01: Git Basics & Commits

## In Simple Words
**Git** is a version control system that records every change you make to your project over time—just like saving checkpoints in a video game. If you ever break something or want to see what changed yesterday, you can inspect or jump back to an earlier checkpoint (called a **commit**).

Git works locally on your computer, so you don't even need an internet connection to track your work.

---

## 1. First-Time Git Setup
Before making your first commit, tell Git who you are so every checkpoint has your name and email attached to it.

```bash
# Set your name (used in commit history)
git config --global user.name "Your Name"

# Set your email (use the same email as your GitHub account)
git config --global user.email "you@example.com"

# Optional: set the default branch name to 'main'
git config --global init.defaultBranch main

# Verify your configuration
git config --list
```

---

## 2. Creating a Repository & Making Your First Commit
Git uses a **three-step workflow**: edit files in your **Working Directory**, stage them with `git add` into the **Staging Area**, and save a snapshot with `git commit`.

```bash
# Step 1: Create a project folder and move into it
mkdir my-project
cd my-project

# Step 2: Initialize a new Git repository (creates a hidden .git folder)
git init

# Step 3: Create a file and check what Git sees
echo "# My Project" > README.md
git status                        # Shows README.md as "Untracked"

# Step 4: Stage the file (prepare it for the snapshot)
git add README.md                 # Or use 'git add .' to stage everything

# Step 5: Save the snapshot with a clear message
git commit -m "Add project README"
```

---

## 3. Viewing Your Commit History
Once you have a few commits, you can inspect the timeline of your project.

```bash
# Show compact one-line history of commits
git log --oneline

# Show detailed history (author, date, full message)
git log

# Show the last 3 commits with file statistics
git log -n 3 --stat
```

---

## Quick Reference: Core Git Concepts & Commands

| Command / Concept | What It Does |
| :--- | :--- |
| `git init` | Turns the current folder into a Git repository |
| `git status` | Shows modified, staged, and untracked files |
| `git add <file>` / `git add .` | Moves changes into the Staging Area |
| `git commit -m "message"` | Saves staged changes as a permanent snapshot |
| `git log --oneline` | Lists commits in a short, readable format |
| **Working Directory** | Your actual project files on disk |
| **Staging Area** | The waiting room for changes going into the next commit |

---

## Common Mistakes & Tips

> **Tip:** Write commit messages in the **imperative mood** (e.g., `"Add login form"` instead of `"Added login form"` or `"fixes"`). A good commit message completes the sentence: *"If applied, this commit will..."*

> **Tip:** Don't wait until the end of the day to commit. Make small, focused commits—one logical change per commit—so it is easy to understand and undo if needed.

> **Tip:** If you forget to run `git add` before `git commit`, Git will tell you `"nothing added to commit"`. Always check `git status` if you are unsure!

---

## Mini Exercise
1. Create a new folder called `git-practice` and `cd` into it.
2. Run `git init` to initialize Git.
3. Create a file named `notes.txt` with one line of text inside it.
4. Run `git status` to see that `notes.txt` is untracked.
5. Stage it with `git add notes.txt` and commit it with `git commit -m "Add initial notes"`.
6. Add a second line to `notes.txt`, then stage and commit it with `"Update notes with second line"`.
7. Run `git log --oneline` to verify both commits appear in your history.
