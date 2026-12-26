# Beginner 01: Git Basics & Commits

## 1. What is Git?
**Git** is a version control system that tracks every change to your code—like a "save point" system in a video game.

## 2. First-Time Setup
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## 3. Core Daily Commands
```bash
git init                          # Start a Git repo in current folder
git status                        # Check changed/untracked files
git add .                         # Stage all changes
git commit -m "Add home page"     # Save a snapshot with a message
git log --oneline                 # View commit history
```

## Mini Exercise
Initialize a folder with `git init`, create `notes.txt`, stage it with `git add .`, and commit it.
