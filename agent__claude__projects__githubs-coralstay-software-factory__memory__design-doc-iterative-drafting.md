---
name: design-doc-iterative-drafting
description: Sigkill Foundry 설계 문서(design/, 5문서 SDD)는 반복 초안 — 세부 확정을 매번 묻지 말 것; 원본은 design/ 하나
metadata:
  node_type: memory
  type: feedback
  originSessionId: 28a4d886-5f2d-4411-98d4-719179c480ae
  modified: 2026-10-05T05:43:00.735Z
---

2026-10-05부터 프로젝트명은 **Sigkill Foundry**(구 "에이전트 레일 파이프라인")이고, 설계서는
`design/` 아래 장별 Markdown(00~13장 + 부록)으로 쓴다. 사용자는 이 문서를 "처음부터 하나씩 읽어가며
수정하고, 그 과정에서 전체 계획을 다시 설계하는" 중이라고 했다. 세부 문구·결정(예: SIGTERM→SIGKILL
순서 vs 즉시 kill -9)은 "뭐든 상관없다"고 했다.

**Why:** 초안 단계라 지금의 결정은 모두 다시 읽으며 바뀔 수 있다. 세부마다 확인을 받으면 흐름만 끊긴다.

**How to apply:** 장을 쓸 때는 현재 코드·원천 문서 기준으로 그럴듯한 쪽을 골라 쓰고, 고른 근거만
한 줄로 남긴다. 확인 질문은 범위나 구조가 바뀌는 결정(부품 포함·제외, 장 구성)에만 한다.
관련: [[next-session-design-questions]]

**원본은 저장소 `design/**/*.md` 하나다** (2026-10-11 유저 결정). Claude 앱 문서는 더 이상 편집 원본이 아니고
동기화도 하지 않는다 — 에이전트가 조상 문서를 파일로 읽고(ORC-019) git 이력 · PR로 관리하기 위해서다. 장 목차는
`design/README.md`. 2026-10-05~11 사이에는 Claude 앱 문서가 편집 원본이었으므로 그 시기 기록을 볼 때 주의한다.
컴포넌트 저장소(agent-orchestrator · claude-code-agile-hooks · coding-agent-git-commit-tool)도 같은 5문서 구조 ·
같은 규칙이고, 요구사항 번호는 최상위 2.03 · 2.04에서만 매긴다.

같은 날 사용자가 "SDD 할거야 … 블루프린트 작성하는거야"라고 해서 문서를 **SDD 블루프린트**로 다시 썼다:
규범 용어(MUST/SHOULD/MAY) · 요구사항 ID(ORC/RAIL/TRL/BL/NFR) · 원칙 P1~P9 · 미결은 TBD(Q-n).
진척 상황("지금 어디까지 왔는가")과 경위 서술은 넣지 않는다 — 사용자가 중요하지 않다고 했다.
