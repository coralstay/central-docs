---
name: feedback-pr-merge-override
description: 'User can explicitly authorize this session to merge PRs directly, overriding the project''s default "user merges manually" rule — scoped, not standing.'
metadata:
  node_type: memory
  type: feedback
  originSessionId: e04888fc-c7b2-4495-9497-0b03c8a13e99
  modified: 2026-09-18T14:07:04.167Z
---

Default project rule (plan-v6, see [[plan-v1-invariants]]) is: this session opens PRs but the
user merges them manually (no squash, merge-commit style). On 2026-09-18 the user explicitly
said "머지도 네가하렴" (merge it yourself too), authorizing this session to run
`gh pr merge --merge` directly for a specific batch of housekeeping PRs.

**Why:** Sped up a multi-PR cleanup sequence (M6 milestone removal, M9 governance commit,
plan-v1 rewrite) where waiting for manual merge between each dependent PR would have blocked
progress.

**How to apply:** Treat this as a one-time scope override, not a new standing rule — continue
defaulting to "open PR, ask user to merge" unless the user re-authorizes direct merging for a
given batch of work. Do not assume it applies to PRs opened by the bootstrapped
implementer/reviewer/verify sessions (their session prompts still encode the original
user-merges rule).
