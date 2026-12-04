---
name: docs-flow-to-factory
description: agent-orchestartor 산출물은 coralstay-software-factory 문서/아티팩트로 반영되는 구조
metadata:
  node_type: memory
  type: project
  originSessionId: 54551353-c332-4d39-9c79-8b3a2844fb81
  modified: 2026-10-03T03:15:02.811Z
---

agent-orchestartor는 coralstay-software-factory(~/githubs/coralstay-software-factory) 설계 중 JVM 오케스트레이터만
CLI 워킹스켈레톤으로 구현하는 저장소다. 여기서 만든 문서·실측 결과·수정 사항은 팩토리의 README · 아키텍처.md ·
RFC html/PDF · diagrams 등 아티팩트로 바로 반영된다. 팩토리 문서는 미검증 가설이라 재검증 대상이다.

**Why:** 유저가 2026-10-03 "이 프로젝트에서 생성한 문서들이 coralstay-softwarefactory 아티팩트나 다른 문서들로 반영되는 구조라는걸 기억해두고"라고 명시.
**How to apply:** 태스크마다 팩토리 문서 해당 절을 함께 고치고(팩토리 저장소 docs 브랜치), RFC html·diagrams를 고치면 build-diagrams.py/build-pdf.sh로 재생성. 관련: [[token-measurement-git-logbook]]
