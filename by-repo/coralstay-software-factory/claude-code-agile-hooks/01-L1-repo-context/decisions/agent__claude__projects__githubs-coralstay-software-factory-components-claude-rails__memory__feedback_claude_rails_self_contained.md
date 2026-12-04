---
name: claude-rails-self-contained
description: "claude-rails rules and their rationale must be self-contained — never follow, cite, or depend on other projects' conventions (e.g. git-logbook/git-format)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: e1433229-6e83-47c3-8e9e-f1eb5568865f
  modified: 2026-10-03T03:25:56.520Z
---

claude-rails must not know about other projects. Its rules (commit style, merge policy, workflow) and their justification live inside this repo; never write "follow git-logbook" or cite another repo's decisions/docs as the basis.

**Why:** user said on 2026-10-03 that deferring to another project's conventions raises coupling ("결합도를 높이는 방법이야. 몰라야 돼").

**How to apply:** when writing decisions, drafts, README, or memory for claude-rails, ground evidence in this repo's own observations. Existing references to git-format (decision-10, DRAFT-9, TASK-24) are coupling to remove when those items are next touched (Done tasks stay as historical record). Related: [[always-rebase-merge]].
