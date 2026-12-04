---
name: feedback-spring-doc-citations
description: "Every Spring-related code decision must be commented with the specific local doc file/section it's based on"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: e06aa1d1-190f-4c97-b875-fc87c45095c6
  modified: 2026-08-18T03:53:31.733Z
---

Whenever code in this curriculum reflects something learned from Spring official docs (a starter name, an annotation's package, a config property, a behavior), add a short comment next to that code citing the specific doc file (and section/anchor if applicable) under `references/` that it came from.

**Why:** The user explicitly asked to combine Claude Code learning with genuinely learning Spring from its official docs, not just from Claude's own training knowledge — the citation makes it traceable and checkable. This is an explicit exception to the general "don't over-comment" default, scoped to this project only. See [[reference_spring_docs_local]] and [[project_claude_code_curriculum]].

**How to apply:** Format like: `// ref: spring-boot-docs testing/test-modules.adoc — @WebMvcTest lives in spring-boot-webmvc-test`. Apply retroactively when touching old code and going forward for all new Spring code in this repo. Don't do this for plain Java/generic code with no Spring doc basis — only cite when a doc genuinely informed the decision.
