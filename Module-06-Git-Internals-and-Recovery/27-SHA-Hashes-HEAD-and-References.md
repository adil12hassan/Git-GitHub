# Lesson 27 — SHA Hashes, HEAD and References

> ARQYON Git & GitHub Academy | Module 06 — Git Internals and Recovery

## Learning objectives

Understand object IDs, branch pointers, detached HEAD and revision syntax.

## Practice setup

Run in Windows PowerShell with Git installed. Each lesson uses a fresh disposable repository; do not run destructive examples in production.

```powershell
$lab = Join-Path $env:TEMP ('arqyon-lesson-27-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $lab | Out-Null
Set-Location $lab
git init -b main
git config user.name 'Academy Student'
git config user.email 'student@example.invalid'
Set-Content app.txt 'version 1'
git add app.txt
git commit -m 'chore: initial snapshot'
```

## Lesson

An object ID identifies the object by hashing its type, length and content. Traditional Git repositories use SHA-1 (40 hexadecimal characters); SHA-256 repositories use 64. An abbreviated ID works only when unambiguous. Hashes are not encryption or proof of authorship.

A branch is a movable reference to a commit. HEAD usually points symbolically to the current branch. In detached HEAD mode it points directly to a commit. A new commit advances the current branch, or HEAD itself when detached.

```powershell
git rev-parse HEAD
git rev-parse --short HEAD
git symbolic-ref HEAD
git show-ref
git switch -c feature/demo
Add-Content app.txt 'version 2'
git commit -am 'feat: update app'
git rev-parse HEAD~1
git switch --detach HEAD~1
git status
git switch feature/demo
```

Expect `refs/heads/main` initially and a detached HEAD message after switching to the parent. `HEAD~1` means first parent; `HEAD^2` means second parent of a merge commit, if present. `origin/main` is a local remote-tracking reference, not a live query of the server.

**Troubleshooting:** If you commit while detached, preserve the work before leaving with `git switch -c rescue/detached`. If a short hash is ambiguous, use a longer one. Use `git show <revision>` to inspect before changing branches.

**Exercise:** Compare main and feature/demo with `git rev-parse main feature/demo`. Create a tag and observe that it stays fixed when the branch advances.

**Quiz:** Does a branch contain copies of files? What does detached HEAD mean? Is a hash a digital signature?

<details><summary>Answers</summary>
No, it references a commit. Detached HEAD directly references a commit. No, a hash identifies content; signatures separately authenticate it.
</details>

## Official reference

- [Git documentation](https://git-scm.com/docs/gitrevisions)
- [Pro Git: Git Internals](https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain)

---

Previous: [26](./26-Git-Objects.md) | Next: [28](./28-The-Git-Directory.md)
