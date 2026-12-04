# Lesson 24 — Git rebase and interactive rebase

ARQYON Git & GitHub Academy | Module 05

## Learning objective
Replay commits onto a new base and clean up unpublished history.

## Theory
Rebase replays commits, usually creating new commit IDs. Unlike merge, it can produce a linear history. Before: main A-B-C, feature A-B-D. After rebasing feature onto main: A-B-C-D′. The original D is replaced on the feature branch.

Interactive rebase (`git rebase -i HEAD~2`) opens a todo list: pick keeps a commit, reword edits its message, squash combines it with the preceding commit and edits the message, fixup combines while discarding its message, edit pauses, drop omits it. Entries are oldest first. Use a backup branch and avoid rewriting shared commits.

## Practice setup
```powershell
# Run from a scratch directory, not an existing project.
mkdir git-lab-24
cd git-lab-24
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
git switch -c feature
Set-Content feature.txt 'feature'
git add feature.txt
git commit -m 'feat: add feature'
Add-Content feature.txt 'details'
git commit -am 'docs: add details'
git switch main
Set-Content main.txt 'main update'
git add main.txt
git commit -m 'feat: update main'
git switch feature
git branch backup-feature
git rebase main
git log --graph --oneline --all
git rebase -i HEAD~2
```

### Expected result
The feature commits are replayed above the main update. In the editor, keep the first pick and change the second pick to squash, save, then edit the combined message.

## Troubleshooting and safety
On conflicts, resolve and stage files, then `git rebase --continue`; use `git rebase --abort` to cancel. Never force push shared history casually. For an agreed rewrite of your own remote branch, prefer `--force-with-lease` over `--force`.

## Independent exercise
Compare the backup branch with feature using git diff; confirm the final file contents match after squashing.

## Knowledge check
Why do rebased commits get new IDs?

<details>
<summary>Answer</summary>

Their parent history changes, which changes the commit object hash.

</details>

## References
- [Official Git manual](https://git-scm.com/docs/git-rebase)
- [Pro Git](https://git-scm.com/book/en/v2)

---
Previous: [Git stash](23-Git-Stash.md) | Next: [Git cherry-pick](25-Git-Cherry-Pick.md)
