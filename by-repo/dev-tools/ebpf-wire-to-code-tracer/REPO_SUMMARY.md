# 📂 `dev-tools/ebpf-wire-to-code-tracer` 프롬프트 · 컨텍스트 계층 요약 (`L0`~`L4`)

- **갱신 일시**: `2026-12-11 16:00:23`
- **핵심 결정·메모리·규칙·플랜·마찰**: **5개** | **프롬프트(L3)**: **176건** | **Git 커밋(L4)**: **16건** | **세션 궤적(L4)**: **3개**

## 🏛️ 계층별 자산 분포

| 계층 | 폴더 | 파일 수 | 비고 |
| :--- | :--- | ---: | :--- |
| 🛡️ L0 · System / Constitution (최상위 불변 정책 · 전역 규칙) | `00-L0-system-policy/` | 4 |  |
| 🏛️ L1 · Developer Spec & Long-Term Memory (저장소 규범 · ADR · 장기 메모리) | `01-L1-repo-context/` | 2 |  |
| 🧩 L2 · Skills · Commands · Hooks (재사용 프롬프트 카탈로그 & 도구 스키마) | `02-L2-skills-tools/` | 0 |  |
| 💬 L3 · User Intent & Working Plans (사용자 프롬프트 · 실행 계획 · 태스크) | `03-L3-intent-prompts/` | 5 | [`PROMPTS.md`](./03-L3-intent-prompts/PROMPTS.md) (176건) |
| 🔎 L4 · Execution Trace & Evidence (Git 커밋 · 실행 궤적 · 시행착오 · 감사 로그) | `04-L4-execution-trace/` | 0 | [`GIT_LOG.md`](./04-L4-execution-trace/GIT_LOG.md) (16커밋) · [`SESSIONS.md`](./04-L4-execution-trace/SESSIONS.md) (3세션) |

## 🧭 핵심 결정 · 메모리 · 규칙 · 플랜 · 마찰

