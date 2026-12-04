# Lesson 04: Working Directory, Staging Area and Repository

> ARQYON Git & GitHub Academy | Module 01 — Fundamentals

## Learning objectives
Understand Git's three main areas and inspect staged versus unstaged changes.

## 1. The three areas
- Working directory: files you edit on disk.
- Staging area (index): the proposed contents of the next ordinary commit.
- Local repository: stored objects, references and recorded history, normally under `.git`.

```text
Working directory -- git add --> Index -- git commit --> Repository
```
`HEAD` normally refers to the current branch, whose tip identifies the current commit. The index can contain a different version of a file from the working directory.

## 2. Guided practice
Use a fresh practice repository to avoid altering previous exercises.
```powershell
mkdir git-architecture-lab
cd git-architecture-lab
git init
Set-Content -Encoding utf8 app.txt 'A'
git add app.txt
git commit -m "Add baseline"
Set-Content -Encoding utf8 app.txt 'B'
git add app.txt
Set-Content -Encoding utf8 app.txt 'C'
git status --short
git diff
git diff --staged
```
Expected short status: `MM app.txt`. The first M represents a staged modification; the second represents an unstaged modification. `git diff` compares B with C; `git diff --staged` compares A with B.
```powershell
git commit -m "Record version B"
git show HEAD:app.txt
Get-Content app.txt
git status --short
```
The committed file contains B, while the working file contains C. The remaining status should show an unstaged modification.

## 3. Unstaging safely
```powershell
git add app.txt
git restore --staged app.txt
```
This removes the staged change relative to HEAD without discarding the working file. Do not confuse it with `git restore app.txt`, which can discard unstaged edits.

## 4. Professional practices
Inspect `git diff --staged` before committing. Stage related changes together, and do not edit `.git` manually. Use `git add -p` to select individual changes when appropriate.

## Exercises
1. Repeat the A/B/C experiment with another file.
2. Explain why staging is useful for separating unrelated changes.
3. Stage and unstage a change without losing its content.

## Quiz
1. Which area determines the contents of an ordinary commit?
2. What does `git diff --staged` compare?
3. Does unstaging normally delete working changes?

<details><summary>Answers</summary>
1. The index. 2. The index against HEAD. 3. No.
</details>

## References
- [Pro Git book](https://git-scm.com/book/en/v2)
- [Git reference](https://git-scm.com/docs)
- [GitHub documentation](https://docs.github.com/)

[Previous lesson](03-Git-Installation-and-Configuration.md) | [Next lesson](05-Git-Lifecycle.md)
