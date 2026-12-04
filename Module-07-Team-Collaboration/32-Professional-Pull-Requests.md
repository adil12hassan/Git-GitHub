# Lesson 32: Professional Pull Requests

> ARQYON Git & GitHub Academy | Module 07

## Learning objectives
Create a focused PR; select base and head; communicate testing and risk.

## Theory
A pull request (PR) proposes integrating changes from a head branch into a base branch. It provides a place for discussion, automated checks and review. Opening a PR does not merge it.

## Guided practice
In a disposable repository with a configured origin and an existing main branch:

```powershell
git switch main
git pull --ff-only
git switch -c docs/setup-guide
Add-Content README.md 'Run the tests before submitting changes.'
git add README.md
git diff --cached
git commit -m "docs: clarify testing instructions"
git push -u origin docs/setup-guide
```

On GitHub open **Pull requests > New pull request**. Select main as base and docs/setup-guide as compare. For a fork, use the original repository as base and your fork as head. Review Files changed before submitting. Use a draft PR when work is incomplete.

## Example PR description
```markdown
## Summary
Clarifies the setup guide.
## Testing
- Reviewed rendered Markdown.
## Risk
Documentation only; no runtime changes.
## Related issue
Closes #12
```
Only include an issue number that exists. Closing keywords generally close linked issues when merged into the default branch. Report actual tests, not invented results.

## Merge choices
Merge commit preserves branch history; squash merge combines changes into one commit; rebase merge reapplies commits without a merge commit. Follow repository policy. After merge, switch to main and pull before starting another task.

## Exercise
Open a draft PR, mark it ready, and inspect its diff and checks. Add another commit to the same branch and observe the PR update.

## Troubleshooting
If no changes appear, verify base/head and `git log origin/main..HEAD`. If checks fail, inspect logs rather than bypassing them.

## Quiz
1. Which branch receives changes? Base.
2. Does a new push update an open PR? Yes, when pushed to its head branch.
3. When is a draft useful? Before work is ready for formal review.

## Official reference
- [GitHub documentation](https://docs.github.com/en/pull-requests)

---
Previous: [Forking Repositories](31-Forking-Repositories.md) | Next: [Code Reviews](33-Code-Reviews.md)
