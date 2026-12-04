---
name: feedback-backlog-first-session-workflow
description: "Session workflow starts from the backlog, not git log/commits — commits are just a record"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 7a848b03-f244-48e5-8a7a-26b84404fd26
  modified: 2026-08-22T08:30:41.857Z
---

Git commits are just a historical record, not the source of truth for what's decided or in
progress. The actual workflow for this project always starts from the backlog:

1. Get briefed — summarize how far things have gotten (current backlog state: what's done, what's
   in progress).
2. Pull the detailed records (relevant tasks/decisions/milestones under `backlog/`).
3. Then either expand the backlog (create more tasks/milestones) or proceed with an existing task
   (`backlog task list --ready` etc.).

**Why**: A backlog decision/task is real once it exists as a file under `backlog/`, independent of
whether it's been git-committed yet. Checking `git log`/`git status` to judge whether something
"really happened" or "was really decided" is the wrong signal — it conflates version-control state
with backlog state. This came up directly: Claude misjudged a set of already-real backlog decisions
as "just exploration" and deleted them; the fix was not "check git history more carefully" but
"read the backlog's own content as the source of truth in the first place."

**How to apply**: At the start of a session (or when resuming after a gap), read backlog state
first (`backlog task list`, `backlog milestone list`, `backlog decision list`, or targeted
`backlog task view`) to brief yourself, not `git log`. Use git only for what it's actually for —
diffing, staging, and (per [[feedback_user_runs_commits]]) handing the commit off to the user.
