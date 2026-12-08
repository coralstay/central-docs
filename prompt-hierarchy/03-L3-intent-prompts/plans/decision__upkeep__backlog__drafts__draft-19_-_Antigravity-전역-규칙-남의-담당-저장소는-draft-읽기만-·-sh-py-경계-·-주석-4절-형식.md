---
id: DRAFT-19
title: 'Antigravity 전역 규칙: 남의 담당 저장소는 draft + 읽기만 · sh/py 경계 · 주석 4절 형식'
status: Draft
assignee: []
created_date: '2026-11-29T09:47:00Z'
updated_date: '2026-12-08T09:52:00Z'
labels:
  - agents
  - antigravity
dependencies: []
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
