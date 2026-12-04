# Lesson 14 — README, Licenses and Repository Documentation

> ARQYON Git & GitHub Academy | Module 03

## Learning objectives

Understand readme, licenses and repository documentation, apply the workflow in a sandbox, and diagnose common problems safely.

## Concepts and practical workflow

A README is the entry point for developers. It should explain what a project does, how to run it, how to test it, and where to find further documentation. Avoid unsupported performance claims or instructions that have not been validated.

## Example README structure

```markdown
# Git Academy Practice
A sandbox for learning Git and GitHub.

## Requirements
Git and PowerShell.

## Getting started
Clone this repository and read the lesson files.

## Documentation
See [the guide](docs/guide.md).

## License
See LICENSE if a license has been selected.
```

GitHub renders Markdown headings, fenced code blocks, tables and relative links. Relative links work in clones and across branches when the target exists. Use descriptive link text and accessible image descriptions.

## Supporting documents

`CONTRIBUTING.md` explains contribution steps; `SECURITY.md` describes vulnerability reporting; `CHANGELOG.md` records meaningful changes; `docs/` holds longer guides. Keep instructions synchronized with the code.

## Licensing

MIT is permissive and requires preservation of its copyright and permission notice. Apache-2.0 includes express patent provisions and notice requirements. GPL-3.0 has copyleft obligations when distributing covered derivative works. Without a license, ordinary copyright restrictions generally apply. Choose a license only if you have rights to the code and understand its obligations; commercial private projects may intentionally remain proprietary.

## Practice

```powershell
New-Item -ItemType Directory -Force docs
Set-Content docs/guide.md '# Practice guide'
Add-Content README.md "`nSee [the guide](docs/guide.md)."
git add README.md docs/guide.md
git diff --cached
git commit -m "docs: add practice guide"
git push
```

Expected: the README link opens the guide on GitHub. Check spelling and path capitalization if it fails.

## Exercises

1. Add purpose, prerequisites and usage instructions to your README.
2. Create a contribution guide with a review workflow.
3. Compare MIT and GPL before choosing a license for any real project.

## Quiz

- What is the benefit of relative links? **Portability.**
- Does a README replace a license? **No.**
- Where should vulnerability reporting instructions go? **SECURITY.md.**

## Official reference

[Documentation](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)

---
Previous: [13](./13-HTTPS-SSH-and-Authentication.md) | Next: [15](./15-Repository-Settings-Permissions-and-Visibility.md)
