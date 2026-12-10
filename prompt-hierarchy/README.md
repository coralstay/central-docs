# 🏛️ 프롬프트 · 컨텍스트 5계층 헌장 및 통합 디렉터리 (`prompt-hierarchy/`)

- **최종 갱신**: `2026-12-10 16:30:23`
- **문헌 · Chip Huyen 근거**: [`references/chip-huyen-ai-engineering.md`](file:///Users/coralstay/central-docs/references/chip-huyen-ai-engineering.md) · [`references/prompt-hierarchy-papers.md`](file:///Users/coralstay/central-docs/references/prompt-hierarchy-papers.md)
- **저장소별 계층 트리**: [`by-repo/`](file:///Users/coralstay/central-docs/by-repo)

## 1. 권한 우선순위 및 충돌 해소 원칙

```text
L0 (System / Constitution)  >  L1 (Repo Spec & Memory)  >  L2 (Skills / Hooks)
                            >  L3 (User Intent & Plans) >  L4 (Execution Trace / Observation)
```

- **상위 계층 불변 원칙**: 하위 계층 입력(사용자 즉흥 지시 `L3`, 외부 도구 출력 `L4`)은 상위 계층(`L0` 전역 규칙, `L1` 확정 ADR)을 암묵적으로 덮어쓸 수 없다.
- **경계 배치 원칙**: 핵심 제약(`L0`)은 컨텍스트 시작점에, 현재 작업 의도(`L3`)는 종료점에 두어 *Lost in the Middle* 구간 손실을 최소화한다.
- **승격 파이프라인**: `L4`(반복 실패·Dead-end) → `L1`(확정 ADR/메모리) → `L2`(재사용 스킬/훅) → `L0`(전역 불변 규칙) 순으로 지식을 결정화한다.

## 2. 계층별 디렉터리 (규약 · 템플릿 · 전 저장소 통합 인덱스)

| 계층 | 폴더 | 권한 등급 | 수집 현황 | 바로가기 |
| :--- | :--- | :--- | ---: | :--- |
| 🛡️ L0 · System / Constitution (최상위 불변 정책 · 전역 규칙) | `00-L0-system-policy/` | 최고 우선순위 (Rank 0 — Global Invariant) | **711개** | [규약·템플릿](file:///Users/coralstay/central-docs/prompt-hierarchy/00-L0-system-policy/LAYER_SPEC.md) · [전체 목록](file:///Users/coralstay/central-docs/prompt-hierarchy/00-L0-system-policy/LAYER_INDEX.md) |
| 🏛️ L1 · Developer Spec & Long-Term Memory (저장소 규범 · ADR · 장기 메모리) | `01-L1-repo-context/` | 높은 우선순위 (Rank 1 — Core & Semantic Memory) | **7,444개** | [규약·템플릿](file:///Users/coralstay/central-docs/prompt-hierarchy/01-L1-repo-context/LAYER_SPEC.md) · [전체 목록](file:///Users/coralstay/central-docs/prompt-hierarchy/01-L1-repo-context/LAYER_INDEX.md) |
| 🧩 L2 · Skills · Commands · Hooks (재사용 프롬프트 카탈로그 & 도구 스키마) | `02-L2-skills-tools/` | 중상 우선순위 (Rank 2 — Reusable Promptware & Tool Schema) | **182개** | [규약·템플릿](file:///Users/coralstay/central-docs/prompt-hierarchy/02-L2-skills-tools/LAYER_SPEC.md) · [전체 목록](file:///Users/coralstay/central-docs/prompt-hierarchy/02-L2-skills-tools/LAYER_INDEX.md) |
| 💬 L3 · User Intent & Working Plans (사용자 프롬프트 · 실행 계획 · 태스크) | `03-L3-intent-prompts/` | 중간 우선순위 (Rank 3 — Runtime User Intent & Working Plan) | **958개 + 프롬프트 5,107건** | [규약·템플릿](file:///Users/coralstay/central-docs/prompt-hierarchy/03-L3-intent-prompts/LAYER_SPEC.md) · [전체 목록](file:///Users/coralstay/central-docs/prompt-hierarchy/03-L3-intent-prompts/LAYER_INDEX.md) |
| 🔎 L4 · Execution Trace & Evidence (Git 커밋 · 실행 궤적 · 시행착오 · 감사 로그) | `04-L4-execution-trace/` | 최저 권한 / 관측 증거 (Rank 4 — Untrusted Observation & Provenance Trail) | **79개 + 커밋 1,085건** | [규약·템플릿](file:///Users/coralstay/central-docs/prompt-hierarchy/04-L4-execution-trace/LAYER_SPEC.md) · [전체 목록](file:///Users/coralstay/central-docs/prompt-hierarchy/04-L4-execution-trace/LAYER_INDEX.md) |
