# Lesson 15 — Repository Settings, Permissions and Visibility

> ARQYON Git & GitHub Academy | Module 03

## Learning objectives

Understand repository settings, permissions and visibility, apply the workflow in a sandbox, and diagnose common problems safely.

## Concepts and practical workflow

Repository settings control collaboration and governance. Personal repositories and organization repositories have different permission models. Organization repository roles typically include Read, Triage, Write, Maintain and Admin; assign only the access required. Organization policies may override repository settings.

## Configure your practice repository

Open Settings on GitHub as an authorized owner. Under General, review the description, default branch and enabled features. Under Collaborators or Manage access, inspect access without inviting anyone unnecessarily. Review Actions permissions and restrict workflow access where appropriate. Under Rules or Branches, explore rulesets and branch protection.

A protected main branch can require pull requests, reviews and status checks. Enable required checks only after a working workflow exists. Some rules and security features depend on plan and visibility. Do not change a production repository's settings for this exercise.

## Safe collaboration exercise

```powershell
git switch main
git pull --ff-only
git switch -c docs/repository-policy
Set-Content docs/repository-policy.md '# Repository policy'
Add-Content docs/repository-policy.md 'Use reviewed pull requests for shared changes.'
git add docs/repository-policy.md
git commit -m "docs: describe repository policy"
git push -u origin docs/repository-policy
```

Open a pull request targeting main on GitHub. Inspect the diff, then merge if permitted. A solo learner may not be able to satisfy a required independent approval; use a trusted collaborator or leave that requirement disabled in the sandbox. After merging:

```powershell
git switch main
git pull --ff-only
git branch -d docs/repository-policy
```

If squash merging prevents safe branch deletion, keep the local branch until you verify its changes are integrated. Never bypass protection just to finish an exercise.

## Visibility and destructive settings

Changing visibility, transferring ownership and deleting repositories have significant consequences. Review dependencies, permissions and backups before acting. A private repository is not a substitute for secrets management.

## Module 03 practical lab

Configure `git-academy-practice` as a professional sandbox. Verify private visibility, a working authenticated remote, a clear README and documentation, and a successful pull request. Record which protection features are available on your plan. Do not expose credentials or change real project settings.

### Completion checklist

- [ ] Repository cloned and remote verified.
- [ ] Fetch, pull and push demonstrated.
- [ ] Authentication verified securely.
- [ ] README and documentation links work.
- [ ] Access reviewed and pull request completed.

## Quiz

- Which principle guides access assignment? **Least privilege.**
- Why require status checks? **To prevent merging changes that fail required validation.**
- Can every private repository use every enterprise feature? **No.**

## Official reference

[Documentation](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features)

---
Previous: [14](./14-README-Licenses-and-Repository-Documentation.md) | Next: Module 04 — Branching and Merging (upcoming)
