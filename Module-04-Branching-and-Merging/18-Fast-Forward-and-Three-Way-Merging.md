# Lesson 18 — Fast-Forward and Three-Way Merging

ARQYON Git & GitHub Academy | Module 04

## Learning objective
Integrate branches and distinguish merge types.

## Theory
A merge integrates another branch into the current branch. When the current tip is an ancestor of the incoming tip, Git can fast-forward the current reference without a merge commit. When both branches have diverged, Git uses their common ancestor and both tips for a three-way merge, normally creating a commit with two parents.

## Guided practice
Continue from Lesson 17. The two feature branches modify different files.

```powershell
git switch main
git merge --ff-only feature/login
git log --oneline --graph --all
git merge --no-edit feature/user-profile
git log --oneline --graph --all --decorate
git status
```

Expected: the first merge fast-forwards; the second creates a merge commit. Both login.txt and profile.txt now exist on main.

```text
      D---------M  main
     /         /
A---B---------E
```

M has parents D and E. The common ancestor is B.

| Option | Meaning |
|---|---|
| `--ff-only` | Refuse if fast-forward is impossible |
| `--no-ff` | Create a merge commit when integrating new commits, even if fast-forward is possible |
| `--squash` | Stage combined changes without recording merge ancestry; commit separately |
| `--abort` | Attempt to cancel an in-progress conflicted merge |

## Troubleshooting and best practices
Start with a clean working tree. If `--ff-only` fails, inspect the graph instead of forcing changes. Test the integrated code before publishing. A squash merge does not make the source commits ancestors of the target branch.

## Exercise
Create a docs branch, commit a new file, then merge it into main with `--no-ff`. Inspect the resulting parents with `git show --no-patch --pretty=raw HEAD`.

## Quiz
1. Does fast-forward create a merge commit?
2. How many parents does an ordinary three-way merge commit have?

<details><summary>Answers</summary>

1. No.
2. Two.

</details>

## References
- [Pro Git: Git Branching](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
- [Git branch](https://git-scm.com/docs/git-branch)
- [Git merge](https://git-scm.com/docs/git-merge)
- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)

Previous: [17](./17-Creating-Switching-and-Deleting-Branches.md) | Next: [Lesson 19](./19-Resolving-Merge-Conflicts.md)
