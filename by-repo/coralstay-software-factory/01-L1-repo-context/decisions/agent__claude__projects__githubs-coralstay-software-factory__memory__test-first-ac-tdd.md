---
name: test-first-ac-tdd
description: "테스트 먼저는 AC 하나씩 TDD + 비즈니스 규칙 테스트; 규칙 목록은 태스크 카드 구성 요소, 훅으로 강제(2026-10-11 결정)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 963a795d-e4f4-45e2-89d8-11817c196929
  modified: 2026-10-11T08:33:35.758Z
---

테스트 먼저 방식은 **AC 하나씩 TDD**다: AC #n 테스트(실패) → 최소 구현 → 정리 → 커밋 → 다음 AC.
테스트는 AC만이 아니라 **비즈니스 로직(규칙)**도 다뤄야 하고, 그 규칙 목록(`## 비즈니스 규칙`, `- B<k> (AC #<n>) …`)은
**태스크 카드의 구성 요소**다. 테스트 표식은 `<카드 ID>#<n>` / `<카드 ID>#B<k>`.
claude-code-agile-hooks 훅(`require_test_first.py`)으로 강제하고, 설계 결정(최상위 ADR-020)으로 남긴다.

**Why:** 유저가 "테스트 코드 먼저"를 약속이 아니라 훅으로 강제하길 원했고, AC만 테스트하면 비즈니스 로직이 빠진다고 지적했다.
"이건 설계 결정이니 문서에 남겨라"고 했다.

**How to apply:** 태스크 카드를 만들거나 다듬을 때 비즈니스 규칙 절을 반드시 채운다. 구현 지시(서브에이전트 포함)에는
"AC마다 테스트 먼저, 규칙 테스트 포함, 표식 규약"을 넣는다. 관련: [[design-doc-iterative-drafting]]
