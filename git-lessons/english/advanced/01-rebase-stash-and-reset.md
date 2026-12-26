# Advanced 01: Stash, Reset & Rebase

## 1. `git stash` (Save Work Temporarily)
Need to switch branches urgently without committing half-finished work?
```bash
git stash          # Save uncommitted changes temporarily
git stash pop      # Bring them back later
```

## 2. Undoing Mistakes (`git reset`)
```bash
git restore file.txt       # Discard unsaved changes in one file
git reset --soft HEAD~1    # Undo last commit, keep changes staged
git reset --hard HEAD~1    # Undo last commit AND delete changes (careful!)
```

## 3. `git rebase`
Moves your feature commits cleanly on top of the latest `main`:
```bash
git switch feature/login
git rebase main
```
