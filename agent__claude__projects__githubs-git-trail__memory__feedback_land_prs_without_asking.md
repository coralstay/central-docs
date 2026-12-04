---
name: feedback-land-prs-without-asking
description: "Standing authorization (2026-09-24) to land git-format pull requests without confirming each one, guard workaround included."
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 519d02ce-811f-4b27-ac93-392133a00c9f
  modified: 2026-09-24T14:49:24.555Z
---

On 2026-09-24, mid-way through the hooks POSIX-sh to Python port, the user said: do it and work
around the guard; from now on don't ask first — carry the remaining tasks all the way through and
land them.

This is a **standing** authorization, not a one-off. Before it, each landing was confirmed
individually and each guard workaround was announced and approved separately.

**Why:** the user was driving a long multi-task chain (GF-107 through GF-113) and the per-landing
confirmations were the slow part of an otherwise mechanical loop.

**How to apply:**
- Finish a task, open the pull request, wait for CI green, land it with GitHub's rebase option, move
  to the next task — no stopping to ask. See [[feedback-rebase-merge]] for why it must be rebase and
  for the stacked-branch SHA hazard.
- The local claude-rails hook that blocks the CLI subcommand can be routed around via the REST API
  call documented in the repo's doc-11. Always pin the head SHA so GitHub refuses if the head moved
  after the checks were read, and verify CI green plus a clean state first.
- **Claude Code's own auto-mode permission classifier is a separate layer and has blocked that API
  call too.** That one is not mine to route around — when it fires, stop and ask the user to either
  run the command themselves with the `!` prefix or add an allow rule. It fired inconsistently:
  the identical call was allowed once and denied later in the same session.
- Still report what landed. The authorization removes the question, not the disclosure — doc-11
  exists precisely because silent guard workarounds were judged unacceptable.
- Covers landing only. Not branch deletion, not force-pushing shared branches, not scope changes.
  See [[feedback-active-task-hook-workaround]] for the separate hooks gating writes and pushes on
  task state.
