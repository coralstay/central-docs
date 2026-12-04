---
name: feedback-backlogging-via-draft-not-skill
description: "Don't use the /backlogging skill; route plan-mode approval through backlog draft create -> user re-approval -> backlog draft promote instead"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 790e8f8f-cf96-4882-a029-41e581298fd4
  modified: 2026-09-10T03:33:47.864Z
---

Stop invoking the `/backlogging` skill for turning a plan into backlog items. Instead, use a
two-stage approval flow that goes through backlog's own draft feature:

1. In plan mode, show the plan as prompt output (as usual).
2. Once approved, put the result into a **backlog draft** via `backlog draft create` — not a
   real task yet.
3. The user reviews the draft. Only on a second, separate approval, promote it with
   `backlog draft promote <ID>` into a real task.
4. Right after promotion, attach related decisions/docs with
   `backlog task edit <ID> --add-ref decision-N --doc <path|url>`.

**Why:** user explicitly asked to stop using `/backlogging` and described this draft-based
two-step approval instead (2026-09-10 session). This also sidesteps a `require_active_task.py`
hook gap ([[project_claude_rails_hooks]]): the hook blocks Edit/Write whenever the session's cwd
is a backlog project and no task is In Progress, with no awareness of _which_ file is being
written — so creating a real task too early (before the user's actual go-ahead) forces premature
task/branch churn just to satisfy the hook. Routing through a draft first, and only promoting
after explicit re-approval, keeps task creation aligned with genuine user intent instead of being
driven by hook mechanics.

**How to apply:** This is now codified in the global `~/.claude/CLAUDE.md` "Backlog.md 워크플로"
section, step 2. Applies to every backlog.md project, not just langtoolchain. If `/backlogging` is
invoked out of habit, stop and use the draft flow instead.
