---
name: feedback-commit-hooks-slow-and-strict
description: "This repo's pre-commit/commit-msg hooks run the full test suite (slow) and enforce branch-naming + title-length rules — always commit in the background with a long timeout, on a task/TASK-<id> branch, with a <=50-char title."
metadata:
  node_type: memory
  type: project
  originSessionId: e04888fc-c7b2-4495-9497-0b03c8a13e99
  modified: 2026-09-18T14:07:21.568Z
---

`.claude-rails.json` sets `testCommand: scripts/test-all.sh`, which the `pre_commit_check` hook
runs on every commit — it runs `pnpm test` (frontend) AND `./gradlew test` (backend), even for
commits that only touch backlog markdown. A cold Gradle daemon start makes this take well over
2 minutes.

Separately, `commit-msg` hook rejects: (1) commit titles over 50 chars ("[type][subsystem]
<description>" format), (2) commits made on a branch that doesn't match `task/TASK-<id>`
(exception: main/master/develop/release). Both are hard blocks (non-zero exit), not warnings —
a blocked commit leaves changes staged/uncommitted with no visible error unless you check
`git log`/`git status` afterward.

**Why:** Hit both in practice on 2026-09-18: a governance-only commit (archiving a milestone)
got blocked twice — once for a 66-char title, once for being on a non-task-pattern branch
(`chore/...`) — and the eventual valid commit silently timed out in the foreground at the
2-minute Bash default because gradle was cold-starting.

**How to apply:** For ANY commit in this repo: (1) create a lightweight `backlog task create`
even for pure housekeeping/governance work so the branch can be named `task/TASK-<id>`; (2) keep
commit titles to 50 chars max; (3) always run `git commit` with `run_in_background: true` and a
timeout near the 600000ms max, then wait for the notification instead of assuming a timeout
means failure — check `git log -1` before retrying.
