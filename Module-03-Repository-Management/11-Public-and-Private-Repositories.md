# Lesson 11 — Public and Private Repositories

> ARQYON Git & GitHub Academy | Module 03

## Learning objectives

Understand public and private repositories, apply the workflow in a sandbox, and diagnose common problems safely.

## Concepts and practical workflow

GitHub hosts Git repositories and adds collaboration, access control and automation. A public repository can be read and cloned by anyone; only authorized users can push. A private repository restricts access to authorized accounts. Private does not mean encrypted against all administrators or safe for storing credentials. Internal visibility is available in eligible enterprise environments.

## Create a repository

In GitHub, choose **New repository**, select an owner, enter `git-academy-practice`, and select Private. If you already have local commits, leave README, license and gitignore initialization unchecked to avoid creating an independent history. Otherwise initialize with a README and clone it.

```powershell
git clone https://github.com/YOUR-USERNAME/git-academy-practice.git
cd git-academy-practice
git status
```

Replace YOUR-USERNAME with your account. This example assumes you initialized the remote with a README. Authentication may be requested. Expected: a clean working tree on the default branch.

## Choosing visibility

| Project | Recommended starting visibility |
|---|---|
| Learning notes intended for publication | Public |
| Unreleased commercial application | Private |
| Customer source code | Private, with contractual authorization |

Public repositories are not automatically open source: a license determines reuse rights. Changing visibility does not retract copies already cloned. Never commit secrets, even in private repositories.

## Troubleshooting

`Repository not found` can mean the URL is wrong or your account lacks access. Verify the owner, repository name and signed-in account.

## Exercises

1. Create a private practice repository with a README.
2. Clone it and inspect `git status`.
3. Explain whether a stranger can push to a public repository.

## Quiz

- Does public visibility grant write access? **No.**
- Does making a repository private erase existing clones? **No.**
- Does a public repository automatically grant reuse rights? **No.**

## Official reference

[Documentation](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories)

---
Previous: [Lesson 10](../Module-02-Essential-Git-Commands/10-Removing-Renaming-and-Ignoring-Files.md) | Next: [12](./12-Remote-Repositories-Push-Pull-and-Fetch.md)
