---
name: feedback-learning-tasks-hands-on
description: "학습 커리큘럼 태스크에서는 사용자가 실습 명령을 직접 실행하고, Claude는 backlog 관리만 처리"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: acc14d94-8b49-4b26-83e0-d13f5b94affa
  modified: 2026-09-04T14:05:26.236Z
---

claude-settings 저장소의 커리큘럼 태스크(TASK-2~10 등, "[커리큘럼 N]" 계열)를 진행할 때,
`/model`, `/effort`, `/status` 같은 실습성 슬래시 커맨드는 **사용자가 직접 세션에서 실행**한다.
Claude가 대신 실행하거나 결과를 대신 만들어내면 안 된다.

**Why:** 사용자가 "내가 학습하는거야"라고 명시했고, 처음 계획에서 Claude가 실습까지 안내/대행하려 하자
"아니 내가 직접 해야된다니까?"라며 명확히 정정함. 학습 목적 태스크는 사용자 본인이 손으로 해봐야
의미가 있음.

**How to apply:**
- 역할 분담: 사용자 = 실제 명령 실행/실습, Claude = backlog CLI 작업(상태 전환, 브랜치 전환, AC 체크,
  final summary, 커밋) 처리.
- 사용자가 실행 결과(출력/설명)를 공유하면 그것을 AC 증거로 삼아 진행한다.
- 사용자는 backlog를 CLI 대신 **웹 브라우저 UI**로 직접 수정할 수도 있다고 언급함 — 태스크 상태를
  전제하고 행동하기 전에 `backlog task view`로 최신 상태를 재확인할 것.
- 이 원칙은 TASK-2뿐 아니라 앞으로 진행할 커리큘럼 태스크 전반(TASK-3~10)에도 동일하게 적용.
