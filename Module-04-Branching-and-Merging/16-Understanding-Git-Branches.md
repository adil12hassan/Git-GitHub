# Lesson 16 — Understanding Git Branches

ARQYON Git & GitHub Academy | Module 04

## Learning objective
Explain branch pointers, HEAD and divergent history.

## Theory
A branch is a movable reference to a commit, not a separate copy of your project. Each commit records a snapshot and its parent(s). HEAD normally points to the currently checked-out branch; committing advances that branch alone. Branches make independent feature development inexpensive.

```text
A---B---C  main
     \---D  feature/login
```

Both branches share A and B. Changes in D do not appear in main until integrated. A detached HEAD points directly to a commit rather than a branch; create a branch before leaving valuable detached work.

## Guided practice
Create a disposable repository outside the academy repository. Use your configured Git identity from Module 01.

```powershell
mkdir git-branch-lab
cd git-branch-lab
git init -b main
Set-Content app.txt 'base'
git add app.txt
git commit -m "feat: initialize practice app"
git branch feature/login
git branch -v
git switch feature/login
Set-Content login.txt 'login feature'
git add login.txt
git commit -m "feat: add login"
git switch main
git log --all --graph --oneline --decorate
```

Expected: two branches, with feature/login one commit ahead of main. The login file is absent on main. Commit hashes vary.

`git branch -v` shows local branch tips; `git branch -a` includes remote-tracking references. `git symbolic-ref --short HEAD` identifies the current branch.

## Troubleshooting and best practices
If Git refuses to switch because local changes would be overwritten, commit or stash them first. Do not force checkout to bypass the warning. Keep branches focused on a single task.

## Exercise
Draw the commit graph, switch between both branches, and verify which files exist on each.

## Quiz
1. Does creating a branch duplicate all files?
2. What moves when you commit on a branch?

<details><summary>Answers</summary>

1. No; it creates a reference to a commit.
2. The current branch reference advances to the new commit.

</details>

## References
- [Pro Git: Git Branching](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
- [Git branch](https://git-scm.com/docs/git-branch)
- [Git merge](https://git-scm.com/docs/git-merge)
- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)

Previous: [Lesson 15](../Module-03-Repository-Management/15-Repository-Settings-Permissions-and-Visibility.md) | Next: [Lesson 17](./17-Creating-Switching-and-Deleting-Branches.md)
