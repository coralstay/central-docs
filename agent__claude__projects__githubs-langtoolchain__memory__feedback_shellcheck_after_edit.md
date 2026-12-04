---
name: feedback-shellcheck-after-edit
description: User wants shellcheck run every time shell script code is edited in this project
metadata: 
  node_type: memory
  type: feedback
  originSessionId: d8a66224-6121-49ce-ac35-4ee5cbbcd07d
  modified: 2026-08-28T04:34:12.767Z
---

Always run `shellcheck` (with `-s sh` for this repo's POSIX-only scripts) immediately after editing any `.sh` file, before moving on or reporting the change as done.

**Why:** User explicitly said "항상 쉘 체크 돌리고 코드 수정했으면" (always run shellcheck after modifying code) mid-session, after several rounds of shell script edits.

**How to apply:** Treat `shellcheck -s sh <changed files>` as a mandatory step of the edit loop for shell scripts in [[project-langtoolchain-posix-conventions]] (and any other shell-heavy project), not an optional nice-to-have. Pair it with `dash -n` syntax checks and the project's shellspec suite where those exist — see [[project-langtoolchain-posix-conventions]] for the full verification loop used in this repo.
