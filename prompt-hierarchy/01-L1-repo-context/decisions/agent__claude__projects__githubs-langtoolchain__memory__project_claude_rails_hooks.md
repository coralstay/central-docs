---
name: project-claude-rails-hooks
description: langtoolchain has claude-rails hooks enforcing a task-branch workflow for edits/commits/pushes
metadata: 
  node_type: memory
  type: project
  originSessionId: dcf5daea-f802-4f51-92b6-26b8742fd78b
  modified: 2026-08-30T05:11:56.250Z
---

This repo (or this machine's global Claude Code config) has `claude-rails` hooks installed at `$HOME/.claude/hooks/claude-rails/` that enforce a specific workflow, discovered live during the TASK-113 work (2026-08-30):

- `require-active-task.sh` (PreToolUse on Edit, and apparently Write too — it fired even on a Write to a memory file outside the repo, while cwd was the repo): blocks unless a backlog task is In-Progress AND has been viewed this session via `backlog task view <ID> --plain`.
- `pre-commit-check.sh` (PreToolUse on Bash git commit): blocks commits unless on a `task/TASK-ID` branch.
- `pre-push-check.sh`: blocks `git push` unless the active task is marked Done.
- `block-stop-if-dirty.sh` (Stop hook): blocks ending the turn if there are uncommitted changes — forces small-unit commits before stopping.

**Why:** Not something the user described directly this session — discovered only through hook block messages while trying to edit/commit/push normally. See [[project_langtoolchain_posix_conventions]].

**How to apply:** When doing implementation work in this repo, expect to need: (1) an In-Progress backlog task, viewed via `backlog task view <ID> --plain`, before editing or even writing files elsewhere while cwd is this repo; (2) a `task/TASK-ID` branch before committing; (3) the task marked Done before pushing. After merging a task branch to main and pushing (confirmed via AskUserQuestion the first time this came up — user chose "merge to main + push" over "merge only" or "leave as-is"), delete the merged task branch (`git branch -d task/TASK-ID`). Since this was the first time task branches came up this session (all earlier work went straight to commits on main), don't assume the merge/push answer is a standing rule for every future task — but merge+push+delete-branch is the reasonable default now that it's been confirmed once. Even trivial non-code work (like writing a memory file) may need a throwaway backlog task created/activated/viewed just to get past `require-active-task.sh`.
