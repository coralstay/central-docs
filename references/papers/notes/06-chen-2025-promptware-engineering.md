# [06] Chen et al. (2025, ACM TOSEM) — *Promptware Engineering* 읽기 노트

## 1. 서지
- **제목**: *Promptware Engineering: Software Engineering for Prompt-Enabled Systems*
- **저자 / 소속**: Zhenpeng Chen, Chong Wang, Weisong Sun, Xuanzhe Liu, Jie M. Zhang, Yang Liu
- **식별자 / 날짜**: `arXiv:2503.02400` (`2025-03-04`, 개정 `2026-01-27`) · ACM TOSEM 게재
- **라이선스**: `CC BY 4.0` (`참고-노트` 원칙에 따라 **원문 PDF 미보관, 링크 + 자기 말 요약만 보관**)
- **동료심사 여부**: 동료심사 저널(ACM TOSEM) 게재
- **원문 링크**: [arXiv:2503.02400](https://arxiv.org/abs/2503.02400)
- **읽은 날짜**: `2026-11-29`

## 2. 요약 (자기 말 정리)
- LLM을 확률적 런타임으로 삼아 자연어 프롬프트로 동작을 프로그래밍하는 새로운 소프트웨어 형태를 **Promptware**로 정의한다.
- 형식 언어·결정론적 런타임에 기반한 전통 소프트웨어와 달리, 모호한 자연어와 비결정적 LLM 위에서 임시방편 시행착오로 프롬프트를 개발하는 병목을 **Promptware Crisis**라 명명한다.
- 이를 극복하기 위해 요구사항 공학·설계·구현·테스트·디버깅·진화·배포·모니터링에 이르는 전통 소프트웨어 공학(SE) 수명주기를 프롬프트 자산 전반에 체계적으로 적용하는 로드맵을 제시한다.

## 3. 재는 것과 닿는 범위
- 프롬프트 기반 시스템의 생애주기 방법론과 연구 로드맵을 제시하는 비전·체계화 논문이다.
- 재사용되는 스킬·커맨드·훅을 단순 텍스트가 아니라 테스트·버전 관리 대상 소프트웨어로 다루는 철학적 근거가 된다.

## 4. 이 아카이브(`L0`~`L4`)와의 연결
- `02-L2-skills-tools/`에 Claude·Codex·Cursor·프로젝트 스킬(`SKILL.md`)과 훅을 독립 계층으로 모아 관리하는 근거.
- `central-docs-collector.py`의 사전 테스트 게이트(`--test`), `COVERAGE_AUDIT.md`, 로컬 Git 스냅샷(`--git-snapshot`)이 곧 Promptware 테스트·진화·모니터링 구현이다.

## 5. 열린 질문
- `~/.claude/skills/`, `~/.codex/skills/`, `~/.cursor/skills-cursor/`에 흩어진 스킬들의 중복과 드리프트를 자동으로 비교 검증할 수 있을까?
