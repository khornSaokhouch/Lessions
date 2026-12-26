# Intermediate 03: Tags & Releases

## In Simple Words
A **Git tag** is like a permanent bookmark on a specific commit—most commonly used to mark software version numbers like `v1.0.0` or `v2.1.3`. Unlike a branch, a tag **never moves** forward when you make new commits.

On GitHub, you can turn a tag into a **Release**, complete with release notes and downloadable binaries (like `.apk`, `.zip`, or installers).

---

## 1. Creating Lightweight vs. Annotated Tags
There are two kinds of tags: **lightweight** (just a name) and **annotated** (recommended for releases because it stores the tagger's name, date, and a message).

```bash
# Create an annotated tag on the current commit (Recommended)
git tag -a v1.0.0 -m "First public release"

# Create a lightweight tag (quick local bookmark)
git tag v1.0.0-draft

# Tag an older commit using its commit hash
git tag -a v0.9.0 a1b2c3d -m "Beta release"
```

---

## 2. Viewing & Pushing Tags to GitHub
By default, `git push` does **not** upload tags to GitHub. You must push them explicitly.

```bash
# List all tags
git tag

# Filter tags by pattern
git tag -l "v1.*"

# Inspect details of an annotated tag
git show v1.0.0

# Push a single tag to GitHub
git push origin v1.0.0

# Push all local tags at once
git push --tags
```

---

## 3. Deleting a Tag (Local & Remote)
If you tagged the wrong commit, you can delete the tag and recreate it.

```bash
# Delete a tag locally
git tag -d v1.0.0

# Delete a tag from GitHub
git push origin --delete v1.0.0
```

---

## Quick Reference: Semantic Versioning (`MAJOR.MINOR.PATCH`)

| Version Part | When to Increment | Example |
| :--- | :--- | :--- |
| **MAJOR** (`1.0.0` → `2.0.0`) | Breaking changes that are incompatible with older versions | Redesigning API endpoints |
| **MINOR** (`1.0.0` → `1.1.0`) | New features added in a backwards-compatible way | Adding dark mode |
| **PATCH** (`1.0.0` → `1.0.1`) | Backwards-compatible bug fixes | Fixing a login typo |

---

## Common Mistakes & Tips

> **Tip:** Always use **annotated tags** (`git tag -a`) for official releases. Many CI/CD tools and package managers rely on the metadata inside annotated tags.

> **Tip:** Once a tag like `v1.0.0` is pushed and users have downloaded it, avoid deleting and reusing the same version number—create `v1.0.1` instead so nobody gets confused by mismatched code.

> **Tip:** After pushing a tag to GitHub, go to your repo's **Releases** tab and click **"Draft a new release"** to attach release notes and build files.

---

## Mini Exercise
1. In your `git-practice` repo, run `git log --oneline` to view your commits.
2. Create an annotated tag on your latest commit: `git tag -a v1.0.0 -m "Initial practice release"`.
3. Run `git tag` and `git show v1.0.0` to inspect the tag details.
4. Push the tag to GitHub with `git push origin v1.0.0`.
5. Check the **Tags / Releases** section of your GitHub repository in the browser.
