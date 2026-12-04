---
name: project-repo-rescope-2026-08
description: "RESOLVED: langtoolchain went private 2026-08-28 over scope concerns, but the rescope-into-a-fresh-repo plan was dropped — work continued and shipped in the same coralstay/langtoolchain repo, made public again"
metadata: 
  node_type: memory
  type: project
  originSessionId: d8a66224-6121-49ce-ac35-4ee5cbbcd07d
  modified: 2026-08-30T05:12:08.928Z
---

**Resolved (2026-08-29/30):** despite the halt described below, the user did NOT end up moving to a fresh repo. Work continued directly in `coralstay/langtoolchain` — extensive feature work (companion tools, arrow-key TUI), a full POSIX printf/echo pass, README rewrites (English unification + macOS-only/personal-tooling disclosure), and the repo was explicitly made public again. Treat the "redo in a fresh repo" plan below as abandoned; the existing repo, backlog history, and shellspec suite are the ongoing project, not something superseded.

On 2026-08-28 the user deliberately switched `coralstay/langtoolchain` from public to private, intending to move files into a fresh repo and republish it public. Partway through picking `.gitignore` candidates (directory-by-directory), the user stopped and said "프로젝트가 섞였네" (the project got mixed up) and then "이 프로젝트 범위에 맞게 다시 프로젝트를 하는게 나을듯" (better to redo the project to fit its scope) — deciding to halt and reconsider rather than patch the existing repo.

**Why:** Echoes an earlier scope discussion in the same session: langtoolchain's core mission is "install compilers," but the repo had grown to include a large POSIX-conversion effort, an 87+ task `backlog/` history, a 99-example shellspec suite, e2e CI, and heavily-elaborated bilingual READMEs — all built up over one long session. When actually deciding what to carry into a fresh public repo, the user seems to have judged that this accumulated scope doesn't match what they now want the shipped project to be.

**How to apply:** If a future session picks this back up, don't assume the old repo's full surface area (tests, CI, backlog, docs) should be preserved as-is in whatever "redone" project follows — the user explicitly wants to re-derive scope, not carry everything over by default. Ask what the new intended scope is rather than resuming the file-by-file gitignore triage where it left off. Also note: the user separately mentioned wanting a **new LICENSE** (previous one may not fit) and plans to **rewrite the README from scratch**, and mentioned experimenting with whether consistently-formatted git commit messages give an AI useful context in this kind of AI-collaborated project — that's part of their motivation for keeping commit-message formatting disciplined going forward, independent of the rescoping decision.

No destructive action was taken before the halt — no `.gitignore` was written, no files were moved, no new repo was created. The private-repo switch itself was already done by the user directly, not by Claude.
