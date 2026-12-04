---
name: feedback-subagent-milestone-gate
description: Before starting a milestone that depends on other subagent-completed milestones, user requires a refactor pass + UAT on the prerequisite work first
metadata:
  type: feedback
---

When multiple milestones are executed via background subagents (each in an isolated worktree,
committing locally only, never pushing/merging — see [[project_claude_rails_hooks]]), do not
start a dependent follow-on milestone as soon as its prerequisite's subagent reports "Done."

The user's actual gate is: re-review/refactor the delivered code, then run user acceptance
testing (UAT) on the merged result — only after both pass does the next dependent milestone
start.

**Why:** stated explicitly 2026-09-03 when four milestones (m-11/m-12/m-13/m-14) were running in
parallel and a fifth (m-15, "실목록 기반 선택 UI") was already backlogged with a `--dep TASK-119`
gate on m-12. The user clarified that satisfying the backlog dependency alone isn't enough —
subagent-authored code needs a human-reviewed refactor + UAT pass before it's trusted as a
foundation for further work.

**How to apply:** when a subagent-executed milestone finishes and a dependent milestone is queued
behind it (via `--dep` or just sequencing), do not offer to launch the dependent milestone's
execution immediately. Instead, treat "merge prerequisite branches to main → refactor review →
UAT" as a required step first, and only propose starting the next milestone after the user
confirms that gate passed. This applies generally to this project's subagent-delegated milestone
workflow, not just m-12 → m-15.
