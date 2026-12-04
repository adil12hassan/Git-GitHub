# Lesson 06: Initializing and Cloning Repositories

> ARQYON Git & GitHub Academy | Module 02 — Essential Git Commands

## Learning objectives
Distinguish initialization from cloning, inspect repository roots and understand remote configuration.

## 1. Start a new repository
`git init` creates Git metadata in `.git`; it does not create a GitHub repository or commit files. `-b main` selects the initial branch name.

```powershell
mkdir git-commands-lab
cd git-commands-lab
git init -b main
git status
git rev-parse --show-toplevel
Set-Content -Encoding ascii README.md '# Git Commands Lab'
git add README.md
git commit -m "docs: initialize lab"
```
Expected: initially Git reports no commits; after the commit, the working tree is clean. Configure your identity as taught in Lesson 03 if Git requests it.

## 2. Clone an existing repository
A normal clone downloads repository history, configures a remote named `origin`, and checks out the default branch. It does not grant write access to the source.

```powershell
cd ..
git clone git-commands-lab git-commands-copy
cd git-commands-copy
git remote -v
git log --oneline
```
This local clone works without GitHub or network access. For a public remote example: `git clone https://github.com/octocat/Hello-World.git`.

| Command | Purpose |
|---|---|
| `git init` | Start tracking a directory |
| `git clone <url> <directory>` | Copy an existing repository into a new directory |
| `git remote -v` | Inspect configured remote URLs |
| `git rev-parse --show-toplevel` | Locate repository root |

## Troubleshooting and best practices
- Destination already exists: choose a new directory or an empty destination.
- Not a git repository: check `Get-Location` and enter the correct directory.
- Avoid accidentally initializing nested repositories or your entire home directory.
- Never embed access tokens in clone URLs.

## Exercises
1. Compare the log of the original repository and its clone.
2. Create a second empty repository and compare its remotes with the clone.
3. Return to `git-commands-lab` for the next lesson.

## Quiz
<details><summary>Does git init upload files to GitHub?</summary>No. It initializes local metadata.</details>
<details><summary>What is origin?</summary>The conventional remote name automatically configured by clone.</details>

## References
- [git-init](https://git-scm.com/docs/git-init)
- [git-clone](https://git-scm.com/docs/git-clone)

---
[Previous lesson](../Module-01-Git-Fundamentals/05-Git-Lifecycle.md) | [Next lesson](07-Tracking-and-Staging.md)
