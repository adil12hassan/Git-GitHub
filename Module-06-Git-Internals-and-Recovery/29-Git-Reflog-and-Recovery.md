# Lesson 29 — Git Reflog and Recovering Lost Commits

> ARQYON Git & GitHub Academy | Module 06 — Git Internals and Recovery

## Learning objectives

Recover commits after accidental branch deletion or reset; understand recovery limits.

## Practice setup

Run in Windows PowerShell with Git installed. Each lesson uses a fresh disposable repository; do not run destructive examples in production.

```powershell
$lab = Join-Path $env:TEMP ('arqyon-lesson-29-' + [guid]::NewGuid().ToString('N'))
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

Reflogs record local reference updates. HEAD reflog records switches and commits; branch reflogs track branch updates when enabled. They are not shared by push or clone. Entries expire and unreachable objects can eventually be pruned, so recovery is not guaranteed. Reflog cannot reliably recover never-staged working changes.

```powershell
git switch -c feature/recovery
Add-Content app.txt 'valuable feature'
git commit -am 'feat: valuable feature'
git switch main
git branch -D feature/recovery
git reflog --date=iso
```

The forced deletion is intentional in this disposable repository. Locate the entry for `feat: valuable feature`, copy its hash, and replace the placeholder below (do not type angle brackets).

```powershell
$lost = 'PASTE_COMMIT_HASH_HERE'
git show $lost
git branch rescue/feature $lost
git switch rescue/feature
Get-Content app.txt
```

Expect the recovered file to include `valuable feature`. A new branch makes the commit reachable again. For an accidental reset, inspect `git reflog` and create a rescue branch at the old tip before deciding how to integrate it. Reflog selectors such as `'HEAD@{1}'` should be quoted in PowerShell and can change as new operations occur.

**Troubleshooting:** If reflog has no entry, `git fsck --no-reflogs --unreachable` may reveal surviving objects. Inspect candidates with `git show`. Avoid garbage collection or pruning during recovery. If objects are gone, check another clone or backup.

**Exercise:** Make another commit, record its hash, reset one commit back in this lab only, then recover it with a new branch. Verify with `git log --all --graph --oneline`.

**Quiz:** Is reflog a remote backup? What should you do first after finding a lost commit? Can expired and pruned objects always be recovered?

<details><summary>Answers</summary>
No; create a rescue reference after verifying the commit; no.
</details>

## Official reference

- [Git documentation](https://git-scm.com/docs/git-reflog)
- [Pro Git: Git Internals](https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain)

---

Previous: [28](./28-The-Git-Directory.md) | Next: [30](./30-Git-Bisect.md)
