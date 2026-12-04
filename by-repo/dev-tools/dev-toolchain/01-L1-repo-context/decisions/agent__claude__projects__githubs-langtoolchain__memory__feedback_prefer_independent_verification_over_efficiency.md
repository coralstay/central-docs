---
name: feedback-prefer-independent-verification-over-efficiency
description: User deliberately spends extra tokens on independent/fresh-context execution and review rather than optimizing for token efficiency, because familiarity creates blind spots
metadata:
  type: feedback
---

When choosing between doing a fix myself inline (cheap, reuses my warm context) and
dispatching a fresh subagent or independent reviewer (expensive, re-derives context from
scratch), do not default to the cheap option purely for token efficiency — the user explicitly
prefers spending the extra tokens to get independent verification.

**Why:** stated 2026-09-03 in langtoolchain, right after I proposed doing a small bug fix
(TASK-130) inline myself instead of via a worktree subagent, to save tokens (the session had
already hit a usage limit once this session — see [[feedback_subagent_milestone_gate]]). The
user's response: "가능하다고 본다... 일부러 토큰을 태워서 다른 문제점이 없는지 피드백받아
보자고. 이건 문맥을 아는 사람조차도 실수할 수 있어. 에이전트도 마찬가지고." (I think it's
feasible either way, but let's deliberately burn tokens to get feedback on whether there are
other problems — even someone who already knows the context can make mistakes, and the same
goes for an agent.) The point: my own familiarity with the code from this session is exactly
the kind of blind spot an independent fresh pass (subagent, or a separate reviewer) is meant to
catch — reusing my own context to save tokens defeats that purpose.

**How to apply:** for real implementation/fix work in this project (not trivial one-liners),
default to dispatching a fresh subagent (or a separate review pass) rather than doing it inline
myself, even when inline would clearly be cheaper and I'm confident in my own understanding.
Only skip this for genuinely trivial, low-stakes changes. This preference can coexist with
token-cost caution stated elsewhere in the same conversation — the user is choosing to spend
on verification specifically, not being reckless with tokens in general.

**Reinforced** (same conversation, immediately after): "서브에이전트 주로 쓰는편이고
생각하지못한 맹점이 존재할 수 있어서 서브에이전트를 쓴다고" — this is the user's general
habit/default across projects, not a one-off call for this particular fix. Treat "dispatch a
subagent" as the default posture for real implementation work in general, not a judgment call
made fresh each time.

**Promoted to global** (2026-09-03): also written into `~/.claude/CLAUDE.md` under "서브에이전트
사용 원칙" per the user's explicit request ("전역 메모리에 넣어") — applies across all projects,
not just langtoolchain. This project memory file stays as the detailed why/history record.