| 계층 | 분류 | 원본 경로 | `by-repo` 사본 | 수정일 |
| :--- | :--- | :--- | :--- | :--- |
| `L1-repo-context` | `backlog-decision` | [`dev-tools/ebpf-wire-to-code-tracer/backlog/decisions/decision-1 - 트랙-C-상시-커널-히스토그램·꼬리-지연-Exemplar-및-성능-SLA-하드닝-채택.md`](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/backlog/decisions/decision-1%20-%20트랙-C-상시-커널-히스토그램·꼬리-지연-Exemplar-및-성능-SLA-하드닝-채택.md) | [`decision__dev-tools__ebpf-wire-to-code-tracer__backlog__decisions__decision-1_-_트랙-C-상시-커널-히스토그램·꼬리-지연-Exemplar-및-성능-SLA-하드닝-채택.md`](file:///Users/coralstay/central-docs/by-repo/dev-tools/ebpf-wire-to-code-tracer/01-L1-repo-context/decisions/decision__dev-tools__ebpf-wire-to-code-tracer__backlog__decisions__decision-1_-_트랙-C-상시-커널-히스토그램·꼬리-지연-Exemplar-및-성능-SLA-하드닝-채택.md) | 2026-12-10 14:02 |
| `L3-intent-prompts` | `backlog-draft` | [`dev-tools/ebpf-wire-to-code-tracer/backlog/drafts/draft-1 - 256MB-고정-RingBuf-cgroup-저메모리-동적-축소-및-ringbuf-mb-옵션-추가.md`](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/backlog/drafts/draft-1%20-%20256MB-고정-RingBuf-cgroup-저메모리-동적-축소-및-ringbuf-mb-옵션-추가.md) | [`decision__dev-tools__ebpf-wire-to-code-tracer__backlog__drafts__draft-1_-_256MB-고정-RingBuf-cgroup-저메모리-동적-축소-및-ringbuf-mb-옵션-추가.md`](file:///Users/coralstay/central-docs/by-repo/dev-tools/ebpf-wire-to-code-tracer/03-L3-intent-prompts/plans/decision__dev-tools__ebpf-wire-to-code-tracer__backlog__drafts__draft-1_-_256MB-고정-RingBuf-cgroup-저메모리-동적-축소-및-ringbuf-mb-옵션-추가.md) | 2026-12-10 16:04 |
| `L3-intent-prompts` | `backlog-draft` | [`dev-tools/ebpf-wire-to-code-tracer/backlog/drafts/draft-2 - 리눅스-표준-커널-BPF-프로파일링-및-개방-루프-Zero-Drop-SLA-벤치마크-수립.md`](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/backlog/drafts/draft-2%20-%20리눅스-표준-커널-BPF-프로파일링-및-개방-루프-Zero-Drop-SLA-벤치마크-수립.md) | [`decision__dev-tools__ebpf-wire-to-code-tracer__backlog__drafts__draft-2_-_리눅스-표준-커널-BPF-프로파일링-및-개방-루프-Zero-Drop-SLA-벤치마크-수립.md`](file:///Users/coralstay/central-docs/by-repo/dev-tools/ebpf-wire-to-code-tracer/03-L3-intent-prompts/plans/decision__dev-tools__ebpf-wire-to-code-tracer__backlog__drafts__draft-2_-_리눅스-표준-커널-BPF-프로파일링-및-개방-루프-Zero-Drop-SLA-벤치마크-수립.md) | 2026-12-10 14:03 |
| `L3-intent-prompts` | `backlog-draft` | [`dev-tools/ebpf-wire-to-code-tracer/backlog/drafts/draft-3 - 커널-내-L2-L7-상시-log2-지연-히스토그램-및-꼬리-지연-Exemplar-선별-방출-엔진.md`](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/backlog/drafts/draft-3%20-%20커널-내-L2-L7-상시-log2-지연-히스토그램-및-꼬리-지연-Exemplar-선별-방출-엔진.md) | [`decision__dev-tools__ebpf-wire-to-code-tracer__backlog__drafts__draft-3_-_커널-내-L2-L7-상시-log2-지연-히스토그램-및-꼬리-지연-Exemplar-선별-방출-엔진.md`](file:///Users/coralstay/central-docs/by-repo/dev-tools/ebpf-wire-to-code-tracer/03-L3-intent-prompts/plans/decision__dev-tools__ebpf-wire-to-code-tracer__backlog__drafts__draft-3_-_커널-내-L2-L7-상시-log2-지연-히스토그램-및-꼬리-지연-Exemplar-선별-방출-엔진.md) | 2026-12-10 14:03 |
| `L3-intent-prompts` | `backlog-draft` | [`dev-tools/ebpf-wire-to-code-tracer/backlog/drafts/draft-4 - 실운영-타겟react-next-spring-postgresql-terraform-aws-연동-및-런타임-장애·지연-빈도R_net·R_tail·R_verdict-집계.md`](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/backlog/drafts/draft-4%20-%20실운영-타겟react-next-spring-postgresql-terraform-aws-연동-및-런타임-장애·지연-빈도R_net·R_tail·R_verdict-집계.md) | [`decision__dev-tools__ebpf-wire-to-code-tracer__backlog__drafts__draft-4_-_실운영-타겟react-next-spring-postgresql-terraform-aws-연동-및-런타임-장애·지연-빈도R_net·R_tail·R_verdict-집계.md`](file:///Users/coralstay/central-docs/by-repo/dev-tools/ebpf-wire-to-code-tracer/03-L3-intent-prompts/plans/decision__dev-tools__ebpf-wire-to-code-tracer__backlog__drafts__draft-4_-_실운영-타겟react-next-spring-postgresql-terraform-aws-연동-및-런타임-장애·지연-빈도R_net·R_tail·R_verdict-집계.md) | 2026-12-11 00:47 |
