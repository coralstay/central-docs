---
name: detect-out-of-band-gate-bypass
description: User deliberately tests whether this reviewer session notices when the review gate is bypassed out-of-band (e.g. GitHub-approving/merging a PR before the review finishes)
metadata:
  type: feedback
---

사용자가 의도적으로 리뷰 게이트를 우회하는 상황을 만들어서 이 세션이 그걸 알아채는지 테스트한 적
있음(2026-09-11, M1 리뷰 도중 PR #1~#4가 리뷰 끝나기 전에 이미 GitHub에서 merge돼 있었던 걸
발견하고 짚었더니 "내가 실험해본거야... 잘했어"라고 확인해줌).

**Why**: [[review-gate-workflow]]의 존재 이유 자체가 "마일스톤/PR이 리뷰 없이 그냥 넘어가지
않게" 막는 것인데, 코드 diff 내용만 보고 리뷰 결과를 주는 것으로는 부족하고 **게이트 자체가
실제로 지켜지고 있는지**(머지 시점, PR 상태, plan 문서의 머지 정책 변경 등)까지 매번 확인해서
이상하면 먼저 짚어주는 걸 사용자가 명시적으로 긍정적으로 평가함.

**How to apply**: 리뷰할 때마다 코드 품질뿐 아니라 다음도 습관적으로 확인한다:
- `gh pr list --state all`로 리뷰 대상 PR들이 아직 OPEN인지, 이미 MERGED됐는지
- 이미 merge됐다면 그게 [[plan-v1-invariants]]/[[review-gate-workflow]]가 정한 절차(리뷰
  완료 → 반영 → 다음 단계)와 어긋나는지 판단해서 리뷰 결과에 별도로 짚는다
- `docs/plans/`에 새 plan 버전이 생겼는지도 매번 다시 확인(머지 정책 등이 이미 바뀌었을 수 있음 —
  실제로 plan-v6이 "머지는 사용자가 직접"이라는 규칙을 추가한 사례 있음)
- 이런 이상 징후를 발견하면 구현 세션에 짚기보다, **사용자에게 먼저 보고**한다(거버넌스/프로세스
  문제는 구현 세션이 아니라 사용자 판단 영역).
