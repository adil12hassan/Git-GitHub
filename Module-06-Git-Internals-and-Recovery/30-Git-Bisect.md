# Lesson 30 — Git Bisect and Debugging Through History

> ARQYON Git & GitHub Academy | Module 06 — Git Internals and Recovery

## Learning objectives

Use binary search to identify a regression; automate tests and finish a bisect safely.

## Practice setup

Run in Windows PowerShell with Git installed. Each lesson uses a fresh disposable repository; do not run destructive examples in production.

```powershell
$lab = Join-Path $env:TEMP ('arqyon-lesson-30-' + [guid]::NewGuid().ToString('N'))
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

Git bisect narrows a known-good to known-bad commit range by testing intermediate revisions. It is most useful when the regression is reproducible and the tested property changes consistently across the range. Git selects candidates; you classify them. A simple linear history with 128 candidates can often be narrowed in about seven tests.

```powershell
git tag good
Set-Content app.txt 'version 2'
git commit -am 'feat: version 2'
Set-Content app.txt 'BUG'
git commit -am 'feat: introduce regression'
Set-Content app.txt 'BUG with extra feature'
git commit -am 'feat: extra feature'
git bisect start
git bisect bad HEAD
git bisect good good
```

At each stop run `Get-Content app.txt`. If the text contains BUG, run `git bisect bad`; otherwise run `git bisect good`. Repeat until Git reports the first bad commit. Expect `feat: introduce regression` in this example. Record the hash and inspect it.

```powershell
git bisect log
git bisect reset
```

Reset ends the session and normally returns to the original checkout. `git bisect skip` marks an untestable revision, which may leave multiple possible culprits.

### Automated bisect

For this same repository, create a test script outside the repository (so switching revisions cannot remove it):

```powershell
$test = Join-Path (Split-Path -Parent (Get-Location).Path) 'bisect-test.ps1'
@'
if (-not (Test-Path app.txt)) { exit 125 }
if (Select-String -Path app.txt -Pattern 'BUG' -Quiet) { exit 1 }
exit 0
'@ | Set-Content $test
git bisect start HEAD good
git bisect run powershell.exe -NoProfile -File "$test"
git bisect reset
```

Exit 0 means good, 1 means bad, 125 means skip. Git also treats other exit codes 1–127 except 125 as bad. If script execution is blocked, use the manual method or follow your organization's approved PowerShell policy. Test the script on known good and bad revisions before relying on automation.

**Troubleshooting:** Start with a clean working tree. If builds fail for unrelated reasons, skip rather than label bad. Flaky tests undermine the result.

### Module 06 practical lab

1. Inspect the first bad commit with `git show` and identify its parent and tree with `git cat-file -p`.
2. Create a branch from the bad commit, make a new commit, return to main and intentionally delete that branch in this practice repository.
3. Recover the deleted commit using reflog and a rescue branch.
4. Verify the recovered object and branch with `git show` and `git log --all --graph --oneline`.
5. Write a short incident report containing the regression hash, evidence, recovery steps and proposed fix. Do not rewrite shared history to fix a published regression; use a new fix or revert commit as appropriate.

**Assessment:** Pass when you identify the correct regression, restore the lost branch and explain the difference between a blob, tree, commit and ref.

**Quiz:** Why is a reproducible test important? What does exit 125 mean? How do you end bisect?

<details><summary>Answers</summary>
Consistent classification is necessary to narrow the range; skip an untestable commit; `git bisect reset`.
</details>

## Official reference

- [Git documentation](https://git-scm.com/docs/git-bisect)
- [Pro Git: Git Internals](https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain)

---

Previous: [29](./29-Git-Reflog-and-Recovery.md) | Next: Module 07 — Team Collaboration (upcoming)
