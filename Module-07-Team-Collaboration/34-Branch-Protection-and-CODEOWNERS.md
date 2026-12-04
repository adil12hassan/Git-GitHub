# Lesson 34: Branch Protection, Rulesets and CODEOWNERS

> ARQYON Git & GitHub Academy | Module 07

## Learning objectives
Configure protected branches; understand required checks and ownership.

## Theory
Branch protection and rulesets enforce repository policies on matching branches. They can require pull requests, reviews, successful status checks and resolved conversations, and restrict deletion or force pushes. Rulesets can apply across multiple targets; applicable rules can combine. Availability depends on repository visibility, plan and permissions.

## Guided practice
Use a disposable GitHub repository where you have administrator access. In Settings, locate Rules > Rulesets or Branches > Branch protection rules. Target main. Require a pull request, block force pushes and deletion, and require one approval if a second eligible reviewer is available. Enable required checks only after a workflow has produced the intended check. Avoid locking yourself out; inspect bypass permissions and test the rule with a collaborator.

## CODEOWNERS
Create `.github/CODEOWNERS` on the base branch. Replace example usernames with real users who have write access.

```text
* @example-maintainer
/docs/ @example-docs-owner
/src/auth/ @example-security-owner
```
The last matching pattern wins. Teams must be visible and have appropriate write access. GitHub searches supported CODEOWNERS locations in order: `.github/`, repository root, then `docs/`. Ownership requests reviews; it does not by itself require approval. Enable required code-owner review in the applicable rule if desired. Protect the CODEOWNERS file itself with an appropriate owner.

## Exercise
Open a PR changing a file under docs. Check whether its owner is requested. With a collaborator, verify that merge is blocked until required approval is received. If your plan does not support the rule, document the expected behavior instead.

## Troubleshooting
Missing owner requests can result from invalid patterns, missing permissions, or a CODEOWNERS file absent from the base branch. A required check that never runs can block merges; inspect its workflow and trigger conditions.

## Quiz
1. Does CODEOWNERS grant write access? No.
2. Does it automatically enforce approval? No; configure a rule.
3. Why avoid force pushes to main? They can rewrite shared history.

## Official reference
- [GitHub documentation](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository)

---
Previous: [Code Reviews](33-Code-Reviews.md) | Next: [Collaborative Development Workflows](35-Collaborative-Development-Workflows.md)
