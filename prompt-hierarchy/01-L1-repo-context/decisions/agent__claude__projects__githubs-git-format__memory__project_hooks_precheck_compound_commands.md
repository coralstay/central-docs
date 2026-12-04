---
name: project-hooks-precheck-compound-commands
description: claude-rails PreToolUse hooks evaluate the ENTIRE compound Bash command before any of it runs, so chaining a state change with the action it unblocks always fails.
metadata:
  type: project
---

The claude-rails PreToolUse hooks on Bash inspect the whole command string **before any part of it
executes**, and they evaluate repo state as it is at that moment. Two consequences, both hit for
real on 2026-09-25:

1. `pre_push_check.py` — chaining the thing that satisfies the gate with the gated action fails:
   `backlog task edit GF-116 ... -s Done && git push ...` was rejected with
   `[claude-rails] GF-116 가 아직 Done 상태가 아닙니다 (현재: In Progress)`, because at pre-check
   time the task was still In Progress. The edit never got to run.
2. `pre_git_safety_check.py` — the `gh pr merge` prohibition fires when that command appears anywhere
   in a compound command, even though the identical merge command is permitted when issued alone.

**How to apply:** run each gated step as its own Bash call. Specifically: finalize the backlog task
(check ACs, final summary, `-s Done`) in one call, commit in the next, push in the next, and issue
`gh pr merge <N> --rebase --delete-branch` completely alone. Do not try to batch them for speed —
the pre-check makes batching strictly slower, not faster.

Related: [[feedback-active-task-hook-workaround]] (the same family of hooks blocking Edit/Write on a
`cwd`-only check) and [[feedback-rebase-merge]] (which notes these hooks also do naive substring
matching on the whole command text). The common lesson across all three: these hooks read the raw
command text and ambient state, never the intended execution order.
