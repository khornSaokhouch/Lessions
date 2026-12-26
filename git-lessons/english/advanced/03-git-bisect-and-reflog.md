# Advanced 03: Recovery (`git reflog`) & Bug Hunting (`git bisect`)

## 1. Recover Lost Commits with `git reflog`
Even after `git reset --hard`, Git remembers your recent positions for 30+ days:
```bash
git reflog
git checkout <commit-hash>
```

## 2. Find Which Commit Broke Something (`git bisect`)
```bash
git bisect start
git bisect bad                 # Current commit is broken
git bisect good v1.0.0         # This older tag worked
# Git checks out the middle commit; test it and run `git bisect good` or `git bisect bad`
git bisect reset               # Exit when done
```
