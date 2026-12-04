---
name: reference-spring-docs-local
description: "Local sparse-checkout copies of Spring official docs, used during the Claude Code curriculum"
metadata: 
  node_type: memory
  type: reference
  originSessionId: e06aa1d1-190f-4c97-b875-fc87c45095c6
  modified: 2026-08-18T03:33:41.646Z
---

Spring official documentation is mirrored locally in `~/claude-code-training/references/` via sparse-checkout (docs-only, blobless shallow clones — no source code):

- `references/spring-boot/documentation/spring-boot-docs` — Spring Boot reference docs (entry: `src/docs/antora/nav.adoc`)
- `references/spring-boot/documentation/spring-boot-actuator-docs` — Actuator docs
- `references/spring-framework/framework-docs` — Spring Framework reference docs (entry: `modules/ROOT/pages/index.adoc`)

Format is Antora/AsciiDoc (`.adoc`). Full list and refresh instructions in `references/README.md`.

**How to apply:** Prefer these local docs over WebSearch/WebFetch when answering Spring implementation or concept questions inside this project, per [[project_claude_code_curriculum]]. Spring Security and Spring Data repos are planned to be added the same way (sparse-checkout) when the curriculum reaches Phase 2 / Phase 5 — check if they exist yet before assuming they don't.
