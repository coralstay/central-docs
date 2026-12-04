---
name: license-agpl
description: "User-written code managed under ~/githubs is AGPL-3.0-only; external OSS there and code outside ~/githubs are not covered"
metadata:
  node_type: memory
  type: user
  originSessionId: f8a26667-53d6-4acf-88a2-c199b81c3dff
  modified: 2026-10-30T19:08:23.742Z
---

User rule (2026-10-31): source code managed under `~/githubs/` is licensed AGPL-3.0-only — scope is ONLY ~/githubs,
not every piece of code the user writes elsewhere (e.g. ~/.claude hooks, other dirs). Within ~/githubs, exceptions are external
open source — `~/githubs/opensource/`, vendored code, and code ported from upstream projects (e.g. agile-hooks
hooks ported from karanb192/claude-code-hooks, MIT, recorded in THIRD_PARTY_NOTICES.md).

**Why:** user's stated licensing policy for their workspace.

**How to apply:**
- SPDX id is `AGPL-3.0-only` (user decided 2026-10-31, NOT -or-later). Use it in source headers ([[source-header-ssot]]).
  Existing READMEs say plain "AGPL-3.0" (deprecated SPDX id) — align to -only when touching them.
- Done 2026-10-31: every ~/githubs repo now has an AGPL-3.0 LICENSE and "-only" wording (MIT repos omnivim,
  dev-toolchain, devOps-LifeCycle, handcrafted-cpp relicensed — sole author). Five repos with book/third-party material
  in history (handcrafted-cpp, coding-style, omnivim, handcrafted-java, databases) were re-initialized and their GitHub
  repos recreated (Private); old history backed up in ~/githubs-backup/2026-10-31/. Book material stays local, gitignored.
- Public repos (factory + components) only accept main changes via PR (ruleset, merge method "merge", 0 approvals);
  Claude's hooks forbid `gh repo delete` and pushes to main — hand those to the user as scripts.
- Exception (user decision 2026-11-01): kernel-side BPF code in dev-tools/ebpf-wire-to-code-tracer stays GPL-2.0
  (progs/, tracer_kernel.c, kray_bpf_core_compat.h, test_progs.c, Makefile) — documented in its LICENSING.md.
- All repos must have main locked (ruleset "main-protect": PR required, signed commits, no force-push/deletion).
  Free plan can't protect private repos → apply right after making them public
  (~/githubs-backup/2026-10-31/publish-and-protect.sh).
