---
name: conflict-decisions-2026-10-22
description: "2026-10-22 충돌 목록(A1~A6, C2) 결정 결과 — A1~A6 · C2 전부 확정, 문서 반영 draft 대기, 문서 반영은 전부 정한 뒤 유저 확인"
metadata:
  node_type: memory
  type: project
  originSessionId: 7a132a2a-f04d-41ba-9c39-1f6c4c642637
  modified: 2026-10-30T11:26:07.193Z
---

2026-10-22 세션에서 하루 작업(hooks TASK-58~66, 최상위 TASK-14~18, AO-27/28)으로 드러난 충돌을 유저와 하나씩 결정하는 중이다. 유저가 토큰 부족으로 멈추고 **"A2부터 다시 결정하자"**고 했다. 문서 반영은 전부 정한 뒤 유저가 확인하고 나서 한다.

**A1 확정 (계획 승인 검사 위치):**
- In Progress 전환은 사람도 에이전트도 할 수 있다.
- 계획 승인 검사(Plan-Approved + humanSigners)는 claude-code-agile-hooks에만 두고, 훅이 설치된 경우에만 적용된다. 사람이 터미널에서 직접 전환하면 훅이 보지 못하며, 사람의 직접 착수는 검사 대상이 아니다.
- agent-orchestrator는 훅을 모른다(독립적으로 떼어 쓸 수 있어야 함 — 유저가 훅 스크립트 호출안을 이 이유로 거부). main claim 커밋(decision-9)은 없어지고, 에이전트가 세션 안에서 전환한다. 전환 실패는 "착수 안 됨" 일반 실패로 회수, 같은 카드 중복 실행은 오케스트레이터 자체 잠금.

**A1 수정 (2026-10-29, A2 결과로 재결정):** 계획 승인 검사 시점을 "In Progress 전환"에서 **`task/<ID>` 브랜치 생성 · 전환 시점**으로 옮긴다(유저 선택 b). 이유: A2로 착수 판단이 브랜치 존재가 됐는데 검사가 상태 전환에 있으면, 승인 없이 브랜치만 만들어도 "착수한 카드"가 된다. 검사는 여전히 claude-code-agile-hooks에만 두고 훅 설치 시에만 적용(사람이 터미널에서 직접 만든 브랜치는 대상 아님) — 이 부분은 유지. In Progress 상태 전환은 계속 요구한다(유저 선택 가) — 단 판단 기준이 아니라 브랜치 생성 뒤 따라오는 기록. 이유: 카드 이력에 착수 시점이 남아야 함(A3 실제치 기록이 읽을 수 있음).

**A2 확정 (2026-10-29, 착수 표시):** `task/<ID>` 브랜치가 있으면(main에 미병합) 착수한 것으로 본다. 확인은 `git branch -a --list '*task/*' --no-merged main`. main에 착수 커밋은 남기지 않는다. 문서에는 "main의 backlog 화면(list · view · overview · search · `backlog browser`)엔 착수가 To Do로 보인다"는 제한을 함께 적는다. 근거 실측(backlog 1.51.0, 2026-10-29): 로컬·원격 브랜치 모두 어느 화면에도 반영 안 됨 — branch scan은 ID 발번용. 조회 스크립트안(⑤)은 보류.

**A3 확정 (2026-10-29, 유저 선택 c):** 오케스트레이터 직접 커밋(이제 실제치 기록 커밋만)은 당장은 사람 커밋으로 보이게 두되, 지우는 환경변수에 `CLAUDE_PID`를 추가한다(GF-130이 SESSION_ID·PID로 판정을 바꾸면 PID만 남아 부모 Claude 세션 커밋으로 오판될 수 있음). 오케스트레이터를 '사람도 AI도 아닌 프로그램'으로 밝히는 세 번째 종류는 coding-agent-git-commit-tool GF-130 작업 때 함께 설계한다. 근거: `BacklogCardSource.java` STRIPPED_ENV, AO decision-5.

