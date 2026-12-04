---
name: feedback-no-comments-on-fixes
description: User rejected a bugfix edit because it added an explanatory comment; wants fixes applied without comments unless explicitly asked
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 44df5e5b-4029-4d94-94a4-f49817921aaa
  modified: 2026-08-19T01:40:10.469Z
---

Do not add comments explaining a fix/change when applying an edit, even for non-obvious bugs (e.g. explaining *why* a state-carry-forward line exists). Just make the code change.

**Why:** User explicitly rejected an Edit tool call to `.github/scripts/check-doc-updates.sh` solely because it included a comment explaining the rationale for the fix, and said "주석은 달지말고 수정해" (fix it without adding comments).

**How to apply:** This reinforces the general house style (default to no comments unless the WHY is non-obvious and would confuse a future reader) — but the signal here is stronger: even for a subtle bug where the rationale isn't obvious from the code alone, this user still prefers no comment. Skip comments on fixes/edits in this project unless the user asks for one.
