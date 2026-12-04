# [02] Wallace et al. (2024) — *The Instruction Hierarchy* 읽기 노트

## 1. 서지
- **제목**: *The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions*
- **저자 / 소속**: Eric Wallace, Kai Xiao, Reimar Leike, Lilian Weng, Johannes Heidecke, Alex Beutel (OpenAI)
- **식별자 / 날짜**: `arXiv:2404.13208` (`2024-04-19`)
- **라이선스**: `arXiv.org perpetual, non-exclusive license 1.0` (원문 PDF 재배포 불가 → **원문 사본 미보관, 링크만 참조**)
- **동료심사 여부**: arXiv 프리프린트 (산업 연구 보고서)
- **원문 링크**: [arXiv:2404.13208](https://arxiv.org/abs/2404.13208)
- **읽은 날짜**: `2026-11-29`

## 2. 요약 (자기 말 정리)
- 기존 LLM이 프롬프트 인젝션과 탈옥에 취약한 구조적 원인을, 개발자의 시스템 지시와 신뢰할 수 없는 사용자·외부 도구 텍스트를 동일한 우선순위로 처리하는 점에서 찾는다.
- 해결책으로 출처 신뢰도에 따라 **System > User > Tool/Third-Party Output** 순서의 명시적 명령 계층을 정의한다.
- 복합 지시를 계층별 하위 과제로 분해하고, 하위 계층 입력이 상위 규칙과 충돌하는 합성 학습 데이터를 구성해 모델이 하위 지시를 선택적으로 무시하도록 미세조정·강화학습했다.
- GPT-3.5 적용 결과 학습 때 보지 못한 간접 인젝션·시스템 프롬프트 탈취 공격 방어력이 크게 상승하면서 일반 성능 저하는 미미했다.

## 3. 재는 것과 닿는 범위
- GPT-3.5 계열 모델 대상의 프롬프트 인젝션·탈옥·시스템 메시지 추출 방어율과 과잉 거절(over-refusal) 트레이드오프를 측정했다.
- 모델 가중치 학습 기법 논문이지만, 그 전제인 **신뢰 경계 기반 우선순위 설계**는 파일·컨텍스트 아키텍처에도 그대로 유효하다.

## 4. 이 아카이브(`L0`~`L4`)와의 연결
- [`prompt-hierarchy/README.md`](file:///Users/coralstay/central-docs/prompt-hierarchy/README.md)의 최상위 충돌 해소 규칙(`L0 > L1 > L2 > L3 > L4`)의 핵심 근거.
- `04-L4-execution-trace/`의 도구 출력·외부 로그·커밋 기록은 절대 상위 지시로 실행되지 않는 순수 관측 증거로 분리했다.

## 5. 열린 질문
- 외부 문서나 이슈 댓글(`L4`)을 에이전트가 읽을 때 간접 프롬프트 인젝션을 사전에 걸러내는 정적 스캐너를 `L0` 훅으로 추가할 필요가 있는가?
