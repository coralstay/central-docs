---
name: m9-governance-milestone
description: "New top-priority milestone M9 (workflow governance + token measurement) decided 2026-09-12, blocks M2 resumption until Done"
metadata:
  node_type: memory
  type: project
  originSessionId: 4278efc0-ba0e-45ae-a4a7-f6c7abb93449
  modified: 2026-09-12T06:05:40.639Z
---

User decided (2026-09-12, implementer session, plan mode) to pause M2 (public case-study
page) feature work and insert a new milestone **M9 — 워크플로 거버넌스 및 토큰 측정**
ahead of it. M9 must fully complete (including reviewer/verify + a merged
milestone-transition PR, see [[milestone_transition_pr_gate]]) before M2 work resumes.

**Why**: repeated recurring problems — shared-directory races (solved via per-role
worktrees), ambiguous milestone-transition timing, no way for a subagent to self-report
token usage, and (new) recap doc-3 merge conflicts from every role appending to one file.
User wanted these formalized as backlog tasks/rules in one governance pass rather than
patched ad hoc.

**Externalized 2026-09-12**: milestone **m-7** created, 7 tasks promoted from drafts and
attached — TASK-55 (plan-v17.md), TASK-56 (milestone-transition-PR template, deps
TASK-55), TASK-57 (Tokens-Estimated procedure/plan-v18, deps TASK-55), TASK-58
(task-graph script, no dep), TASK-59 (git-format trailer verification, blocked on
git-format PR #4 merge — external, no in-backlog dep), TASK-60 (leaf-principle audit, no
dep), TASK-61 (recap doc role-split, deps TASK-55). Full plan text also still lives at
`~/.claude/plans/2-partitioned-popcorn.md`.

**The 6 confirmed items** (now realized as the above 7 tasks under m-7):

1. Per-role worktree + implementer-opens-PR/user-merges — reconfirmed existing plan-v6 rule, no change.
2. **New**: before starting the next milestone, implementer opens a dedicated no-code "proceed to milestone N?" PR; only once _that PR_ is merged on remote does the next milestone start. Reviewer/verify PASS docs remain a necessary precondition, this PR-merge is the sufficient/explicit user-approval gate. Applies only to the implementer role.
3. Milestone reorder: M6 (Virtual Threads) now requires M7 (infra/deploy) fully Done first — was previously ordered before it.
4. Token measurement: researched official Claude Code APIs (hooks have no cost/token fields; `claude -p --output-format json` is real but single-shot-only; OpenTelemetry is heaviest-but-official; Anthropic Usage API is org-level only) — verdict: git-format's existing transcript-JSONL-parsing (GF-96, already merged upstream in `~/githubs/git-format` PR #4) remains the only viable per-commit mechanism. Design: actual tokens auto-recorded per commit (already built); _estimated_ tokens must be a manual heuristic recorded by the orchestrator when assigning a leaf task (based on historical actuals), compared to actual at task completion.
5. **New, user-proposed**: doc-3 (`진행 로그`) is a single file every role appends to → structural merge-conflict generator (same root cause class as the earlier `--doc` list-replace bug and TASK-53 `updated_date` regression). Fix: split into 4 role-owned backlog docs (`진행 로그 (implementer/reviewer/verify/logger)`), each role appends only to its own; doc-3 frozen (no new entries, history kept). Worktree separation does NOT fix this — it's a merge-time conflict across branches, not a live directory race — clarified explicitly to the user.
6. Task-dependency graph doc (`docs/plans/task-graph.md`) must contain **two graph levels in one document**: a milestone-level graph (nodes=M1..M9, edges=milestone dependencies like M7→M6, M9→M2) and a task-level graph (per-milestone Mermaid subgraphs with backlog `dependencies`/`parent_task_id` edges). Generate once for the _entire_ existing backlog (all milestones, not just new ones), then **regenerate on every single new task creation, no exceptions** — this is a hard procedural rule going forward, not a periodic nice-to-have.

See [[recap_doc_role_split]] and [[task_graph_two_levels]] for the two most novel pieces once those get their own memory files.
