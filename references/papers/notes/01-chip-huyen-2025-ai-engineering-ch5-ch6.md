# [01] Chip Huyen (2025) — *AI Engineering* (Ch.5–6 & Ch.10) 읽기 노트

## 1. 서지
- **제목**: *AI Engineering: Building Applications with Foundation Models* (Ch.5 Prompt Engineering, Ch.6 RAG and Agents, Ch.10 Architecture & User Feedback)
- **저자 / 출판**: Chip Huyen · O'Reilly Media (2025, ISBN `9781098166298`)
- **라이선스**: All Rights Reserved (도서 본문 및 `huyenchip.com` 블로그, `chiphuyen/aie-book` LICENSE 미명시) — **원문 사본 미보관, 공식 링크만 참조**
- **동료심사 여부**: 기술 출판서(O'Reilly 편집·기술 리뷰 경유)
- **공식 링크**: [O'Reilly](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) · [GitHub `aie-book`](https://github.com/chiphuyen/aie-book) · [Books Hub](https://huyenchip.com/books) · [Agents 블로그](https://huyenchip.com/2025/01/07/agents.html) · [GenAI Platform 블로그](https://huyenchip.com/2024/07/25/genai-platform.html)
- **읽은 날짜**: `2026-11-29`

## 2. 요약 (자기 말 정리)
- Ch.5는 프롬프트를 단발성 문구 실험이 아니라 프로덕션 엔지니어링 대상으로 본다. 프롬프트 구조를 **작업 설명(Task Description)·예시(Examples)·입력(Task Input)** 3부분으로 나누고, 전역 규칙을 담는 **System Prompt**와 런타임 요청을 담는 **User Prompt**를 분리한다.
- 방어적 프롬프트 엔지니어링 절에서는 OpenAI의 *Instruction Hierarchy* 연구를 인용해 하위 입력이 상위 시스템 지시를 덮어쓰지 못하게 하는 신뢰 계층의 필요성을 설명하며, 긴 입력 중간에 핵심 지시가 묻히는 위치 편향과 사소한 포맷 변화에 대한 민감도를 경고한다.
- 실무 운영에서는 프롬프트를 코드 문자열에서 분리해 독립 카탈로그로 버전 관리·평가·롤백할 것을 권고한다.
- Ch.6은 RAG와 에이전트를 모두 가중치를 바꾸지 않고 입력 컨텍스트만으로 모델 행동을 제어하는 기법으로 묶고, 컨텍스트 윈도우 한계를 넘기 위해 외부 검색·메모리·도구·계획 계층이 필수임을 정리한다.

## 3. 재는 것과 닿는 범위
- 파운데이션 모델 기반 애플리케이션 전반의 시스템 설계서 성격이며, 특정 벤치마크 수치보다 프로덕션 아키텍처 패턴과 실패 모드 분류에 초점을 둔다.
- Ch.5의 계층 논의는 API 호출 시점의 권한 분리(System vs User vs Tool)와 카탈로그 관리까지 다루며, 개인 멀티-에이전트 파일 아카이브 구조까지 직접 정의하지는 않는다.

## 4. 이 아카이브(`L0`~`L4`)와의 연결
- [`prompt-hierarchy/README.md`](file:///Users/coralstay/central-docs/prompt-hierarchy/README.md): `L0`(전역 불변 규칙)와 `L3`(런타임 사용자 의도) 분리, `L2`(스킬·훅 카탈로그) 독립 관리, `L3` 작성 템플릿의 3요소 구조(Task Description / Examples / Task Input)에 직접 반영했다.
- 근거로 쓰지 않는 범위: 파인튜닝(Ch.7)·추론 최적화(Ch.9)는 이 문서 수집기의 범위 밖이다.

## 5. 열린 질문
- `L2` 스킬·커맨드의 버전 변경이 에이전트 출력 품질에 미치는 회귀를 어떻게 자동 회귀 테스트(Evaluation Pipeline)로 붙일 것인가?
