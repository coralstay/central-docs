---
name: feedback-no-claude-session-line
description: "user wants the \"Claude-Session:\" URL line removed from commit messages in this repo"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: dcf5daea-f802-4f51-92b6-26b8742fd78b
  modified: 2026-08-29T10:51:39.900Z
---

Do not include the `Claude-Session: https://claude.ai/code/...` line in git commit messages for this repo. Keep the `Co-Authored-By: Claude Sonnet 5 <noreply@anthropic.com>` trailer, but drop the session URL line.

**Why:** User explicitly asked to remove it ("클로드세션 아이디 지워") when reviewing a commit in progress.

**How to apply:** When drafting commit messages for this project (langtoolchain), omit the Claude-Session trailer line entirely, even though the default commit template in system instructions includes it.
