---
name: feedback-always-state-bugs-found
description: "User is often not reading the code directly, so bug reports/fixes must always be explicitly named in the response text, not left implicit in diffs"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: e78fb08f-e8c1-41b5-bbb0-14ec73babca3
  modified: 2026-08-21T15:48:16.710Z
---

User said (2026-08-22): "다시 버그수정해봐. 난 지금 코드를 보고있지않아서 그리고 버그를 수정했다면
어떤 버그를 수정했는지 항상 명시해" — "Try fixing bugs again. I'm not looking at the code right now,
so whenever you fix a bug, always state clearly which bug you fixed."

**Why:** The user frequently isn't reading the code/diff directly and relies on the chat response to
know what changed. A fix landing silently in a diff isn't enough — they need it named in prose.

**How to apply:** Every time a bug is found and/or fixed, explicitly describe in the response: what the
bug was, how it was confirmed (test/repro), and what the fix does — before or instead of just showing
the diff. This applies broadly, not just to shell script work. See [[feedback_no_comments_on_fixes]] for
the related-but-distinct preference about not adding comments in the code itself — that's about code
content, this is about the chat response.
