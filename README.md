# Project Documentation

This is a simple project with documentation files.

## Git Debugging Exercise Solution (Summary)

This repository was intentionally created with Git workflow issues. The steps below summarize how I identified and fixed each issue.

### Task 1: Inspect history (find problematic commits)

Commands used:
- `git log --oneline --all --graph --decorate`
- `git show <hash>`
- `git log -p -- <file>`

Findings are documented in `TASK1_FINDINGS.md`.

### Task 2: Clean up commit history (split the mixed commit)

Problem: the commit titled `quick fix` bundled unrelated changes.

Approach:
- Created a safety branch: `git branch backup/main-before-task2 main`
- Used interactive rebase to stop at the mixed commit: `git rebase -i <base>`
- Split the commit by uncommitting it and recommitting in logical pieces:
	- `git reset HEAD^`
	- `git add <file>` / `git commit -m "..."` (repeat per logical change)

Result: the original mixed commit was replaced by three clear commits with conventional messages.

### Task 3: Fix the mistake safely (undo incorrect content)

Problem: `todo.txt` contained an accidental line that should not be present.

Approach:
- I fixed it with a *new commit* instead of rewriting history (safer for shared/public history):
	- Edit `todo.txt` to remove the accidental line
	- `git commit -am "fix: remove accidental todo line"`

Why this approach: `git revert` / new fix commits preserve history and are the safest default when changes may already be shared.

### Task 4: Merge conflict resolution (`feature/login` → `main`)

Goal: integrate the `feature/login` branch into `main`.

Approach:
- `git checkout main`
- `git merge --no-ff feature/login -m "merge: integrate feature/login"`

Notes: In this run, Git merged automatically (no manual conflict markers were required). If a conflict had occurred in `notes.txt`, the correct resolution would have been to keep *both* sets of valid notes and then commit the merge.

### Task 5: Remove leaked secrets (current state)

Problem: a live-looking API key was committed in `secrets.txt`.

Approach:
- Removed the secret from the working tree and committed the removal:
	- Replace the value so it is not hardcoded (left blank in this exercise)
	- `git commit -am "chore: remove hardcoded API key"`

What I would do in production:
- Immediately revoke/rotate the credential with the provider
- Assume the key is compromised; audit logs and downstream access
- Remove it from history using `git filter-repo` (or equivalent) if required
- Add secret scanning (CI checks + pre-commit hooks) and ensure secrets come from environment variables / a secret manager

### Task 6: Rebase and sync

Goal: keep the feature branch up-to-date with `main` and maintain a linear feature history.

Approach:
- `git checkout feature/login`
- `git rebase main`

Why rebase: for feature branches, rebase keeps history linear and avoids extra merge commits. For shared branches, merge is often safer.

### Task 7 (Bonus): Recover a lost commit

Goal: recover a commit that was removed from branch history.

Approach:
- Used reflog to find the commit that was reset away:
	- `git reflog show feature/login`
- Recovered it to a new branch:
	- `git branch recovered/lost-commit <hash>`

Recovered commit content: it adds `helpers.txt` with helper documentation.

## Files

- notes.txt - Project notes
- todo.txt - Task list
- auth-notes.txt - Authentication planning notes

## Features

- Feature A: Completed
- Feature B: In progress

## Recent Updates

- Performance improvements planned
- Database optimization completed
