# 💬 L3 · User Intent & Working Plans (사용자 프롬프트 · 실행 계획 · 태스크)

- **계층 코드**: `L3-intent-prompts` (`03-L3-intent-prompts/`)
- **우선순위**: 중간 우선순위 (Rank 3 — Runtime User Intent & Working Plan)
- **역할**: 4대 AI 도구 사용자 프롬프트(영구 병합), 플랜, Antigravity 브레인 산출물, 백로그 태스크·초안
- **충돌 해소 규칙**: 사용자의 실시간 작업 의도와 실행 계획이다. L0/L1과 충돌하면 에이전트가 먼저 충돌을 알리고 확인을 받는다. 원본 TTL 삭제에 대비해 Append-only로 영구 보존한다.
- **컨텍스트 배치 원칙**: Chip Huyen Ch.5 Prompt Anatomy(Task Description → Canonical Examples → Task Input) 및 구조화 노트/플랜 형식으로 명확히 기술한다 (Schulhoff et al. 2024).
- **표준 저장 경로**: `by-repo/<repo>/03-L3-intent-prompts/PROMPTS.md`, `~/.claude/plans/`, `<repo>/backlog/{tasks,drafts,milestones}/`
- **문헌 근거**: Wallace et al. (2024) User Message Tier; Schulhoff et al. (2024, arXiv:2406.06608) Prompt Taxonomy; Anthropic (2025)
- **배치된 실물 파일 목록**: [`LAYER_INDEX.md`](./LAYER_INDEX.md) (927개)

---

## 표준 작성 템플릿 (Copy & Reuse)

```markdown
# [L3-INTENT / PLAN] <작업 목표>

## 1. Task Description (역할 · 목표 · 출력 형식)
- 목표: <달성하려는 구체적 상태>
- 제약: <건드리지 말아야 할 범위>

## 2. Canonical Examples / Acceptance Criteria
- [ ] <검증 가능한 완료 조건 1>
- [ ] <검증 가능한 완료 조건 2>

## 3. Task Input (대상 파일 · 데이터 · 링크)
- `<path>`
```
