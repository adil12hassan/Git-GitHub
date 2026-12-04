# Lesson 19 — Understanding and Resolving Merge Conflicts

ARQYON Git & GitHub Academy | Module 04

## Learning objective
Recognize, resolve, validate and abort conflicting merges.

## Theory
A conflict occurs when Git cannot automatically reconcile changes, for example when both branches modify the same line differently. Conflicts can also involve deletion, renaming or binary files. They are not necessarily bugs in Git.

## Guided practice
Continue on main in the disposable repository.

```powershell
git switch main
git switch -c feature/title
Set-Content app.txt 'HireFlow development'
git add app.txt
git commit -m "feat: change development title"
git switch main
Set-Content app.txt 'HireFlow production'
git add app.txt
git commit -m "feat: change production title"
git merge feature/title
git status
git diff --name-only --diff-filter=U
Get-Content app.txt
```

Expected: Git reports a content conflict. The file contains markers similar to:

```text
<<<<<<< HEAD
HireFlow production
=======
HireFlow development
>>>>>>> feature/title
```

HEAD represents the current branch in this merge. The other section represents the incoming branch. Decide on the correct combined behavior rather than blindly selecting one side.

```powershell
Set-Content app.txt 'HireFlow application'
git add app.txt
git diff --cached
git diff --check
git diff --cached --check
git commit -m "merge: resolve application title conflict"
git status
```

Expected: a clean working tree and a merge commit. In a real project, run the test suite before committing. VS Code's merge editor can help review both versions.

## Canceling a merge
Before committing the resolution, `git merge --abort` attempts to restore the pre-merge state. Starting clean makes recovery safer. Do not run abort after the merge has already been committed.

## Exercise
Repeat the conflict using a new branch and a different line. This time abort, verify the original state, then merge again and resolve.

## Quiz
1. Is removing conflict markers enough?
2. What marks a file as resolved?

<details><summary>Answers</summary>

1. No; verify the intended behavior and run tests.
2. Stage the resolved file with `git add` (or stage its intended deletion).

</details>

## References
- [Pro Git: Git Branching](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
- [Git branch](https://git-scm.com/docs/git-branch)
- [Git merge](https://git-scm.com/docs/git-merge)
- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)

Previous: [18](./18-Fast-Forward-and-Three-Way-Merging.md) | Next: [Lesson 20](./20-Branching-Strategies.md)
