---
name: no-superseded-history
description: 바뀐 설계는 이력·Amendment로 남겨 참조하지 말고 현재 설계로 본문을 바로 맞춘다
metadata:
  type: feedback
---

설계가 바뀌면 이전 안(옛 도구 명칭, 폐기된 범위 등)을 Amendment 절이나 "구 ~" 병기로 남겨 계속 참조하지 않는다.
backlog 결정·태스크·문서 본문을 현재 설계로 바로 고친다. 완료된 태스크의 체크 기록·테스트 픽스처 같은 실제 기록물은 건드리지 않는다.

**Why:** 유저 2026-10-03 "설계 일관성이 바뀐부분은 앞으로 참조하지마", 개명 이력 서술에 "필요한내용이니?"라고 지적.
**How to apply:** 계획·결정·문서에 변경 이력 서술을 넣지 말고 현재 상태만. 관련: [[token-measurement-git-logbook]]
