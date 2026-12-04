---
name: project-shared-worktree-hookspath-hazard
description: git-format's own core.hooksPath/commit.template repeatedly get clobbered to a stale sandboxed-session temp path, shared across all worktrees of this repo — check and fix before trusting local trailers.
metadata:
  type: project
---

This repo's `.git/config` (`core.hooksPath`, `commit.template`, and apparently also `user.name`/
`user.email` in at least one observed case) lives in the **shared common git dir** — `git worktree`
does not isolate these unless `extensions.worktreeConfig` is enabled (it is not, confirmed
2026-09-19). Something in the sandboxed Bash-tool environment used across sessions/subagents
repeatedly points `core.hooksPath` at a temp directory (`/var/folders/.../tmp.XXXXXXXX/hooks`) that
no longer exists, silently disabling every local git-format hook (commits then go through with none
of `Task-Id`/`AI-Tool`/`Tokens-Used`/etc. trailers attached — no error, just quietly missing).

Observed repeatedly across separate sessions: GF-96's own finalization notes hit it once
(`tmp.kyByl4Bz3k`), a GF-97 follow-up commit hit a different stale path (`tmp.IrJmXxj3Zy`) minutes
after a clean push, and GF-98's implementation session hit yet another (`tmp.UhcyCPLM8G`) that had
also propagated back into the main repo and a sibling worktree by the time GF-98 finished — because
all three (main repo + 2 worktrees) share the same underlying config.

**Why:** none of this is a bug in git-format's own code (`install.sh`/`hooks/*` are correct) — it's
an artifact of how sandboxed Bash sessions in this environment interact with a shared git config
across concurrent worktrees of the same repo. git-format can't fix this from inside its own hooks.

**How to apply:** before trusting that a commit in this repo (in any of its worktrees) actually ran
the git-format hooks — especially before treating a missing trailer as a real finding — run
`git config --get core.hooksPath` first. If it points at a `tmp.*` path (check with `[ -d
"$(git config --get core.hooksPath)" ]`), fix it with `./install.sh --no-global .` in that same
worktree (safe, idempotent, only touches local git config, not hook logic) before continuing. Expect
to have to redo this in a worktree after other concurrent sessions/subagents have been active, since
the fix in one worktree can get clobbered by another worktree's sandboxed session shortly after.
