---
name: feedback-active-task-hook-workaround
description: How to proceed when claude-rails' require_active_task.py blocks Write/Edit because no backlog task is In Progress, even for files outside the repo (e.g. the plan-mode plan file).
metadata:
  type: feedback
---

`~/.claude/hooks/claude-rails/require_active_task.py` (PreToolUse, matcher `Edit|Write`) blocks
**every** Edit/Write tool call whenever `cwd` is a backlog.md project (`.git/` + `backlog/config.yml`)
and no task has status "In Progress" — it only checks `cwd`, not the path being written, so it also
blocks writes to files entirely outside the repo (e.g. Claude Code's own plan-mode plan file under
`~/.claude/plans/`, or files under `~/.claude/projects/.../memory/`).

**Resolution (confirmed with the user, always do it this way — do not disable/bypass the hook):**

1. If Plan Mode needs the plan file written and this hook blocks the `Write` tool call, write the
   plan file's content via `Bash` (heredoc/`cat >`) instead. This isn't a hook bypass — writing the
   plan file's *content* is explicitly permitted by Plan Mode; only the specific tool (`Write`)
   triggers the hook's over-broad `cwd`-only matcher. `ExitPlanMode` just reads the file's content
   regardless of which tool produced it.
2. For actual backlog bookkeeping (creating tasks, milestones, drafts, refs) do it by calling the
   `backlog` CLI via `Bash`, never by hand-editing `backlog/**` markdown (also required generally,
   per this project's CLAUDE.md). CLI calls aren't intercepted by this hook either (not an Edit/Write
   tool call) — **this is exactly the path the hook is designed to push you toward.**
3. Only after a task is moved to "In Progress" (and its `task/<ID>` branch checked out) does the
   hook allow normal `Edit`/`Write` calls for implementation, docs, decisions, or memory files in
   that same `cwd`.

**Why:** the user explicitly said this friction is intentional ("그러라고 있는 차단 훅이야") and
told me to always resolve it this way rather than loosening the hook or finding another workaround.

**How to apply:** any time `require_active_task.py` (or an equivalent project-local
"no active task -> block Edit/Write" hook) fires while in Plan Mode, or before a backlog task
exists yet, reach for steps 1-2 above instead of asking the user to change hook config.
