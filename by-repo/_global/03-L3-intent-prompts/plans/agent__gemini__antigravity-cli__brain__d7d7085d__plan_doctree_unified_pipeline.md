# `freeride` 전 레포 파이프라인 `doctree` 통합 설계서

> [!IMPORTANT]
> 현재는 **설계 확정 단계**이며 코드 변경은 아직 시작하지 않았습니다. 아래 아키텍처와 4대 결정 사항을 확인해 주시면 Step 1부터 순차 구현합니다.

---

## 1. 현황 진단: 왜 통합이 필요한가?

[`layout.yaml`](file:///Users/coralstay/githubs/freeride/layout.yaml) 기준 `freeride` 15개 컴포넌트는 현재 4세대로 분열되어 있습니다.

| 현재 세대 | 해당 프로젝트 | 현재 방식의 한계 |
| :--- | :--- | :--- |
| **4단계 VLM + `.txt` IR** | [`handcrafted-python`](file:///Users/coralstay/githubs/freeride/handcrafted-python) | 최신 2단 VLM(`ocr.txt → vlm.txt → .md`)과 섹션 `.txt` IR을 유일하게 구현했으나 `scripts/handcrafted/`(34모듈·17,759줄)에 갇혀 있음 |
| **`.py` 데이터 + 개별 생성기** | [`handcrafted-cpp`](file:///Users/coralstay/githubs/freeride/handcrafted-cpp), [`databases`](file:///Users/coralstay/githubs/freeride/databases), [`coding-style-refactoring-principles`](file:///Users/coralstay/githubs/freeride/coding-style-refactoring-principles) | `ocr_pdf.swift`를 각자 복제 보유(VLM 전무), 데이터 포맷도 `ITEMS` dict(`cpp`/`db`)와 `SECTIONS` 7-튜플(`coding-style`)로 제각각 |
| **구형 `doctree parse` 직결** | [`devOps-LifeCycle`](file:///Users/coralstay/githubs/freeride/devOps-LifeCycle) | [`pdf_page_ingestor.py`](file:///Users/coralstay/githubs/freeride/doctree/src/doctree/pdf_threat_audit/pdf_page_ingestor.py)의 간이 PDF 스트림 파서에 의존(`1`건만 존재) |
| **빈 초기 스캐폴드** | [`handcrafted-java`](file:///Users/coralstay/githubs/freeride/handcrafted-java), [`math`](file:///Users/coralstay/githubs/freeride/math), [`handcrafted-ts`](file:///Users/coralstay/githubs/freeride/handcrafted-ts) 등 8곳 | `scripts/*.sh` 틀만 있고 OCR·VLM·생성 파이프라인 전무 |

**통합 원칙 (SSOT `doctree` + 얇은 언어/도메인 어댑터)**:
1. **Stage 0 ~ Stage 3(PDF 정리 → Apple Vision OCR → 2단 VLM 전사/구조화 → 섹션형 `.txt` IR)** 은 언어와 무관하므로 **`doctree`가 단일 진실 원천(SSOT)** 으로 통합 제공합니다.
2. **Stage 4(실습 코드 렌더링·구문/컴파일/실행 검증·도메인 문맥 합성)** 및 **R&D 벤치마크(`exp_two_stage`, `copyrisk`, `stats`)** 만 각 레포의 언어 어댑터로 남깁니다.

---

## 2. 통합 파이프라인 아키텍처

```mermaid
flowchart TD
    REPO["대상 레포 (python / cpp / databases / ts / math / ...)"] --> CFG[".doctree-track.yaml\n(lang / source_langs / runner / gitignore 정책)"]

    subgraph DOCTREE ["공통 컨트롤러: doctree CLI (SSOT)"]
        S0["doctree pull / organize\nPDF 확보 & contents/<도서>/ 정리"]
        S1A["doctree ocr\n단일 ocr_pdf.swift → page_NNNN.ocr.txt"]
        S1B["doctree vlm (Stage 1-B)\n순수 평문 전처리 → page_NNNN.vlm.txt + Gate 1"]
        S2["doctree vlm (Stage 2)\n마크다운 구조화 → page_NNNN.md + Gate 2 (Lexical Diff)\n(모호 문단만 이미지 재참조 + visual_consult_log + 1회 escalation)"]
        S3["doctree parse\n장·절·문단 파싱 → content_data/<도서>/<도서>_PPP_LL.txt IR\n(+ doctree migrate: 구 ITEMS/SECTIONS → .txt)"]
        S4["doctree validate / practice / snippet / audit\n공통 IR 검증 + 4대 파일 + 스니펫 + 언어 훅 실행"]
    end

    S0 --> S1A --> S1B --> S2 --> S3 --> S4
    CFG -. "언어별 R6 플러그인 / 렌더링 / 실행 커맨드" .-> S2
    CFG -.-> S4

    subgraph ADAPTER ["레포별 최소 고유 영역"]
        LANG_V["구문/실행기\n(Python AST+pytest / C++ clang+++ctest / SQL+db.sh / TS / Java)"]
        LANG_T["템플릿·조언·합성기\n(render 템플릿 / masters / context_exercises / tips)"]
        RND["연구·벤치마크 (handcrafted-python 전용)\nexp_two_stage · copyrisk · stats"]
    end

    S4 --> LANG_V
    S4 --> LANG_T
```

---

## 3. [`doctree`](file:///Users/coralstay/githubs/freeride/doctree) 코어 배치 설계 (엄격 게이트 양립 구조)

현재 [`doctree/pyproject.toml`](file:///Users/coralstay/githubs/freeride/doctree/pyproject.toml#L51-L84)은 **`PyYAML`·`rich` 등 최소 의존성** 아래 **`branch coverage 100%` (`fail_under = 100`), `max-complexity = 7`, `max-branches = 7`, `max-statements = 50`, `vulture`** 를 강제합니다.  
따라서 [`handcrafted-python/scripts/handcrafted/`](file:///Users/coralstay/githubs/freeride/handcrafted-python/scripts/handcrafted)의 대용량 단일 파일(`1,000`줄대)과 VLM SDK를 그대로 복붙하지 않고 아래처럼 모듈화합니다.

### 3.1 의존성 분리
- `doctree` 기본 설치: 기존 Drive 대장·스캐폴드·감사 경량 의존성 유지.
- 선택 의존성 extra `[pipeline]`: `google-genai`, VLM/HTTP 클라이언트는 `doctree[pipeline]`으로 분리(미설치 환경에서 `doctree vlm` 호출 시 명확한 `DoctreeBoundaryError` 안내).

### 3.2 `src/doctree/` 신규/개편 모듈 배치

| 모듈 경로 | 원천 모듈 (`handcrafted-python` 등) | 책임 및 설계 요점 |
| :--- | :--- | :--- |
| `drive_sync/workspace_sync_engine.py` | 신규 [`plan_pdf_relocation.md`](file:///Users/coralstay/.gemini/antigravity-cli/brain/d7d7085d-2361-43d5-be03-2844675c99ac/plan_pdf_relocation.md) | `plan_contents_relocation()`, `apply_contents_relocation()` (`doctree organize`) |
| `pipeline/vision_ocr.py` | 4개 레포 `scripts/ocr_pdf.swift` + `ingest.py` | 단일 `ocr_pdf.swift` 번들링·자동 빌드(`.build/ocr_pdf`)·`clean_ocr_text()`·줄번호 정제 |
| `pipeline/two_stage_vlm.py` | `two_stage_vlm.py` + `vlm_prompts.py` + `vlm.py` | Stage 1-B(`.vlm.txt`) ↔ Stage 2(`.md`) 분리, `visual_consult_log`, 1회 `escalation`, 프롬프트 `--lang` 변수화 |
| `pipeline/verify_rules.py` | `verify_rules.py` + `benchmark.py` 판정 코어 | `R1~R5`, `R7~R9`, `Lexical Diff` 공통 내장 + **언어별 `R6` 검사기 테이블**(`py` AST / `cpp` 컴파일 문법 / `sql` 세미콜론·키워드 등) |
| `pipeline/section_ir.py` | `loader.py` + `schema.py` | 전 레포 통합 섹션형 `.txt` IR Codec + 레거시 `.py`(`ITEMS` dict, `coding-style` 7-튜플 `SECTIONS`) 읽기·변환(`doctree migrate`) |
| `pipeline/book_structurer.py` | `structurer.py` | 기존 [`pdf_page_ingestor.py`](file:///Users/coralstay/githubs/freeride/doctree/src/doctree/pdf_threat_audit/pdf_page_ingestor.py)의 간이 파서를 대체/승격(`.md`/`.vlm.txt` → 섹션형 `.txt` IR, 미전사 PDF만 레거시 폴백) |
| `content_taxonomy/practice_kata_builder.py` | 기존 모듈 확장 | `SUPPORTED_LANG_MAP`에 `ts`/`js`/`sh`/`hcl`/`tex` 추가 + 섹션형 `.txt` IR 직접 입력 + `main.*`/`test.*`/`README.md`/`PITFALLS.md`/`.skeleton/` 다언어 생성 |
| `runtime_env/track_manifest.py` | 신규 | 각 프로젝트 루트의 `.doctree-track.yaml` 로드 및 언어별 `syntax` / `run` / `test` 커맨드 디스패치 |

> [!NOTE]
> 각 모듈 함수는 `complexity <= 7`, `statements <= 50` 규칙에 맞춰 **책임당 150~250줄 이내의 작은 모듈**로 분해하고, VLM 호출 클라이언트는 Protocol/Fake 주입으로 **오프라인 100% branch coverage**를 유지합니다.

---

## 4. 전 레포 통합 데이터 · 설정 규격

### 4.1 트랙 선언 매니페스트 (`.doctree-track.yaml`)
각 형제 레포 루트에 1개 두어 `doctree`가 언어·실행기를 자동 판별합니다(파일이 없으면 [`project_layout_profiles.yaml`](file:///Users/coralstay/githubs/freeride/doctree/config/project_layout_profiles.yaml) 기본값 사용).

```yaml
schema_version: 1
track: handcrafted-cpp        # python | cpp | sql | java | ts | math | devops
target_lang: cpp
content_langs: [c, cpp]       # 원서 코드펜스 및 R6 구문 검증 대상
runner:
  compile_check: ["clang++", "-std=c++20", "-fsyntax-only"]
  run: ["./scripts/run.sh", "{item_dir}"]
  test: ["./scripts/test.sh", "{item_dir}"]
copyright:
  # 상용 원서 기반 폴더는 gitignore 제외, 자체 집필 접미사만 추적
  track_only_suffix: "-핸드크래프티드"
```

### 4.2 통합 섹션형 `.txt` IR 규격 (모든 형제 레포 합집합)
[`loader.py`](file:///Users/coralstay/githubs/freeride/handcrafted-python/scripts/handcrafted/loader.py)의 `*.txt` 포맷을 상위 호환 확장하여 Python·C++·SQL·Coding-Style·Math를 모두 담습니다.
- **공통 섹션**: `SECTION_DIR`, `SECTION_TITLE`, `NUM`, `SLUG`, `TITLE`, `PAGE`, `LINE`, `TARGET_LANG`, `CONCEPT`, `PROBLEM`, `TARGET_CODE`, `EXPECTED_OUTPUT`, `TEST_CODE`, `STEP`, `PITFALL`, `FORMULA`, `TABLE`, `FIGURE`, `REFS_JSON`, `CASES_JSON`, `EXTRA_FILES_JSON`
- **언어/도서 확장 섹션**: `ORIGINAL_LANG` + `ORIGINAL_CODE`(원서 R·C·의사코드), **`ENGINE` + `SCHEMA_FIXTURES`**([`databases`](file:///Users/coralstay/githubs/freeride/databases)의 `mysql`/`postgres`/`oracle`/`mongo` 및 초기화 DDL/시드 픽스처 수용)
- **레거시 호환**: `handcrafted-cpp`(`ITEMS` dict)와 `coding-style`(`SECTIONS` 7-튜플)은 로더가 즉시 읽을 수 있고, `doctree migrate` 한 번으로 `<도서>_PPP_LL.txt` + `BOOK.txt`로 무손실 변환됩니다.

### 4.3 `doctree scaffold` 규격 현실화
[`project_layout_profiles.yaml`](file:///Users/coralstay/githubs/freeride/doctree/config/project_layout_profiles.yaml)을 갱신해:
1. `.gitignore` 표준 항목에 상용 원서 제외 규격(`/practice/*/`, `!/practice/*-핸드크래프티드/`, `/scripts/*/`)을 옵션 또는 기본 정책으로 지원합니다.
2. `scripts/{run,test,reset,locate,snippets,help}` 검사는 `.sh`뿐 아니라 `.py` CLI(`hc` + `.doctree-track.yaml`)도 정상 프로파일로 인정해 `doctree scaffold handcrafted --check` 오탐 8건을 해소합니다.

---

## 5. 단계별 마이그레이션 로드맵

### Step 1 — 레이아웃 · PDF 정리 · 단일 OCR 통합 (`doctree`)
- [`project_layout_profiles.yaml`](file:///Users/coralstay/githubs/freeride/doctree/config/project_layout_profiles.yaml) · `workspace_settings.py` · `project_scaffolder.py` 갱신.
- [`plan_pdf_relocation.md`](file:///Users/coralstay/.gemini/antigravity-cli/brain/d7d7085d-2361-43d5-be03-2844675c99ac/plan_pdf_relocation.md)의 `doctree organize` 구현 후 [`handcrafted-python/contents/`](file:///Users/coralstay/githubs/freeride/handcrafted-python/contents) 13개 PDF 위치 정규화(`hc books` `[PDF ✗]` 경고 해소).
- 단일 `ocr_pdf.swift`를 `doctree ocr`로 통합(전체 테스트 100% 커버리지).

### Step 2 — 2단 VLM & `.txt` IR 엔진 이식 (`doctree[pipeline]`)
- `two_stage_vlm.py` · `verify_rules.py` · `section_ir.py` · `book_structurer.py`를 `doctree`로 분해 이식.
- `doctree vlm` / `doctree parse` / `doctree migrate` / `doctree validate` 명령 등록 (`python`, `cpp`, `sql`, `java`, `ts` 다언어 `R6` 플러그인 + 100% branch coverage).

### Step 3 — [`handcrafted-python`](file:///Users/coralstay/githubs/freeride/handcrafted-python) 슬림화 및 검증
- `ingest.py` · `vlm_pipeline.py` · `two_stage_vlm.py` · `verify_rules.py` · `structurer.py` · `loader.py` 중 공통 코어를 `doctree` 호출 어댑터로 전환.
- `handcrafted-python`에는 Python 실행기(`runner`/`audit`/`extlibs`), `context_exercises.py`, R&D 실험기(`exp_two_stage.py`, `copyrisk.py`, `stats.py`, `benchmark.py`)만 남겨 기존 `pytest 43/43` 및 `18,179`문항 감사 `0건` 유지 확인.

### Step 4 — 활성 형제 3개 레포 전환 (`cpp` · `databases` · `coding-style`)
1. **[`handcrafted-cpp`](file:///Users/coralstay/githubs/freeride/handcrafted-cpp)**: `119`개 `content_data/*/*.py`를 `doctree migrate`로 `.txt` IR 전환(또는 호환 로드), 중복 `scripts/ocr_pdf.swift` 제거 후 `.doctree-track.yaml` 추가.
2. **[`databases`](file:///Users/coralstay/githubs/freeride/databases)**: `18`권 `scripts/content*_data/*.py`를 `ENGINE`/`SCHEMA_FIXTURES` 포함 `.txt` IR로 전환, `db.sh`와 연동, 중복 `ocr_pdf.swift` 제거.
3. **[`coding-style-refactoring-principles`](file:///Users/coralstay/githubs/freeride/coding-style-refactoring-principles)**: `9`대 명저 `SECTIONS` 데이터를 `.txt` IR로 전환하고 로컬 전용 `ocr_cache.py` · `ocr_pdf.swift`를 `doctree ocr` 위임으로 정리.

### Step 5 — 나머지 트랙 가동 및 워크스페이스 정리
- [`devOps-LifeCycle`](file:///Users/coralstay/githubs/freeride/devOps-LifeCycle), [`handcrafted-java`](file:///Users/coralstay/githubs/freeride/handcrafted-java), [`math`](file:///Users/coralstay/githubs/freeride/math), [`handcrafted-ts`](file:///Users/coralstay/githubs/freeride/handcrafted-ts) 등 나머지 스캐폴드에 `.doctree-track.yaml` 배치 후 별도 스크립트 복사 없이 `doctree ocr → vlm → parse → practice` 가동 확인.
- [`freeride/layout.yaml`](file:///Users/coralstay/githubs/freeride/layout.yaml) 메타데이터(`handcrafted-python.repository` 등) 동기화.

---

## 6. 착수 전 확정할 4가지 설계 결정 (Open Decisions)

1. **`doctree` 통합 형태**:
   - **A안 (권장)**: `doctree` 내부 서브패키지(`doctree[pipeline]`)로 통합하고 `[pipeline]` extra로 VLM 의존성만 선택 분리
   - **B안**: 별도 `freeride-pipeline` 공유 파이썬 패키지로 분리하고 `doctree`가 이를 의존
2. **`handcrafted-python`의 `hc` CLI 유지 방식**:
   - **A안 (권장)**: `hc` 진입점·실험 CLI는 유지하되 내부 코어(Stage 1~3)를 `doctree` 호출로 얇게 위임
   - **B안**: `handcrafted-python`은 현재 자립 코드 그대로 동결하고, 형제 레포들만 `doctree` 신파이프라인 사용
3. **`coding-style` / `cpp` / `databases` 구 `.py` 데이터 처리**:
   - **A안 (권장)**: `doctree migrate`로 전부 섹션형 `.txt` IR로 변환 후 `.py` 제거(로더 하위호환은 유지)
   - **B안**: 기존 `.py` 파일은 그대로 두고 신규 도서만 `.txt` IR 사용
4. **착수 순서**: **Step 1(`doctree organize` + `ocr` + 레이아웃 규격 개정)** 부터 바로 진행할지, **Step 1~2를 한 번에 `doctree` PR 단위로** 묶어 진행할지 여부
