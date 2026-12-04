---
name: feedback-writing-style
description: "User wants README/project-doc content concise and free of rhetorical or grandiose phrasing. Does NOT apply to conversational chat replies — those should stay natural, full-sentence prose."
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 8501f718-70e2-4253-a12b-f8ef5bd714dc
  modified: 2026-08-28T09:39:22.732Z
---

**Scope: written project documentation (README, doc sections, etc.), not
conversational chat replies to the user.** This was explicitly clarified
after an overcorrection — see the incident note below.

Avoid rhetorical/emphatic phrasing like "~은 원래 목적의 절반이다" (dramatic
framing of a fact) and grandiose/formal vocabulary where a plain word works
— e.g. "창립 목적" (founding purpose) instead of "원래 목적" (original
purpose) — in doc content specifically.

**Why:** User corrected README-related prose twice: once for dramatic
framing ("원래 목적의 절반이다~ 이런문체말고 좀 더 간결하게"), once for a
pompous word choice ("거창한단어좀 안쓰면안되냐 ㅋ 클로드 왜이래").

**Incident — do not repeat:** After the second correction, the next few
chat replies were overcorrected into clipped, subject/verb-dropping
report-style fragments (e.g. "GF-74: ... 수정. 나머지는 ... 확인."). The
user flagged this ("왜 어조가 바뀌었나?") and clarified the feedback was
about README/doc writing only ("프로젝트의 리드미나 이런걸 간결하게 쓰라는거지"),
not about how to talk in chat.

**How to apply:** In README/doc content, use short declarative sentences,
plain vocabulary, no rhetorical build-up. In chat replies to the user, keep
normal natural full-sentence prose — concise is fine, but don't drop
grammar or write in telegraphic/report fragments just because a doc-writing
correction happened recently.

**Extension (2026-09-19):** the same concision preference applies to plan-mode plan files, not just
README/doc content. A plan drafted at 244 lines got the same feedback ("줄여봐. 길어") as README
prose has before. When writing a plan file, use short bullets and compact tables instead of fully
spelled-out prose drafts or verbose restated context — state the decision and the concrete diff,
skip the narrative justification unless it's load-bearing. This still doesn't apply to conversational
chat replies (see the incident note above) — only to the written artifact itself.

**Exception for git-format's README specifically (2026-09-20):** the user explicitly asked to
convert git-format's README to match the formal honorific register ("-습니다"/"-드립니다"/
"말씀드립니다") used by the sibling repo coralstay/claude-rails, since both are "the same kind of
hook project" and should read consistently. This is a deliberate, repo-specific override of the
general "keep plain, no rhetorical flourish" rule above — it's not rhetorical/grandiose, it's a
consistent polite register modeled on a real sibling document. Keep git-format's README (section
titles like "왜 만들었는지 말씀드립니다", body sentences ending in "-습니다"/"-드립니다") in this
register going forward; don't revert it to the plain "-입니다/-합니다" style without being asked.
This does not apply to other docs (backlog/docs/*, decision files, other repos) unless the user says
so for those specifically.
