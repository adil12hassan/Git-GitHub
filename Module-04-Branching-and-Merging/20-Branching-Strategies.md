# Lesson 20 — Branching Strategies: Git Flow, GitHub Flow and Trunk-Based Development

ARQYON Git & GitHub Academy | Module 04

## Learning objective
Choose a workflow based on release cadence and team needs.

## Theory
## Compare the strategies

| Strategy | Structure | Suitable for | Trade-off |
|---|---|---|---|
| Git Flow | main, develop, feature, release and hotfix branches | Scheduled versioned releases | More integration overhead |
| GitHub Flow | main plus short-lived task branches and pull requests | Frequent web deployments | Requires reliable checks and deploy discipline |
| Trunk-based | Frequent integration into main, often via very short branches | Continuous integration and delivery | Requires strong tests and small changes |

Git Flow typically merges features into develop, prepares release branches and integrates releases into main and develop. Hotfixes originate from the production line and must be integrated back. GitHub Flow uses a branch, commits, pull request, review, checks, merge and deployment as appropriate. Trunk-based development avoids long-lived divergent branches; feature flags can hide incomplete functionality.

For a solo web application such as HireFlow, GitHub Flow is a reasonable starting choice. A compiler with supported release lines may additionally need maintenance branches. No strategy is universally best.

## Practical lab — complete module workflow
Use a fresh disposable repository outside the course repository.

```powershell
mkdir git-workflow-lab
cd git-workflow-lab
git init -b main
Set-Content README.md '# Workflow lab'
git add README.md
git commit -m "docs: initialize lab"
git switch -c feature/api
Set-Content api.txt 'API contract v1'
git add api.txt
git commit -m "feat: define API contract"
git switch main
git switch -c feature/ui
Set-Content ui.txt 'UI contract v1'
git add ui.txt
git commit -m "feat: define UI contract"
git switch main
git merge --ff-only feature/api
git merge --no-edit feature/ui
git log --all --graph --oneline --decorate
git branch --merged main
git branch -d feature/api feature/ui
git status
```

Expected: both files on main, a clean working tree, and both feature branches removed. The graph retains their commits.

### Optional GitHub extension
Create an empty private practice repository on GitHub, then configure its URL as origin and push main. Create a new short-lived branch, commit a small change, push with `git push -u origin feature/docs` (using that branch name), and open a pull request targeting main. Review the diff and merge only after checks pass. Fetch and update local main with `git pull --ff-only`. Branch protection and required reviews depend on plan and permissions; a solo author cannot approve their own PR as an independent reviewer.

## Assessment checklist
- Explain HEAD and branch references.
- Create, rename and safely delete branches.
- Demonstrate fast-forward and three-way merges.
- Reproduce, resolve and abort a conflict.
- Explain your chosen workflow and why it suits your project.

## Quiz
1. Which workflow generally avoids long-lived feature branches?
2. Why should main remain deployable?
3. Is a pull request itself a Git command?

<details><summary>Answers</summary>

1. Trunk-based development; GitHub Flow also favors short-lived branches.
2. It reduces integration risk and supports reliable releases.
3. No; it is a hosting-platform collaboration feature.

</details>

## References
- [Pro Git: Git Branching](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
- [Git branch](https://git-scm.com/docs/git-branch)
- [Git merge](https://git-scm.com/docs/git-merge)
- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)

Previous: [19](./19-Resolving-Merge-Conflicts.md) | Next: Module 05 — Advanced Git Operations (upcoming)
