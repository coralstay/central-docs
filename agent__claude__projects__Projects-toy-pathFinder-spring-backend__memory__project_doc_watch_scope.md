---
name: project_doc_watch_scope
description: "doc-watch GitHub Actions (release/tag watch) is scoped for personal-project use, not team practice — user confirmed this assessment"
metadata: 
  node_type: memory
  type: project
  originSessionId: e7fc3a49-be83-48f9-8b02-b816b1a3b523
  modified: 2026-08-19T05:35:06.583Z
---

The `doc-watch` GitHub Actions pipeline (`.github/workflows/doc-watch-check-updates.yml` + `.github/scripts/doc-watch/*`, see `docs/adhoc-retrospectives/2026-08-18-official-docs-watch-github-actions.md`) is a good fit for this project's personal workflow ("스택 고정 + 신호 뜨면 그때 논의") but not suited for team/real-work use as-is. User (coralstay) explicitly agreed with this assessment on 2026-08-19.

**Why:** Two structural issues make it weak for team adoption: (1) release/tag detection for the 56 tracked technologies largely duplicates what Renovate/Dependabot already do better (proper semver comparison, grouping, PR automation) — this script does naive string comparison (`normalized_tag != pinned_version`), which can misfire on pre-release tags; (2) 42 of 56 tracked entries are `planned` (not yet actually used in the codebase), so weekly auto-generated issues are mostly noise about libraries nobody has adopted yet, risking alert fatigue in a team setting. The one genuinely non-redundant part — `fetch-official-doc.sh`'s raw doc snapshots that give AI coding assistants current framework context — is fully manual and decoupled from the automated release-watch, so it doesn't inherit the noise problem.

**How to apply:** If the user asks about extending doc-watch to a team/shared repo, default recommendation: track only `implemented` sources (drop `planned`), or replace the release-watch half with Renovate/Dependabot and keep only the raw-snapshot scripts. Don't suggest scaling this pipeline up as-is for team use — that direction was already considered and rejected.
