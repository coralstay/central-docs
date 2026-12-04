---
name: project-langtoolchain-posix-conventions
description: "langtoolchain repo conventions - POSIX sh only, verification loop, backlog CLI usage"
metadata: 
  node_type: memory
  type: project
  originSessionId: d8a66224-6121-49ce-ac35-4ee5cbbcd07d
  modified: 2026-08-29T12:38:13.224Z
---

langtoolchain (coralstay/langtoolchain, public, MIT) is a macOS `curl | sh` installer for Node/Java/Python/Rust/Go via asdf + Homebrew. As of 2026-08, the entire codebase was converted from bash to strict POSIX sh (visual style still follows Google's shell style guide - 2-space indent, snake_case - but the compatibility layer is POSIX, not bash).

**Why:** Explicit user policy: adopt Google style guide's visual rules but replace its bash-specific "Bashisms" guidance with POSIX sh equivalents, project-wide. `local` is the one deliberate non-POSIX exception (supported by all real POSIX shells incl. dash).

**How to apply:**
- Never introduce bash-only syntax (`[[ ]]`, arrays, process substitution, `BASH_REMATCH`, `pipefail`, `&>`, `${BASH_SOURCE[0]}`) — this repo has no bash dependency anywhere, including tests.
- Standard verification loop after any shell script change: `shellcheck -s sh <files>` (see [[feedback-shellcheck-after-edit]]), `dash -n <files>` for real POSIX syntax checking (macOS's own `/bin/sh` is bash-in-posix-mode and too lenient to catch real bashisms), and the shellspec suite under `spec/` run twice — once as `shellspec` (bash) and once as `shellspec --shell dash`.
- The `backlog` CLI (Backlog.md) is the project's task tracker (`backlog/tasks/task-N - slug.md`). User wants every non-trivial finding (bug, gap, design decision) recorded as a task before or while fixing it, with acceptance criteria and evidence comments citing how it was verified.
- Never push without being asked, but the user has been consistently asking for push after each logical batch of backlog work completes ("백로그 완료하면 커밋 푸쉬").
- CI: `.github/workflows/e2e-verify.yml` runs real end-to-end install/uninstall cycles on GitHub-hosted macOS runners (arm64 + Intel), workflow_dispatch only. Public repo → macOS runner minutes are free/unlimited, no quota concerns.
- Test-safety hazard specific to this repo: `scripts/uninstall/05_purge_asdf_core.sh` and similar phases can run real `brew uninstall`/`asdf uninstall` against the machine actually running the tests if a spec's PATH-restriction trick to hide `brew`/`asdf` gets silently defeated by a later code change (e.g. `ensure_brew_on_path()` re-adding Homebrew's fixed install prefix unconditionally). A near-miss on 2026-08-28 (TASK-81) actually triggered a real `brew uninstall asdf` on the dev machine this way. Prefer `Mock <cmd>` (shellspec) over PATH restriction alone for any spec exercising a script that can reach a real system-mutating command — Mock wins the PATH lookup regardless of what the script under test does to PATH afterward. After any change to a phase script that touches brew/asdf, re-run the specs that exercise it and diff real system state (e.g. `brew`'s own install receipt timestamps) as a sanity check, not just "tests passed".
- Language split (decided 2026-08-29, m-6/TASK-96.2): every user-facing runtime string in `scripts/` (log/step/die/prompt text) is English — a Korean/English mix was found during a UX pass and the user chose to unify on English rather than Korean. Everything else in the repo stays Korean: code comments, backlog task titles/descriptions, commit messages, and most of README's prose (only README's literal quoted-output transcript blocks were updated to match the new English strings). Keep new user-facing strings in `scripts/` English; keep new comments/backlog/commits Korean.
- `/backlogging` custom command (`.claude/commands/backlogging.md`) exists in this repo too now (copied from aws-launcher) — see [[reference-backlogging-command]]. Turns a plan/discussion into an Epic(milestone)->Story->Task backlog structure via the `backlog` CLI, planning only, no implementation as part of running it.
