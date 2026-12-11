# 💬 Claude Code · Antigravity 전체 사용자 프롬프트 공개 아카이브

지금까지 작업하며 직접 작성한 **Claude Code**와 **Antigravity**의 모든 사용자 프롬프트를 전수 수집·중복 제거·민감정보 정화(Redaction)하여 공개하는 아카이브입니다.
GitHub 웹 브라우저에서 깨짐 없이 바로 읽을 수 있도록 **모든 마크다운 파일을 400 KB 이하 월·파트별로 자동 분할**하고, 기계 분석용 **정형 JSONL 데이터셋**을 함께 제공합니다.

- **최종 갱신**: `2026-12-11 15:59:53`
- **Claude Code + Antigravity 총합**: **5,184건** (기간: `2026-08-17 13:45:48` ~ `2026-12-11 15:57:53`)
  - **Claude Code**: **3,329건** (`6`개 마크다운 파일)
  - **Antigravity**: **1,855건** (`4`개 마크다운 파일)
- **보조 도구 (Codex · Cursor 포함 전체)**: **5,217건** (보조 `33건`)
- **상위 아카이브**: [`central-docs` 루트](../README.md) · [`PROMPT_HIERARCHY.md`](../PROMPT_HIERARCHY.md) · [`COVERAGE_AUDIT.md`](../COVERAGE_AUDIT.md)

---

## 📦 1. 정형 Raw 데이터셋 (JSONL — 기계 분석 · RAG · 평가용)

| 파일 | 범위 | 건수 | 크기 |
| :--- | :--- | ---: | ---: |
| [`data/claude-and-antigravity.jsonl`](./data/claude-and-antigravity.jsonl) | **Claude Code + Antigravity 통합** | **5,184건** | 3.1 MB |
| [`data/claude.jsonl`](./data/claude.jsonl) | Claude Code 전용 | **3,329건** | 1.8 MB |
| [`data/antigravity.jsonl`](./data/antigravity.jsonl) | Antigravity 전용 | **1,855건** | 1.3 MB |
| [`data/all-tools.jsonl`](./data/all-tools.jsonl) | 전체 4개 도구 통합 (Codex · Cursor 포함) | **5,217건** | 3.2 MB |

**JSONL 1줄 스키마 (고정 8개 키)**:
`timestamp_iso` · `sort_ts` · `tool` · `channel` · `project` · `session_id` · `source_path` · `prompt_text`

---

## 🤖 2. Claude Code 월별 프롬프트 (GitHub 웹 즉시 열람)

| 연-월 | 파트 | 파일 | 건수 | 기간 | 크기 |
| :--- | :---: | :--- | ---: | :--- | ---: |
| `2026-08` | 단일 | [`./claude/2026-08.md`](./claude/2026-08.md) | **877건** | `2026-08-17` ~ `2026-08-30` | 253.3 KB |
| `2026-09` | 1/2 | [`./claude/2026-09-part1.md`](./claude/2026-09-part1.md) | **500건** | `2026-09-03` ~ `2026-09-10` | 296.0 KB |
| `2026-09` | 2/2 | [`./claude/2026-09-part2.md`](./claude/2026-09-part2.md) | **590건** | `2026-09-10` ~ `2026-09-26` | 329.2 KB |
| `2026-10` | 단일 | [`./claude/2026-10.md`](./claude/2026-10.md) | **647건** | `2026-10-03` ~ `2026-10-31` | 193.8 KB |
| `2026-11` | 단일 | [`./claude/2026-11.md`](./claude/2026-11.md) | **614건** | `2026-11-01` ~ `2026-11-30` | 267.5 KB |
| `2026-12` | 단일 | [`./claude/2026-12.md`](./claude/2026-12.md) | **101건** | `2026-12-04` ~ `2026-12-11` | 47.6 KB |

---

## 🚀 3. Antigravity 월별 프롬프트 (GitHub 웹 즉시 열람)

| 연-월 | 파트 | 파일 | 건수 | 기간 | 크기 |
| :--- | :---: | :--- | ---: | :--- | ---: |
| `2026-10` | 단일 | [`./antigravity/2026-10.md`](./antigravity/2026-10.md) | **774건** | `2026-10-22` ~ `2026-10-31` | 229.4 KB |
| `2026-11` | 1/2 | [`./antigravity/2026-11-part1.md`](./antigravity/2026-11-part1.md) | **532건** | `2026-11-01` ~ `2026-11-22` | 371.9 KB |
| `2026-11` | 2/2 | [`./antigravity/2026-11-part2.md`](./antigravity/2026-11-part2.md) | **132건** | `2026-11-22` ~ `2026-11-30` | 76.3 KB |
| `2026-12` | 단일 | [`./antigravity/2026-12.md`](./antigravity/2026-12.md) | **417건** | `2026-12-04` ~ `2026-12-11` | 321.7 KB |

---

## 🧭 4. 보조 도구 (Codex · Cursor)

| 연-월 | 파일 | 건수 | 크기 |
| :--- | :--- | ---: | ---: |
| `2026-08` | [`./other/2026-08.md`](./other/2026-08.md) | **4건** | 1.1 KB |
| `2026-10` | [`./other/2026-10.md`](./other/2026-10.md) | **29건** | 88.0 KB |

---

## 🛡️ 수집 · 중복 제거 · 공개 정화 원칙

- **전문 우선 + Append-only 보존**: `history.jsonl` 축약본보다 원본 세션 트랜스크립트를 우선 스캔하고, 직전 JSONL Record를 승계 병합해 30일 TTL 삭제분도 영구 보존합니다.
- **서브에이전트·시스템 노이즈 배제**: 서브에이전트 위임 로그(`subagents/agent-*.jsonl`), 중단 마커, 단순 제어어(`clear`/`exit` 등)는 제외하고 사람이 직접 입력한 프롬프트만 추출합니다.
- **공개 안전 정화(Redaction)**: 로컬 원본 파일은 일절 수정하지 않으며, 공개 저장소 기록 시 개인키·API 시크릿·JWT·이메일·전화번호·사설 IP·로컬 계정명·제3자 실명을 자동 마스킹합니다.
- **수동 갱신 명령**: `central-docs --git-snapshot --git-push`
