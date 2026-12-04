# Lesson 01: Introduction to Version Control Systems

> ARQYON Git & GitHub Academy | Module 01 — Fundamentals

## Learning objectives
Understand version control, distinguish centralized and distributed systems, and explain why commits matter.

## 1. What is version control?
A version control system (VCS) records changes to files over time. Instead of maintaining `project-final.zip`, `project-final-2.zip` and other copies, you maintain a history of meaningful revisions. You can compare revisions, recover earlier work and collaborate without manually combining entire folders.

A commit is a recorded snapshot of tracked content, accompanied by metadata such as its author, message and parent commit. Git does not automatically record every edit: you choose what to commit.

## 2. Types of version control
| Type | Description | Example |
|---|---|---|
| Local | History is stored on one machine | RCS |
| Centralized | A central server maintains the shared history | Subversion |
| Distributed | Each normal clone has its own repository and history | Git |

Distributed systems allow local commits without an internet connection. Sharing those commits requires communication with another repository.

## 3. Practical scenario
Imagine fixing a compiler bug in Cury. Before changing the parser, record a working baseline. After fixing and testing the bug, create another commit. If the change introduces a regression, the two revisions can be compared. A commit is not a substitute for an off-device backup.

## 4. Guided practice (PowerShell)
If Git is not installed, read Lesson 03 first. Run these commands in a new practice directory, not a production repository.
```powershell
mkdir git-fundamentals-lab
cd git-fundamentals-lab
git init
Set-Content -Encoding utf8 notes.txt 'Version one'
git status
git add notes.txt
git commit -m "Add initial notes"
Set-Content -Encoding utf8 notes.txt 'Version two'
git diff
git add notes.txt
git commit -m "Update notes"
git log --oneline
```
If Git requests your identity, configure it using Lesson 03 and retry the commit. Expect two commits in the log, with different hashes. The diff shows the old and new text.

## 5. Common mistakes
- Saving a file is not the same as committing it.
- A local repository alone does not protect against disk failure.
- Avoid committing passwords, tokens or generated dependencies.

## Exercises
1. Explain how version control differs from copying folders.
2. Add a third revision and inspect the history.
3. Explain why small, meaningful commits are useful.

## Quiz
1. Can Git create commits offline?
2. What does a commit represent?
3. Does saving a file automatically create a commit?

<details><summary>Answers</summary>
1. Yes. 2. A recorded snapshot and associated metadata. 3. No.
</details>

## References
- [Pro Git book](https://git-scm.com/book/en/v2)
- [Git reference](https://git-scm.com/docs)
- [GitHub documentation](https://docs.github.com/)

[Next lesson](02-Git-vs-GitHub.md)
