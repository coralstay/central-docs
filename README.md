# 🗂️ central-docs — 소프트웨어 엔지니어링 · 의사결정 · 프롬프트 중앙 아카이브

[![License: AGPL-3.0-only](https://img.shields.io/badge/license-AGPL--3.0--only-blue.svg)](./LICENSE)

`coralstay` 워크스페이스의 전 저장소 아키텍처·의사결정(ADR/Task/Dead-end)·에이전트 규칙·스킬과 멀티 에이전트(Claude Code · Antigravity · Codex · Cursor) 실행 중 축적된 프롬프트 코퍼스, 그리고 보유 도서·논문 234건의 공인 서지(`ISBN-13` · `DOI` · `arXiv`) 검증 대장을 단일 계층 구조(`L0`~`L4`)로 통합 보존하는 공개 아카이브입니다. ([`central-docs-collector`](https://github.com/coralstay/central-docs-collector)가 자동 생성·정화)

- **최종 스냅샷**: `2026-12-11 16:00:25`
- **수집 자산 수**: **1,933개** (마크다운 `1,644개` / 설정·스크립트·데이터셋 `289개`)
- **영구 보존 프롬프트**: **5,217건** (원본 30일 TTL 만료분 Append-only 승계 포함)

## 🧭 핵심 진입점 (GitHub 상대 경로 바로가기)

| 구분 | 파일 / 디렉터리 | 역할 및 수록 내용 |
| :--- | :--- | :--- |
| **전체 파일 색인** | [`INDEX.md`](./INDEX.md) | 6대 관점별·프로젝트별 전체 수집 파일 목록 및 해시 색인 |
| **프롬프트 5계층 헌장** | [`PROMPT_HIERARCHY.md`](./PROMPT_HIERARCHY.md) · [`prompt-hierarchy/`](./prompt-hierarchy/) | `L0(헌법) > L1(저장소 맥락) > L2(스킬·훅) > L3(작업 의도) > L4(실행 흔적)` 5계층 분류 체계 |
| **의사결정 통합 색인** | [`DECISIONS_INDEX.md`](./DECISIONS_INDEX.md) · [`by-repo/`](./by-repo/) | 저장소별 아키텍처 결정(ADR), 백로그 카드, 마찰(Friction)·Dead-end 및 서명 커밋 로그 |
| **보유 서재 234권 대장** | [`references/verified-library-catalog.md`](./references/verified-library-catalog.md) | 보유 도서 211권(`ISBN-13` 체크섬 100% 검증 + 판권지 실물 Vision OCR 206권) · 논문 13편(`DOI`/`arXiv`) · 전자책 10종 구매·소장 추정 대장 |
| **핵심 문헌 읽기 노트** | [`references/README.md`](./references/README.md) | Chip Huyen *AI Engineering*(2025) 및 프롬프트 계층 설계 논문 9편 한국어 읽기 노트 (원문 PDF 미포함) |
| **완전성 · 정화 감사** | [`COVERAGE_AUDIT.md`](./COVERAGE_AUDIT.md) | 워크스페이스 전수 분류 누락 `0건` 검증 및 다계층 민감정보·개인정보 정화(Redaction) 통계 |
| **L4 세션 실행 궤적** | [`trajectories/README.md`](./trajectories/README.md) · [`trajectories/data/`](./trajectories/data/) | **Antigravity · Claude Code 주 세션 63개** (62,297 스텝) — 사용자 입력 · 에이전트 응답/생성 프롬프트 전문 · 도구 실행 기록 (400 KB 분할 MD + JSONL) |
| **프롬프트 공개 쇼케이스** | [`prompts/README.md`](./prompts/README.md) · [`prompts/data/claude-and-antigravity.jsonl`](./prompts/data/claude-and-antigravity.jsonl) | **Claude Code · Antigravity 전체 프롬프트** — GitHub 웹 즉시 렌더링용 400 KB 이하 월별 분할 마크다운 + 정화 Raw JSONL |
| **프롬프트 시계열 Record** | [`prompt__EXTRACTED__ALL_PROMPTS_TIMELINE.md`](./prompt__EXTRACTED__ALL_PROMPTS_TIMELINE.md) | 도구·프로젝트 횡단 전체 사용자 프롬프트 단일 통합본 |
| **정규화 데이터셋** | [`prompt__EXTRACTED__ALL_PROMPTS_DATASET.jsonl`](./prompt__EXTRACTED__ALL_PROMPTS_DATASET.jsonl) | 정화 완료된 전체 프롬프트 정규화 JSONL 데이터셋 |

## 📊 6대 수집 관점 요약

| 관점 코드 | 관점 명칭 | 설명 | 파일 수 |
| :--- | :--- | :--- | ---: |
| `decision` | 🧭 의사결정 (Decisions & ADR) | 프로젝트 진행 중 확정된 아키텍처·기술·정책 의사결정 및 시행착오(Dead-end) 기록 | **995개** |
| `prompt` | 💬 프롬프트 & 대화 기록 (Prompts) | Claude, Antigravity, Gemini 등에 입력한 모든 프롬프트 히스토리·명세·스탠드업 및 추출 아카이브 | **63개** |
| `agent` | 🤖 AI 에이전트 & Antigravity | Claude, Antigravity, Gemini, Agents 지침·플랜·브레인 산출물 및 규칙 설정 | **283개** |
| `skill` | 🧩 Skill · Command · Hook | 에이전트 스킬, 슬래시 커맨드, Git/에이전트 훅 스크립트 및 정책 계약 | **175개** |
| `design` | 📐 설계 & 구현 (Design & Impl) | 소프트웨어 요구사항·아키텍처 설계서·구조 문서·다이어그램 및 구현 컨벤션 설정 | **335개** |
| `ops-sec` | 🛡️ 운영 & 보안 (Ops & Security) | 보안 스캔·시크릿 가드레일·인프라·컨테이너·CI/CD·품질 게이트 정책 및 설정 | **82개** |

## 🛡️ 공개 정화(Redaction) 및 저작권 원칙

- **개인정보 · 시크릿 제로(Zero-Leak)**: 수집 과정에서 개인키·API 토큰·비공개 클라우드 링크·주민등록번호·연락처·증명서 번호·개인 이메일·로컬 호스트 계정명·사설 IP/MAC/VM 식별자·제3자 실명 및 비공개 기관명은 다계층 필터를 통해 자동 마스킹됩니다.
- **저작권 준수(Zero-Copyright-Leak)**: 도서·논문 원문 PDF/HTML 및 서적 목차 덤프는 수집에서 원천 차단되며, 공식 서지 식별자(`ISBN-13`·`DOI`·`arXiv`)와 직접 작성한 요약 노트만 수록합니다.
- **라이선스**: [`AGPL-3.0-only`](./LICENSE)
