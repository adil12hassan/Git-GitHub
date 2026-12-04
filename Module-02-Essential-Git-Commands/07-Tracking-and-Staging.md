# Lesson 07: Tracking and Staging Files

> ARQYON Git & GitHub Academy | Module 02 — Essential Git Commands

## Learning objectives
Stage selected changes, inspect the index and distinguish staging from committing.

## 1. The staging area
`git add` copies the current content of selected files into the index, which defines the next commit. Editing a file again does not automatically update its staged content.

Run inside `git-commands-lab` from Lesson 06.

```powershell
Set-Content -Encoding ascii app.txt 'Version 1'
Set-Content -Encoding ascii notes.txt 'Draft notes'
git status --short
git add app.txt
git diff --cached
Add-Content app.txt 'Version 2'
git status --short
git diff
```
Expected: `AM app.txt` and `?? notes.txt`. The first line of app.txt is staged; the second is not.

```powershell
git add app.txt
git commit -m "feat: add sample application"
git add notes.txt
git restore --staged notes.txt
git status --short
```
Expected: notes.txt is untracked again; its content remains on disk.

## 2. Selecting changes
| Command | Effect |
|---|---|
| `git add app.txt` | Stage one file |
| `git add .` | Stage changes under current directory |
| `git add -A` | Stage additions, modifications and deletions across the repository |
| `git add -u` | Stage modifications and deletions of tracked files |
| `git add -p` | Interactively select change hunks in tracked files |
| `git restore --staged <file>` | Unstage without discarding working changes (requires HEAD) |

Try `git add -p` after editing a tracked file. Enter `y` to stage a hunk, `n` to skip it, or `q` to quit.

## Troubleshooting and best practices
Review `git diff --cached` before committing. Do not blindly stage credentials, build output or unrelated edits. An ignored file is normally skipped; inspect ignore rules instead of forcing it into Git.

## Exercises
1. Modify app.txt and stage only that file.
2. Inspect both staged and unstaged changes.
3. Unstage app.txt and verify that its edits remain; then stage and commit it.

## Quiz
<details><summary>Does git add create a commit?</summary>No, it updates the index.</details>
<details><summary>How do you inspect staged changes?</summary>git diff --cached.</details>

## References
- [git-add](https://git-scm.com/docs/git-add)
- [git-restore](https://git-scm.com/docs/git-restore)

---
[Previous lesson](06-Initializing-and-Cloning.md) | [Next lesson](08-Commits-and-Commit-Messages.md)
