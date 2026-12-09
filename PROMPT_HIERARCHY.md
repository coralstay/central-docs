# 🏛️ 프롬프트 · 컨텍스트 5계층 아카이브 (`PROMPT_HIERARCHY`)

- **최종 갱신**: `2026-12-09 19:15:18`
- **총 수집 자산**: **9,346개** | **영구 보존 프롬프트(L3)**: **5,019건** | **Git 커밋(L4)**: **1,027건**
- **프롬프트 계층 통합 디렉터리 (규약·템플릿·전수목록)**: [`prompt-hierarchy/`](file:///Users/coralstay/central-docs/prompt-hierarchy)
- **Chip Huyen & 논문 레퍼런스 디렉터리**: [`references/`](file:///Users/coralstay/central-docs/references) ([Chip Huyen 링크 모음](file:///Users/coralstay/central-docs/references/chip-huyen-ai-engineering.md) · [핵심 논문](file:///Users/coralstay/central-docs/references/prompt-hierarchy-papers.md))
- **저장소별 계층 폴더**: [`by-repo/`](file:///Users/coralstay/central-docs/by-repo) (각 저장소 아래 `00-L0`~`04-L4` 순 정렬)

## 1. 5계층 구조 및 실시간 집계

| 계층 | 폴더명 | 권한 · 성격 | 수집 현황 | 문헌 근거 |
| :--- | :--- | :--- | ---: | :--- |
| 🛡️ L0 · System / Constitution (최상위 불변 정책 · 전역 규칙) | `00-L0-system-policy/` | 하위 지시가 절대 덮어쓸 수 없는 전역 소유권 규칙, 보안 정책, CI/운영 가드레일 | **710개** | Wallace et al. (2024, arXiv:2404.13208) Privileged System Tier; Chip Huyen (2025, Ch.5) System Prompt & Instruction Hierarchy |
| 🏛️ L1 · Developer Spec & Long-Term Memory (저장소 규범 · ADR · 장기 메모리) | `01-L1-repo-context/` | 프로젝트 지침(CLAUDE.md/AGENTS.md), ADR, 설계서, 프로젝트 장기 메모리, 워크스페이스 SSOT(.tsv) | **7,434개** | Chip Huyen (2025, Ch.5-6) Separating Prompts from Code & Memory; Packer et al. (2023, arXiv:2310.08560) Core/Archival Memory |
| 🧩 L2 · Skills · Commands · Hooks (재사용 프롬프트 카탈로그 & 도구 스키마) | `02-L2-skills-tools/` | 파라미터화된 스킬(SKILL.md), 슬래시 커맨드, 훅 스크립트, 커스텀 에이전트 정의 | **182개** | Chip Huyen (2025, Ch.5) Prompt Catalog & Versioning; Chen et al. (2025, arXiv:2503.02400) Promptware Engineering |
| 💬 L3 · User Intent & Working Plans (사용자 프롬프트 · 실행 계획 · 태스크) | `03-L3-intent-prompts/` | 4대 AI 도구 사용자 프롬프트(영구 병합), 플랜, Antigravity 브레인 산출물, 백로그 태스크·초안 | **942개 + 프롬프트 5,019건** | Wallace et al. (2024) User Message Tier; Schulhoff et al. (2024, arXiv:2406.06608) Prompt Taxonomy; Anthropic (2025) |
| 🔎 L4 · Execution Trace & Evidence (Git 커밋 · 실행 궤적 · 시행착오 · 감사 로그) | `04-L4-execution-trace/` | 수동·AI Git 커밋 이력(서명·트레일러), Dead-end 레지스트리, 바운티, 스탠드업, 파이프라인·누락 감사 로그 | **78개 + 커밋 1,027건** | Bouzenia & Pradel (2025, arXiv:2506.18824) Thought-Action-Result Trajectories; Mei et al. (2025, arXiv:2507.13334) |

## 2. 왜 이 계층을 쓰는가 — Chip Huyen 저서 및 논문 근거

> **Chip Huyen, _AI Engineering_ (O'Reilly, 2025)** Ch.5(*Prompt Engineering*)는 **System Prompt vs User Prompt 분리**, **Instruction Hierarchy**(OpenAI Wallace et al. 2024 인용), **위치 편향(Lost in the Middle)**, **프롬프트의 코드 분리·카탈로그·버전 관리**를 다루며, Ch.6(*RAG and Agents*)에서 **에이전트 메모리·컨텍스트 구성**을 다룹니다. 아래 5계층(`L0`→`L4`)은 이 프레임워크에 최신 소프트웨어 공학·컨텍스트 공학 논문을 결합해 개인 워크스페이스 전체에 적용한 실전 아키텍처입니다.

| 저자 / 연도 | 저서 · 논문 제목 | 핵심 근거 및 본 아카이브 반영 지점 |
| :--- | :--- | :--- |
| **Chip Huyen (O'Reilly, 2025)** | [AI Engineering: Building Applications with Foundation Models (Ch.5 Prompt Engineering & Ch.6 RAG and Agents)](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) | System vs User Prompt 분리, Instruction Hierarchy(OpenAI 2024 인용), 위치 편향(Lost in the Middle), 프롬프트 카탈로그·버전 관리, 에이전트 메모리 계층 제시 |
| **Wallace et al. (OpenAI, 2024)** | [The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions (arXiv:2404.13208)](https://arxiv.org/abs/2404.13208) | System > User > Tool Output 권한 계층 정립 — 하위 계층 입력이 상위 정책을 덮어쓰지 못하도록 모델·설계 수준 계층화 |
| **Liu et al. (Stanford/UC Berkeley, 2023 / TACL 2024)** | [Lost in the Middle: How Language Models Use Long Contexts (arXiv:2307.03172)](https://arxiv.org/abs/2307.03172) | 긴 컨텍스트 중간 구간 정보 유실(U자형 주의 곡선) 실증 — 핵심 규칙(L0)·현재 의도(L3)를 평탄 덤프가 아닌 계층 경계로 분리해야 하는 근거 |
| **Packer et al. (UC Berkeley, 2023)** | [MemGPT: Towards LLMs as Operating Systems (arXiv:2310.08560)](https://arxiv.org/abs/2310.08560) | OS 가상 메모리 비유 기반 Core Memory(L1) / Working Context(L3) / Recall·Archival Storage(L4) 계층 메모리 모델 제시 |
| **Schulhoff et al. (UMD/OpenAI/Stanford/Microsoft, 2024)** | [The Prompt Report: A Systematic Survey of Prompt Engineering Techniques (arXiv:2406.06608)](https://arxiv.org/abs/2406.06608) | 1,565편 체계적 문헌 조사 기반 33개 표준 용어 및 58종 프롬프팅 기법 분류체계(Taxonomy) 정립 |
| **Chen et al. (2025, ACM TOSEM)** | [Promptware Engineering: Software Engineering for Prompt-Enabled Systems (arXiv:2503.02400)](https://arxiv.org/abs/2503.02400) | 프롬프트를 일급 소프트웨어 산출물(Promptware)로 보고 요구사항·설계·테스트·버전 진화 수명주기 적용 제안 |
| **Bouzenia & Pradel (CISPA/Stuttgart, 2025, ASE)** | [Understanding Software Engineering Agents: A Study of Thought-Action-Result Trajectories (arXiv:2506.18824)](https://arxiv.org/abs/2506.18824) | 코딩 에이전트의 Thought-Action-Result 궤적(Trajectory) 통합 로그 형식 및 성공/실패 안티패턴 실증 분석 |
| **Mei et al. (2025)** | [A Survey of Context Engineering for Large Language Models (arXiv:2507.13334)](https://arxiv.org/abs/2507.13334) | 단일 프롬프트에서 전체 컨텍스트 페이로드(규칙·도구·메모리·실행 궤적) 공학으로의 패러다임 전환 정식화 |
| **Anthropic Applied AI (2025)** | [Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | Context Rot 대응을 위한 고신호 토큰 선별, 시스템 프롬프트 구획화(L0), 구조화 노트(L3), 컴팩션·서브에이전트 패턴 제시 |
