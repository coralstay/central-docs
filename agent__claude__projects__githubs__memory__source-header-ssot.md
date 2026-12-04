---
name: source-header-ssot
description: User wants source files + their header comments (YAML frontmatter in comments) to be the SSOT for project state across all their code; tool = dev-tools/source-header
metadata:
  node_type: memory
  type: project
  originSessionId: f8a26667-53d6-4acf-88a2-c199b81c3dff
  modified: 2026-10-30T18:57:29.480Z
---

Decided 2026-10-31: the SSOT for project state and simple source management is each source file's
top-of-file comment block holding YAML frontmatter (Backlog.md field names: created_date, updated_date,
labels; plus title, description, authors, license (SPDX), status draft/review/published/deprecated/archived, task).
Applies to ALL code the user writes under ~/githubs (not just backlog projects).

**Why:** user wants state to live with the code, not in separate docs; Backlog.md cards only carry workflow
(AC/DoD/branch) and are cross-checked against headers via `task:`.

**How to apply:**
- Tool lives at `~/githubs/dev-tools/source-header` (standalone, stdlib-only, must work without Claude Code).
- Enforcement = git pre-commit + CI; Claude Code hook is optional extra only.
- Executables live as symlinks under `~/githubs/bin/` (`bin/source-header`).
- Git hooks (decided 2026-10-31): every project uses `git config core.hooksPath .githooks` (committed dir) with
  per-hook dispatchers running `<hook>.d/*` one-liners that call bin commands. Hook host = coding-agent-git-commit-tool
  (its DRAFT-22); source-header only exposes `source-header hook pre-commit`. Earlier bin/git-pre-commit symlink idea is dropped.
- Global commit.gpgsign uses the `human` key, so Claude's commits are human-signed; user knows and keeps it as is.
  Still never create `Plan-Approved` commits — ask the user to.
- User asks "how does it work / how is it used" repeatedly before approving — explain concrete usage + runtime flow up front.
- Related: [[githubs-backlog-sandbox]]
