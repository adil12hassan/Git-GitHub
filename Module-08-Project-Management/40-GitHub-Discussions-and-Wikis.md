# Lesson 40 — GitHub Discussions and Wikis

**Module 08 · ARQYON Git & GitHub Academy**

## Objectives
Choose the correct communication surface, maintain durable documentation and integrate all project-management skills.

## 1. Choose the right tool
| Surface | Best use |
|---|---|
| Issues | Actionable bugs and features |
| Discussions | Questions, ideas and community conversation |
| Pull requests | Review of proposed code changes |
| Wiki | Durable reference documentation |
| README | Project introduction and quick start |

## 2. Discussions
In a practice repository, open Settings and enable Discussions if available. Open the Discussions tab and create a question in a Q&A category. Write a clear title, explain what you tried, and include a minimal example. In Q&A categories, an appropriate answer can be marked as accepted. Convert an actionable discussion into an issue using the available discussion controls or create a linked issue manually.

Use announcements for release communication and ideas for exploratory proposals. Do not post confidential details in public discussions. Establish moderation rules and keep conversations respectful.

## 3. Wikis
Enable Wikis in repository settings if your plan supports it. Create a Home page and pages for Setup, Architecture and Troubleshooting. Use descriptive headings and cross-links. A wiki is a separate Git repository; after creating the first page, copy the clone URL shown by GitHub.

```powershell
# Replace OWNER and REPO with your practice repository.
git clone https://github.com/OWNER/REPO.wiki.git academy-wiki
Set-Location academy-wiki
git status
```

Edit an existing Markdown page, review `git diff`, then stage, commit and push using the wiki's current branch. Wiki availability and editing permissions vary by repository visibility and plan. If unavailable, maintain versioned documentation in a `docs/` directory instead; this also supports normal PR review.

## 4. Practical lab — Project management for HireFlow
Create a disposable repository and project representing HireFlow. Do not change the production repository.

1. Create six issues: two bugs, two features and two documentation tasks, each with acceptance criteria.
2. Create type and priority labels, a `v1.1` milestone, and bug/feature templates.
3. Add all issues to a project board with Backlog, Ready, In progress, In review and Done statuses.
4. Configure priority, estimate and iteration fields; create table and roadmap views.
5. Plan a one-week sprint within a chosen capacity and document its goal.
6. Implement a small documentation change on a branch, create a PR with a closing keyword and merge it into the default branch. Verify the issue and project status.
7. Create a discussion and a wiki page (or a `docs/` page if unavailable).
8. Record the sprint outcome and one improvement for the next iteration.

### Assessment rubric (20 points)
| Criterion | Points |
|---|---:|
| Clear issues and templates | 4 |
| Labels and milestone | 3 |
| Project fields, views and automation | 5 |
| Sprint and roadmap | 4 |
| Linked PR and documentation | 4 |

## Troubleshooting
If Discussions or Wikis are missing, check repository settings, permissions and plan availability. If wiki cloning fails, confirm the wiki has an initial page and that your credentials can access it. If project automation does not update status, check that the item is in the project and the workflow is enabled.

## Quiz
1. Where should a reproducible bug be recorded?
2. Is a wiki stored in the same Git repository as application code?
3. What should happen when a discussion becomes actionable?

<details><summary>Answers</summary>

1. An issue. 2. No, it has a separate Git repository. 3. Create or convert to a linked issue with acceptance criteria.
</details>

References: https://docs.github.com/en/discussions and https://docs.github.com/en/communities/documenting-your-project-with-wikis

Previous: [Lesson 39](39-Sprint-Planning-and-Roadmaps.md) · Next module: GitHub Actions and CI/CD.
