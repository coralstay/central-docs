---
name: feedback-commit-backlog-before-worktree-agent
description: Always git-commit newly created backlog scaffolding (milestone/task files) before spawning an isolation:worktree Agent that depends on it
metadata:
  type: feedback
---

`backlog task create` / `backlog milestone add` only write markdown files to the working tree —
they do not commit. An Agent launched with `isolation: "worktree"` gets a fresh git worktree
checked out from the last **commit**, so any uncommitted backlog scaffolding in the main checkout
is invisible to it.

**Why:** discovered 2026-09-03 in langtoolchain. Created milestone m-14 + TASK-125/126 (and later
m-15 + TASK-127-129) via the `backlog` CLI in the main checkout but never committed them, then
immediately launched a worktree-isolated subagent to execute m-14. The agent's worktree didn't
have TASK-125/126 at all, so it silently reconstructed its own copies from the mission-brief text,
did the real implementation work against its reconstruction, and only flagged the discrepancy in
its final report. A diff against the original confirmed the reconstruction was faithful in intent,
but the completed/Done backlog history now lives only on the agent's task/* branches, split from
the original (still "To Do", never-committed) files sitting in the main checkout — a manual
reconciliation was needed before merging. See [[project_claude_rails_hooks]] for the surrounding
worktree/branch workflow.

**How to apply:** immediately after creating backlog milestones/tasks with the CLI (whether via
`/backlogging` or ad hoc), commit that scaffolding to the current branch before launching any
`isolation: "worktree"` agent that will read or execute those tasks. If a worktree agent reports
it "couldn't find" a task you just created, suspect this exact cause first.