**A4 확정 (2026-10-29, 유저 선택 b):** 오케스트레이터 토큰 실제치는 당분간 decision-8의 `session` 값(헤드리스 `claude -p` JSON usage)만 기록한다 — 오케스트레이터 안에서 끝나 Q-18과 무관. `commits` 값(커밋 트레일러 합계, `CommitLedger`)은 최상위 Q-18(토큰 계량 컴포넌트)이 정해진 뒤 붙인다. 충돌 원인: AO decision-5는 coding-agent-git-commit-tool의 `Tokens-Used` 트레일러를 읽는데, 최상위 ADR-021로 그 도구는 더 이상 토큰을 재지 않는다 → decision-5 수정 필요.

**A5 확정 (2026-10-29, 유저 선택 a):** ① 작업 순서 파일(`backlog/work-order.md`) 최신 여부 검사(RAIL-023)는 In Progress 전환이 아니라 `task/<ID>` 브랜치 생성·전환 시점으로 옮겨 계획 승인 검사와 함께 claude-code-agile-hooks에서만 한다(훅엔 아직 work-order 검사 코드 없음, TASK-64). ② 오케스트레이터 배정 조건(ORC-005)은 `isReady ∧ To Do ∧ task/<ID> 브랜치 없음` — A2로 main에선 착수 카드도 To Do로 보이므로 브랜치 부재를 추가. 오케스트레이터는 work-order.md를 읽지 않는다(훅 산출물에 기대지 않음, A1 원칙; 의존 순서는 isReady가 보장).

