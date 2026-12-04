---
name: feedback-draft-promote-commit-cadence
description: Backlog 작업은 드래프트 생성 → 커밋 → 승격 → 커밋 → 실제 작업 순서로, 각 단계를 따로 커밋한다
metadata:
  type: feedback
---

새 작업을 backlog에 올릴 때는 반드시 이 순서를 지키고 **각 단계를 별도 커밋으로** 남긴다.

1. `backlog draft create` + `draft edit`으로 카드를 채운다
2. **커밋** (드래프트 생성 자체를 이력에 남긴다)
3. `backlog draft promote <ID>`
4. **커밋** (승격을 이력에 남긴다)
5. 그 다음에 실제 구현 작업을 시작한다

**Why:** 유저가 2026-09-26에 명시했다. 태스크를 `backlog task create`로 바로 만들지 말고
드래프트를 경유하라는 것이고(승격 전에 유저가 검토할 창을 만든다), 생성과 승격이 각각
독립된 커밋으로 남아야 나중에 "언제 무엇이 태스크가 됐는지"를 이력에서 읽을 수 있다.

**How to apply:** 드래프트를 만든 직후 커밋하고, 승격 직후 또 커밋한다. 두 단계를 한
커밋에 합치지 않는다. 구현 커밋과도 섞지 않는다. 관련: [[feedback-writing-style]],
[[project-no-direct-main-push]].
