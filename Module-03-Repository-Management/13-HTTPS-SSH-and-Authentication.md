# Lesson 13 — HTTPS, SSH and Authentication

> ARQYON Git & GitHub Academy | Module 03

## Learning objectives

Understand https, ssh and authentication, apply the workflow in a sandbox, and diagnose common problems safely.

## Concepts and practical workflow

Authentication establishes your identity; authorization determines what you may access. Git commit author configuration is not authentication. GitHub does not accept account passwords for Git operations over HTTPS.

## HTTPS

Git for Windows commonly includes Git Credential Manager. Clone an HTTPS URL and follow the browser sign-in prompt if offered. A personal access token can also authenticate supported HTTPS operations; prefer narrowly scoped, expiring tokens. Never embed a token in a remote URL or commit it.

```powershell
git remote -v
git config --show-origin --get credential.helper
```

## SSH setup on Windows

Check for existing keys first to avoid overwriting them.

```powershell
Get-ChildItem $HOME/.ssh -ErrorAction SilentlyContinue
ssh-keygen -t ed25519 -C "YOUR-EMAIL"
```

Choose a unique path if a key already exists and use a passphrase. For the default path, copy only the public key:

```powershell
Get-Content $HOME/.ssh/id_ed25519.pub | Set-Clipboard
```

In GitHub Settings → SSH and GPG keys, add the public key. Never upload the private key. Verify the server fingerprint against GitHub's published fingerprints before accepting a new host.

```powershell
ssh -T git@github.com
git remote set-url origin git@github.com:YOUR-USERNAME/git-academy-practice.git
git fetch origin
```

Expected: GitHub confirms successful authentication but says shell access is unavailable; the SSH test may return exit code 1 even on success. If you chose a nondefault key, configure SSH to select it. Organization SSO may require additional authorization.

## Troubleshooting

`Permission denied (publickey)` indicates a key selection or registration problem. Inspect `ssh -vT git@github.com` locally; avoid sharing sensitive diagnostic output. For HTTPS failures, verify account access and credential expiry. Revoke exposed tokens immediately.

## Exercises

1. Inspect your existing authentication method.
2. Configure SSH on the practice repository, or keep HTTPS and verify it works.
3. Enable two-factor authentication and store recovery codes securely.

## Quiz

- Which key goes to GitHub? **Public key.**
- Is git user.email proof of identity? **No.**
- Should a token be saved in README? **Never.**

## Official reference

[Documentation](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

---
Previous: [12](./12-Remote-Repositories-Push-Pull-and-Fetch.md) | Next: [14](./14-README-Licenses-and-Repository-Documentation.md)
