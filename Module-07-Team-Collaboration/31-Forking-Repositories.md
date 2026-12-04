# Lesson 31: Forking Repositories

> ARQYON Git & GitHub Academy | Module 07

## Learning objectives
Distinguish forks from clones; configure upstream; synchronize a contribution branch.

## Theory
A fork is a separate GitHub repository linked to an original repository. A clone is a local copy. Forks are useful when you cannot push to the original. The remote `origin` normally points to your fork, while `upstream` points to the original. Neither name has special meaning to Git.

## Guided practice
Choose a disposable repository owned by a collaborator who permits forking. On GitHub select **Fork**, then clone your fork. Replace OWNER and REPO below with actual values.

```powershell
git clone https://github.com/YOUR-USER/REPO.git
cd REPO
git remote add upstream https://github.com/OWNER/REPO.git
git remote -v
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main
git switch -c docs/improve-guide
```

Assume both repositories use `main`; inspect `git branch -a` otherwise. The fast-forward-only merge refuses divergent history rather than silently creating a merge commit. If it fails, inspect `git log --all --graph --oneline` and reconcile changes deliberately. Keep your fork's main branch free of contribution-specific commits.

## Exercise
Edit a documentation file, commit it and push your feature branch with `git push -u origin docs/improve-guide`. Confirm the branch appears in your fork. Explain which remote receives your push.

## Troubleshooting
If upstream already exists, inspect `git remote -v` before changing it. If forking is disabled, ask the owner for an approved contribution workflow. A private fork is subject to the original repository's access policies.

## Quiz
1. Does cloning create a GitHub fork? No; it creates a local copy.
2. Does fetch change your working files? Normally no; it updates remote-tracking references.
3. Why keep main clean? To simplify synchronization with upstream.

## Official reference
- [GitHub documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks)

---
Previous: Module 06 — Git Bisect | Next: [Professional Pull Requests](32-Professional-Pull-Requests.md)
