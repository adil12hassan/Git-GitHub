# Lesson 28 — Understanding the .git Directory

> ARQYON Git & GitHub Academy | Module 06 — Git Internals and Recovery

## Learning objectives

Inspect repository metadata safely; distinguish the index, refs, objects and configuration.

## Practice setup

Run in Windows PowerShell with Git installed. Each lesson uses a fresh disposable repository; do not run destructive examples in production.

```powershell
$lab = Join-Path $env:TEMP ('arqyon-lesson-28-' + [guid]::NewGuid().ToString('N'))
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

In a normal repository, `.git` contains metadata, not the checked-out project files. In linked worktrees or submodules it can instead be a file pointing to the actual metadata directory. Use Git commands rather than assuming a fixed storage layout.

| Component | Purpose |
|---|---|
| HEAD | Current branch or detached commit |
| objects | Loose and packed objects |
| refs / packed-refs | Reference storage in traditional repositories |
| index | Staged snapshot and cached file metadata |
| config | Local repository configuration |
| logs | Reflogs, when enabled |
| hooks | Local hook scripts |

```powershell
git rev-parse --git-dir
git rev-parse --git-common-dir
Get-ChildItem -Force .git
Get-Content .git/HEAD
git config --local --list
git ls-files --stage
git count-objects -v
```

Expect HEAD to contain `ref: refs/heads/main` in this fresh practice repository. The index listing contains mode, blob ID, stage number and path. Stage zero is the normal resolved entry. During conflicts stages 1–3 can represent base, ours and theirs.

```powershell
Add-Content app.txt 'unstaged change'
git diff
git add app.txt
git diff --cached
git ls-files --stage
```

The staged blob ID changes after adding the file. The working file, index and committed tree are distinct. Git may pack refs or use alternative reference storage, so a missing loose ref file is not evidence of corruption.

**Troubleshooting:** Never delete `.git` to fix an error: it can remove local history and metadata. If Git reports a lock file, first check whether another Git process is running. Do not remove locks blindly. Use `git fsck` to diagnose suspected object corruption.

**Exercise:** Inspect the index before and after staging a new file. Compare `git config --local --list` with `git config --show-origin --list` (do not publish sensitive configuration).

**Quiz:** Where are staged entries stored? Does cloning copy local hooks? Why might a ref not appear as a file?

<details><summary>Answers</summary>
In the index; no, local hooks are not normally cloned; refs may be packed or stored using another backend.
</details>

## Official reference

- [Git documentation](https://git-scm.com/docs/gitrepository-layout)
- [Pro Git: Git Internals](https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain)

---

Previous: [27](./27-SHA-Hashes-HEAD-and-References.md) | Next: [29](./29-Git-Reflog-and-Recovery.md)
