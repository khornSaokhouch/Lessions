# Beginner 02: GitHub, Push & Pull

## In Simple Words
While **Git** lives on your computer, **GitHub** is a website that hosts your Git repositories in the cloud. Think of Git as your local notebook and GitHub as Google Drive for your code: it backs up your work, lets you access it from any computer, and makes it easy to collaborate with teammates.

Connecting your local repository to GitHub lets you **push** (upload) your commits and **pull** (download) changes made by others.

---

## 1. Connecting a Local Repo to GitHub
First, create an empty repository on GitHub (without a README), then link your local project to it using `git remote add`.

```bash
# Link your local repo to the remote GitHub repository (named 'origin')
git remote add origin https://github.com/username/my-project.git

# Verify the remote URL was added
git remote -v

# Rename your current branch to 'main' (if it isn't already)
git branch -M main

# Push your commits to GitHub and set 'origin main' as the default upstream
git push -u origin main
```

---

## 2. Daily Sync: Push & Pull
Once `origin main` is linked with `-u`, your daily workflow is much shorter.

```bash
# Before starting work, download the latest changes from GitHub
git pull

# Make changes locally, stage, and commit them
git add .
git commit -m "Update homepage layout"

# Upload your new commits to GitHub
git push
```

---

## 3. Cloning an Existing Repository
If a project already exists on GitHub, you don't run `git init`—instead, you **clone** it, which downloads the entire project and automatically sets up `origin`.

```bash
# Download a repository from GitHub into a new folder
git clone https://github.com/username/awesome-app.git

# Move into the cloned folder
cd awesome-app

# Check that the remote 'origin' is already configured
git remote -v
```

---

## Quick Reference: Remote Commands

| Command | Purpose |
| :--- | :--- |
| `git remote add origin <url>` | Connects your local repo to a GitHub URL |
| `git remote -v` | Lists all configured remote URLs |
| `git push -u origin main` | First-time push that remembers `origin main` |
| `git push` | Uploads local commits to GitHub |
| `git pull` | Downloads and merges remote changes into your branch |
| `git clone <url>` | Copies an existing GitHub repo to your computer |

---

## Common Mistakes & Tips

> **Tip:** Always run `git pull` before you start coding and before you `git push` when working with others. Pushing without pulling first often causes a `"rejected - fetch first"` error if someone else pushed new commits.

> **Tip:** Never put passwords, API keys, or secret tokens in files you push to a public GitHub repo—anyone on the internet can read them, even if you delete them in a later commit!

> **Tip:** If HTTPS asks for a password on the command line, GitHub requires a **Personal Access Token (PAT)** instead of your account password—or you can configure **SSH keys** for passwordless pushes.

---

## Mini Exercise
1. Create a new **empty** repository on GitHub named `hello-git`.
2. In your local `git-practice` folder from Lesson 01, copy the HTTPS URL from GitHub and run `git remote add origin <URL>`.
3. Run `git branch -M main` and `git push -u origin main`.
4. Refresh your GitHub page in the browser and verify `notes.txt` is visible.
5. Edit `notes.txt` directly on GitHub, commit it on the website, then run `git pull` in your terminal to bring that change down to your computer.
