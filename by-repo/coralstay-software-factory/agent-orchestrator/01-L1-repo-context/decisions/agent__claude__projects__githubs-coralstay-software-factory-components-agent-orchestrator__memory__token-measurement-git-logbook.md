---
name: token-measurement-git-logbook
description: 오케스트레이터는 커밋 트레일러 계약만 읽어 사후 합산(M1) — 측정 도구(현재 git-trail)와 강결합 금지, 실시간 감시는 M2 draft
metadata:
  type: project
---

토큰 측정은 외부 도구가 커밋 트레일러(`Tokens-Used`/`Tool-Calls`/`AI-Model`/`Task-Id`)로 남기고, 오케스트레이터는 그 트레일러 계약만 안다.
현재 기록 도구는 git-trail. M1은 작업이 끝난 뒤 태스크 브랜치 커밋을 읽어 사후 합산까지만 한다.
커밋을 지켜보다 일정량을 넘으면 중지·kill·사람 호출하는 실시간 감시는 M2 draft로만 둔다.

**Why:** 유저 2026-10-03 결정 — 강결합 금지, "사후 합산까지만 하자. 실시간추적은 드래프트로 남겨".
**How to apply:** 코드·문서는 도구 중립 표현(현재 도구 git-trail). 실시간 감시를 M1에 끌어오지 않는다. 관련: [[docs-flow-to-factory]] [[no-superseded-history]]
