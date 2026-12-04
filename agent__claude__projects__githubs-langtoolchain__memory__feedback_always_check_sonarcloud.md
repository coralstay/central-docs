---
name: feedback-always-check-sonarcloud
description: SonarCloud must be part of the standard verification checklist for this project, alongside shellspec/shellcheck, not a one-off setup step
metadata:
  type: feedback
---

Whenever doing a verification/final-check pass in the langtoolchain project (after merging
work, before reporting a milestone/task complete), check SonarCloud's quality gate status
and open issues for the project (`amosqp` org, `coralstay_langtoolchain` project) in addition to
`shellspec` (sh/bash/dash) and `shellcheck -s sh` — not just shellspec/shellcheck as had been
the routine before SonarCloud was adopted (decision-13).

**Why:** stated explicitly (2026-09-05) — "소나큐브도 달았자나 그것도 늘 항상 체크하도록"
(we set up SonarCloud too, so always check that as well) — right after a verification pass
that only ran shellspec/shellcheck, omitting SonarCloud entirely despite it having just been
integrated (TASK-152, decision-13/14).

**How to apply:** add a SonarCloud check to the same points in the workflow where shellspec/
shellcheck already run as a matter of course — after merging a task/milestone's work into
main, and before declaring work "done" to the user. Useful checks: quality gate status via
`https://sonarcloud.io/api/qualitygates/project_status?projectKey=coralstay_langtoolchain`
(public, no auth needed per 2026-09-04 testing) and open issue count via
`https://sonarcloud.io/api/issues/search?organization=amosqp&componentKeys=coralstay_langtoolchain&resolved=false`.
Note SonarCloud only analyzes what's actually been pushed to GitHub (CI-based analysis runs
on push/PR to main per `.github/workflows/sonarcloud.yml`) — local-only merges won't show up
until pushed, so push first if a fresh check is needed.
