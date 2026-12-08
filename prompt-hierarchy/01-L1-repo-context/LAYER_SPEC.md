# 🏛️ L1 · Developer Spec & Long-Term Memory (저장소 규범 · ADR · 장기 메모리)

- **계층 코드**: `L1-repo-context` (`01-L1-repo-context/`)
- **우선순위**: 높은 우선순위 (Rank 1 — Core & Semantic Memory)
- **역할**: 프로젝트 지침(CLAUDE.md/AGENTS.md), ADR, 설계서, 프로젝트 장기 메모리, 워크스페이스 SSOT(.tsv)
- **충돌 해소 규칙**: L0 전역 정책 범위 안에서 저장소 고유 규범·아키텍처 결정(ADR)·장기 메모리를 정의한다. L3 임시 요청과 충돌하면 L1 ADR을 명시적으로 개정(새 ADR 작성)한 뒤 진행한다.
- **컨텍스트 배치 원칙**: 저장소 진입 시 로드되는 정적 컨텍스트(`CLAUDE.md`, `AGENTS.md`, `MEMORY.md`)에 최소·고신호 토큰으로 유지한다 (Packer et al. 2023 Core Memory; Anthropic 2025).
- **표준 저장 경로**: `<repo>/CLAUDE.md`, `<repo>/backlog/decisions/`, `<repo>/design/`, `~/.claude/projects/*/memory/`, `dev-toolchain/workspace/*.tsv`
- **문헌 근거**: Chip Huyen (2025, Ch.5-6) Separating Prompts from Code & Memory; Packer et al. (2023, arXiv:2310.08560) Core/Archival Memory
- **배치된 실물 파일 목록**: [`LAYER_INDEX.md`](./LAYER_INDEX.md) (7,434개)

---

## 표준 작성 템플릿 (Copy & Reuse)

```markdown
# [L1-DECISION / CONTEXT] <결정 또는 저장소 규범 제목>

- **저장소**: `<repo>`
- **상태**: `Proposed | Accepted | Superseded`
- **근거**: <실측 데이터 / 논문 / 제약 조건>

## 결정 내용
- <채택한 설계·규칙>

## 기각한 대안과 이유
- <대안 A>: <기각 사유>
```