**A6 확정 (2026-10-29, 유저 선택 a):** DoD 항목 끝에 `(수동)` 표시가 있으면 Done 게이트(claude-code-agile-hooks require_test_first.py, TASK-61 AC #4)가 그 항목의 `<ID>#D<n>` 테스트 표식을 요구하지 않는다. 표시가 카드에 드러나므로 계획 리뷰·승인 때 사람이 '정말 테스트 불가인지' 함께 판단한다. 테스트 가능한 DoD는 계속 표식 필수. 예: '전체 테스트 통과·커버리지 100%', '각 커밋에 TASK ID' 같은 메타·절차 항목.

**C2 확정 (2026-10-29, 유저 선택 c):** TASK-14의 design/ 커밋 5개(1ea925d~7ea2884, ID·Task-Id 없음, task-14→15→17→18 쌓인 브랜치·원격에 push됨)는 이력을 고치지 않는다 — TASK-66 AC #3 안내로 두고 main 병합 시 범위에서 빠짐. 재발 방지로 claude-code-agile-hooks가 `task/<ID>` 브랜치에서 메시지에 그 ID가 없는 커밋을 거부하게 한다(새 draft 필요).

**A1 · A6 보완 (2026-10-29, 실행 중 발견):** ① 오케스트레이터는 자기 Java 프로세스에서 `git worktree add`로 브랜치를 만들어 훅을 거치지 않으므로, 착수 검사(계획 승인 · 계획/AC/DoD 형식 · 작업 순서)는 **브랜치 생성 · 전환 때와 `-s "In Progress"` 때 둘 다** 한다(유저 선택). 에이전트 세션의 전환이 막히면 '착수 안 됨'으로 회수. ② `(수동)` 예외를 **AC에도** 허용 — 코드 저장소의 문서 전용 카드(AO-29)가 testFirst Done 게이트에 막혀서. AO-29는 유저가 터미널에서 직접 Done.

**반영 진행 (2026-10-29):** 계획 승인됨(~/.claude/plans/greedy-meandering-ripple.md). 최상위 DRAFT-1(992c0e6, task/task-18 위) · agent-orchestrator DRAFT-9 문서 · DRAFT-10 코드(c1a6d6e, task/AO-28 위) 작성 → 유저 검토 대기. 유저 결정: PR #20(AO-28)은 단독 병합 금지, 위에 쌓아 함께 병합 / hooks는 유저가 PR #55~#60 병합한 뒤 draft(H1 설치본 project_root·타임아웃 회수, H2 브랜치 시점 게이트, H3 (수동), H4 커밋 ID) + TASK-64·65·66 수정 / session은 오케스트레이터(ClaudeCodeRunner)가 읽음, ADR-021 예외.

**How to apply:** 실행 상태(2026-10-29): 최상위 TASK-19 In Progress(task/task-19, AC 1~9 체크, Done은 컴포넌트 전파 뒤) · AO-29 In Progress(task/AO-29, 유저가 터미널에서 직접 Done 예정 — testFirst 게이트, (수동) AC 미구현) · AO-30 Done(task/AO-30, 쌓인 브랜치 AO-28→29→30, push 없음). ① squash 대응 확정(2026-10-29): 병합 후 task/<ID> 브랜치 삭제를 규칙으로(GitHub 자동 삭제 + fetch --prune), 판정 코드는 git cherry 유지, '미삭제 squash 브랜치는 착수 중으로 보임' 한계 명시 — TASK-19 · AO-29(decision-14)에 반영 필요. hooks PR은 Claude가 병합하기로(충돌 시 멈춤) → #55~#59 전부 main과 충돌(README · CLAUDE.md.snippet · dedup_drift_guard · REGISTRY · 등록 계약 테스트 · settings.hooks.json), #60만 clean ② 설치된 훅 pre_commit_check · pre_push_check가 명령의 대상 저장소가 아니라 세션 cwd(훅 payload cwd)를 봄 — 다른 저장소 테스트 실행, 최상위 task/task-19 In Progress 때문에 hooks push 거부. H1 카드에 수정 포함. 임시 대응(유저 승인): hooks PR 병합 동안 최상위 체크아웃을 task/task-18로 전환 → 끝나면 task/task-19로 복귀할 것 ③ hooks draft는 PR #55~#60 병합 뒤(H2는 두 시점, H3는 AC에도 (수동)). 용어는 쉬운 말로 풀어 설명할 것(유저가 "의존 전부", "go 판정" 같은 용어를 몰라 되물었다). [[workflow-decisions-2026-10-12]]


**hooks draft 세부 결정 (2026-10-29~30, DRAFT-8~11 반영 전):** ① task 브랜치 밖 Edit/Write는 거부(require_active_task) ② 착수 검사 트리거는 화이트리스트로 `git switch` · `git checkout`이 task/<ID>를 대상으로 할 때만(git branch · worktree add 제외 — In Progress 검사가 받침), 유저: '단순히 생각해' ③ 메시지를 미리 알 수 없는 커밋(에디터 · 동적 메시지)은 거부 ④ cwd 버그는 H1(DRAFT-8)에서 backlog_commit_scope · backlog 명령 검사 훅까지 모두 고침. DRAFT-8 · 9 반영 커밋 389eb2c · 5f5cebb (backlog/drafts-2026-10-29)

**절차 갈래 선택 구조 (2026-10-30, 유저 지시):** hooks는 여러 절차(게이트)의 묶음이고, 절차마다 갈래(예: 계획 승인 signed/commit/none)를 설정으로 골라 쓸 수 있어야 한다는 조건. 승인 방식 같은 질문은 설계를 되돌리지 말고 갈래 선택으로 푼다. 그 설정은 **사람만** 바꾼다(config-guard 보호). 그 전에 claude-code-agile-hooks를 다시 읽고 동작 방식을 **설계 문서부터** 정의한다 — humanSigners 질문은 이 작업 뒤로 보류.

**hooks 승격 (2026-10-30, backlog/drafts-2026-10-29, push 안 함):** DRAFT-8~11 → TASK-67(H1) · 68(H2, dep 67, ref decision-14) · 69(H3) · 70(H4, dep 67), TASK-66 dep 70. 작업 순서: 1단계 64 · 65 · 67 · 69 / 2단계 68 · 70 / 3단계 66. hooks PR #55~#60은 전부 병합됨(main 22b5eaf, 유저가 직접 merge — git-safety 훅이 gh pr merge 금지). 착수 전 유저 조치: hooks 설정에 humanSigners, 카드별 서명 Plan-Approved 커밋. 주의: scripts/work_order.py가 계속 755로 바뀜(원인 불명) — 볼 때마다 644로. config_guard가 설치본 경로가 든 명령을 막으므로 work_order는 저장소의 scripts/work_order.py로 실행.

**최상위 스택 병합 (2026-10-30):** PR #14~#17(TASK-14~18)을 유저가 merge commit으로 main에 병합(cc47a81), 원격 브랜치 자동 삭제, 로컬 task-14·15·17 삭제. main을 task/task-19에 합침(ab712d8, design 변경 없음). 로컬 task/task-18은 task-19에 포함돼 남아 있음(-d 불가, 지워도 됨). 다음: 최상위 design/ 드리프트 정리(서브에이전트 3개 감사 결과 약 38건) — 유저 확인 후 plan → draft.
