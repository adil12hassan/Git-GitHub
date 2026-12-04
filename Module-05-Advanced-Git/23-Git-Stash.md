# Lesson 23 — Git stash

ARQYON Git & GitHub Academy | Module 05

## Learning objective
Temporarily save unfinished work and resume it safely.

## Theory
Stash stores changes locally without creating a normal branch commit. By default it saves staged and unstaged tracked changes. Use `-u` to include untracked files; `-a` also includes ignored files and should be used cautiously. Stashes are not pushed to GitHub.

`apply` retains the stash; `pop` applies it and removes it on success. `--index` attempts to restore staging state too. `drop` deletes one stash; `clear` deletes all. Prefer apply and verify before dropping.

## Practice setup
```powershell
# Run from a scratch directory, not an existing project.
mkdir git-lab-23
cd git-lab-23
git init -b main
Set-Content notes.txt 'version one'
git add notes.txt
git commit -m 'docs: initial notes'
Add-Content notes.txt 'version two'
git commit -am 'docs: update notes'
```
Git must already have your name and email configured. Use a fresh directory for each lesson.

## Guided exercise
```powershell
Add-Content notes.txt 'unfinished feature'
Set-Content draft.txt 'draft'
git stash push -u -m 'feature draft'
git status --short
git stash list
git stash show -p 'stash@{0}'
git stash apply 'stash@{0}'
git status --short
git stash drop 'stash@{0}' 
```

### Expected result
Status is clean after stashing; notes.txt and draft.txt return after apply. The stash is removed only by the final drop.

## Troubleshooting and safety
Quote stash references in PowerShell. If applying causes conflicts, resolve them manually; there is no stash abort command. Keep the stash until verified.

## Independent exercise
Create two named stashes and restore the older one by its current index.

## Knowledge check
Which command restores changes without deleting the stash?

<details>
<summary>Answer</summary>

git stash apply.

</details>

## References
- [Official Git manual](https://git-scm.com/docs/git-stash)
- [Pro Git](https://git-scm.com/book/en/v2)

---
Previous: [Git revert and restore](22-Git-Revert-and-Restore.md) | Next: [Git rebase and interactive rebase](24-Git-Rebase-and-Interactive-Rebase.md)
