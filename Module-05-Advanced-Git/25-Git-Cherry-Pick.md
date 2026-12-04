# Lesson 25 — Git cherry-pick

ARQYON Git & GitHub Academy | Module 05

## Learning objective
Transfer selected commits without merging an entire branch.

## Theory
Cherry-pick applies the changes introduced by a selected commit onto the current branch, normally creating a new commit. It is useful for backporting fixes to release branches. `-x` records the source commit ID in the new message when applicable; `--no-commit` applies changes without committing. Dependencies on earlier commits can cause conflicts or broken builds. Do not routinely cherry-pick entire feature branches instead of merging.

## Practice setup
```powershell
# Run from a scratch directory, not an existing project.
mkdir git-lab-25
cd git-lab-25
git init -b main
Set-Content notes.txt 'version one'
git add notes.txt
git commit -m 'docs: initial notes'
Add-Content notes.txt 'version two'
git commit -am 'docs: update notes'
```
Git must already have your name and email configured. Use a fresh directory for each lesson.

## Guided exercise
```powershell
git switch -c fix
Set-Content fix.txt 'bug fixed'
git add fix.txt
git commit -m 'fix: correct bug'
$fix = git rev-parse HEAD
Set-Content experiment.txt 'experimental work'
git add experiment.txt
git commit -m 'feat: experiment'
git switch main
git cherry-pick -x $fix
git log --oneline -3
Get-ChildItem -Name
```

### Expected result
main contains fix.txt but not experiment.txt. The selected change is represented by a new commit.

## Troubleshooting and safety
On conflict, resolve and stage files then run `git cherry-pick --continue`, or cancel with `git cherry-pick --abort`. Run tests after backporting.

## Independent exercise
Create a release branch from the first commit and cherry-pick the fix onto it. Verify the fix is present and the experiment is absent.

## Knowledge check
Does cherry-pick merge the entire source branch?

<details>
<summary>Answer</summary>

No, it applies selected commits.

</details>

## Module 05 practical lab
In a fresh disposable repository, create two commits, undo an unpublished commit with soft reset and recommit it, revert a committed change, stash an unfinished edit, rebase a feature branch onto main, and cherry-pick one fix onto a release branch. Record `git log --graph --all --oneline` and `git status` after each operation. Pass when the final tree contains the intended fix, no unintended edits, and you can explain which operations rewrite history. Never use a production repository for this lab.

## References
- [Official Git manual](https://git-scm.com/docs/git-cherry-pick)
- [Pro Git](https://git-scm.com/book/en/v2)

---
Previous: [Git rebase and interactive rebase](24-Git-Rebase-and-Interactive-Rebase.md) | Next: Module 06 — Git Internals and Recovery
