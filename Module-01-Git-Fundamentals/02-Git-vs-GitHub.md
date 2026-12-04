# Lesson 02: Git vs. GitHub and Their Architecture

> ARQYON Git & GitHub Academy | Module 01 — Fundamentals

## Learning objectives
Distinguish Git from GitHub, understand local and remote repositories, and describe synchronization.

## 1. Git and GitHub
Git is a distributed version control tool that runs locally. GitHub is a hosted platform for Git repositories, collaboration, code review and automation. Git can work without GitHub, and GitHub adds features that are not part of Git itself.

| Capability | Git | GitHub |
|---|---|---|
| Local commits | Yes | Not required |
| Branches and history | Yes | Displays and hosts them |
| Pull requests and issues | Not built in | Yes |
| CI/CD | Not built in | GitHub Actions |

## 2. Local and remote architecture
```text
Working files -> Staging area -> Local repository
                                      |   ^
                                    push fetch
                                      v   |
                                 Remote repository
```
A remote is a named reference to another repository. `origin` is a conventional name, not a special server. Fetch downloads remote history and updates remote-tracking references; pull fetches and integrates changes according to configuration. Push sends commits and requests updates to remote references.

## 3. Guided practice
Create an empty private repository on GitHub named `git-fundamentals-lab` without initializing a README. In your Lesson 01 repository, run:
```powershell
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/git-fundamentals-lab.git
git remote -v
git push -u origin main
```
Replace `YOUR-USERNAME` with your actual username. Authenticate through the credential manager when prompted. Do not enter your GitHub account password as a Git HTTPS password. If `origin` already exists, inspect it before changing anything.

Refresh your GitHub repository. The notes file and commit history should appear. The `-u` flag establishes an upstream relationship for the branch.

## 4. Common mistakes
- A local commit does not automatically appear on GitHub.
- A pull request is a collaboration feature, not the same as `git pull`.
- Never force-push simply to fix a rejected push; inspect remote changes first.

## Exercises
1. Inspect your remote with `git remote -v`.
2. Create another local commit and verify that GitHub does not show it until you push.
3. Describe the difference between fetch and pull.

## Quiz
1. Is GitHub required to use Git?
2. What does `origin` represent?
3. Which operation sends local commits to a remote?

<details><summary>Answers</summary>
1. No. 2. A conventional remote name. 3. `git push`.
</details>

## References
- [Pro Git book](https://git-scm.com/book/en/v2)
- [Git reference](https://git-scm.com/docs)
- [GitHub documentation](https://docs.github.com/)

[Previous lesson](01-Version-Control.md) | [Next lesson](03-Git-Installation-and-Configuration.md)
