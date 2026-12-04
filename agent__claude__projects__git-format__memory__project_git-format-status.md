---
name: project-git-format-status
description: git-format repo (github.com/coralstay/git-format) build status and next-session resume point
metadata: 
  node_type: memory
  type: project
  originSessionId: 6de884d5-1243-4b96-be61-ddede05bf9db
  modified: 2026-08-24T13:19:05.078Z
---

git-format (github.com/coralstay/git-format) is a language-agnostic git commit
convention + hook framework (Conventional Commits, --no-verify bypass
detection, AI-attribution footers, per-language checks for TS/Python/Java/
C++/SQL). Built entirely across a single long session on 2026-08-24, tracked
via `backlog.md` CLI (tasks GF-1 through GF-40) inside the repo itself.

As of 2026-08-24: GF-1~22 and GF-29~40 are Done, merged to `main`, pushed.
main is clean and in sync with origin. GF-23~28 remain To Do — these are the
back half of an ISO/IEC 25010 + ISO/IEC 29119-4 robustness-testing plan
(decision-7 in the repo's backlog/decisions/).

**Why: user paused mid-decision on scope.** When last asked whether to do
all 6 remaining tasks or just the two that seemed substantive, the user said
"하긴 해야될거야" (guess it does need doing) but didn't pick a scope before
ending the session, then explicitly asked to save a resume point instead.

**How to apply**: at the start of the next git-format session, read GF-23's
backlog comment (`backlog task view GF-23 --plain`, or read the file in
`backlog/tasks/`) for the full pause-point note, and re-ask the user whether
to do GF-23~26 (format-coverage-style tests: commit-msg equivalence/boundary
tests, dispatcher multi-language tests, post-commit state-transition tests,
install.sh portability tests) + GF-27 (shell-injection safety via malicious
branch names/commit messages) + GF-28 (GitHub Actions robustness: shallow-
clone behavior, GITHUB_TOKEN permission scoping) — or just 27/28, which the
assistant argued were the two with real teeth. Don't assume; the user's
answer wasn't captured before the session ended.

Also worth knowing for future sessions: this session found and fixed 10 real
bugs via `/code-review` (GF-30~39) that ad-hoc manual testing had missed —
e.g. the merge-commit exemption in commit-msg never actually fired (wrong
hook-argument assumption), a stale verification marker could defeat
--no-verify detection, and the CI backstop (verify.yml) was silently a
no-op for C++/SQL checks because nothing was staged in the checkout. Real
GitHub Actions runs (not local simulation) surfaced additional
platform-specific issues (shellcheck version differences, tool paths
differing between macOS/Homebrew and ubuntu-latest) — real CI verification
mattered more than local testing throughout this build.
