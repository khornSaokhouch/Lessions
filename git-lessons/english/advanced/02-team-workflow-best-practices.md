# Advanced 02: Team Workflow Best Practices

## 1. Write Clear Commit Messages
Use short, imperative messages:
- Good: `Add login form validation`
- Bad: `fix stuff` / `asdf`

## 2. Keep PRs Small & Focused
One feature or bug fix per branch/PR makes code review fast and safe.

## 3. Golden Rules
1. Never commit `.env` or API keys.
2. Always `git pull` before starting new work.
3. Never force-push (`git push --force`) to shared `main`.
