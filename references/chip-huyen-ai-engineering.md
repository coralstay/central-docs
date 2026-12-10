# 📚 Chip Huyen — AI Engineering & Prompt Engineering 레퍼런스 모음

- **최종 갱신**: `2026-12-10 14:52:41`
- **상위 목차**: [`references/README.md`](./README.md) · [`PROMPT_HIERARCHY.md`](file:///Users/coralstay/central-docs/PROMPT_HIERARCHY.md) · [`prompt-hierarchy/`](file:///Users/coralstay/central-docs/prompt-hierarchy)

## 1. Chip Huyen 공식 링크 전수 목록

| 구분 | 제목 / 링크 | 핵심 내용 및 활용 지점 |
| :--- | :--- | :--- |
| `도서 · 공식 허브` | [Chip Huyen — Books Landing Page](https://huyenchip.com/books) | AI Engineering(2025), Designing Machine Learning Systems(2022), Machine Learning Interviews 공식 소개 페이지 |
| `도서 · O'Reilly` | [AI Engineering: Building Applications with Foundation Models (O'Reilly, 2025, ISBN 9781098166298)](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) | Ch.5 Prompt Engineering(System/User 분리, Instruction Hierarchy, 위치 편향, 프롬프트 카탈로그·버전 관리) 및 Ch.6 RAG and Agents(메모리·도구·계획) |
| `도서 · 공식 GitHub` | [chiphuyen/aie-book — AI Engineering 공식 동반 저장소](https://github.com/chiphuyen/aie-book) | 책 집필 시 수집한 참고 문헌, 챕터별 요약, 프레임워크, 커뮤니티 학습 자료 공식 저장소 |
| `도서 · 챕터별 참고자료` | [chiphuyen/aie-book/resources.md — 챕터별 큐레이션 논문·가이드·보안 도구 목록](https://github.com/chiphuyen/aie-book/blob/main/resources.md) | Ch.5 Prompt Engineering 가이드(Anthropic/Brex), Instruction Hierarchy·Prompt Injection 논문, PyRIT/Garak 등 방어 도구 수록 |
| `도서 · 챕터 요약` | [chiphuyen/aie-book/chapter-summaries.md — 전 챕터 핵심 요약](https://github.com/chiphuyen/aie-book/blob/main/chapter-summaries.md) | Prompt Anatomy(Task Description / Examples / Task Input), Robustness, RAG, Agents, Evaluation 요약 |
| `블로그 · 전체 아카이브` | [Chip Huyen Blog Archive](https://huyenchip.com/blog/) | AI Engineering · MLOps · LLM 프로덕션 에세이 전체 아카이브 |
| `블로그 · 에이전트 (2025)` | [Agents (2025-01-07)](https://huyenchip.com/2025/01/07/agents.html) | AI 에이전트 핵심 구조(Tools · Planning · Memory), 실패 모드 및 멀티스텝 평가 프레임워크 |
| `블로그 · 플랫폼 (2024)` | [Building A Generative AI Platform (2024-07-25)](https://huyenchip.com/2024/07/25/genai-platform.html) | 엔터프라이즈 GenAI 플랫폼 계층(컨텍스트 보강·가드레일·라우팅·캐싱·관측성·보안) |
| `블로그 · 오픈소스 (2024)` | [What I Learned from Looking at 900 Most Popular Open Source AI Tools (2024-03-14)](https://huyenchip.com/2024/03/14/ai-oss.html) | 오픈소스 AI 생태계 900개 저장소 구조 분석 및 파운데이션 모델 스택 동향 |
| `블로그 · 연구 과제 (2023)` | [Open Challenges in LLM Research (2023-08-16)](https://huyenchip.com/2023/08/16/llm-research-open-challenges.html) | 환각 감소, 긴 컨텍스트·RAG 최적화, 에이전트 신뢰성, 효율화 등 10대 핵심 난제 |
| `블로그 · 프로덕션 (2023)` | [Building LLM Applications for Production (2023-04-11)](https://huyenchip.com/2023/04/11/llm-engineering.html) | 프롬프트 민감도·비결정성·제어 흐름 조합 등 데모에서 프로덕션으로 가는 핵심 장벽 분석 |
| `Ch.5 추천 · 튜토리얼` | [Anthropic Prompt Engineering Interactive Tutorial](https://github.com/anthropics/courses/tree/master/prompt_engineering_interactive_tutorial) | Chip Huyen Ch.5 추천 — 9챕터 실습 기반 XML 구획화·구조화 프롬프팅 튜토리얼 |
| `Ch.5 추천 · 실무 가이드` | [Brex Prompt Engineering Guide](https://github.com/brexhq/prompt-engineering) | Chip Huyen Ch.5 추천 — 실제 프로덕션 시스템 프롬프트·컨텍스트 관리 실무 핸드북 |
| `Ch.5 추천 · 보안 스캐너` | [NVIDIA Garak (LLM Vulnerability Scanner)](https://github.com/NVIDIA/garak) | Chip Huyen Ch.5 Defensive Prompt Engineering 추천 — 프롬프트 인젝션·탈옥·유출 자동 탐지 스캐너 |
| `Ch.5 추천 · 레드팀 도구` | [Microsoft Azure PyRIT (Python Risk Identification Tool)](https://github.com/Azure/PyRIT) | Chip Huyen Ch.5 Defensive Prompt Engineering 추천 — 생성형 AI 자동화 레드팀 평가 프레임워크 |

## 2. *AI Engineering* (O'Reilly, 2025) Ch.5–Ch.6 핵심 요약 (본 아카이브 적용 근거)

1. **System Prompt vs. User Prompt 분리 (Ch.5)**: 전역 제약·역할·가드레일(`L0`)과 동적 작업 입력(`L3`)을 엄격히 분리.
2. **Instruction Hierarchy (Ch.5 — Defensive Prompt Engineering)**: OpenAI *Wallace et al. (2024)* 인용 — `System > User > Model/Tool Output` 권한 계층으로 프롬프트 인젝션·탈옥 방어.
3. **Prompt Anatomy (Ch.5)**: `Task Description(역할·지시·출력형식)` + `Examples(Few-shot)` + `Task Input(입력 데이터)` 3요소 구조화.
4. **위치 편향(Position Bias, Ch.5)**: *Lost in the Middle (Liu et al., 2023)* 근거 — 긴 평탄 텍스트 중간에 묻히지 않도록 핵심 규약을 경계 위치에 배치.
5. **프롬프트 코드 분리 · 카탈로그 · 버전 관리 (Ch.5 — Organizing and Versioning Prompts)**: 프롬프트를 코드 문자열에서 분리해 독립 카탈로그(`L2`)로 버전 관리·테스트·롤백.
6. **RAG & 에이전트 메모리 계층 (Ch.6)**: 유한 컨텍스트 윈도우를 극복하기 위해 단기 컨텍스트(`L3`)와 외부 장기 메모리(`L1`)·검색/관측(`L4`)을 계층적으로 운영.
