---
name: always-rebase-merge
description: "claude-rails merge rule — local integration is rebase + ff-only, remote GitHub PRs merge with a merge commit"
metadata:
  node_type: memory
  type: feedback
  originSessionId: e1433229-6e83-47c3-8e9e-f1eb5568865f
  modified: 2026-10-03T03:32:05.387Z
---

Local and remote integration follow different rules in `claude-rails` (decision-11):

- **Local (trunk-based):** `main` is the trunk; a task branch appends work on top of latest `main`, so it always catches up by `git rebase main` (never by merging main in) — even after the branch was pushed. Integrate with `git merge --ff-only`. Never create a merge commit locally. Only `main`'s history is off-limits for rewriting.
- **Remote (GitHub PR):** merge with an explicit merge commit — `gh pr merge --merge`. Never `--rebase` or `--squash`.

**Why:** user stated this on 2026-10-03, correcting both the older "always rebase" rule (decision-5) and decision-10's "never rebase". Unpushed local commits can be rewritten freely; GitHub's rebase/squash re-creates already-shared commits with a new committer (coralstay → coralstay, observed in this repo), so remote integration must preserve commit objects.

**How to apply:** after a remote merge commit, sync local `main` with `git pull --ff-only`. Push and PR merges still need human approval (decision-4). Do not justify or source this rule from other projects — see [[claude-rails-self-contained]].
