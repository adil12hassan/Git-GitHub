# Lesson 12 — Remote Repositories, Push, Pull and Fetch

> ARQYON Git & GitHub Academy | Module 03

## Learning objectives

Understand remote repositories, push, pull and fetch, apply the workflow in a sandbox, and diagnose common problems safely.

## Concepts and practical workflow

A remote is a named reference to another repository. `origin` is the conventional name created by cloning. Remote-tracking branches such as `origin/main` represent the last fetched state, not a live view of the server.

## Connect and inspect

```powershell
git remote -v
git branch -vv
git fetch origin
git log --oneline --all --graph
```

For an existing local repository with no remote, use `git remote add origin https://github.com/YOUR-USERNAME/git-academy-practice.git`. If origin already exists, inspect it before using `git remote set-url origin <URL>`.

## Publish a commit

In the practice clone, assuming the default branch is main:

```powershell
Add-Content README.md "`nRemote practice"
git add README.md
git commit -m "docs: add remote practice notes"
git push -u origin main
```

`-u` establishes upstream tracking. Later `git push` can use that relationship. Expected: the new commit appears on GitHub.

## Fetch versus pull

```powershell
git fetch origin
git log --oneline HEAD..origin/main
git pull --ff-only
```

Fetch downloads objects and updates remote-tracking references without integrating them into your current branch. Pull fetches and integrates; `--ff-only` refuses divergent history rather than silently creating a merge. If branches diverge, inspect history and choose a merge or rebase deliberately (covered later).

## Troubleshooting

A non-fast-forward rejection means the remote has history your push cannot safely replace. Fetch and inspect; do not force push as a default. If no upstream is configured, set it with `git push -u origin main`. Substitute your actual branch name if different.

## Exercises

1. Edit README on GitHub, then fetch locally. Compare HEAD with origin/main.
2. Pull with `--ff-only` and verify the new text.
3. Make a local commit and push it.

## Quiz

- Does fetch modify your checked-out files? **Normally no.**
- What does upstream tracking provide? **A default remote branch relationship.**
- Why avoid force push? **It can replace shared history.**

## Official reference

[Documentation](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)

---
Previous: [11](./11-Public-and-Private-Repositories.md) | Next: [13](./13-HTTPS-SSH-and-Authentication.md)
