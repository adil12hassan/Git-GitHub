# Lesson 22 — Git revert and restore

ARQYON Git & GitHub Academy | Module 05

## Learning objective
Undo published commits safely and restore selected file versions.

## Theory
Revert creates a new commit applying the inverse of an earlier commit. It preserves history and is normally appropriate for shared branches. Restore changes files in the working tree or index without moving the branch.

`git restore --staged notes.txt` unstages a file while retaining edits. `git restore notes.txt` replaces working-tree contents with the index version. `git restore --source=HEAD~1 -- notes.txt` copies an older committed version into the working tree. Review diffs before discarding changes. Reverting a merge requires choosing a mainline parent with `-m`; do not guess that parent.

## Practice setup
```powershell
# Run from a scratch directory, not an existing project.
mkdir git-lab-22
cd git-lab-22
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
git revert --no-edit HEAD
git log --oneline -3
Add-Content notes.txt 'temporary edit'
git add notes.txt
git restore --staged notes.txt
git diff
git restore notes.txt
git status --short
```

### Expected result
The revert adds a third commit; the temporary edit is unstaged and then discarded. Status is clean.

## Troubleshooting and safety
If revert conflicts, resolve files, stage them and run `git revert --continue`, or cancel with `git revert --abort`.

## Independent exercise
Restore notes.txt from HEAD~1, inspect the diff, then commit the restored version.

## Knowledge check
Does revert erase the original commit?

<details>
<summary>Answer</summary>

No. It adds an inverse commit.

</details>

## References
- [Official Git manual](https://git-scm.com/docs/git-revert)
- [Pro Git](https://git-scm.com/book/en/v2)

---
Previous: [Git reset: soft, mixed and hard](21-Git-Reset.md) | Next: [Git stash](23-Git-Stash.md)
