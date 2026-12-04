# Lesson 35: Collaborative Development Workflows

> ARQYON Git & GitHub Academy | Module 07

## Learning objectives
Coordinate issues, branches, reviews, integration and releases in a team.

## Theory
A reliable workflow makes changes small, traceable and reviewable. For a small team, GitHub Flow is a useful default: create an issue, branch from updated main, implement, test, open a PR, review, merge and synchronize. Larger teams may need release branches or trunk-based development with feature flags. Choose according to release cadence and risk.

## Module practical lab: simulate a development team
Use a disposable GitHub repository, not a production project. Invite a willing collaborator with appropriate access. Create two issues: improve setup documentation and add a troubleshooting guide. Assign one issue to each participant. Both start from updated main.

```powershell
git switch main
git pull --ff-only
git switch -c docs/setup
# Edit README.md in VS Code
git add README.md
git commit -m "docs: improve setup instructions"
git push -u origin docs/setup
```
The collaborator uses a different branch, such as docs/troubleshooting. Open separate PRs, link the corresponding issues, review each other's changes, and merge the first approved PR. Before merging the second, synchronize its branch if needed:

```powershell
git fetch origin
git switch docs/troubleshooting
git merge origin/main
# If conflicts occur, resolve them, stage the files and commit.
git push
```
Run these commands in the collaborator's clone or where that branch exists. If a merge conflict occurs, inspect `git status`; resolve and test, or use `git merge --abort` to cancel. Re-request review if necessary. After both PRs merge, update local main with `git pull --ff-only` and delete merged local branches with `git branch -d BRANCH` (squash merges may require manual verification before deletion).

## Acceptance criteria
- Two issues and two focused PRs exist.
- Each PR has a meaningful description and actual testing notes.
- Independent review is recorded when a collaborator is available.
- Both changes appear on main and the working tree is clean.
- Branch rules are tested if available.

If solo, simulate both branches and document the review steps; independent approval remains untested.

## Troubleshooting
Avoid overlapping edits where possible. Communicate breaking changes early. Never force-push a shared branch without explicit coordination. Revert a faulty merged PR through a new reviewed change rather than rewriting main.

## Quiz
1. Why use small PRs? Easier review and lower integration risk.
2. What should happen after main changes? Synchronize as needed and retest.
3. How should a faulty shared commit be undone? Prefer a revert commit.

## Official reference
- [GitHub documentation](https://docs.github.com/en/get-started/using-github/github-flow)

---
Previous: [Branch Protection, Rulesets and CODEOWNERS](34-Branch-Protection-and-CODEOWNERS.md) | Next: Module 08 — GitHub Project Management
