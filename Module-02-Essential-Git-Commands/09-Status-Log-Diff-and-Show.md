# Lesson 09: Inspecting Status, Log, Diff and Show

> ARQYON Git & GitHub Academy | Module 02 — Essential Git Commands

## Learning objectives
Inspect repository state, compare snapshots and investigate historical changes.

## 1. Status and history
```powershell
git status
git status --short
git log --oneline -5
git log --graph --oneline --decorate --all
git log -- README.md
```
`status` describes current changes; `log` describes commit history. The graph displays branch relationships. `--` separates revision arguments from file paths.

## 2. Compare changes
In the lab repository, run:
```powershell
Add-Content feature.txt 'New requirement'
git diff
git add feature.txt
git diff
git diff --cached
git diff HEAD
```
Expected: the first diff displays the new line, the second is empty for feature.txt, and the last two display the staged addition.

| Command | Comparison |
|---|---|
| `git diff` | Index vs working tree |
| `git diff --cached` | HEAD vs index |
| `git diff HEAD` | HEAD vs working tree for tracked changes |
| `git diff HEAD~1 HEAD` | Previous commit vs latest commit |

The last command requires a parent commit. Untracked files do not appear in ordinary diff output.

## 3. Inspect a commit
```powershell
git show HEAD
git show --stat HEAD
git show HEAD:README.md
git commit -m "docs: record new requirement"
```
A patch uses `+` for added lines and `-` for removed lines. `git show HEAD:README.md` displays the committed file, not its current working copy.

## Troubleshooting and best practices
Press `q` to exit the Git pager, or use `git --no-pager log --oneline`. An empty diff does not necessarily mean a clean repository: changes may be staged or files untracked. Check status as well.

## Exercises
1. Find the commit that introduced feature.txt using `git log -- feature.txt`.
2. Inspect that commit using its hash with git show.
3. Demonstrate the difference between staged and unstaged diffs.

## Quiz
<details><summary>Which command shows commit history?</summary>git log.</details>
<details><summary>Which command compares the index against HEAD?</summary>git diff --cached.</details>

## References
- [git-status](https://git-scm.com/docs/git-status)
- [git-log](https://git-scm.com/docs/git-log)
- [git-diff](https://git-scm.com/docs/git-diff)
- [git-show](https://git-scm.com/docs/git-show)

---
[Previous lesson](08-Commits-and-Commit-Messages.md) | [Next lesson](10-Removing-Renaming-and-Ignoring-Files.md)
