---
name: practice-pipeline-redesign
description: Practice-code pipeline redesign (templates → book code verbatim + grounded LLM generation); spec file and who implements it
metadata:
  node_type: memory
  type: project
  originSessionId: a5645386-7d9e-405f-8ca5-e96f666b6b8d
  modified: 2026-11-29T10:04:07.058Z
---

As of 2026-11-29, the user decided to replace the template-based practice code generation (courseware_audit_20 + context_exercises templates caused 60–97% duplicate target code across 13 books) with: book code verbatim when present, Gemini-generated grounded code otherwise, execution-verified.

The full agreed spec is `prompts/llm-practice-pipeline.md` (untracked, not committed). Implementation is being done by the user in **Antigravity**, not by Claude Code subagents.

**Why:** The user drives implementation in another tool; Claude's role in this session was investigation and spec writing.
**How to apply:** If asked about this work later, read that spec first and check the repo/branches for what Antigravity actually implemented before assuming state. Don't re-open decisions in §3/§6 of the spec.
