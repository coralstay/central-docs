# 🧩 L2 · Skills · Commands · Hooks (재사용 프롬프트 카탈로그 & 도구 스키마)

- **계층 코드**: `L2-skills-tools` (`02-L2-skills-tools/`)
- **우선순위**: 중상 우선순위 (Rank 2 — Reusable Promptware & Tool Schema)
- **역할**: 파라미터화된 스킬(SKILL.md), 슬래시 커맨드, 훅 스크립트, 커스텀 에이전트 정의
- **충돌 해소 규칙**: L0/L1 정책을 준수하는 재사용 절차·스킬·훅 계약이다. 코드와 분리된 독립 파일로 버전 관리하며 테스트로 회귀를 막는다 (Chip Huyen Ch.5; Chen et al. 2025 Promptware Engineering).
- **컨텍스트 배치 원칙**: 필요한 작업 시점에만 온디맨드로 로드(Progressive Disclosure)해 컨텍스트 비대화(Context Rot)를 방지한다 (Anthropic 2025).
- **표준 저장 경로**: `~/.claude/{skills,hooks}`, `~/.codex/skills`, `~/.cursor/{agents,skills-cursor}`, `<repo>/{.agents/skills,.claude/commands,hooks}`
- **문헌 근거**: Chip Huyen (2025, Ch.5) Prompt Catalog & Versioning; Chen et al. (2025, arXiv:2503.02400) Promptware Engineering
- **배치된 실물 파일 목록**: [`LAYER_INDEX.md`](./LAYER_INDEX.md) (169개)

---

## 표준 작성 템플릿 (Copy & Reuse)

```markdown
---
name: <skill-name>
description: <언제 이 스킬을 활성화할지 1~2문장>
---

# [L2-SKILL] <스킬 제목>

## 입력 (Inputs)
- <필수 인자·전제 조건>

## 실행 절차 (Steps)
1. <검증 가능한 단계 1>
2. <검증 가능한 단계 2>

## 완료 기준 (Exit Criteria)
- <통과해야 할 테스트/린트/산출물>
```
