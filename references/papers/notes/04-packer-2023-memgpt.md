# [04] Packer et al. (2023) — *MemGPT* 읽기 노트

## 1. 서지
- **제목**: *MemGPT: Towards LLMs as Operating Systems*
- **저자 / 소속**: Charles Packer, Sarah Wooders, Kevin Lin, Vivian Fang, Shishir G. Patil, Ion Stoica, Joseph E. Gonzalez (UC Berkeley)
- **식별자 / 날짜**: `arXiv:2310.08560` (`2023-10-12`, 개정 `2024-02-12`)
- **라이선스**: `CC BY 4.0` (재배포 가능 라이선스이나 `참고-노트` 저작권 원칙에 따라 **원문 PDF 미보관, 링크 + 자기 말 요약만 보관**)
- **동료심사 여부**: arXiv 프리프린트 (후속 오픈소스 Letta로 발전)
- **원문 링크**: [arXiv:2310.08560](https://arxiv.org/abs/2310.08560)
- **읽은 날짜**: `2026-11-29`

## 2. 요약 (자기 말 정리)
- 고정 길이 컨텍스트 윈도우 한계를 운영체제의 가상 메모리(RAM ↔ Disk 페이징) 개념으로 재해석해 **가상 컨텍스트 관리(Virtual Context Management)** 를 제안했다.
- 메모리를 컨텍스트 안에 상주하는 **Core/Working Memory**와 외부 디스크·DB에 영구 저장되는 **Recall/Archival Memory**로 계층화하고, 에이전트가 도구 호출과 제어 인터럽트를 통해 필요한 기록을 동적으로 페이지 인·아웃하도록 설계했다.
- 대용량 문서 분석과 장기 멀티세션 대화에서 컨텍스트 길이를 넘어서는 기억 일관성을 입증했다.

## 3. 재는 것과 닿는 범위
- 장문 문서 검색 QA와 다중 세션 일관성 대화 벤치마크에서 고정 컨텍스트 기준선 대비 성능을 평가했다.
- 파일시스템 기반 개인 지식 아카이브에서도 "상시 로드(`L0`/`L1`) vs 온디맨드 검색(`L3`/`L4`)" 계층 설계의 직접 모델이 된다.

## 4. 이 아카이브(`L0`~`L4`)와의 연결
- `01-L1-repo-context/`(ADR·Claude 프로젝트 메모리·Codex 메모리·`CLAUDE.md`) = **Core/Archival Memory**.
- `03-L3-intent-prompts/prompts/`(4,500+건 프롬프트) 및 `04-L4-execution-trace/`(700+건 커밋) + `central-docs -f` 검색 = **외부 Recall Storage(필요 시 페이지 인)**.

## 5. 열린 질문
- 장기적으로 `central-docs -f` 문자열 검색 외에 로컬 임베딩/BM25 하이브리드 검색을 붙여 Recall 정밀도를 높일 필요가 있는가?
