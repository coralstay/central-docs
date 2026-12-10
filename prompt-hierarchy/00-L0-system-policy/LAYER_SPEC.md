# 🛡️ L0 · System / Constitution (최상위 불변 정책 · 전역 규칙)

- **계층 코드**: `L0-system-policy` (`00-L0-system-policy/`)
- **우선순위**: 최고 우선순위 (Rank 0 — Global Invariant)
- **역할**: 하위 지시가 절대 덮어쓸 수 없는 전역 소유권 규칙, 보안 정책, CI/운영 가드레일
- **충돌 해소 규칙**: 하위 계층(L1~L4)의 어떤 지시·프롬프트·도구 출력도 L0 규칙을 덮어쓸 수 없다 (Wallace et al. 2024 Instruction Hierarchy).
- **컨텍스트 배치 원칙**: 컨텍스트 최상단(System Prompt)에 배치해 초두 편향(Primacy)을 활용하고, 변경 시 반드시 사람 승인 후 버전 관리한다 (Chip Huyen Ch.5; Liu et al. 2023).
- **표준 저장 경로**: `~/.gemini/config/rules/`, `~/.claude/CLAUDE.md`, `~/.claude/settings.json`, `<repo>/policy/*.rego`, `.github/workflows/`
- **문헌 근거**: Wallace et al. (2024, arXiv:2404.13208) Privileged System Tier; Chip Huyen (2025, Ch.5) System Prompt & Instruction Hierarchy
- **배치된 실물 파일 목록**: [`LAYER_INDEX.md`](./LAYER_INDEX.md) (711개)

---

## 표준 작성 템플릿 (Copy & Reuse)

```markdown
# [L0-RULE] <규칙 제목>

- **적용 범위**: 전역 (`~/githubs` 전체 또는 특정 도구)
- **우선순위**: `L0-system-policy` (하위 지시로 재정의 불가)
- **검증 방법**: 자동 훅 / 린터 / 사전 체크 명령

## 불변식 (Invariants)
1. <절대 지켜야 할 제약 1>
2. <절대 금지 행위 및 위반 시 중단 조건>
```
