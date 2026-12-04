# Lesson 36 — GitHub Issues

**Module 08 · ARQYON Git & GitHub Academy**

## Learning objectives
Understand issue tracking, write reproducible bug reports, assign work, link pull requests and close issues responsibly.

## 1. What is an issue?
An issue is a persistent record of work or discussion associated with a repository. Unlike a commit, it describes a problem or desired outcome rather than a code snapshot. Issues can have assignees, labels, milestones, comments and project associations. Use one issue per independently actionable outcome.

## 2. Create a useful issue
In a disposable GitHub repository, open **Issues → New issue**. Use this example:

```markdown
## Problem
The job search returns an error when the search box is empty.
## Steps to reproduce
1. Open the jobs page.
2. Clear the search field.
3. Submit the form.
## Expected behavior
Display the default list of jobs.
## Actual behavior
The page displays an error.
## Acceptance criteria
- [ ] Empty search returns the default list.
- [ ] Existing filters still work.
- [ ] Regression test passes.
```

Assign the issue to yourself and add the `bug` label if available. Never include credentials, private customer data or production tokens in a report.

## 3. Work from the terminal
Install GitHub CLI separately if necessary. From a clone of your practice repository, run in PowerShell:

```powershell
gh auth login
gh auth status
gh issue create --title "Fix empty search" --body "Empty search should return the default job list."
gh issue list --state open
gh issue view 1
gh issue comment 1 --body "Reproduced locally; adding a regression test."
```

Replace `1` with the actual issue number. The create command returns the issue URL; list shows open issues. CLI authentication is separate from merely installing Git.

## 4. Link work to an issue
Create a feature branch, implement the fix, and open a pull request with `Closes #1` in its description (replace the number). When the PR merges into the default branch, GitHub can automatically close the linked issue. Use `Refs #1` or a plain reference when the work is only partial.

```powershell
git switch -c fix/empty-search
# Implement and test the fix before committing.
```

Close manually with `gh issue close 1` only when the outcome is resolved or a reason for closure is documented. Reopen with `gh issue reopen 1` if the problem persists.

## 5. Troubleshooting and professional practice
- Issues tab missing: check repository settings and permissions.
- Issue not closed after merge: check the closing keyword, issue number and target branch.
- Duplicate report: link to the original and close with an explanation.
- Avoid assigning work without agreement; an assignee is accountable for coordinating the outcome, not necessarily doing every task.

## Exercise
Create three issues: a bug, a feature and a documentation improvement. Include acceptance criteria, assign one and link a test PR to it. Verify the issue timeline after merging.

## Quiz
1. How does an issue differ from a commit?
2. When does `Closes #1` automatically close an issue?
3. Why should acceptance criteria be testable?

<details><summary>Answers</summary>

1. An issue tracks work; a commit records a repository snapshot.
2. Normally when the linked PR is merged into the default branch.
3. They provide an objective definition of completion.
</details>

Reference: https://docs.github.com/en/issues/tracking-your-work-with-issues

Next: [Lesson 37](37-Labels-Milestones-and-Issue-Templates.md)
