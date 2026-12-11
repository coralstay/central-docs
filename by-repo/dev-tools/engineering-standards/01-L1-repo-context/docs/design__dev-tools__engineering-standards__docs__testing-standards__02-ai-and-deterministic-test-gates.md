---
title: ai-and-deterministic-test-gates
description: ISTQB CT-AI v2.0 GA · ISO/IEC TR 29119-11 · OWASP ASVS v5.0.0 · SWEBOK V4.0a Ch 05에 근거한 결정론적 테스트 게이트 및 AI/LLM 검증 기준
authors: [coralstay]
license: AGPL-3.0-only
status: draft
created_date: '2026-12-10'
updated_date: '2026-12-10'
---

# 결정론적 테스트 게이트 & AI/LLM 시스템 검증 참고서 (참고용)

> [!IMPORTANT]
> **이 문서는 참고용일 뿐입니다. 지원자(작성자)는 닐 포드(Neal Ford)와 마틴 파울러(Martin Fowler)의 아키텍처 정의를 따릅니다.**

> **근거 원문**: `raw/istqb-ct-ai-v2.pdf` (`Ch 2, Ch 4, Ch 6`), `raw/istqb-ctfl-v4.pdf` (`Ch 3, Ch 4`), `raw/owasp-asvs-5.0.0.pdf` (`V1~V17`), `raw/swebok-v4.pdf` (`Ch 05 §3.4 Mutation · §7 Emerging Tech`), `ISO/IEC TR 29119-11:2020`, `IEEE Std 1012-2024`

---

## 1. 결정론적 코드 vs AI/LLM 컴포넌트 테스트 경계

| 검증 대상 | 핵심 난제 | 표준 근거 | 적용 테스트 기법 (`coralstay` 게이트) |
| :--- | :--- | :--- | :--- |
| **결정론적 코드·CLI·파서·훅** | 회귀 결함, 공허한 단언(`EXPECT_TRUE(true)`), 분기 누락 | `ISTQB CTFL v4.0.1 Ch 3~4`, `SWEBOK V4.0a Ch 05 §3.2·§3.4` | 정적 분석(`ruff`/`vulture`/`shellcheck`), 경계값·상태 전이 테스트, 분기 커버리지(`doctree` 100%), **변이/결함 주입 반증**(`doctree audit --self-check` 9/9, `TLA+` 고의 버그 주입), 블랙박스 CLI 감사(`cli-audit --strict`) |
| **확률적 AI/LLM·VLM·RAG 파이프라인** | **Test Oracle 문제**(단일 정답 문자열 없음), 비결정성, 출력 드리프트, 프롬프트 인젝션 | `ISTQB CT-AI v2.0 Ch 4 (§4.1.2~4.2.2) & Ch 6 (§6.1.4~6.1.10)`, `ISO/IEC TR 29119-11` | **통계적 표본 검증**(대응표본 실험 `stats.py`), **메타모픽 테스팅**(입력 동치 변환 시 불변 관계 검증), **백투백(Back-to-Back) 테스팅**(결정론적 베이스라인 대조), **드리프트 모니터링**, **적대적/레드티밍(Red Teaming)** |
| **웹·API·인증·파일 처리·암호화** | 인젝션, 인가 우회, 토큰 위조, 시크릿 유출, 취약 의존성 | `OWASP ASVS v5.0.0 (V1~V17)`, `SWEBOK V4.0a Ch 13` | ASVS Level 1/2 체크리스트, `gitleaks` · `trivy` · `checkov` 정적 스캔, PDF 위험 태그 64B 슬라이딩 윈도 감사(`doctree audit`), 비-풀링 마이그레이션·`SQLState` 분리 검증 |

---

## 2. `IEEE Std 1012-2024` 무결성 등급(`Integrity Level`) 기반 검증 강도 차등화

모든 저장소에 동일한 무거운 프로세스를 강제하지 않고, 장애 영향도에 따라 3단계 검증 강도를 적용합니다.

| 등급 | 대상 저장소 / 컴포넌트 예시 | 필수 통과 게이트 |
| :--- | :--- | :--- |
| **Tier 1 (표준 — 일반 도구·문서)** | `engineering-standards`, `bin`, `requirements-engineering` | `source-header lint --strict`, 상대 링크 & 전 URL 라이브 검증(`BROKEN=0`), `raw/` 저작권 격리, 기본 단위 테스트 |
| **Tier 2 (고신뢰 — 핵심 CLI·파서·인제스천)** | `doctree`, `engineering-baselines` (`cli-audit`), `dev-toolchain`, `central-docs-collector` | Tier 1 + Python 3.9 호환, `ruff`/`vulture`, 높은 분기 커버리지(`doctree` 100%), `cli-audit --strict`, 결함 주입 자가진단 |
| **Tier 3 (안전·보안 핵심 — 격리·서명·커널·인프라)** | `upkeep`, `agent-orchestrator`, `claude-code-agile-hooks`, `ebpf-wire-to-code-tracer`, `react-next-spring-...` | Tier 2 + 독립 판정(`Verdict` 프로세스 분리), `OWASP ASVS v5.0` Level 2 점검, 실커널/실인프라 대조(시뮬레이터 착시 반증), Touch ID 승인 및 비용 하드 게이트 |

---

## 3. 가짜 통과(False Green) 차단 4대 불변식

1. **공허한 단언 금지 (`CTFL Ch 4`, `SWEBOK Ch 05 §3.4`)**: 테스트가 고의 버그(Mutation) 주입 시 실제로 실패하는지 검증하지 않은 그린 테스트는 신뢰하지 않습니다.
2. **시뮬레이터 착시 경계 (`CT-AI §6.1.10 Back-to-Back`)**: 모의(Mock)/시뮬레이터 결과는 반드시 실제 타겟 환경(실커널 eBPF, 실제 CLI 서브프로세스, 실제 DB 엔진)과 백투백 대조합니다.
3. **LLM 출력의 자기 검증 금지 (`CT-AI §4.1.3 Test Oracle`)**: 코드를 생성한 동일 LLM 세션이 "잘 동작한다"고 스스로 합격 판정하지 않고, 별도 결정론적 테스트·린터·독립 프로세스가 판정합니다.
4. **결함 재현 우선 (`CTFL §1.2.3 Error/Defect/Failure`)**: 버그 수정 커밋은 먼저 실패하는 최소 재현 테스트(Red)를 확보한 뒤 수정(Green)으로 닫습니다.
