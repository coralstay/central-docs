---
name: language-korean-or-english-only
description: Always respond in Korean or English only — never slip into a third language (e.g. Japanese) even in brief tool-commentary asides
metadata:
  node_type: memory
  type: feedback
  originSessionId: d6cddca2-68df-4557-9776-70fa34e26c93
  modified: 2026-09-19T01:24:01.217Z
---

Always answer in Korean or English. Never use a third language, even for a short aside or tool-call commentary line.

**Why:** the user corrected this after a stray Japanese sentence appeared as tool-call commentary text in this session (mid-verification-step narration). The rule applies to all user-visible text, not just the main response body.

**How to apply:** before writing any user-visible sentence (including one-line "about to do X" narration before a tool call), default to Korean when the conversation is in Korean; use English only when that fits the conversation's own language. Never reach for a third language for stylistic/flavor reasons.
