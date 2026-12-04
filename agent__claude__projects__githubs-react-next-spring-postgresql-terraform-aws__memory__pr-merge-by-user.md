---
name: pr-merge-by-user
description: "gh pr merge is blocked by the git-safety hook; Claude creates per-task PRs, the user merges them"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 25d408ea-64c1-46af-a687-8ce86af8931e
  modified: 2026-10-21T04:03:29.367Z
---

Per-task PRs (task/TASK-N → main) are created by Claude, but `gh pr merge` is forbidden by `pre_git_safety_check.py`. Even when the user says "CI 녹색이면 병합까지" (2026-10-21), do not try to bypass the hook — push + open the PR, confirm CI, and tell the user which PRs are ready to merge.

**Why:** the hook encodes the user's durable rule that merging to main is a human action.
**How to apply:** after finishing a task: push branch, `gh pr create`, check CI, report "PR #N ready to merge". Related: [[ask-options-before-deciding]]
