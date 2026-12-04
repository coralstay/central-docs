---
name: feedback-shell-testing-caution
description: "Hard-won lessons on safely testing shell installer scripts that touch Homebrew/asdf on the user's real dev machine"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: e7c81aaa-7c60-441b-92b0-a7758381d482
  modified: 2026-08-24T13:19:52.619Z
---

While building and testing `langtoolchain` (see [[project-langtoolchain]]), a few real incidents shaped how
to test this kind of tool safely:

- **Homebrew is never `$HOME`-scoped.** Tried to "sandbox" an uninstall test by overriding `$HOME` to a fake
  directory — `brew uninstall` still ran against the real, system-wide Homebrew and actually deleted `zlib`
  and `asdf` from the real machine. Had to reinstall both to repair it. **Why**: Homebrew's install prefix
  (`/opt/homebrew` or `/usr/local`) is fixed and global, unrelated to `$HOME`. **How to apply**: any phase
  that calls `brew install`/`brew uninstall` for real must be tested with `--dry-run` unless you genuinely
  intend to mutate the real system; only asdf-scoped state (`$ASDF_DATA_DIR`) is safely sandboxable via env
  var override.
- **Real execution testing catches bugs static review misses, and vice versa.** In the same session: running
  the actual uninstall against a realistic rc file (not just `--dry-run`) surfaced that the Java-home sed
  pattern silently never matched on macOS's BSD `sed` (its `\|` alternation is a GNU extension) — that bug
  survived multiple earlier `--dry-run`-only regression passes undetected. Separately, `shellcheck -s bash`
  caught a `set -e`-masking pattern (`export VAR="$(cmd)"`) that no amount of execution testing would have
  surfaced (the command always happened to succeed in this environment). **How to apply**: for bash-heavy
  projects, run both `shellcheck` AND real (not just dry-run) execution against realistic fixture data before
  calling a change verified — neither alone is sufficient.
- **Confirmed after use, not corrected**: this user is comfortable with agents finding and immediately fixing
  small, well-understood, low-blast-radius bugs (not just cataloging them) as long as each fix is verified
  (re-run tests, reproduce-then-fix-then-reconfirm) and logged — they use a `backlog.md` CLI board
  (see [[reference-langtoolchain-backlog]]) for this, want the "why the bug existed" explained plainly in the
  task description but explicitly do NOT want that narrative style repeated in user-facing docs like README
  (they pushed back once: "철학? 같은거 만들지마" — keep README sections practical/plain, not framed as
  discovery stories or abstract "philosophy").
