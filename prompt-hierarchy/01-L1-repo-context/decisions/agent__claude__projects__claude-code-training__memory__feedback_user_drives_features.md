---
name: feedback-user-drives-features
description: "In this curriculum, the user must personally invoke/type Claude Code feature usage, not watch Claude do it"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: e06aa1d1-190f-4c97-b875-fc87c45095c6
  modified: 2026-08-18T03:53:26.850Z
---

When a curriculum checkpoint involves a Claude Code *feature* (Plan Mode, custom skills/slash commands, hooks, subagents, MCP, scheduling, multi-agent SendMessage, worktrees, etc.), do not just invoke it and narrate the result. Instead: explain what the feature is and why it fits this moment, tell the user exactly what to type/run, and wait for them to do it themselves before proceeding.

**Why:** After watching Phase 0 be done entirely by Claude, the user asked "계속 이렇게 진행하면 나는 무엇을 학습하나?" — passive observation doesn't build the judgment/muscle memory of deciding when and how to invoke a feature. See [[project_claude_code_curriculum]].

**How to apply:** Spring/Java boilerplate implementation itself can still be written by Claude (that's not the skill being taught). But the Claude-Code-mechanics moments — entering plan mode, writing a skill file, configuring a hook, delegating to a subagent, setting up MCP, scheduling a loop/cron, cross-session messaging — should be hands-on for the user. If a step requires an interactive terminal (e.g. GPG passphrase), that pattern of handing the exact command to the user via `!` already works well and should continue for any tool-limited case too.
