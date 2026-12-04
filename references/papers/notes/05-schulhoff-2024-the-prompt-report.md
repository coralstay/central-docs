# [05] Schulhoff et al. (2024) — *The Prompt Report* 읽기 노트

## 1. 서지
- **제목**: *The Prompt Report: A Systematic Survey of Prompt Engineering Techniques*
- **저자 / 소속**: Sander Schulhoff, Michael Ilie, Nishant Balepur 외 28명 (University of Maryland · OpenAI · Stanford · Microsoft 등)
- **식별자 / 날짜**: `arXiv:2406.06608` (`2024-06-06`, 개정 `2025-02-26`)
- **라이선스**: `CC BY 4.0` (`참고-노트` 원칙에 따라 **원문 PDF 미보관, 링크 + 자기 말 요약만 보관**)
- **동료심사 여부**: 체계적 문헌조사 프리프린트(PRISMA 파이프라인, 1,565편 분석)
- **원문 링크**: [arXiv:2406.06608](https://arxiv.org/abs/2406.06608)
- **읽은 날짜**: `2026-11-29`

## 2. 요약 (자기 말 정리)
- 파편화된 프롬프트 엔지니어링 용어를 정리하기 위해 PRISMA 방법론으로 문헌을 전수 조사해 **33개 표준 어휘**, **58종 텍스트 LLM 프롬프팅 기법(6대 범주)**, **40종 멀티모달 기법**의 분류체계(Taxonomy)를 구축했다.
- 6대 범주는 In-Context Learning, Thought Generation(CoT 등), Decomposition, Ensembling, Self-Criticism, 자동화·보안 보조 패러다임으로 구분된다.
- 메타분석을 통해 예시 순서·구두점·표현 방식 같은 작은 변형이 모델 정확도를 크게 흔드는 민감도 문제를 정량 확인했다.

## 3. 재는 것과 닿는 범위
- 학계·산업계에 발표된 프롬프팅 기법 문헌 전반을 아우르는 분류체계 및 메타분석이다.
- 개별 프롬프트 기법의 분류 기준은 매우 정밀하지만, 멀티-턴 코딩 에이전트의 파일·커밋·훅 운영 구조는 별도의 컨텍스트 공학 문헌으로 보완해야 한다.

## 4. 이 아카이브(`L0`~`L4`)와의 연결
- `03-L3-intent-prompts/`의 프롬프트 용어와 구조화 기준(지시·예시·출력 형식·자기검증 조건)을 정하는 표준 어휘집으로 활용한다.

## 5. 열린 질문
- 축적된 4,500+건의 개인 프롬프트(`ALL_PROMPTS_DATASET.jsonl`)를 *The Prompt Report*의 6대 범주나 작업 의도별로 자동 태깅해 패턴 회고에 쓸 수 있을까?
