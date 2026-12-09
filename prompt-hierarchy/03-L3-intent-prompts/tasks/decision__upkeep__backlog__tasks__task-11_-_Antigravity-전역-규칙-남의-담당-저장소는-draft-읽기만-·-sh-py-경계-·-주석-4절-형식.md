---
id: TASK-11
title: 'Antigravity 전역 규칙: 남의 담당 저장소는 draft + 읽기만 · sh/py 경계 · 주석 4절 형식'
status: To Do
assignee: []
created_date: '2026-11-29T09:47:00Z'
updated_date: '2026-12-09T00:16:00Z'
labels:
  - agents
  - antigravity
dependencies: []
documentation:
  - >-
    ~/githubs/dev-tools/dev-toolchain/backlog/decisions/decision-25
    - 저장소를-에이전트별로-나눠-갖는다-담당은-workspace-repos.tsv-담당-열이-SSOT.md
  - >-
    ~/githubs/dev-tools/dev-toolchain/backlog/decisions/decision-26
    - 모든-저장소는-처음-진입점만-sh-나머지는-py-decision-24-의-범위를-전-저장소로-넓힘.md
  - https://github.com/coralstay/source-header/blob/main/README.md
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## 배경
- 2026-12-08 Antigravity 가 agents/antigravity-repo-ownership.md · 설치 스크립트 · 테스트를 'Weak Code Ownership(남의 담당 저장소도 worktree 로 수정 허용)'으로 바꿔 main 에 push 하고 설치본도 갱신했다(d2469d1).
- 같은 날 유저 결정: "다른 레포에서 할일이 필요하면 드래프트로 만들고 읽기만 한다." dev-toolchain decision-25 개정 · agile-hooks 안내문 카드와 같은 규칙.
- 2026-11-29 유저 결정(dev-toolchain decision-26): 처음 진입점만 sh, 셸이 source 하는 조각은 셸, 생성물 제외, 나머지는 py — "안티그래비티도 적용".
- 2026-11-30 유저 결정(source-header decision-1): 소스 · 테스트 파일 헤더 아래 [왜] [동작] [확인] [한계] 4절 — Antigravity 담당 저장소도 Antigravity 가 적용한다.

## 범위
- agents/antigravity-repo-ownership.md: 담당 줄을 'antigravity 가 아니면 그 저장소에 draft 만 만들고 코드는 읽기만'으로, sh/py 경계 한 줄, 주석 형식(source-header README 헤더 + 4절) 한 줄
- tests/test_install_antigravity_rules.py 문구 검사를 새 규칙으로
- 유저가 scripts/install-antigravity-rules.sh --force 로 다시 설치 → Antigravity 새 세션에서 확인

## 하지 않는 것
Antigravity 담당 저장소의 파일을 직접 고치기
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 agents/antigravity-repo-ownership.md 의 담당 규칙이 '담당 확인 → antigravity 가 아니면 그 저장소에 draft 만 만들고 코드는 읽기만, unknown 은 묻기, 서명은 자기 키(ai-antigravity)'이고 담당 표를 옮겨 적지 않는다
- [ ] #2 같은 파일에 sh/py 경계 한 줄(처음 진입점만 sh, 셸이 source 하는 조각은 셸, 생성물 제외, 나머지 py · 시스템 python3 3.9 표준 라이브러리, decision-26)과 주석 형식 한 줄(source-header README: 헤더 + [왜] [동작] [확인] [한계], decision-1)이 있다
- [ ] #3 tests/test_install_antigravity_rules.py 가 세 규칙의 문구를 검사하고(<ID>#n 표식), 설치 스크립트 동작 테스트는 그대로 통과한다
<!-- AC:END -->

## Definition of Done
<!-- DOD:BEGIN -->
- [ ] #1 pytest · source-header lint --strict 출력을 Notes 에 첨부
- [ ] #2 [수동 검증] 유저가 scripts/install-antigravity-rules.sh --force 로 다시 설치하고 Antigravity 새 세션에서 세 규칙을 받는지 확인(Manual-Verified 서명)
<!-- DOD:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
### Subjective
유저 결정 셋을 Antigravity 가 매 세션 받는 전역 규칙에 반영한다: 2026-12-08 '남의 담당 저장소는 draft + 읽기만', 2026-11-29 sh/py 경계(decision-26), 2026-11-30 주석 4절(source-header decision-1).

### Objective
- 지금 원본(d2469d1, Antigravity 가 12-08 수정): 'Weak Code Ownership — 타 담당 저장소도 worktree 로 수정 · 커밋 가능'. 설치본도 같은 내용
- 설치 스크립트: 다르면 덮지 않고 diff 후 exit 1, --force 로만 교체(TASK-9)
- testFirst(scripts/**) · 커밋 전 testCommand 없음

### Assessment
규칙 파일 하나에 세 줄을 담는다(파일 이름 유지 — 설치 경로가 바뀌면 옛 파일이 남는다). 문구 테스트를 먼저 고친다.

### Plan
1. test_install_antigravity_rules.py 문구 검사를 새 규칙 셋으로(실패 확인, 커밋).
2. agents/antigravity-repo-ownership.md 수정 → 테스트 통과 → 커밋.
3. pytest · lint → 유저 --force 설치 · Antigravity 새 세션 확인 · Manual-Verified → Done → PR.
<!-- SECTION:PLAN:END -->
