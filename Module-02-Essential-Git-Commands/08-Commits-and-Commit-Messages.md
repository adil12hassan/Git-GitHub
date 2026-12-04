# Lesson 08: Commits and Professional Commit Messages

> ARQYON Git & GitHub Academy | Module 02 — Essential Git Commands

## Learning objectives
Create focused commits, write useful messages and understand safe amendment.

## 1. Commit anatomy
A commit records a snapshot of the index, parent commit references, author and committer metadata, and a message. A commit is local until shared. Its identifier changes if its contents or metadata change.

In the lab repository, start with a clean tracked working tree (untracked notes.txt is fine).

```powershell
Set-Content -Encoding ascii feature.txt 'Search feature'
git add feature.txt
git diff --cached
git commit -m "feat: add search feature placeholder"
git show --stat HEAD
```
Expected: a new commit containing feature.txt.

## 2. Professional messages
Conventional Commits is an optional team convention: `type(scope): description`.

| Type | Example |
|---|---|
| feat | `feat(auth): add login validation` |
| fix | `fix(api): handle missing user` |
| docs | `docs: explain installation` |
| refactor | `refactor(parser): simplify token handling` |
| test | `test: cover invalid inputs` |
| chore | `chore: update tooling` |

Use a concise imperative subject and explain why in the body when necessary.

```powershell
Add-Content feature.txt 'Validate query'
git add feature.txt
git commit -m "feat: document query validation" -m "Record validation requirements before implementation."
```

## 3. Amend a local commit
```powershell
git commit --amend -m "docs: document query validation requirements"
git log -1 --oneline
```
Amend replaces the latest commit, including any currently staged changes. Only amend unpublished commits in this beginner lab. Rewriting shared history can disrupt collaborators.

## Troubleshooting and best practices
- Nothing to commit: inspect status and stage intended changes.
- Identity unknown: configure user.name and user.email.
- `git commit -am` stages tracked modifications and deletions, but not new untracked files.
- Keep each commit focused; avoid messages such as `update` or `stuff`.

## Exercises
1. Create separate documentation and feature commits.
2. Write a commit message with a body explaining why.
3. Amend an unpublished commit and compare its old and new hashes.

## Quiz
<details><summary>Does a commit include unstaged changes?</summary>No, an ordinary commit records the index.</details>
<details><summary>Why does amend change the hash?</summary>It creates a replacement commit with different content or metadata.</details>

## References
- [git-commit](https://git-scm.com/docs/git-commit)
- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)

---
[Previous lesson](07-Tracking-and-Staging.md) | [Next lesson](09-Status-Log-Diff-and-Show.md)
