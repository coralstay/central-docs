---
name: githubs-backlog-sandbox
description: "~/githubs/backlog is a practice sandbox for learning Backlog.md CLI, not a real project"
metadata:
  node_type: memory
  type: project
  originSessionId: d1f0836d-26cf-4596-b226-078c66e31f5c
  modified: 2026-09-10T06:40:05.696Z
---

`~/githubs/backlog` is **not a real project** — it's a personal sandbox directory the
user created to learn/practice the open-source Backlog.md CLI's workflow (tasks, drafts, milestones,
decisions). Its `tasks/`, `milestones/`, `decisions/`, `docs/` content is practice data, not real work
history. A `README.md` documenting this was added at the user's request (2026-09-10).

**Why this matters:** this directory has no `.git` (not a git repo itself), but it sits directly under
`~/githubs`, and its `backlog/config.yml` causes a false positive in the
`require_active_task.py` Claude Code hook — see [[claude_rails_hook_false_positive]] for the related
unresolved bug.

**How to apply:** don't treat this folder as a real backlog-tracked project; don't try to "finish" its
tasks or milestones.
