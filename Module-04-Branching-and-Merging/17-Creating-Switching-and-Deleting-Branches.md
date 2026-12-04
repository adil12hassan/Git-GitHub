# Lesson 17 — Creating, Switching and Deleting Branches

ARQYON Git & GitHub Academy | Module 04

## Learning objective
Create, rename, inspect and safely remove branches.

## Theory
`git branch name` creates a branch without switching. `git switch -c name` creates and switches in one operation. `git switch name` changes the checked-out branch and updates the working tree and index where safe.

## Guided practice
Continue in git-branch-lab from Lesson 16, on main.

```powershell
git switch main
git switch -c feature/profile
Set-Content profile.txt 'profile feature'
git add profile.txt
git commit -m "feat: add profile"
git branch -m feature/user-profile
git switch main
git branch --list
git branch --no-merged main
git branch scratch
git branch -d scratch
```

Expected: feature/login and feature/user-profile are not merged into main. The scratch branch is safely deleted because it points to main.

| Command | Purpose |
|---|---|
| `git switch -` | Return to previous branch |
| `git branch -m new-name` | Rename current branch |
| `git branch -d name` | Delete a merged branch (relative to upstream or HEAD) |
| `git branch -D name` | Force deletion; can lose easy access to commits |
| `git push -u origin feature/name` | Publish and configure upstream |
| `git push origin --delete feature/name` | Delete a remote branch |

The remote commands require a configured remote and permission. Local deletion does not delete a remote branch. `git fetch --prune` removes stale remote-tracking references, not local branches.

## Troubleshooting and best practices
You cannot delete the branch currently checked out. Switch away first. If safe deletion refuses, inspect `git log main..feature/user-profile` before deciding what to do. Do not force-delete unmerged work during this course.

## Exercise
Create a branch named docs/readme, rename it to docs/guide, switch to main and delete it safely without adding commits.

## Quiz
1. Does `git branch test` switch branches?
2. Does deleting a local branch delete its remote counterpart?

<details><summary>Answers</summary>

1. No.
2. No.

</details>

## References
- [Pro Git: Git Branching](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
- [Git branch](https://git-scm.com/docs/git-branch)
- [Git merge](https://git-scm.com/docs/git-merge)
- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)

Previous: [16](./16-Understanding-Git-Branches.md) | Next: [Lesson 18](./18-Fast-Forward-and-Three-Way-Merging.md)
