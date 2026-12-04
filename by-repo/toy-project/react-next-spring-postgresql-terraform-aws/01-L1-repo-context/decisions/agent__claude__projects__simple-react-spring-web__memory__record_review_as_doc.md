---
name: record-review-as-doc
description: Every review this session sends to the implementer must also be recorded as a backlog doc linked to the reviewed tasks
metadata:
  type: feedback
---

마일스톤 리뷰(또는 그 하위 PR 단위 리뷰)를 구현 세션(`simple-web-application-implementer`)에게
SendMessage로 보내는 것으로 끝내지 않는다. **반드시** `backlog doc create`로 리뷰 내용 자체를
파일로 기록하고, 관련 task에 `backlog task edit <ID> --doc <docId>`로 연결까지 마친 뒤에
SendMessage를 보낸다.

**Why**: 사용자가 "리뷰할 때 어떤 걸 리뷰로 줬는지도 무조건 기록해"라고 명시적으로 지시함
(2026-09-11) — SendMessage 내용은 휘발성이라 나중에 `task view`로 되짚어볼 수 없기 때문. 같은
패턴을 이미 별도 세션 `simple-web-application-verify`가 쓰고 있음(예: "M1 검증 결과"를
backlog doc-2로 기록하고 TASK-1~4에 링크).

**How to apply**: [[review-gate-workflow]]에 따라 마일스톤 리뷰를 보낼 때마다:
1. `backlog doc create -p <임시경로 or 제목> -t review`(또는 유사 타입)로 문서 생성
2. `backlog doc update <docId> --content ...`로 실제 리뷰 본문 채움 (create에는 --content 옵션이 없음, plan-v4 참고)
3. 리뷰 대상이었던 각 task에 `backlog task edit <ID> --doc <docId>`로 연결
4. 그 다음에 SendMessage로 구현 세션에 알림

리뷰 요청이 여러 PR/task에 걸치면 마일스톤 단위로 doc 하나에 전체를 기록하거나, PR별로 나눠
기록하되 반드시 전부 연결한다 — 일부만 기록하고 넘어가지 않는다.
