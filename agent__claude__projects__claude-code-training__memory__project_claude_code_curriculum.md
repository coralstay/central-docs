---
name: project-claude-code-curriculum
description: Long-running Claude Code feature curriculum in ~/claude-code-training using Java/Spring/Gradle practice projects
metadata: 
  node_type: memory
  type: project
  originSessionId: e06aa1d1-190f-4c97-b875-fc87c45095c6
  modified: 2026-08-18T03:29:24.145Z
---

User is running a multi-session curriculum in `~/claude-code-training` to learn every official Claude Code feature step by step, using Java + Spring Boot + Gradle practice projects (not Maven — user explicitly asked for Gradle, see [[feedback_build_tool_gradle]]).

**Why:** Not a 1-2 day thing — intended to continue indefinitely across many sessions. The user keeps Claude Code running and continues where they left off if a session disconnects.

**How to apply:** At the start of any session in this directory, read `PROGRESS.md` (current phase/status) and `CURRICULUM.md` (full phase breakdown: Phase 0 setup through Phase 10 capstone) before doing anything else. Update `PROGRESS.md` after completing each phase/module — this is the authoritative resume point, not this memory file. Don't re-propose curriculum structure that's already in CURRICULUM.md; treat it as decided unless the user asks to change it.
