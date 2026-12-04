# Lesson 10: Removing, Renaming and Ignoring Files

> ARQYON Git & GitHub Academy | Module 02 — Essential Git Commands

## Learning objectives
Stage deletions and renames, configure ignore patterns and stop tracking generated files safely.

## 1. Remove and rename tracked files
Use the practice repository only. `git rm` removes a tracked file from disk and stages its deletion. `git mv` moves a file and stages the resulting changes.

```powershell
Set-Content -Encoding ascii obsolete.txt 'Disposable practice file'
git add obsolete.txt
git commit -m "chore: add disposable file"
git rm obsolete.txt
git mv feature.txt requirements.txt
git status --short
git commit -m "chore: remove obsolete file and rename requirements"
```
Expected: staged deletion and normally a detected rename. Git infers renames from content similarity rather than storing a dedicated rename object.

## 2. Ignore generated and local files
```powershell
Set-Content -Encoding ascii .gitignore @('node_modules/', 'dist/', '*.log', '.env', '!.env.example')
Set-Content -Encoding ascii debug.log 'Practice log'
Set-Content -Encoding ascii .env.example 'API_URL=example'
git status --short --ignored
git check-ignore -v debug.log
git add .gitignore .env.example
git commit -m "chore: configure ignore rules"
```
Expected: `!! debug.log`. The example environment file is not ignored. Use placeholders only, never real credentials.

Patterns: `*.log` matches log files, `dist/` matches directories named dist, `/dist/` limits matching to the repository root, and `!` negates a previous matching rule (subject to parent-directory exclusion rules).

## 3. Stop tracking without deleting a local file
```powershell
Set-Content -Encoding ascii generated.txt 'Generated practice output'
git add generated.txt
git commit -m "chore: add sample generated file"
Add-Content .gitignore 'generated.txt'
git rm --cached generated.txt
git add .gitignore
git commit -m "chore: stop tracking generated output"
Test-Path generated.txt
```
Expected: `True`. The file remains locally but is removed from the next repository snapshot. It remains in older commits. If a secret was committed, rotate or revoke it; ignoring it is insufficient.

## Troubleshooting and best practices
If git rm refuses due to local changes, inspect and preserve them before proceeding; do not force removal casually. Keep project-wide ignore rules in .gitignore and personal-only rules in .git/info/exclude.

## Module 02 practical lab
Create a fresh repository `essential-git-assessment` outside the existing lab. Initialize it on main, add a README and source file, and make two focused commits. Modify the source file twice and demonstrate staged vs unstaged differences. Commit the changes, rename the source file, add ignore rules for logs, and commit again. Clone the repository locally and compare the latest commit hashes. Finish with a clean status (ignored files are allowed).

## Exercises
1. Explain the difference between git rm and git rm --cached.
2. Create and test a root-only ignore pattern.
3. Complete the module lab and save the output of git log --oneline and git status as evidence outside the repository.

## Quiz
<details><summary>Does .gitignore automatically untrack committed files?</summary>No. Remove them from the index explicitly if appropriate.</details>
<details><summary>Does git rm --cached delete the working file?</summary>No. It removes the index entry while preserving the local file.</details>

## References
- [git-rm](https://git-scm.com/docs/git-rm)
- [git-mv](https://git-scm.com/docs/git-mv)
- [gitignore](https://git-scm.com/docs/gitignore)

---
[Previous lesson](09-Status-Log-Diff-and-Show.md) | Next: Module 03 — Repository Management (upcoming)
