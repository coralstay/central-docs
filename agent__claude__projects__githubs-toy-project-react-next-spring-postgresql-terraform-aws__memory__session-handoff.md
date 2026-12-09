---
name: session-handoff
description: "toy-project 세션 인계(2026-11-21 갱신) — 개발 VM 이름·접속, 커밋 훅 VM 의존, 다음 순서. \"다음 할 일\", \"이어서\" 류 요청 시 먼저 읽기"
metadata:
  node_type: memory
  type: project
  originSessionId: 3e85207d-c87c-4c4d-9eab-60db48cfb6f9
  modified: 2026-12-08T23:32:47.270Z
---

**재개 트리거:** "다음 할 일", "어디까지 했니", "이어서 해" → 이 메모를 읽고 `backlog task list --plain`·`git log --oneline -10`·`git status`로 사실 재확인 후 재개. 방침은 [[run-all-todos-local-first]] (2026-11-17 유저 재확인: "모두 이어가고, 배포는 제일 마지막").

**개발 VM (TASK-69 Done, 2026-11-21):**
- 이름: UTM `board-rocky9.8-5.14.0-687.10.1`, 게스트 hostname `board-rocky9-8-5-14-0-687-10-1`, ssh 별칭 `board-rocky9.8`, 키는 아래 TASK-70 참고. 2026-11-18 IP 192.168.64.15.
- 옛 `rocky-dev` VM 은 꺼 둠 — 삭제·옛 키 정리는 유저 몫(README "옛 이름에서 옮기기").
- UTM 의 `ebpf-wire-to-code-tracer-…` VM 은 다른 프로젝트(ebpf 테스트 진행 중) — 절대 건드리지 않는다.
- VirtioFS 공유 없음(설계대로) → make test 는 rsync 로 /repo 를 맞춘다.

**VM 접속 키 (TASK-70 Done, 2026-11-30):** 파일 키+암호+키체인 방식은 버렸다 — 이 맥의 ssh-agent 가 Secretive 라 파일 키를 받지 않아(ssh-add 거부) BatchMode ssh 가 반복해서 Permission denied 였다(서버는 키를 받아들이고 맥 쪽 서명 실패). 이제 Secretive 키 `ai-claude-code`(~/.ssh/secretive_ai_claude_code.pub) + 생성 ssh 블록의 명시적 IdentityAgent(커밋 훅 환경에 SSH_AUTH_SOCK 이 없을 수 있음). VM 의 옛 파일 키는 제거됨. 접속이 깨지면 먼저 `ssh -G board-rocky9.8 | grep -i identity` 와 Secretive 앱(키 존재·소켓)을 본다. 맥의 옛 키 파일·.bak-task70 삭제는 유저 몫.

**커밋 훅 = VM 의 make test (커밋당 ~10분):** VM 접속이 안 되면 모든 커밋이 막힌다. 그때 승격·Plan-Approved 등은 유저가 별도 터미널에서 커밋한다(`!` 는 AI 키 서명이라 Plan-Approved 로 인정 안 됨). 종료 훅 반복은 `git stash push -m <사유>` 로 멈추고 유저에게 pop 을 안내했다.
- 상태 전환 커밋(In Progress/Done)에는 그 카드 파일만. Done 전에 DoD 표식 `<ID>#D<n>` 도 테스트에 있어야 한다(새 훅 요구).
- 승격·의존 변경 뒤 work-order 재생성은 유저가 `! python3 ~/.claude/hooks/claude-code-agile-hooks/work_order.py`(config_guard 가 나를 막음).

