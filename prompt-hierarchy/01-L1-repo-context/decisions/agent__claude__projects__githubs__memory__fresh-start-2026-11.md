---
name: fresh-start-2026-11
description: "User's end goal (2026-11-01) — archive all old repo histories, re-init every ~/githubs repo as coralstay <[REDACTED_EMAIL]>, redesign GitHub security/auth with separate human vs AI signing keys"
metadata:
  node_type: memory
  type: project
  originSessionId: f8a26667-53d6-4acf-88a2-c199b81c3dff
  modified: 2026-11-12T04:02:12.950Z
---

User's stated end goal ("결국 이게 내가 하고 싶은 일", 2026-11-01):
1. Archive every existing repo's history: GitHub → transfer to a free org `coralstay-archive` (Private + Archived);
   local → `git clone --mirror` into `~/githubs-archive/2026-11-01/` (plus bundles in ~/githubs-backup/).
2. Delete .git in ALL ~/githubs repos and restart with identity `coralstay <231006716+coralstay@users.noreply.github.com>`.
   CORRECTION 2026-11-02: user does NOT want their email public — gmail ([REDACTED_EMAIL]) is the private
   primary account email only; commits use the GitHub noreply address; GitHub settings "Keep my email private" and
   "Block command line pushes that expose my email" stay ON; no gmail in any repo file (contact = GitHub Issues/profile). No coralstay / coralstay / coralstay anywhere in new history or files.
3. Rebuild GitHub security & auth: human key in Mac Secure Enclave via Secretive (Touch ID per signature), separate
   file signing keys per AI agent — Claude Code (`ai-claude-code`) AND Antigravity (`ai-antigravity`); the user
   reminded that Antigravity is also an agent here. allowed_signers principals separate them; humanSigners stays
   ["human"]. Repo baseline (rulesets, secret scanning, Dependabot, Actions perms) enforced by a central workflow in
   coralstay/coralstay. Repos go public one by one after baseline checks.

**Why:** clean identity + verifiable human-vs-agent provenance; old history had personal data and book material.
**How to apply:** plan file ~/.claude/plans/giggly-kindling-snowglobe.md. Related:
[[license-agpl]], [[source-header-ssot]], [[github-account-coralstay]], [[reference-secretive-short-read]].

**Status at end of session 2026-11-06** (verify before relying on it; 2026-11-12 이후의 공개 전환·병합 상태는 [[public-release-2026-11-12]] 참고, 아래 "Next"·"Unpushed" 목록은 낡았다):
- Done:
  - 17 repos re-initialized (human-signed first commit, Verified, Private); 18 archives in coralstay-archive.
  - Ops cards moved out of source-header into a new private repo `coralstay/upkeep` (`~/githubs/upkeep`): TASK-1..6 = old TASK-17..22; 16 friction drafts (label `friction`).
  - New private repo `coralstay/troubleshooting` holds `troubleshooting-1.md` (Secretive short read).
  - All 20 coralstay repos allow merge commits only (squash and rebase off), so human-signed Plan-Approved commits survive merges.
  - agile-hooks: TASK-74 (test git isolation) and TASK-72 (human signature = %GK fingerprint pinned in `~/.claude/hooks/claude-code-agile-hooks/human-signers`; allowedSignersFile and verify programs pinned with -c) are merged (PR #1, #2) and installed.
- Process rules:
  - The user signs Plan-Approved in a separate terminal. `!` runs inside Claude's env and signs with the AI key.
  - Agents can't run `gh pr merge` (hook), so the user merges.
  - upkeep edits need an In Progress card.
- Next:
  - agile-hooks TASK-75 (gate by the command's/file's target repo instead of the session cwd: cd, git -C, BACKLOG_CWD; deny if unknown) is promoted and waits for Plan-Approved. Then TASK-73 (Manual-Verified Done gate) and commit-tool GF-151 (pre-push card-gates). TASK-67 is now timeout recovery only. Draft-10 (gh api main-write paths) is unpromoted.
  - After TASK-73: close upkeep TASK-2/3/4 with Manual-Verified. Re-close source-header TASK-3/16, which went Done through the branch gap.
  - upkeep TASK-3 AC #4 still needs an Antigravity-signed commit Verified on GitHub.
  - ebpf and handcrafted-python cleanup (upkeep draft) waits for Antigravity.
  - Also pending: shrinking the gh token scopes (delete_repo, admin:org); the doctree Drive sharing check before publishing (upkeep TASK-6); an upkeep runbook README that still says "post to #577" (posting is deferred).
- Unpushed at session end:
  - upkeep task/TASK-1 (53 commits)
  - source-header task/TASK-20 (6)
  - commit-tool task/GF-150 (5)
  - agile-hooks main (6 local: TASK-75 card etc.)
  - troubleshooting: 1 uncommitted header edit
