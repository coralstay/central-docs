---
title: testing-standards-overview-and-map
description: ISO/IEC/IEEE 29119 · ISTQB CTFL v4.0.1 · ISTQB CT-AI v2.0 GA · IEEE Std 1012-2024 · OWASP ASVS v5.0.0 원문 PDF 기반 소프트웨어 테스팅 표준 총괄 기준서
authors: [coralstay]
license: AGPL-3.0-only
status: draft
created_date: '2026-12-10'
updated_date: '2026-12-10'
---

# Software Testing 표준 참고서 — 국제 표준 · 실러버스 · 보안 검증 총괄표

> [!IMPORTANT]
> **이 문서는 참고용일 뿐입니다. 지원자(작성자)는 닐 포드(Neal Ford)와 마틴 파울러(Martin Fowler)의 아키텍처 정의를 따릅니다.** (아래 테스트 표준들은 형식적 문서화 의무가 아니라 아키텍처 특성(`-ilities`)을 검증하는 **피트니스 함수(Fitness Functions)** 설계를 위한 참고 원천으로만 활용합니다.)

> **근거 원문 (로컬 `raw/` — `.gitignore` 격리)**
> - `raw/istqb-ctfl-v4.pdf`: **ISTQB® Certified Tester Foundation Level (CTFL) Syllabus v4.0.1** *(©2024 ISTQB, 78쪽, `SHA-256: 3b072f81db5c...`)*
> - `raw/istqb-ct-ai-v2.pdf`: **ISTQB® Certified Tester AI-Testing (CT-AI) Syllabus v2.0 GA** *(Released 2026-04-17, 93쪽, `SHA-256: 02160246f3d2...`)*
> - `raw/owasp-asvs-5.0.0.pdf`: **OWASP Application Security Verification Standard (ASVS) v5.0.0** *(May 2025, 120쪽, `V1~V17`, `SHA-256: 0b2f1eb5723c...`)*
> - `raw/swebok-v4.pdf` **Chapter 05 (`Software Testing`, PDF p.117~150)**: `ISO/IEC/IEEE 29119` · `IEEE Std 1012` · `ISO/IEC 25010:2023` · 변이/속성 기반 테스팅 연계
> - **공식 배포처**: [ISO/IEC/IEEE 29119 포털](https://softwaretestingstandard.org/) · [ISTQB CTFL v4.0](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/) · [ISTQB CT-AI v2.0](https://istqb.org/certifications/certified-tester-ai-testing-ct-ai/) · [IEEE Std 1012-2024](https://standards.ieee.org/ieee/1012/7324/) · [OWASP ASVS v5.0](https://asvs.dev/)

---

## 1. 4대 소프트웨어 테스팅 표준 체계 총괄

| 표준 / 실러버스 | 성격 · 확보 형태 | 최신 판본 · 핵심 범위 | `coralstay` 워크스페이스 역할 |
| :--- | :--- | :--- | :--- |
| **`ISO/IEC/IEEE 29119`** ([포털](https://softwaretestingstandard.org/)) | 국제 공식 표준 *(유료 규격 · 구조 기준 참조)* | `29119-1:2022`(개념) · `29119-2:2021`(프로세스) · `29119-3:2021`(테스트 문서) · `29119-4:2021`(기법) · `29119-5:2024`(키워드 기반) · **`TR 29119-11:2020`**(AI 시스템 테스팅) | 최상위 테스트 용어·프로세스·산출물 분류 뼈대 |
| **`ISTQB® CTFL v4.0.1`** (`raw/istqb-ctfl-v4.pdf`, 78p) | 국제 실무 사실상 표준 *(무료 공식 PDF 확보)* | Ch 1 기초 · Ch 2 SDLC 내 테스팅 · Ch 3 정적 테스팅 · Ch 4 테스트 분석·설계(블랙/화이트/경험/협업) · Ch 5 테스트 관리(계획·리스크·추적·결함) · Ch 6 테스트 도구 | 일상 단위·통합·시스템 테스트 설계 기법 및 리스크 기반 테스트 기준 |
| **`ISTQB® CT-AI v2.0 GA`** (`raw/istqb-ct-ai-v2.pdf`, 93p, 2026-04-17) | AI/LLM 테스팅 전문 실러버스 *(무료 공식 PDF 확보)* | Ch 1 AI/GenAI 기초 · Ch 2 AI 품질 특성·인수 기준 · Ch 3 ML/RAG/파인튜닝 · **Ch 4 AI/LLM 테스팅(오라클·레드티밍·통계 접근)** · Ch 5 입력 데이터 테스트 · **Ch 6 메타모픽·적대적·드리프트·백투백 테스트** · Ch 7 배포 테스트 | Agent OS·LLM 기반 파이프라인의 비결정성·환각·오라클 검증 기준 |
| **`IEEE Std 1012-2024`** ([공식](https://standards.ieee.org/ieee/1012/7324/)) | V&V 국제 표준 *(2025-08 발행 최신판)* | 시스템·소프트웨어·하드웨어 전 수명주기 **검증(Verification) 및 타당성 확인(Validation)** · 무결성 등급(`Integrity Level 1~4`)별 독립 검증(`IV&V`) 차등화 | 고위험 모듈(커널 eBPF·서명·격리 오케스트레이터)의 독립 검증 강도 결정 |
| **`OWASP ASVS v5.0.0`** (`raw/owasp-asvs-5.0.0.pdf`, 120p, 2025-05) | 보안 검증 오픈 표준 *(무료 공식 PDF 확보)* | **17개 검증 챕터(`V1~V17`)** · Level 1(기본)~Level 3(고신뢰) · 설계 단계 보안 결함 차단 + Appendix C 암호화 표준(Post-Quantum 포함) | 웹/API/인증/토큰/암호화/로깅 보안 검증 체크리스트 기준 |

---

## 2. 로컬 확보 3대 테스트 원문 PDF 실제 목차 구조

### 2.1 `ISTQB® CTFL v4.0.1` (`raw/istqb-ctfl-v4.pdf`, 78쪽)
| 장 | 원서 챕터명 | 핵심 절 (`Section`) | `coralstay` 직접 적용 |
| :-: | :--- | :--- | :--- |
| **1** | **Fundamentals of Testing** *(p.14)* | 1.1 목적·디버깅 분리 · 1.2 Error/Defect/Failure/Root Cause · 1.3 7대 원칙 · 1.4 테스트 활동·Testware·추적성 · 1.5 필수 역량 | `troubleshooting` RCA(근본 원인 규명) · `req-lint` 요구-테스트 추적성 |
| **2** | **Testing Throughout the SDLC** *(p.24)* | 2.1 SDLC 맥락(Shift-Left·CI/CD·TDD/ATDD/BDD) · 2.2 테스트 레벨·유형(기능/비기능/화이트/확인·회귀) · 2.3 유지보수 테스팅 | `claude-code-agile-hooks` TDD 선행 강제 · 회귀 테스트 |
| **3** | **Static Testing** *(p.32)* | 3.1 정적 분석·리뷰 기초 · 3.2 피드백·리뷰 프로세스 | `ruff` · `vulture` · `shellcheck` · `source-header` · `req-lint` |
| **4** | **Test Analysis and Design** *(p.38)* | 4.2 블랙박스(동등 분할·경계값·결정표·상태 전이) · 4.3 화이트박스(문장·분기 커버리지) · 4.4 경험 기반 · 4.5 협업 기반(ATDD) | `doctree` 100% 분기 커버리지 · `cli-audit` 블랙박스 계약 테스트 |
| **5** | **Managing the Test Activities** *(p.47)* | 5.1 테스트 계획(종료 기준·피라미드·사분면) · 5.2 리스크 관리 · 5.3 모니터링·완료 · 5.4 형상 관리 · 5.5 결함 관리 | [test-plan-29119-istqb-template.md](../../templates/test-plan-29119-istqb-template.md) |
| **6** | **Test Tools** *(p.58)* | 6.1 도구 지원 분류 · 6.2 테스트 자동화의 이점과 리스크 | 무-LLM 자동 검증 CLI군(`bin/`) 및 유지보수 비용 통제 |

### 2.2 `ISTQB® CT-AI v2.0 GA` (`raw/istqb-ct-ai-v2.pdf`, 93쪽, 2026-04-17)
| 장 | 원서 챕터명 | 핵심 절 (`Section`) | Agent OS 적용 초점 |
| :-: | :--- | :--- | :--- |
| **1** | **Introduction to AI** *(p.14)* | 1.1.1 AI vs 기존 시스템 · 1.1.4 Generative AI · 1.1.8 AI 규제·표준 | 결정론적 코드와 확률적 LLM 경계 구분 |
| **2** | **Quality Characteristics for AI-Based Systems** *(p.21)* | 2.1.1 AI 특화 품질 특성 · 2.1.2 AI와 안전 · 2.2.1 AI 인수 기준 | AI 모듈의 정량 허용 오차·안전 임계치 사전 선언 |
| **3** | **Machine Learning** *(p.26)* | 3.1.4 Pretrained Models, Fine-Tuning & **RAG** · 3.2 데이터 준비 · 3.3 분류 성능 지표 · 3.4 신경망 커버리지 | `Apache Lucene` 역색인 기반 참고 코드 검색·RAG 평가(`Recall@K`) |
| **4** | **Testing AI-Based Systems** *(p.38)* | 4.1.1 Locked vs Adaptive · 4.1.2 통계적 테스팅 근거 · **4.1.3 Test Oracles** · **4.2 Testing GenAI & LLMs / Red Teaming** · 4.3 테스트 레벨·리스크 기반 테스팅 | LLM 프롬프트·도구 호출의 오라클 설계 및 적대적 레드티밍 |
| **5** | **Input Data Testing for ML Systems** *(p.46)* | 5.1 입력 데이터 품질·편향·경계 검증 | `doctree` OCR/VLM 입력 코퍼스·PII 정화 파이프라인 검증 |
| **6** | **Testing Methods for ML Systems** *(p.55)* | **6.1.4 Adversarial** · **6.1.5 Metamorphic** · **6.1.7 Drift** · 6.1.8 Over/Underfitting · 6.1.9 A/B · **6.1.10 Back-to-Back Testing** | `handcrafted-python` 대응표본 실험 · 결정론적 대조 검증 |
| **7** | **ML Development & Deployment Testing** *(p.63)* | 7.1.1 개발 리스크·완화 · 7.1.2 배포 테스팅 | 모델·프롬프트 변경 시 회귀 배포 게이트 |

### 2.3 `OWASP ASVS v5.0.0` (`raw/owasp-asvs-5.0.0.pdf`, 120쪽, 2025-05)
5.0판은 4.x의 14장에서 **17개 검증 챕터(`V1~V17`)**로 재편되었고, 구현 강제가 아닌 **보안 목표(Security Goals) 및 문서화된 보안 결정**을 중심으로 개선되었습니다(PDF p.20).

- **입력·비즈니스·프론트·API**: `V1` Encoding & Sanitization · `V2` Validation & Business Logic · `V3` Web Frontend Security · `V4` API & Web Service · `V5` File Handling
- **인증·세션·인가·토큰**: `V6` Authentication · `V7` Session Management · `V8` Authorization · `V9` Self-contained Tokens · `V10` OAuth & OIDC
- **암호·통신·설정·데이터**: `V11` Cryptography *(+ Appendix C 암호화 표준)* · `V12` Secure Communication · `V13` Configuration · `V14` Data Protection
- **설계·로깅·실시간 미디어**: `V15` Secure Coding & Architecture · `V16` Security Logging & Error Handling · `V17` WebRTC

---

## 3. `freeride` 보유 실무 테스트 도서 5권과의 연계

국제 표준(`29119` · `ISTQB` · `IEEE 1012` · `ASVS`)의 상위 규범을 실제 코드·테스트 스위트에 구현할 때는 이미 `freeride` 서재에 보유한 5권의 실무 원서와 결합합니다:
1. 블라디미르 코리코프, *단위 테스트* (`drive:069`, ISBN `9791161755748`) — 좋은 단위 테스트 4대 기둥(회귀 방지·리팩터링 내성·빠른 피드백·유지보수성)
2. 켄트 벡, *테스트 주도 개발(TDD)* (`drive:071`, ISBN `9788966261024`) — Red-Green-Refactor 사이클
3. 커털린 투도세, *JUnit in Action 3판* (`drive:068`, ISBN `9788966264483`) — JUnit 기반 테스트 구조
4. 제프 랭어 외, *자바와 JUnit을 활용한 실용주의 단위 테스트* (`drive:070`, ISBN `9791160508383`) — BICEP / CORRECT 경계 조건 점검
5. 장재만, *Apache JMeter 오픈소스로 대용량 웹 서비스 성능 테스트하기* (`drive:067`, ISBN `9788968487231`) — 부하·성능 테스트 실측
