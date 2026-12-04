# agile-hooks: backlog_commit_scope 가 충돌 병합을 마무리하는 커밋은 막지 않는다

## Context
source-header TASK-42(미병합 브랜치 정리)에서 `task/TASK-20`을 병합하다 `backlog/work-order.md` 충돌을 풀고 `git commit`으로 마무리하려 했다. 그러자 `backlog_commit_scope.py`가 "상태 전환 커밋에 다른 변경이 섞였다"며 막았다.
- 이 훅은 `git commit` 때 스테이징을 읽어 규칙 1~5를 검사한다. 규칙은 draft 생성·승격·상태 전환·작업 순서 커밋을 각각 단독으로 남기라는 것이다.
- 병합을 마무리하는 커밋에는 병합되는 브랜치의 변경이 한꺼번에 스테이징된다. 이 경우에는 TASK-3·16 → Done, TASK-17~22 archive 등이 함께 들어 있었다. 그 변경들은 원래 브랜치에서 이미 한 커밋씩 이 훅을 통과한 것이다.
- 충돌 없는 병합은 git이 직접 커밋해서 훅이 보지 못한다(TASK-25 병합은 통과했다). 그래서 충돌 있는 병합만 막힌다. 막히는 기준이 우연에 달려 있는 셈이다.
- 같은 문제가 upkeep TASK-8(`task/TASK-1`, 커밋 53개, work-order.md add/add 충돌)에서도 생긴다.

유저 결정(2026-11-22): 훅을 고친다(A안). cherry-pick으로 다시 쌓지 않는다.

## 변경
- `hooks/backlog_commit_scope.py`: 대상 저장소(TASK-75 `command_target_dir`·`project_root`로 이미 정함)에서 **병합이 진행 중이면**(`git rev-parse -q --verify MERGE_HEAD` 성공) 규칙 1~5를 건너뛰고 통과한다.
  - 판단은 대상 저장소의 git 디렉터리 기준이다(워크트리 포함, `git -C <root>`로 묻는다).
  - `MERGE_HEAD`를 확인할 수 없으면(git 실패) 지금처럼 검사한다(통과로 기울지 않음).
  - cherry-pick·revert·rebase 진행 중은 이번 범위가 아니다(지금처럼 검사).
- 이 판단을 다른 훅이 쓸 일이 생기면 dedup REGISTRY로 공유한다. 이번에는 이 훅 하나에만 둔다.
- README 표와 해당 절에 "충돌 병합의 마무리 커밋은 검사하지 않는다(병합되는 커밋은 각 브랜치에서 이미 검사됨)"를 추가한다.

## 비즈니스 규칙
- B1 (AC #1) 병합 진행 중인 커밋은 규칙 1~5로 막지 않는다.
- B2 (AC #2) 병합 중이 아니면 기존 규칙이 그대로다(회귀 없음).
- B3 (AC #2) MERGE_HEAD 확인이 실패하면 검사한다(조용히 통과하지 않음).

## AC
1. 충돌 병합을 마무리하는 `git commit`(상태 전환 + 다른 변경이 섞인 스테이징)이 MERGE_HEAD가 있으면 통과한다. 실제 git 저장소로 재현하는 테스트(`TASK-<ID>#1`·`#B1`)가 있다.
2. 병합 중이 아니면 같은 스테이징이 지금처럼 거부된다. MERGE_HEAD 확인 실패는 검사로 이어진다(`#2`·`#B2`·`#B3`).
3. README에 예외와 이유가 있다. coverageCommand 100%, lint 0.

DoD: 설치 후 source-header TASK-42에서 `task/TASK-20` 병합 마무리 커밋이 실제로 통과하는지 확인(유저 설치 → 내가 재시도).

## 진행
draft → 유저 확인 → 승격 → Plan-Approved 서명 → 테스트 먼저 → 구현 → 검증 → 유저 설치 → TASK-42 재시도로 실전 확인 → Done → PR → 병합. 그 뒤 TASK-42 · upkeep TASK-8을 이어서 한다.

## 하지 않는 것
cherry-pick·rebase 진행 중 예외, 다른 훅의 병합 처리.
