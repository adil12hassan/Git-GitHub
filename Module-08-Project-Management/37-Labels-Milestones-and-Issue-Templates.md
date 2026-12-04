# Lesson 37 — Labels, Milestones and Issue Templates

**Module 08 · ARQYON Git & GitHub Academy**

## Objectives
Classify work consistently, group deliverables by release and standardize incoming reports.

## 1. Labels and milestones
Labels are reusable classifications; an issue may have several. A milestone groups issues and pull requests around a goal and can have a due date. An issue belongs to at most one milestone at a time. Milestone completion is based on closed versus total associated items, not effort spent.

| Label | Purpose |
|---|---|
| type:bug | Incorrect behavior |
| type:feature | New capability |
| priority:high | Urgent work |
| area:backend | Backend responsibility |

In your practice repository, open Issues and use Labels and Milestones to create these categories and a milestone named `v1.1`. Assign issues to the milestone using their sidebar.

```powershell
gh label create "priority:high" --color B60205 --description "Urgent work"
gh issue edit 1 --add-label "priority:high"
gh issue edit 1 --milestone "v1.1"
gh issue list --label "priority:high"
```

Use an existing issue number. If a label already exists, inspect it rather than creating a duplicate.

## 2. Markdown issue templates
Create `.github/ISSUE_TEMPLATE/bug_report.md` in the repository:

```markdown
---
name: Bug report
about: Report reproducible incorrect behavior
title: '[Bug] '
labels: bug
---
## Steps to reproduce

## Expected behavior

## Actual behavior

## Environment

## Acceptance criteria
- [ ] Regression test passes
```

The `bug` label must exist for automatic assignment. Commit the template to the default branch and open a new issue to verify the template chooser.

## 3. Structured issue forms
Alternatively, create `.github/ISSUE_TEMPLATE/feature.yml`:

```yaml
name: Feature request
description: Propose a new capability
title: '[Feature] '
body:
  - type: textarea
    id: problem
    attributes:
      label: Problem to solve
    validations:
      required: true
  - type: textarea
    id: acceptance
    attributes:
      label: Acceptance criteria
    validations:
      required: true
```

Forms collect structured input using fields such as textarea, dropdown and checkboxes. Required fields reduce incomplete reports, but cannot guarantee report quality.

## 4. Troubleshooting
If templates do not appear, verify the exact directory, YAML indentation, file extension and default branch. If milestone progress looks misleading, check whether large and small tasks are being counted equally. Keep labels limited and documented; avoid overlapping priority labels.

## Exercise
Create four labels, one milestone, a Markdown bug template and a YAML feature form. Submit one issue through each template and verify the resulting fields and milestone progress.

## Quiz
1. Can an issue have multiple labels?
2. Does milestone progress measure hours worked?
3. Where do issue templates belong?

<details><summary>Answers</summary>

1. Yes. 2. No, it measures item closure. 3. `.github/ISSUE_TEMPLATE/` on the default branch.
</details>

Reference: https://docs.github.com/en/issues

Previous: [Lesson 36](36-GitHub-Issues.md) · Next: [Lesson 38](38-GitHub-Projects-and-Kanban-Boards.md)
