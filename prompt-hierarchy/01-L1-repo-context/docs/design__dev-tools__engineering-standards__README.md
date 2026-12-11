---
title: engineering-standards
description: SWEBOK Guide V4.0a · PMBOK Guide 8th Edition · Software Testing 국제 표준(ISO 29119 · ISTQB CTFL v4.0.1 / CT-AI v2.0 · IEEE 1012-2024 · OWASP ASVS v5.0.0) 원서 기반 3대 공학 표준 저장소
authors: [coralstay]
license: AGPL-3.0-only
status: draft
created_date: '2026-12-10'
updated_date: '2026-12-10'
---

# engineering-standards

> [!IMPORTANT]
> **이 문서는 참고용(Reference)일 뿐입니다. 작성자는 닐 포드(Neal Ford)와 마틴 파울러(Martin Fowler)의 아키텍처 정의를 따릅니다.**
> - **마틴 파울러([Martin Fowler — Software Architecture Guide](https://martinfowler.com/architecture/) · [*Who Needs an Architect?*](https://martinfowler.com/ieeeSoftware/whoNeedsArchitect.pdf))**: 아키텍처는 *“바꾸기 어려운 중요한 결정들(the important stuff — decisions that are hard to change)”*이자 핵심 개발자 간 공유된 이해입니다.
> - **닐 포드([*Fundamentals of Software Architecture*](https://fundamentalsofsoftwarearchitecture.com/) · *Software Architecture: The Hard Parts* · [*Building Evolutionary Architectures*](https://evolutionaryarchitecture.com/))**: 아키텍처는 **시스템 구조 · 아키텍처 특성 · 아키텍처 결정 · 설계 원칙**의 조합이며, **제1법칙(“소프트웨어 아키텍처의 모든 것은 트레이드오프다”)** · **제2법칙(“어떻게보다 왜가 더 중요하다”)** 및 **피트니스 함수(Fitness Functions)**로 검증합니다 *(보유 서재 `drive:059` · `drive:064` · `drive:055` · `drive:043`)*.
> - 따라서 본 저장소의 `SWEBOK` · `PMBOK` · `ISO 29119` · `ISTQB` · `IEEE 1012` · `OWASP ASVS` 문서는 절대 규범이 아니라 **트레이드오프 분석과 누락 점검을 위한 참고 자료**일 뿐입니다.

`coralstay` 워크스페이스 전역의 엔지니어링 판단·품질·테스트 참고 원천이 되는 **3대 핵심 국제 표준·지식체계**(**`SWEBOK® Guide V4.0a`** · **`PMBOK® Guide 8th Edition`** · **`Software Testing` 국제 표준군**)를 실제 보유 원서·공식 무료 실러버스 PDF 5종에 직접 근거해 체계화하고 지속적으로 심화 관리하는 전용 참고 저장소입니다.

> **관련 자매 저장소 역할 분담**
> - **[`requirements-engineering`](https://github.com/coralstay/requirements-engineering)** (`req-lint`): 요구사항 공학 (`ISO/IEC/IEEE 29148` · `EARS` · `RTM`) 및 정적 요구사항 린터
> - **[`engineering-standards`](https://github.com/coralstay/engineering-standards)** *(이 저장소)*: **SWEBOK V4.0a · PMBOK 8th · Software Testing 3대 공학 표준 원서·기준서 전용 Record**
> - **[`engineering-baselines`](https://github.com/coralstay/engineering-baselines)** (`cli-audit`): CLI 표준 10선 · Agent-Ergonomic CLI 규격 및 블랙박스 CLI 계약 감사 도구

---

## 1. 설계 결정 (`Why · How · Verify · Limit`)

| 항목 | 내용 |
| :--- | :--- |
| **1. 왜 필요한가 (`Why`)** | 소프트웨어 공학(`SWEBOK`), 프로젝트 거버넌스(`PMBOK`), 소프트웨어 테스팅(`ISO 29119` · `ISTQB` · `IEEE 1012` · `OWASP ASVS`)은 모든 하위 저장소와 에이전트 파이프라인의 최상위 판단 기준입니다. 실행 도구 저장소와 분리해 **원서 기반 표준 기준서 전용 저장소**로 독립 관리해야 버전 갱신·챕터별 심화·교차 참조가 깔끔하게 누적됩니다. |
| **2. 어떻게 동작하는가 (`How`)** | ① **로컬 원서 레이어 (`raw/`, `.gitignore` 격리)**: 5종 원서·공식 PDF(`swebok-v4.pdf`, `PMBOK-8th.pdf`, `istqb-ctfl-v4.pdf`, `istqb-ct-ai-v2.pdf`, `owasp-asvs-5.0.0.pdf`)를 로컬에 두고 `pdftotext` 및 `doctree ocr`(Apple Vision)로 실제 판권·목차·장절·표·프로세스를 직접 추출·대조합니다.<br>② **공개 기준서·템플릿 레이어 (`docs/`, `templates/`)**: 원서 저작물을 복제하지 않고 정확한 판본·장절·표 색인에 근거한 독자 기준서와 실무 템플릿(PMBOK 8th `Table 4-1` 헌장, `ISO 29119 / ISTQB / ASVS` 경량 테스트 계획서)을 Git으로 관리합니다. |
| **3. 무엇으로 확인하는가 (`Verify`)** | • 로컬 `raw/` 5종 PDF `SHA-256` 무결성 검증 및 `git ls-files` PDF 추적 `0건` 확인<br>• `source-header lint --strict .` 전 파일 머리말 규약 `0건` 위반<br>• 전 문서 상대 링크 유효성 및 공식 참조 URL 라이브 HTTP 검증(`BROKEN=0`) |
| **4. 적용 경계 및 한계 (`Limit`)** | • **저작권 엄수**: 유료 원서(`PMBOK 8th`, `SWEBOK V4.0a`) 및 공식 PDF(`ISTQB`, `ASVS`) 파일 자체는 `.gitignore`로 영구 제외(`raw/`, `*.pdf`, `*.epub`)해 공개 GitHub로 절대 업로드하지 않습니다.<br>• **도구 분리**: 실행 가능한 CLI 검증기(`req-lint`, `cli-audit`)는 각 전담 도구 저장소(`requirements-engineering`, `engineering-baselines`)에서 유지하고, 이 저장소는 순수 표준 Record·템플릿에 집중합니다. |

---

## 2. 로컬 원서·공식 PDF 인벤토리 (`raw/` — `.gitignore` 영구 격리)

| 로컬 파일 (`git` 미추적) | 공식 판본 · 서지 정보 | 쪽수 · 크기 | `SHA-256` 앞 12자리 | 출처 |
| :--- | :--- | :---: | :---: | :--- |
| `raw/swebok-v4.pdf` | **SWEBOK® Guide V4.0a** *(Aug 2026 · Ed. Hironori Washizaki · ISBN `978-0-7695-0000-3`)* | `411p` · `5.7 MB` | `0c9db4da0b24` | IEEE Computer Society 공식 PDF |
| `raw/PMBOK-8th.pdf` | **PMBOK® Guide 8th Edition** *(`ANSI/PMI 99-001-2025` · ISBN `978-1-62825-829-5` / `830-1`)* | `335p` · `114 MB` | `11aeba538850` | Google Drive `drive:072` 동기화본 |
| `raw/istqb-ctfl-v4.pdf` | **ISTQB® CTFL Syllabus v4.0.1** *(©2024 ISTQB)* | `78p` · `1.0 MB` | `3b072f81db5c` | [ISTQB CTFL v4.0](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/) 공식 무료 PDF |
| `raw/istqb-ct-ai-v2.pdf` | **ISTQB® CT-AI Syllabus v2.0 GA** *(Released 2026-04-17)* | `93p` · `1.1 MB` | `02160246f3d2` | [ISTQB CT-AI v2.0](https://istqb.org/certifications/certified-tester-ai-testing-ct-ai/) 공식 무료 PDF |
| `raw/owasp-asvs-5.0.0.pdf` | **OWASP ASVS v5.0.0** *(May 2025 · `V1~V17`)* | `120p` · `496 KB` | `0b2f1eb5723c` | [OWASP ASVS v5.0](https://asvs.dev/) 공식 GitHub Release PDF |

---

## 3. 3대 공학 표준 체계 구조

```mermaid
flowchart LR
    subgraph Raw["로컬 원서·공식 PDF (raw/ — .gitignore 격리)"]
        R1["swebok-v4.pdf (411p)"]
        R2["PMBOK-8th.pdf (335p)"]
        R3["istqb-ctfl-v4.pdf (78p)\nistqb-ct-ai-v2.pdf (93p)\nowasp-asvs-5.0.0.pdf (120p)"]
    end

    subgraph Docs["engineering-standards (Git 공개 Record)"]
        D1["docs/swebok-v4/\n18 KA · Appendix B 표준\n6단계 생명주기 품질 게이트"]
        D2["docs/pmbok-8th/\n6 원칙 · Table 2-1 (40 프로세스)\nBacklog·ADR·Appendix X3 AI"]
        D3["docs/testing-standards/\nISO 29119 · ISTQB v4.0.1/CT-AI v2.0\nIEEE 1012-2024 · OWASP ASVS v5.0"]
        TPL["templates/\nPMBOK 8th Table 4-1 헌장\nISO 29119/ISTQB 테스트 계획서"]
    end

    R1 --> D1
    R2 --> D2 --> TPL
    R3 --> D3 --> TPL
```

---

## 4. 문서 구성 및 공식 출처

### 4.1 SWEBOK® Guide V4.0a (IEEE Computer Society)
- **공식 출처**: [SWEBOK v4](https://www.computer.org/education/bodies-of-knowledge/software-engineering/v4) · [SWEBOK 메인](https://www.computer.org/education/bodies-of-knowledge/software-engineering)
- [docs/swebok-v4/01-overview-and-18-kas.md](docs/swebok-v4/01-overview-and-18-kas.md) — 18개 Knowledge Areas 원서 본문 페이지(`p.43~367`)·토픽·Appendix B(170+ 국제 표준)·`Ch 16 §9.6 AI for SE / SE for AI`
- [docs/swebok-v4/02-lifecycle-quality-gates.md](docs/swebok-v4/02-lifecycle-quality-gates.md) — 원서 Ch 01~13 · Ch 18 · Appendix B 기반 6단계 결정론적 생명주기 품질 게이트

### 4.2 PMBOK® Guide 8th Edition (`ANSI/PMI 99-001-2025`)
- **공식 출처**: [PMI — PMBOK® Guide](https://www.pmi.org/standards/pmbok)
- [docs/pmbok-8th/01-principles-and-domains.md](docs/pmbok-8th/01-principles-and-domains.md) — 6대 원칙 · 5대 Focus Areas · **`Table 2-1` 7개 도메인 × 40개 프로세스 정본 매트릭스** · 4단계 테일러링 · **`Appendix X3` AI 3단계(`Automation` · `Assistance` · `Augmentation`)**
- [docs/pmbok-8th/02-backlog-and-adr-mapping.md](docs/pmbok-8th/02-backlog-and-adr-mapping.md) — `Backlog.md` · ADR · Agent OS 1:1 실무 매핑
- [templates/project-charter-pmbok8-template.md](templates/project-charter-pmbok8-template.md) — `Table 4-1`(p.181) Project Charter 12요소 · Scope Statement 4요소 · `Figure 4-5` RBS 템플릿

### 4.3 Software Testing 국제 표준군
- **공식 출처**: [ISO/IEC/IEEE 29119 포털](https://softwaretestingstandard.org/) · [ISTQB CTFL v4.0](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/) · [ISTQB CT-AI v2.0](https://istqb.org/certifications/certified-tester-ai-testing-ct-ai/) · [IEEE Std 1012-2024](https://standards.ieee.org/ieee/1012/7324/) · [OWASP ASVS v5.0](https://asvs.dev/)
- [docs/testing-standards/01-overview-and-standards-map.md](docs/testing-standards/01-overview-and-standards-map.md) — 4대 테스트 표준 체계 및 로컬 확보 3종 PDF(`CTFL v4.0.1` · `CT-AI v2.0 GA` · `ASVS v5.0.0`) 목차·`freeride` 보유 테스트 서적 5권 연계
- [docs/testing-standards/02-ai-and-deterministic-test-gates.md](docs/testing-standards/02-ai-and-deterministic-test-gates.md) — 결정론적 코드 vs AI/LLM 컴포넌트 검증 경계 · `IEEE 1012-2024` 3단계 무결성 등급 · False Green 차단 4대 불변식
- [templates/test-plan-29119-istqb-template.md](templates/test-plan-29119-istqb-template.md) — `ISO 29119-3` · `ISTQB v4.0.1 / CT-AI v2.0` · `ASVS v5.0` 경량 테스트 계획서 템플릿

---

## 5. 앞으로 할 일 (Roadmap — 3대 기준서 원서 심화)

중복 관리를 없애기 위해 3대 공학 표준(`SWEBOK V4.0a` · `PMBOK 8th` · `Software Testing`) 원서 심화 체크리스트는 워크스페이스 통합 할 일·분기점·한계 Record인 **[`github-gardenning/PROJECT_LIMITS_AND_IDEAS.md` §1.1](https://github.com/coralstay/github-gardenning/blob/main/PROJECT_LIMITS_AND_IDEAS.md#11-전역-횡단--저빈도---3대-공학-표준-원서-심화)** 한 곳에서 단일 정본(SSOT)으로 관리합니다.
