# Git & GitHub Homework (10 Problems)

Practice what you learned across all **10 lessons**! Complete each problem in order. Check your work against [ANSWERS.md](./ANSWERS.md) when finished.

---

## Beginner (4 Problems)

### Problem 1: Git Basics & Commits (Lesson: Beginner 01)
Create a new local Git repository and record your first two commits:
1. Create a folder named `git-practice` and initialize a Git repository inside it with `main` as the default branch.
2. Configure your local `user.name` and `user.email`.
3. Create `index.html` with a simple `<h1>Hello Git</h1>` heading, stage it, and commit it with the message `"Initial commit: add index.html"`.
4. Add a `README.md` file with `# Git Practice`, stage it, and commit it with `"Add README.md"`.

**Expected Output:**
- Running `git log --oneline` shows 2 commits on branch `main`.

---

### Problem 2: GitHub, Push & Pull (Lesson: Beginner 02)
Connect your local `git-practice` repository to a remote repository and sync changes:
1. Add a remote named `origin` pointing to `https://github.com/your-username/git-practice.git`.
2. Verify the remote URL was added.
3. Push your `main` branch to `origin` and set upstream tracking (`-u`).
4. Pull the latest changes from `origin main` to confirm your local repo is up to date.

**Expected Output:**
- `git remote -v` displays `origin` for both `(fetch)` and `(push)`.
- `git push -u origin main` uploads your commits and sets tracking, and `git pull` reports `Already up to date.`.

---

### Problem 3: Inspecting Changes with `git status` & `git diff` (Lesson: Beginner 03)
Practice inspecting unstaged and staged changes before committing:
1. Modify `index.html` by adding `<p>Learning Git diff</p>` (do **not** stage it yet).
2. Run a compact status check (`git status -s`) and view the unstaged line-by-line diff.
3. Stage `index.html` with `git add index.html`.
4. Run the command to view the **staged** diff (changes ready to be committed).
5. Commit the change with `"Add paragraph to index.html"`.

**Expected Output:**
- `git status -s` shows ` M index.html` before staging and `M  index.html` after staging.
- `git diff` shows `+ <p>Learning Git diff</p>` before staging, and `git diff --staged` shows it after staging.

---

### Problem 4: `.gitignore` & Keeping a Clean Repo (Lesson: Beginner 04)
Prevent unwanted files from being tracked by Git:
1. Create a `.gitignore` file in the project root that ignores:
   - `.DS_Store`
   - `.env` and `.env.local`
   - `node_modules/` and `dist/`
   - All `*.log` files
2. Create dummy files `.env`, `debug.log`, and `node_modules/test.js`.
3. Run `git status` to verify that `.gitignore` is untracked while `.env`, `debug.log`, and `node_modules/` are completely ignored.
4. Stage and commit `.gitignore` with `"Add .gitignore"`.

**Expected Output:**
- `git status` lists only `.gitignore` as untracked (none of `.env`, `debug.log`, or `node_modules/` appear).

---

## Intermediate (3 Problems)

### Problem 5: Branches & Merging (Lesson: Intermediate 01)
Build a new feature on an isolated branch and merge it back into `main`:
1. Create and switch to a new branch named `feature/about-page`.
2. Create `about.html` with `<h1>About Us</h1>`, stage it, and commit it with `"Add about page"`.
3. Switch back to `main` and merge `feature/about-page` into `main`.
4. Delete the merged `feature/about-page` branch locally.

**Expected Output:**
- `about.html` exists on `main`.
- `git branch` shows only `* main`.

---

### Problem 6: Pull Requests & Merge Conflicts (Lesson: Intermediate 02)
Simulate and resolve a merge conflict between two branches:
1. Ensure `index.html` has a line `<h1>Welcome</h1>` committed on `main`.
2. Create a branch `feature/title-a`, change that line to `<h1>Welcome to App A</h1>`, and commit it.
3. Switch back to `main`, create a branch `feature/title-b`, change the same line to `<h1>Welcome to App B</h1>`, and commit it.
4. Switch to `main`, merge `feature/title-a` (fast-forward), then merge `feature/title-b` to trigger a conflict.
5. Resolve the conflict in `index.html` by keeping `<h1>Welcome to App A & B</h1>`, remove all conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`), stage `index.html`, and complete the merge commit.

**Expected Output:**
- `git status` shows a clean working tree with no unmerged paths.
- `index.html` contains `<h1>Welcome to App A & B</h1>` and no conflict markers.

---

### Problem 7: Tags & Releases (Lesson: Intermediate 03)
Mark a release version using an annotated Git tag:
1. Create an annotated tag named `v1.0.0` on the current commit with the message `"First public release"`.
2. List all tags and inspect the details of `v1.0.0`.
3. Push the `v1.0.0` tag to `origin`.

**Expected Output:**
- `git tag` outputs `v1.0.0`.
- `git show v1.0.0` displays the tagger, date, message `"First public release"`, and the tagged commit.

---

## Advanced (3 Problems)

### Problem 8: Rebase, Stash & Reset (Lesson: Advanced 01)
Temporarily save unfinished work, switch context, and restore it:
1. On a feature branch, modify `README.md` by adding `Work in progress...` without committing.
2. Stash the uncommitted work with a descriptive message `"WIP: update README"`.
3. Verify `git status` is clean, then list your stashes.
4. Restore the stashed changes and remove them from the stash list in a single command.
5. Also write the command to undo the last commit while keeping its changes staged (`--soft`).

**Expected Output:**
- `git stash list` shows `stash@{0}: On ...: WIP: update README` before popping.
- After `git stash pop`, `README.md` contains `Work in progress...` again and the stash list is empty.

---

### Problem 9: Team Workflow & Best Practices (Lesson: Advanced 02)
Follow the standard GitHub Flow cycle using Conventional Commits:
1. Sync your local `main` branch with `origin/main`.
2. Create a short-lived branch `feat/user-avatar`.
3. Create `avatar.js` with `export const avatar = "default.png";`, stage it, and commit using Conventional Commits format (`feat: ...`).
4. Push `feat/user-avatar` to `origin`.
5. After the PR is merged on GitHub, show the cleanup commands to update `main` and delete the local feature branch.

**Expected Output:**
- Commit history includes `feat: add default user avatar`.
- Local `main` is up to date and `feat/user-avatar` is deleted after merge.

---

### Problem 10: `git bisect` & `git reflog` (Lesson: Advanced 03)
Use Git's debugging and recovery tools:
1. **Part A (`git bisect`):** Given a repo where the current commit (`HEAD`) is broken and an older commit `a1b2c3d` worked, write the exact sequence of commands to start bisecting, mark `HEAD` as bad, mark `a1b2c3d` as good, mark a tested middle commit as good, and exit bisect mode once the bad commit is found.
2. **Part B (`git reflog`):** Suppose you accidentally ran `git reset --hard HEAD~2` and lost two commits. Write the commands to inspect the reflog and recover the lost state back to your branch.

**Expected Output:**
- Bisect exits cleanly back to the original branch (`git bisect reset`).
- `git reflog` reveals the previous `HEAD@{n}` hash before the reset, and `git reset --hard <hash>` restores the lost commits.
