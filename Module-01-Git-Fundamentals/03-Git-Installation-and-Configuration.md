# Lesson 03: Git Installation and Configuration

> ARQYON Git & GitHub Academy | Module 01 — Fundamentals

## Learning objectives
Install Git on Windows, configure commit identity, and inspect configuration scopes.

## 1. Installation
Open PowerShell and run:
```powershell
git --version
```
If Git is missing, install Git for Windows from https://git-scm.com/download/win or use Windows Package Manager:
```powershell
winget install --id Git.Git -e
```
Restart the terminal and check the version again. The output should begin with `git version`. Keep Git Credential Manager enabled if using HTTPS authentication.

## 2. Configure identity
```powershell
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
```
Replace the placeholders. Use a verified GitHub email or the exact private noreply address shown in GitHub email settings if you want commit attribution without exposing your personal email. The editor setting assumes VS Code's `code` command is available.

Commit identity is metadata, not authentication. Configuring an email does not log you into GitHub.

## 3. Configuration scopes
| Scope | Meaning |
|---|---|
| System | Installation-wide defaults |
| Global | Defaults for your user account |
| Local | Settings for the current repository |

Local settings generally override global settings for the same key.
```powershell
git config --list --show-origin
git config --global user.name
# Run inside a practice repository:
git config --local user.name "Practice Author"
git config user.name
git config --local --unset user.name
```
The effective name should return to your global value after unsetting the local override. Avoid publishing configuration output without checking it for private information.

## 4. Troubleshooting
| Problem | Solution |
|---|---|
| git is not recognized | Restart terminal; check installation and PATH |
| Author identity unknown | Configure name and email |
| code is not recognized | Install VS Code CLI or choose another editor |
| Authentication failed | Check account and credential manager; identity settings alone cannot fix authentication |

## Exercises
1. Verify Git installation.
2. Configure your own identity and default branch.
3. Test a local identity override in a practice repository and remove it.

## Quiz
1. Does `user.email` authenticate you?
2. Which scope applies only to one repository?
3. How do you inspect where settings originate?

<details><summary>Answers</summary>
1. No. 2. Local. 3. `git config --list --show-origin`.
</details>

## References
- [Pro Git book](https://git-scm.com/book/en/v2)
- [Git reference](https://git-scm.com/docs)
- [GitHub documentation](https://docs.github.com/)

[Previous lesson](02-Git-vs-GitHub.md) | [Next lesson](04-Git-Architecture.md)
