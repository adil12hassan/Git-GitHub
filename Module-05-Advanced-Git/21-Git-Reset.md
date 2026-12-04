# Lesson 21 — Git reset: soft, mixed and hard

ARQYON Git & GitHub Academy | Module 05

## Learning objective
Understand how reset moves a branch and optionally changes the index and working tree.

## Theory
Reset changes local history when given a commit. HEAD normally follows the current branch. The index is the proposed next snapshot; the working tree is your editable files.

| Mode | Branch moves | Index updated | Working tree updated |
|---|---|---|---|
| `--soft` | Yes | No | No |
| `--mixed` (default) | Yes | Yes | No |
| `--hard` | Yes | Yes | Yes |

A path-based reset such as `git reset HEAD -- notes.txt` only updates the index, not the branch. Hard reset discards tracked changes and can remove untracked paths obstructing checkout. A backup branch preserves commits, not uncommitted edits.

## Practice setup
```powershell
# Run from a scratch directory, not an existing project.
mkdir git-lab-21
cd git-lab-21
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
git branch backup-before-reset
git reset --soft HEAD~1
git status --short
git reset --mixed HEAD
git status --short
git reset --hard backup-before-reset
git log --oneline -2
```

### Expected result
After soft reset, notes.txt is staged; after mixed reset it is modified but unstaged. The final hard reset restores the backup commit.

## Troubleshooting and safety
Never use hard reset on valuable uncommitted work. Inspect status and save changes first. Do not reset published history to undo a shared commit.

## Independent exercise
Repeat the exercise using a new commit. Predict the index and working tree state before each command.

## Knowledge check
Which mode preserves the index?

<details>
<summary>Answer</summary>

Soft reset.

</details>

## References
- [Official Git manual](https://git-scm.com/docs/git-reset)
- [Pro Git](https://git-scm.com/book/en/v2)

---
Previous: [Branching strategies](../Module-04-Branching-and-Merging/20-Branching-Strategies.md) | Next: [Git revert and restore](22-Git-Revert-and-Restore.md)
