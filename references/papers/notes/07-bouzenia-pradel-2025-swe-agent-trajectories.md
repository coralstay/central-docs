# [07] Bouzenia & Pradel (2025, ASE) — *SWE Agent Trajectories* 읽기 노트

## 1. 서지
- **제목**: *Understanding Software Engineering Agents: A Study of Thought-Action-Result Trajectories*
- **저자 / 소속**: Islem Bouzenia, Michael Pradel (CISPA / University of Stuttgart)
- **식별자 / 날짜**: `arXiv:2506.18824` (`2025-06-23`, 개정 `2025-10-08`) · ASE 채택
- **라이선스**: `CC BY 4.0` (`참고-노트` 원칙에 따라 **원문 PDF 미보관, 링크 + 자기 말 요약만 보관**)
- **동료심사 여부**: 동료심사 학회(ASE) 채택
- **원문 링크**: [arXiv:2506.18824](https://arxiv.org/abs/2506.18824)
- **읽은 날짜**: `2026-11-29`

## 2. 요약 (자기 말 정리)
- RepairAgent·AutoCodeRover·OpenHands 3종 소프트웨어 공학 에이전트의 이질적 실행 로그를 **Thought-Action-Result 3중 궤적(Trajectory)** 공통 스키마로 통합해 120개 궤적(2,822회 LLM 상호작용)을 실증 분석했다.
- 반복 횟수, 토큰 소비, 반복 행동 패턴, 직전 실행 결과(Result)가 다음 추론(Thought)에 실제로 반영되는지(피드백 정합성)를 정량·정성 평가해 성공 모티프와 실패 안티패턴(반복 루프 등)을 도출했다.
- 최종 패치 결과만으로는 에이전트의 오동작 원인을 진단할 수 없으므로 표준화된 궤적 기록과 실패 패턴 감지가 핵심임을 보여준다.

## 3. 재는 것과 닿는 범위
- 프로그램 수정 및 이슈 해결 과제(SWE 벤치마크) 120개 궤적에 대한 실증 분석이다.
- 서로 다른 에이전트 도구 로그를 단일 포맷으로 정규화해 사후 감사·실패 회고에 활용하는 접근이 개인 멀티-에이전트 환경과 정확히 맞닿는다.

## 4. 이 아카이브(`L0`~`L4`)와의 연결
- 4대 도구(Claude · Antigravity · Codex · Cursor)의 이질적 프롬프트 로그를 단일 JSONL로 정규화하고, `04-L4-execution-trace/{commits/,logs/}`에 수동·AI Git 커밋(`GIT_LOG.md`), Dead-end 레지스트리, 바운티, 훅 파이프라인 로그를 묶어 보관하는 근거.

## 5. 열린 질문
- 반복 실패 궤적(`dead-end-registry.jsonl`)에서 특정 패턴이 일정 횟수 이상 재발하면 자동으로 `L1` ADR 초안이나 `L0` 가드레일 후보를 제안하게 할 수 있을까?
