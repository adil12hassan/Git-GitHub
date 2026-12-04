# Lesson 26 — Git Objects — Blobs, Trees, Commits and Tags

> ARQYON Git & GitHub Academy | Module 06 — Git Internals and Recovery

## Learning objectives

Explain the object database; inspect snapshots; distinguish annotated and lightweight tags.

## Practice setup

Run in Windows PowerShell with Git installed. Each lesson uses a fresh disposable repository; do not run destructive examples in production.

```powershell
$lab = Join-Path $env:TEMP ('arqyon-lesson-26-' + [guid]::NewGuid().ToString('N'))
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

Git stores content-addressed objects. A blob contains file contents, not its filename. A tree maps names and modes to blobs or other trees. A commit points to a root tree and records parents, author, committer and message. An annotated tag is a separate object pointing to another object; a lightweight tag is simply a reference. Identical blob contents can be reused across snapshots. Git may compress objects and pack them together without changing their logical identities.

```powershell
git cat-file -t HEAD
git cat-file -p HEAD
git ls-tree HEAD
git cat-file -p HEAD:app.txt
git hash-object app.txt
git tag -a v0.1 -m "Practice release"
git cat-file -t v0.1
git cat-file -p v0.1
```

Expect `commit` for HEAD, a tree identifier and metadata in the commit, and `tag` for the annotated tag. The blob output is `version 1`. The hash depends on the exact bytes and repository hash format.

`git hash-object` calculates an object ID; adding `-w` also stores the object. `git cat-file -t` reports type, `-p` prints a readable representation, and `-s` reports size. A commit ID changes if its metadata or parent changes, even when its tree is identical.

**Troubleshooting:** `HEAD:app.txt` fails if the path is absent from the committed snapshot. Check `git ls-tree -r HEAD`. Do not manually edit object files.

**Exercise:** Copy app.txt to copy.txt, stage and commit it, then compare the blob IDs using `git ls-tree HEAD`. Create a lightweight tag and compare its type with v0.1.

**Quiz:** Where is a filename stored? Why can two files share a blob? What does an annotated tag add?

<details><summary>Answers</summary>
A tree stores filenames; identical bytes produce the same blob ID in the same hash format; an annotated tag adds tag metadata and a message and may be signed.
</details>

## Official reference

- [Git documentation](https://git-scm.com/docs/git-cat-file)
- [Pro Git: Git Internals](https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain)

---

Previous: [25](../Module-05-Advanced-Git/25-Git-Cherry-Pick.md) | Next: [27](./27-SHA-Hashes-HEAD-and-References.md)
