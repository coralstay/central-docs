---
name: feedback-explore-before-act
description: 'User often asks "how do I do X" purely to research/understand options — don''t jump to investigating the filesystem or taking action until they say so'
metadata:
  node_type: memory
  type: feedback
  originSessionId: 0470b035-6afa-4543-8f7a-9eedcaa0adc3
  modified: 2026-09-20T10:19:10.716Z
---

When the user asks a conceptual/how-to question (e.g. "이걸 통합관리하는 방법은?"), don't immediately run Bash to survey their system or start implementing. They said explicitly: "아니 그냥 어떤방법인지 알아보는중이야. 또 내가 관리해야하니까" (No, I'm just researching what the method is. Also I need to be the one managing it).

**Why:** The user wants to understand approaches and stay the one who manages/executes changes to their own machine config (dotfiles, ~/.claude setup, etc.), not have Claude read their environment and act unprompted. Rejected a read-only `find`/`ls` survey of `~/.claude` and related dirs that was meant to ground a recommendation.

**How to apply:** For "how would I..." / "~하는 방법은?" style questions, answer conceptually first (options + tradeoffs), and only inspect the actual filesystem or make changes if the user explicitly asks for it to be applied to their real setup. This matches the general exploratory-question guidance (2-3 sentence recommendation, don't implement until they agree) — but extend it to also mean "don't investigate their local state either" unless asked.
