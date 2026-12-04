---
name: resume-interrupted-agents-tdd
description: "On any interrupted/failed background subagent (e.g. session-limit errors), resume the same agent rather than restarting, and apply TDD-style bug-fixing (refactor + test alongside each fix)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: d6cddca2-68df-4557-9776-70fa34e26c93
  modified: 2026-09-18T18:31:48.345Z
---

When a background subagent's task-notification comes back with `status: failed` (e.g. "You've hit your session limit"), resume the _same_ agent via `SendMessage` to its agentId/name instead of launching a fresh one — tell it to check its own progress first (git status/diff/log) and continue without repeating completed work.

While fixing bugs (in this project: claude-rails hook scripts), actively refactor and test alongside the fix rather than just patching and moving on — TDD-style: the user explicitly asked to lean on this for every future continuation, not just the task in progress when this was said.

**Why:** stated as a standing instruction after a background subagent (fixing [[claude-rails-hook-duplication-bugs]] on TASK-1) hit a session-limit interruption mid-work. The user wants this behavior for every future interruption in this project, not a one-off.

**How to apply:** whenever a task-notification reports an agent failure/interruption in this project, resume via SendMessage with (a) "continue, don't repeat done work, check current state first" and (b) "refactor + test alongside fixes, TDD" — do this proactively without being asked again each time.