**진행:** TASK-69 Done(11-21), TASK-68 Done(11-26), TASK-70 Done(11-30, task/TASK-70 3da8a8d — task/TASK-36 에서 갈라져 TASK-36 1단계 5f19701 포함). TASK-36 In Progress: 1단계 커밋됨, 2단계(AC#9·#10)는 stash 에 보관. 모두 로컬 브랜치, push·병합은 유저 몫. 2026-11-29 TASK-68 code-unchanged 검사를 0257997→d922b28 고정 구간으로 고침(99d5192).

**2026-12-09 갱신(재개 시 먼저):** DRAFT-24~31 → TASK-71~78 승격, 유저가 TASK-37·71~78 Plan-Approved 서명(사람 키 coW0…). TASK-71 Done(0e7bcb5, 경계 지도·계층 타깃 make test-unit/slice/integration/coverage·커버리지 하한 분기 백 0.82·프 91). TASK-72 In Progress(브랜치 task/TASK-72, 9a8d9b7): stash@{0} 에 테스트 45파일 — 게시판(단위 8·슬라이스 4·@DataJpaTest 3, VM 미실행), 첨부·관리자(단위 6클래스 82개 VM 통과, 슬라이스 2·JPA 2·common 단위 1 미실행), 인증(일부, 에이전트 한도로 중단 — OAuth2LoginSuccessHandlerUnitTest 는 slice 태그 누락으로 층 가드 위반). 다음: pop → 인증 마저 → 계층별 VM 실행·컴파일 수정(Boot 4 test autoconfigure 패키지 경로 미확인) → AC#4(단위+슬라이스 > 통합 696) 개수·분기 커버리지 → 독립 리뷰 → 커밋. 카드 Done 때마다 work-order 재생성은 유저 `!` 필요. 맥 잠금이면 Secretive 서명 거절로 VM·커밋 모두 멈춘다(반복 발생).

**2026-12-04 갱신:** TASK-36 Done(80d4a45). DRAFT-24~31 모두 단독 커밋(ee8a973, 브랜치 task/TASK-36, 작업 트리 깨끗, stash 없음). 그다음은 유저가 draft 검토·승인 + Plan-Approved 서명해야 진행(TASK-37 포함). 맥 잠금이 반복되면 커밋 서명(git commit.gpgsign, Secretive)도 실패한다.

**2026-11-30 끝 상태(이전 기록):** 맥 잠금 화면이면 Secretive 가 서명을 거절(agent refused operation) → VM·커밋 불가. 브랜치 task/TASK-36(49272e3). stash@{0}=TASK-36 독립 리뷰 반영 6건(맥 테스트 녹색, VM 안 k8s_test 미실행) → pop → `./scripts/vm.sh run 'bash scripts/test/k8s_test.sh'` → 커밋 → AC#10 의 "/ 는 프론트" 를 TASK-37 AC 로 옮기고(노트에 사유) Done. stash@{1}=DRAFT-24~31(테스트 피라미드 7장 + Q001 4절) — 스크립트로 한꺼번에 만들어 draft 단독 커밋 훅을 거치지 않았으니 draft 마다 단독 커밋. 개요 문서: https://claude.ai/artifact/6cMtAkat9GAXqceWsrW9EG (4절 [왜][동작][확인][한계] 틀 — 유저가 말한 "왜·어떻게 프레임워크" 는 source-header 4절, Golden Circle 아님). 도구·저장소 선택은 4절로 기록(유저 지시). 새 카드 착수는 유저 Plan-Approved 서명 필요(AFK 중 불가).

**다음 순서:** TASK-36 마무리 → TASK-66 #2(Infracost 키 유저 등록 필요) → work-order.md 순서 → TASK-52(배포) 맨 마지막. draft-23(시각 응답 정책)은 승격 여부 미정.

**TASK-68 에서 배운 것:**
- 노트·description 에 줄 grep 기반 기존 테스트가 찾는 낱말을 쓰면 테스트가 깨진다(sudo → vm_test TASK-64#B1, gradlew → sonar_test TASK-67#2, shellcheck → directives 검사). source_header_check.py 가 BASE 0257997 대비 코드 무변경·표식·지시 주석을 검사한다.
- DoD 표식 `#D<n>` 중 "make test 녹색이 노트에 있다" 류는 make test 안에서 순환한다 — source-header 를 뺀 나머지를 VM 에서 먼저 돌려 확인하고 노트를 쓴 뒤 커밋 훅으로 최종 확인했다.
- AuthRateLimitTest TASK-22#B1 은 VM 부하가 크면(빌드 19분) 간헐 실패 — 단독 재실행으로 확인.
- 병렬 서브에이전트 3~4개는 사용량 한도에 자주 걸렸다 — 멈추면 남은 파일 목록을 뽑아 재시작.
- frontend/src/components/ui(shadcn 생성)는 헤더 제외 — 유저 확인 대기.

**범위 밖으로 적어 둔 것:** 맥 cost_test.sh 124행 unbound variable·sonar_test 19건 실패(VM 에선 통과), vm_proxy_if_mac `ssh "${tty[@]}"` bash 3.2 문제.
