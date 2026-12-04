---
name: jls-scaffold-only-not-content
description: User writes all actual JLS example/test code by hand — Claude should only scaffold structure and note JLS Example-number mappings
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 5bb760d8-9d55-4189-9794-a94f1ec50495
  modified: 2026-08-19T08:04:55.782Z
---

Do not write real demonstration code or real test assertions into the JLS study repo (`jls`). Only scaffold: package/file structure matching the JLS chapter/section table of contents, method stubs with TODO bodies, and — where a section has an officially numbered JLS "Example X.Y[.Z]-N" listing — note that mapping in a comment/Javadoc so the user knows which stub corresponds to which spec example. Leave the actual code inside each stub for the user to type by hand.

**Why:** In this session I (Claude) fully implemented Chapter 3 (Lexical Structure) — 19 real demo methods plus ~35 real JUnit assertions — after the user had asked for a hybrid of "section-based scaffolding + JLS example-number mapping." The user rejected this ("아니. 다시 다 지워. 내가 직접 손으로 타이핑할꺼야. 그러니 네가 코딩할 필요는 없어.") and clarified the actual ask was scaffolding only: directories/sections matching the spec ToC, and example-number mapping noted — not Claude writing the example/test code itself. This is a study project; typing the code by hand is the point of the exercise, related to [[jls_project_scaffold]].

**How to apply:** For every future JLS chapter/section in this repo, stop at: (1) package + file per chapter/section per the existing `chapterNN.slug` convention, (2) a stub method per section/subsection with a Javadoc/comment noting the JLS section number and, if one exists, the exact "Example X.Y-N" id it corresponds to, (3) a TODO body (e.g. `// TODO: 사용자가 직접 작성`) — no real logic, no println of real values, no real assertions. Test stubs stay `@Disabled` with TODO, same rule. If asked to help further, wait for an explicit request to write actual code for a specific section rather than pre-filling chapters ahead of the user.
