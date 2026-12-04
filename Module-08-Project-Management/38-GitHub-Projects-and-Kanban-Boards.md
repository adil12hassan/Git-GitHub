# Lesson 38 — GitHub Projects and Kanban Boards

**Module 08 · ARQYON Git & GitHub Academy**

## Objectives
Create a project, configure fields and views, track work across repositories and automate status transitions.

## 1. Projects versus issues
An issue describes work; a Project organizes work. GitHub Projects can contain issues, pull requests and draft items across repositories. Table, board and roadmap views present the same underlying items differently. Changing an item's Status in one view updates that field in other views.

## 2. Create a practice board
Open your profile or organization Projects page, create a new project and choose a board layout. Name it `Academy Practice`. Add issues from Lesson 36 using the add-item control or the issue sidebar.

Configure the Status field with Backlog, Ready, In progress, In review and Done. Add a single-select Priority field (High, Medium, Low), an Estimate number field and an Iteration field for weekly cycles. Use the board layout grouped by Status and a table view for sorting by priority.

| Item | Status | Priority | Estimate |
|---|---|---|---:|
| Fix empty search | Ready | High | 2 |
| Add profile filters | Backlog | Medium | 3 |
| Improve API docs | In progress | Low | 1 |

Estimates are relative effort points, not promises of hours.

## 3. Filters and automation
Use a view filter such as `is:issue` to focus on issues, or select Status and Priority filters through the interface. Save the view so teammates can reuse it. In project Workflows, inspect built-in automations for closed issues and merged pull requests; enable the relevant workflow and configure its target status to Done. Test by closing a disposable issue. Reopen it and verify whether a separate reopen workflow is needed.

## 4. Terminal access
```powershell
gh auth status
gh project list --owner '@me'
gh project view 1 --owner '@me'
```

Replace `1` with the project number. If CLI reports missing project scopes, follow its authentication guidance; for read access, `gh auth refresh -s read:project` may be appropriate. Project write operations require additional authorization. Do not grant broad permissions unnecessarily.

## 5. Professional workflow
Limit simultaneous In progress items to one or two per developer. Move work to In review when a PR is ready, and Done only after acceptance criteria are met. Keep blocked items visible and explain the blocker. Project visibility and underlying repository permissions are distinct; a project does not automatically grant access to private issues.

## Exercise
Build the board, add three issues, create table and board views, set priorities, move one item through every status and verify a closing automation.

## Quiz
1. Can a project contain issues from different repositories?
2. Are board and table views separate copies of items?
3. Why limit work in progress?

<details><summary>Answers</summary>

1. Yes, subject to access. 2. No, they are views of shared project data. 3. To reduce context switching and finish work sooner.
</details>

Reference: https://docs.github.com/en/issues/planning-and-tracking-with-projects

Previous: [Lesson 37](37-Labels-Milestones-and-Issue-Templates.md) · Next: [Lesson 39](39-Sprint-Planning-and-Roadmaps.md)
