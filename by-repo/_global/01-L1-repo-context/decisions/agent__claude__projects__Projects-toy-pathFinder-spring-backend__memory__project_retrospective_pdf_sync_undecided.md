---
name: project-retrospective-pdf-sync-md-first
description: "md is the source of truth for the retrospective doc; PDF is a secondary derived artifact — direction decided 2026-08-20, implementation still pending"
metadata: 
  node_type: memory
  type: project
  originSessionId: 798063fd-db0f-4c3a-bbe8-bd73f29738b4
  modified: 2026-08-20T10:12:48.963Z
---

`docs/adhoc-retrospectives/2026-08-20-official-docs-watch-github-actions.md` and its rendered
`human-review/2026-08-20-official-docs-watch-github-actions.pdf` can drift: existing CI checks
(`check-mirror-sync.sh`, `check-freshness.sh`) verify §7 code blocks and the Date/filename, but
nothing verifies the committed PDF actually reflects the current md content. Editing prose in the
md (outside §7 code blocks) passes both gates even if the PDF is now stale. Also noted: the PR
gate (`retrospective-doc-check.yml`) only triggers on `pull_request`, never re-runs on merge to
main, so nothing enforces sync at merge/deploy time either.

Two options were discussed 2026-08-20:
- **A**: stop committing the PDF to git; render on-demand/CI-artifact-only (matches how most repos
  handle generated docs — no committed artifact means nothing can go stale).
- **B**: keep committing the PDF, but add a PR-blocking check that re-renders from the current md
  and fails if it differs from the committed PDF (codegen-drift-check pattern).
A periodic cron-based regeneration was ruled out as unusual for this kind of in-repo drift — crons
fit detecting *external* change (like doc-watch's GitHub release watch), not a file that already
changes whenever a human edits the md in the same repo.

**Decision (2026-08-20)**: "md가 우선하는 걸로 하자" — md is authoritative; the PDF is a secondary,
derived convenience artifact. This leans toward option A's spirit (don't treat PDF staleness as
something requiring an enforcement gate), but the user explicitly said to only record this as a
principle for now — no code/workflow changes yet ("아니다 둘다 기록으로해").

**Why**: user went back and forth between A/B without committing to either implementation, then
settled on the underlying principle (md > PDF) while declining to act on it yet.

**How to apply**: when this resurfaces, don't re-litigate A vs B from scratch — start from "md is
authoritative, PDF is secondary" and ask only how far to take that (e.g., drop PDF from git per A,
or just deprioritize strict sync without removing it). Don't implement any code/workflow change
(removing PDF from git tracking, editing `retrospective-doc-check.yml`, editing doc §2/§4) without
the user explicitly asking to act on it. Related: [[project_doc_watch_scope]] (this repo is
personal-workflow-scale, not team CI).
