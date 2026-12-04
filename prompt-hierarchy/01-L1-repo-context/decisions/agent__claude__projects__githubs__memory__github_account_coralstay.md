---
name: github-account-coralstay
description: 'User''s GitHub account was renamed to "coralstay" (previously coralstay, originally coralstay)'
metadata:
  node_type: memory
  type: reference
  originSessionId: d1f0836d-26cf-4596-b226-078c66e31f5c
  modified: 2026-09-10T07:00:32.138Z
---

The user's GitHub account (id 231006716) was renamed on 2026-09-10: `coralstay` → `coralstay` → **`coralstay`**
(current). All repo URLs now live under `github.com/coralstay/<repo>`. Local `gh` CLI auth (in
`~/.config/gh/hosts.yml`) and local repo git remotes were updated to match — see
[[claude_rails_hook_false_positive]] and [[githubs_backlog_sandbox]] for related `~/githubs` context.

Repos confirmed under `coralstay` as of the rename: aws-launcher, claude-cookbooks (fork),
claude-rails, claude-settings, context-hub (fork), fzf (fork), git-format, gitignore (fork),
langtoolchain, openworker (fork), path-Finder-spring-backend, tree-sitter (fork).

**Resolved (2026-09-10):** `~/githubs/container-database`'s old remote pointed to
`coralstay/dev-env-databases`, which no longer existed anywhere (stale even before the rename). Created a
fresh private repo `coralstay/container-database`, pointed the local remote at it, and pushed the existing
history (`.env`/`local_data/` stay gitignored, only `docker-compose.yaml` is tracked).

**How to apply:** when constructing GitHub URLs or remotes for this user's own repos, use `coralstay` as
the owner, not `coralstay` or `coralstay`.

**Identity cleanup (2026-10-31):** user confirmed coralstay (incl. personal email `[REDACTED_EMAIL]`) and
coralstay are all them and none are used anymore. Global `~/.mailmap` (+ `git config --global mailmap.file ~/.mailmap`)
maps all of them to `coralstay <231006716+coralstay@users.noreply.github.com>`; across ~/githubs `git log --use-mailmap`
now shows a single author. Repos still need a committed `.mailmap` for CI/other clones (done per repo during
source-header rollout, see [[source-header-ssot]]). Old-name MIT LICENSEs (e.g. "Copyright (c) 2026 coralstay") are the user's own.
