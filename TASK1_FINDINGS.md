# Task 1 Findings

## 1) Commit mixing unrelated changes
- Problem: A single commit bundled unrelated changes (README docs + adding config + notes update).
- Original commit (before cleanup): `2ee27fa` with message `quick fix` (see `backup/main-before-task2`).
- After cleanup on `main`, this was split into:
  - `docs: add features section to README`
  - `feat: add project config file`
  - `docs: update project status notes`

## 2) Commit introducing incorrect content
- Problem: `todo.txt` contained an accidental line: `This line should not be here - it was added by mistake.`
- Introduced by: `refactor: Update todo list with progress` (current hash: `d6bbc4e`).

## 3) Commit containing sensitive information
- Problem: `secrets.txt` contained a hardcoded live-looking API key (`sk_live_...`).
- Introduced by: `feat: Add configuration file` (current hash: `63a26d1`).
