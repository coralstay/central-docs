# [09] Anthropic Applied AI (2025) — *Effective Context Engineering for AI Agents* 읽기 노트

## 1. 서지
- **제목**: *Effective Context Engineering for AI Agents*
- **저자 / 소속**: Anthropic Applied AI Engineering Team (`2025-09-29` 공개)
- **라이선스**: All Rights Reserved (Anthropic PBC) — **원문 HTML/전문 사본 미보관, 공식 링크 + 자기 말 요약만 보관**
- **동료심사 여부**: 산업 엔지니어링 공식 기술 블로그
- **원문 링크**: [anthropic.com/engineering/effective-context-engineering-for-ai-agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- **읽은 날짜**: `2026-11-29`

## 2. 요약 (자기 말 정리)
- 멀티턴 장기 실행 에이전트에서는 한 번 쓰는 프롬프트보다 매 턴 어떤 토큰을 컨텍스트 윈도우에 넣을지 선별하는 **컨텍스트 엔지니어링**이 성패를 가른다.
- 트랜스포머 주의 예산은 유한하며 토큰이 쌓일수록 회상 정밀도가 떨어지는 **Context Rot**이 발생하므로, 항상 **"목표 달성 확률을 최대화하는 최소 크기의 고신호 토큰 집합"** 을 유지해야 한다.
- 시스템 프롬프트는 경직된 if-else 하드코딩과 모호한 일반론 사이의 **적정 고도(Right Altitude)** 를 지키고 XML/Markdown 헤더로 구획화하며, 도구는 중복 없이 최소·자족적으로 큐레이션한다.
- 장기 작업 관리 3대 패턴으로 **Just-in-Time 경량 식별자 기반 동적 로드**(경로·인덱스만 유지 후 필요 시 읽기), **Compaction(압축)**, **Structured Note-Taking(외부 노트 기록)**, **Sub-Agent 격리**를 제시한다.

## 3. 재는 것과 닿는 범위
- Claude Code 등 실제 프로덕션 코딩 에이전트 구축 경험에서 도출된 실전 아키텍처 가이드다.

## 4. 이 아카이브(`L0`~`L4`)와의 연결
- [`INDEX.md`](file:///Users/coralstay/central-docs/INDEX.md) · [`DECISIONS_INDEX.md`](file:///Users/coralstay/central-docs/DECISIONS_INDEX.md) · [`prompt-hierarchy/`](file:///Users/coralstay/central-docs/prompt-hierarchy) · `by-repo/*/REPO_SUMMARY.md`는 에이전트가 수천 개 파일을 한꺼번에 읽지 않고 **경량 인덱스만 먼저 읽어 필요한 레이어·파일만 Just-in-Time으로 탐색**하도록 설계한 직접 구현이다.

## 5. 열린 질문
- 새 세션을 열 때 해당 저장소의 `REPO_SUMMARY.md` + `00-L0` 핵심 규칙만 자동 요약 주입하는 최소 토큰 온보딩 명령을 만들면 얼마나 토큰이 절감될까?
