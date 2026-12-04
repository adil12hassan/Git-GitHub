# Lesson 33: Code Reviews

> ARQYON Git & GitHub Academy | Module 07

## Learning objectives
Review correctness, security and maintainability; give actionable feedback; resolve conversations.

## Theory
Code review is an independent examination of a proposed change. It complements tests rather than replacing them. Review the purpose first, then correctness, edge cases, security, maintainability and tests.

## Guided practice
Open a collaborator's practice PR. Read its description and Files changed. Inspect a local copy if appropriate using GitHub CLI (installed and authenticated):

```powershell
gh pr checkout 12
git status
git log -3 --oneline
```
Replace 12 with the real PR number. Review unfamiliar code before executing it, especially scripts from forks. Run only trusted tests in an isolated environment.

## Writing feedback
Poor: “This is bad.”
Better: “This function accepts an empty username. Could we reject empty input and add a test? Otherwise invalid records may be created.”

Distinguish blocking correctness or security concerns from optional style suggestions. Use GitHub's review options: Comment, Approve, or Request changes. Approval does not guarantee merge eligibility; repository rules still apply.

## Responding to review
Make changes on the existing PR branch, commit and push. Reply with what changed and resolve the conversation when appropriate. Request another review if needed. Never approve your own work as a substitute for independent review.

## Exercise
Ask a collaborator to submit a small documentation PR with an ambiguous instruction. Leave one actionable comment, have them fix it, and review the new diff. If working alone, write a mock review checklist; do not claim independent approval.

## Troubleshooting
Outdated comments may refer to earlier diffs. Check the current code before reopening them. New commits can invalidate approvals depending on settings.

## Quiz
1. Is a passing CI check enough to prove correctness? No.
2. What makes feedback actionable? Location, problem, impact and suggested resolution.
3. Does resolving a conversation automatically approve a PR? No.

## Official reference
- [GitHub documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests)

---
Previous: [Professional Pull Requests](32-Professional-Pull-Requests.md) | Next: [Branch Protection, Rulesets and CODEOWNERS](34-Branch-Protection-and-CODEOWNERS.md)
