# Advanced 02: Team Workflow & Best Practices

## In Simple Words
When one person writes code, almost any Git habit works. When 5 or 50 people work on the same repository, you need agreed rules so nobody overwrites each other's work, `main` never breaks, and the commit history reads like a clear story.

Most modern teams use **GitHub Flow**: `main` is always deployable, every task gets a short-lived branch, and every change enters `main` via a reviewed Pull Request.

---

## 1. The Daily GitHub Flow Cycle
Follow this repeatable 5-step loop for every feature or bug fix.

```bash
# 1. Start from an up-to-date main branch
git switch main
git pull origin main

# 2. Create a descriptive, short-lived branch
git switch -c feat/user-profile-avatar

# 3. Make small, logical commits using Conventional Commits
git add src/avatar.js
git commit -m "feat: add avatar upload component"

# 4. Push and open a Pull Request on GitHub
git push -u origin feat/user-profile-avatar

# 5. After PR approval & merge, clean up locally
git switch main
git pull origin main
git branch -d feat/user-profile-avatar
```

---

## 2. Writing Conventional Commits
**Conventional Commits** give every commit a clear prefix so teammates (and automated changelog tools) immediately know what changed.

```bash
# Format: <type>(optional scope): <short description>

git commit -m "feat(auth): add Google sign-in button"
git commit -m "fix(cart): prevent negative item quantity"
git commit -m "docs: update API setup instructions"
git commit -m "refactor(api): extract token helper function"
git commit -m "test(auth): add unit tests for login"
```

---

## 3. Setting Up Branch Protection Rules (GitHub)
To prevent accidental pushes directly to `main`, teams enable **Branch Protection** in GitHub (`Settings → Branches → Add branch protection rule`):
- **Require a pull request before merging** (blocks direct `git push` to `main`).
- **Require approvals** (e.g., at least 1 teammate must review).
- **Require status checks to pass** (automated tests/linting must be green before merging).

---

## Quick Reference: Commit Types & Branch Prefixes

| Prefix / Type | When to Use | Example |
| :--- | :--- | :--- |
| `feat:` | A new user-facing feature | `feat: add dark mode toggle` |
| `fix:` | A bug fix | `fix: resolve crash on empty cart` |
| `docs:` | Documentation-only changes | `docs: add setup steps to README` |
| `refactor:` | Code cleanup with no behavior change | `refactor: simplify date formatter` |
| `test:` | Adding or updating tests | `test: add checkout validation tests` |
| `chore:` | Dependencies, build config, tooling | `chore: upgrade flutter_lints` |

---

## Common Mistakes & Tips

> **Tip:** Never commit directly to `main` in a team project—even for a "tiny one-line fix." Small typos have broken production builds! Always go through a branch + PR.

> **Tip:** Keep feature branches short-lived (1–3 days). Long-lived branches drift far away from `main` and cause painful merge conflicts.

> **Tip:** Write helpful Pull Request descriptions: explain **what** changed, **why** it changed, and **how** you tested it (include screenshots for UI changes!).

---

## Mini Exercise
1. In your `git-practice` repo, switch to `main` and run `git pull`.
2. Create a branch named `feat/team-checklist`.
3. Create a file `CHECKLIST.md` with 3 team rules (e.g., "Always pull before branching", "Use Conventional Commits", "Review PRs within 24h").
4. Commit it using a Conventional Commit message: `git commit -m "docs: add team git checklist"`.
5. Push the branch (`git push -u origin feat/team-checklist`), open a Pull Request on GitHub, merge it, then pull `main` locally and delete the branch.
