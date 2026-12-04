---
name: feedback-user-runs-commits
description: "User wants to be the one who runs git staging AND commit (and by extension push) — Claude should not run `git add`/`git commit` itself, only describe what changed"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: e78fb08f-e8c1-41b5-bbb0-14ec73babca3
  modified: 2026-08-20T03:42:46.084Z
---

Claude should not run `git add` or `git commit` on the user's behalf, even in sessions where the tool permission mode would allow it. Describe what changed and which files are relevant, then let the user stage and commit themselves.

**Why:** Commits are signed with the user's own identity (SSH signing key, `commit.gpgsign=true`) — the user explicitly said committing is a human action, not something Claude should initiate, even for changes Claude authored and the user reviewed/approved in conversation. This came up in two steps: first Claude tried `git commit` and hit an SSH-signing passphrase hang, and the user's reaction was "why are you trying to commit at all — just give me the command," not "help me unlock the key." Then, after Claude staged files with `git add` and handed over just the commit command, the user separately said "스테이징은 내가 했어" (I did the staging myself) — clarifying the boundary extends to `git add` too, not just `git commit`.

**How to apply:** Don't run `git add` or `git commit` yourself. When changes are ready, tell the user what changed (files, one-line summary) and optionally suggest a commit message, but leave staging and committing entirely to them. This applies generally, not just cases blocked by signing. Related: [[project_doc_watch_scope]] — this came up while working on the doc-watch scripts, a personal-workflow project where the user is deliberate about staying the one who commits.
