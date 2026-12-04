# [03] Liu et al. (2023 / TACL 2024) — *Lost in the Middle* 읽기 노트

## 1. 서지
- **제목**: *Lost in the Middle: How Language Models Use Long Contexts*
- **저자 / 소속**: Nelson F. Liu, Kevin Lin, John Hewitt, Ashwin Paranjape, Michele Bevilacqua, Fabio Petroni, Percy Liang (Stanford · UC Berkeley · Samaya AI)
- **식별자 / 날짜**: `arXiv:2307.03172` (`2023-07-06`, 개정 `2023-11-20`) · TACL 2024 게재
- **라이선스**: `arXiv.org perpetual, non-exclusive license 1.0` (원문 PDF 재배포 불가 → **원문 사본 미보관, 링크만 참조**)
- **동료심사 여부**: 동료심사 저널(TACL) 게재
- **원문 링크**: [arXiv:2307.03172](https://arxiv.org/abs/2307.03172)
- **읽은 날짜**: `2026-11-29`

## 2. 요약 (자기 말 정리)
- 긴 컨텍스트를 지원하는 언어 모델이 입력 위치에 따라 정보를 얼마나 잘 활용하는지 다중 문서 질의응답과 Key-Value 검색 과제로 실증 분석했다.
- 모델 성능은 정답 근거가 입력의 **맨 앞(초두 편향)** 이나 **맨 뒤(최신 편향)** 에 있을 때 가장 높고, **중간 구간**에 놓이면 급격히 떨어지는 U자형 곡선을 보인다.
- 장문 컨텍스트 전용으로 학습된 모델에서도 전체 길이가 늘어날수록 중간 정보 활용 저하가 반복 관측된다.

## 3. 재는 것과 닿는 범위
- 입력 문서 수와 정답 문서의 배치 인덱스를 바꿔가며 검색·응답 정확도를 측정했다.
- 최신 초장문 모델에서는 절대 하락 폭이 완화되었을 수 있으나, 평탄하게 긴 컨텍스트에 핵심 규칙을 섞어 넣을수록 신호 대 잡음비가 나빠진다는 원리는 여전히 유효하다.

## 4. 이 아카이브(`L0`~`L4`)와의 연결
- 기존 평탄 폴더(`~/central-docs/*.md`)만으로는 핵심 불변 규칙과 과거 대화가 한데 섞이는 문제를 피하기 위해 `prompt-hierarchy/00-L0..04-L4/`와 `by-repo/*/00-L0..04-L4/` 계층 분리를 도입한 직접 근거.
- `LAYER_SPEC.md`에서 `L0` 규칙은 컨텍스트 최상단, `L3` 현재 의도는 최하단에 두는 배치 원칙으로 반영했다.

## 5. 열린 질문
- 저장소별 `REPO_SUMMARY.md`와 `LAYER_INDEX.md`의 길이가 커질 때 핵심 ADR 요약만 상단 50줄 안에 압축 배치하는 자동 요약이 필요한가?
