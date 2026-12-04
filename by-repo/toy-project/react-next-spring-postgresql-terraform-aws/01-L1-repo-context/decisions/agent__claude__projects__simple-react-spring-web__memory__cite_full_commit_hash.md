---
name: cite-full-commit-hash
description: When recording or reporting what state was checked (backlog doc, recap, message to peers), always cite the full 40-char commit hash, not just a branch name
metadata:
  type: feedback
---

상태를 확인/인용할 때 브랜치명만 쓰지 않는다. 브랜치는 계속 움직이는 포인터라 "그때 정확히 뭘
봤는지"가 나중에 재구성 안 된다. **반드시 그 시점의 전체 커밋 해시(`git rev-parse HEAD`, 40자
전체, 축약 안 함)를 함께 기록**한다 — 예: "origin/main, 커밋 <40자 해시> 기준으로 확인함".

**Why**: 구현 세션이 plan-v12(2026-09-11, PR #13)로 명시한 필수 규칙. 실제 사고 사례: 이미
merge된 PR(#7) 브랜치에 milestone 태그 수정 커밋을 나중에 추가로 push했는데, **이미 merge된
PR 브랜치에 커밋을 더 push해도 main에는 자동 반영되지 않는다**는 걸 몰라서 그 수정이 계속
미반영 상태로 방치됐고, 클라우드 크론이 그 상태를 보고 M1 완료로 오판해 M2를 조기 착수하는
사고로 이어짐. 브랜치명만으로는 이런 "겉보기엔 반영된 것 같지만 실제로는 반영 안 된" 상태를
나중에 구분해낼 수 없다.

**How to apply**: [[shared-working-dir-hazard]]에 따라 ref를 못박아 확인할 때, `git show
origin/main:<path>` 뿐 아니라 그 순간의 `git rev-parse origin/main`(전체 해시)도 같이 기록해서
backlog doc/recap/SendMessage에 남긴다. 또한 **이미 merge된 PR 브랜치에 추가 커밋을 push해도
main은 갱신되지 않는다**는 점 자체를 명심 — 머지 후 수정이 필요하면 새 PR을 열어야 한다.
