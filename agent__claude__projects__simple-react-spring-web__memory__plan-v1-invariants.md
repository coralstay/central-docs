---
name: plan-v1-invariants
description: "Key design decisions and hard invariants from docs/plans/plan-v1.md (+v2, v3) to check reviews against"
metadata:
  node_type: memory
  type: reference
  originSessionId: e04888fc-c7b2-4495-9497-0b03c8a13e99
  modified: 2026-09-18T14:07:52.080Z
---

기획 문서는 저장소 내 `docs/plans/plan-v1.md`(원본, 불변식 포함), `plan-v2.md`(aws-launcher
미사용 → 저장소 내 `infra/`에 직접 Terraform 구현으로 변경), `plan-v3.md`([[review-gate-workflow]]
자체를 기록)에 있다. 리뷰할 때 이 문서들과의 정합성을 확인한다.

**(2026-09-18부로 폐지됨, [[project-plan-v1-mutable]] 참고)** 과거 plan-v1의 "실행 불변식"
섹션은 아래 3개를 "절대 변경 금지"로 명시했었으나, 사용자 지시로 그 섹션 자체가 plan-v1.md에서
삭제됐고 plan-v1 "절대 직접 수정 금지" 정책도 폐지됨. 더 이상 강제되는 규칙이 아니므로 리뷰
체크리스트로 쓰지 말 것 — 과거 맥락 참고용으로만 남겨둠:

1. (구) 백로그 leaf task는 항상 정확히 파일 1개만 수정 (`--modified-file`로 관리)
2. (구) leaf task의 실제 구현은 오케스트레이팅 세션이 직접 하지 않고 항상 서브에이전트에 위임
3. (구) Backlog.md CLI의 `-p`/`--modified-file`/`--depends-on` 등을 실제로 활용

**리뷰 시 확인할 핵심 설계 결정**:

- 콘텐츠 정직성: 건축(2년)/실내건축(5년) 챕터는 "이 숙소를 지었다"는 단일 건물 서사가 아니라
  "여러 현장에서 배운 것"이어야 함. 숙박업 운영(3년) 챕터가 진짜 케이스의 중심.
- Booking EXCLUDE 제약: `daterange(start_date, end_date, '[)')`여야 함 — `'[]'`로 하면 당일
  턴오버(체크아웃/체크인 같은 날)가 잘못 차단됨. `btree_gist` 확장 필요.
- 동시성: EXCLUDE 제약 + 낙관적 락(`@Version`)만 사용. 분산 락/메시지큐/비관적 락은 의도적으로
  안 씀 — 이걸 추가했다면 과잉설계로 지적.
- N+1 방지: Room에 딸린 Booking/Expense/Supply/MaintenanceIssue 조회 시 `JOIN FETCH`/
  `@EntityGraph` 필요 + Hibernate Statistics로 쿼리 수 검증하는 테스트 존재해야 함.
- 이미지 저장: DB 블롭 아님, S3 presigned URL 방식이어야 함.
- 결제/PG 연동 범위 제외, 노쇼 위약금은 수동 기록(Expense/메모)만.
- 감사 필드는 JPA Auditing으로 createdAt/updatedAt만(Envers 등 과함).
- JWT 저장: httpOnly 쿠키 우선, 어려우면 최소 XSS 방지(이스케이프+CSP).
- Testcontainers로 실제 Postgres 통합테스트(H2로는 EXCLUDE/daterange 재현 불가).
- Virtual Threads: HikariCP 풀 크기는 작게 유지하고 "DB 커넥션 풀이 진짜 병목"이라는 점을
  README에 명확히 설명해야 함(가상 스레드가 DB 쿼리 자체를 빠르게 한다는 오해 금지). pinning
  문제(`synchronized` 블록 내 블로킹 I/O)를 실제로 확인했는지도 체크.
- AWS 배포(`terraform apply`, 실제 EC2 배포)는 자동 진행 금지 — 사용자 수동 승인 후에만. CI는
  정적 분석(tflint/checkov/trivy 또는 자체 `terraform fmt -check`+`validate`, plan-v2 기준)까지만.
- 커밋 컨벤션: `[type][subsystem] <description>`, 본문 "무엇을 왜", `Task-Id:` 트레일러. 커밋
  단위는 AC보다 잘게, 함수(메서드) 단위.
- claude-rails 훅(pre_commit_check, pre_push_check, protect_secrets 등) 우회(`--no-verify`
  등) 금지 — 리뷰에서 우회 흔적 보이면 바로 지적.

**Why**: 사용자가 명시적으로 "절대 바꾸지 말라"고 지정한 규칙과, 자주 헷갈리기 쉬운 설계 트레이드
오프(과잉설계 방지용 의도적 제외 목록)이므로, 리뷰할 때 이 문서 없이 처음부터 다시 판단하면
놓치기 쉽다.

**How to apply**: [[review-gate-workflow]]에 따라 마일스톤 리뷰 요청이 오면, 이 목록을 체크리스트
삼아 diff를 대조한다. 문서 자체가 최신 상태인지 먼저 확인(plan-v4 이상이 생겼을 수 있음 —
`docs/plans/` 디렉토리를 리뷰 시점에 다시 확인).
