---
name: project-langtoolchain
description: Current state and next steps for the langtoolchain repo (asdf-based macOS multi-language installer)
metadata: 
  node_type: memory
  type: project
  originSessionId: e7c81aaa-7c60-441b-92b0-a7758381d482
  modified: 2026-08-24T13:19:37.841Z
---

`langtoolchain` (`~/langtoolchain`, GitHub `coralstay/langtoolchain`) is a macOS CLI tool
that bootstraps Homebrew + asdf and installs Node.js/Java/Python/Rust/Go via a `curl | bash` one-liner.
Originally started life as `EasyEnv` (a personal zsh dotfile-setup repo) and was fully rewritten this
session into the current bash-3.2-compatible, modular `install.sh`/`uninstall.sh` + `scripts/{install,uninstall}/*.sh`
structure.

**As of 2026-08-24, end of session**: core install/uninstall pipeline is complete and working, including a
`--local[=DIR]` version-pinning feature (global `asdf set -u` vs per-directory `asdf set`, scope carried via
a `# scope: ...` comment line in the selection file, see `read_scope()` in `scripts/lib.sh`). All work is
committed and pushed to `origin/main`.

**Where the remaining work lives**: a `backlog.md` CLI board was added partway through (see `TASK-1` in the
board for why — Done-status tasks there are retroactively-recorded pre-backlog work, not planned-then-executed
work). Check current status with:
```
export ASDF_DATA_DIR="$HOME/.asdf"; export PATH="$ASDF_DATA_DIR/shims:$PATH"
cd ~/langtoolchain
backlog overview          # counts
backlog task list -s "To Do" --plain
backlog milestone list    # 6 epics: 설치/제거 파이프라인 검증, 대화형 CLI & 버전 고정, 예외 처리 & 플랫폼 검증, 문서화, 코드 품질
```

**Critical path among the ~18 real remaining To-Do items** (excludes the 9 story-container tasks, which just
mirror their children's status): `TASK-6` (curl\|bash real remote install), `TASK-9` (Python fresh install —
it's the only language that compiles from source, never actually run this session), and `TASK-20` (Homebrew
bootstrap-from-nothing) are the three root blockers with no dependencies of their own; `TASK-35` (real clean
macOS) and `TASK-34` (Intel Mac) depend on those.

Related: [[feedback-shell-testing-caution]], [[reference-langtoolchain-backlog]]
