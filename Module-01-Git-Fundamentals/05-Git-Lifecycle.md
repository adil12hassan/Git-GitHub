# Lesson 05: Git Lifecycle and File States

> ARQYON Git & GitHub Academy | Module 01 — Fundamentals

## Learning objectives
Recognize untracked, unmodified, modified, staged and ignored files; interpret short status output.

## 1. File lifecycle
A new file is untracked until added. After staging and committing it, the file is tracked and unmodified if its contents match the index and HEAD. Editing it makes it modified. Staging records its current contents in the index. A file may be both staged and modified if edited again after staging.

| Short status | Meaning |
|---|---|
| `??` | Untracked |
| ` M` | Unstaged modification |
| `M ` | Staged modification |
| `A ` | Staged addition |
| `MM` | Staged and unstaged modifications |
| ` D` | Unstaged deletion |
| `!!` | Ignored (when requested) |

A clean tracked file is normally omitted from status output.

## 2. Guided practice
```powershell
mkdir git-lifecycle-lab
cd git-lifecycle-lab
git init
Set-Content -Encoding utf8 main.txt 'Initial content'
git status --short
git add main.txt
git status --short
git commit -m "Add main file"
git status --short
Add-Content main.txt 'Second line'
git status --short
git add main.txt
git status --short
git commit -m "Update main file"
```
Expected sequence: `??`, `A `, no output, ` M`, `M `, then a clean state.

## 3. Ignoring files
```powershell
Set-Content -Encoding ascii .gitignore @('*.log', '.env', 'node_modules/')
Set-Content -Encoding utf8 debug.log 'Practice log'
git status --short --ignored
git add .gitignore
git commit -m "Add ignore rules"
```
Expect `!! debug.log`. Ignore rules apply to untracked files; adding a rule does not automatically untrack a previously committed file. Never use real secrets in this exercise. If a secret was committed, ignoring it later does not remove it from history; revoke or rotate it promptly.

## 4. Module practical lab
Create a fresh repository named `fundamentals-assessment`. Add a README and `.gitignore`, make three meaningful commits, demonstrate an unstaged and staged change, then finish with a clean working tree. Inspect `git log --oneline` and `git status`. Optionally push to a new private GitHub repository using Lesson 02.

## Exercises
1. Explain the difference between untracked and ignored files.
2. Demonstrate `MM` status and explain both columns.
3. Complete the module lab without using destructive commands.

## Quiz
1. What does `??` mean?
2. Does `.gitignore` remove already tracked files?
3. What does an empty `git status --short` normally indicate?

<details><summary>Answers</summary>
1. Untracked file. 2. No. 3. No reported tracked changes or nonignored untracked files.
</details>

## References
- [Pro Git book](https://git-scm.com/book/en/v2)
- [Git reference](https://git-scm.com/docs)
- [GitHub documentation](https://docs.github.com/)

[Previous lesson](04-Git-Architecture.md)
