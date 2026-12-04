# `freeride` 통합 2단 분리 VLM·구조화·IR 파이프라인 설계 및 재실험 계획서

> [!IMPORTANT]
> **핵심 아키텍처 전환 원칙 (`/grill-me` 합의 사항)**
> 기존 단일 VLM 호출(`Image + OCR -> .md`)이 **‘시각 글자 판독(지각)’** 과 **‘마크다운 구문 조립(구조화)’** 및 **‘실습용 코드 번역’** 세 가지 책임을 한 번에 수행하며 일으킨 오류·피드백 혼선을 제거합니다. 컴파일러의 `Lexer -> Parser -> IR -> Codegen` 분리에 대응하는 **4단계 직교 파이프라인**으로 재설계합니다.

---

## 1. 전체 4단계 파이프라인 아키텍처 및 데이터 계약

```mermaid
flowchart TD
    PDF["원본 도서 PDF (contents/도서명/*.pdf)"] --> S1A["Stage 1-A: 광학 OCR 힌트 추출\npage_NNNN.ocr.txt"]
    PDF --> S1B["Stage 1-B: VLM 순수 전처리 정본\npage_NNNN.vlm.txt"]
    S1A --> S1B

    S1B --> G1{"Gate 1: 지각 검증 (R1~R5)\n앵커·수치·읽기순서·워터마크"}
    G1 -- "불합격 (1회 비전 자기교정)" --> S1B
    G1 -- "최종 불합격" --> Q1["격리: page_NNNN.vlm.failed.txt\n+ page_NNNN.vlm.eval.json"]

    G1 -- "합격 (전처리 정본 확정)" --> S2["Stage 2: 문서 구조 파악 및 마크다운 조립\npage_NNNN.md"]
    PDF -. "도해·병합표·2D행렬 모호성 발생 시에만\n선택적 참조 + visual_consult_log 기록" .-> S2

    S2 --> G2{"Gate 2: 구조 검증\nLexical Diff 100% + R6~R9"}
    G2 -- "펜스·표·수식 구조 오류" --> S2
    G2 -- "원문 기호·들여쓰기 오독 의심\n(1회 역추적 Escalation)" --> S1B
    G2 -- "최종 불합격" --> Q2["격리: page_NNNN.failed.md\n+ page_NNNN.md.eval.json"]

    G2 -- "합격 (원문 구조본 확정)" --> S3["Stage 3: 장·절·문단 실습 IR 생성\ncontent_data/도서명/도서명_PPP_LL.txt"]
    S3 --> S4["Stage 4: 학습자용 실습 패키지 렌더링\npractice/도서명/장/번호_슬러그/"]
```

### 단계별 산출물 및 불변 계약 (Invariants)

| 단계 | 산출물 경로 | 허용/포함 요소 | 금지 요소 | 품질 게이트 및 실패 시 피드백 |
| :--- | :--- | :--- | :--- | :--- |
| **Stage 1-A**<br>광학 OCR | `contents/<도서>/.ocr/<도서>/page_NNNN.ocr.txt` | Apple Vision / PDFKit 원시 추출 텍스트 (`ocr_pdf.swift`) | VLM 호출 없음 | 빈 파일·손상 감지만 수행 (`ingest.py`) |
| **Stage 1-B**<br>VLM 전처리 정본 | `contents/<도서>/.ocr/<도서>/page_NNNN.vlm.txt`<br>`page_NNNN.vlm.eval.json` | • 오탈자 없는 원문 글자·숫자·연산자<br>• 코드 4칸 들여쓰기 보존<br>• 탭(`\t`) 구분 표 셀 행<br>• 2차원 수식 최소 기호(`\frac`, `_i`, `^2`)<br>• 그림 내부 가독 텍스트·화살표 평문 나열 | • 마크다운(`#`, ```` ``` ````, `\|---\|`, YAML) 일절 금지<br>• 원서에 없는 번역 코드(예: R→Python) 생성 금지<br>• 쪽번호·머리글·워터마크 제외 | **`Gate 1` (`R1~R5`)**: 디지털 텍스트(`R1`), 동봉 `.py`(`R2`), 고신뢰 앵커(`R3`), 읽기 순서(`R4`), 워터마크/루프(`R5`)<br>→ 실패 시 **비전 재호출 피드백** 1회 후 격리 |
| **Stage 2**<br>구조 파악 문서 | `contents/<도서>/.ocr/<도서>/page_NNNN.md`<br>`page_NNNN.md.eval.json` | • 제목 계층(`#`, `##`, `###`)<br>• 언어별 코드펜스(```` ```python ````, ```` ```r ````, ```` ```text ````)<br>• 마크다운/HTML 표(`\| a \| b \|`)<br>• 수식 블록(`$...$`, `$$...$$`)<br>• 도해 블록(```` ```figure ```` + 흐름도 선택적 `dot:` 필드) | • **`.vlm.txt`의 원문 글자·숫자 시퀀스 임의 수정·요약·삭제 절대 금지**<br>• 원서에 없는 실습용 코드 변환 삽입 금지 | **`Gate 2` (`Lexical Diff == 100%` + `R6~R9`)**:<br>• 구문 경계/마크다운 오류 → **Stage 2 구조 교정**<br>• `.vlm.txt` 기호·들여쓰기 오독 판명 → **Stage 1-B로 1회 역추적(Escalation)** |
| **Stage 3**<br>문단 실습 IR | `content_data/<도서>/<도서>_PPP_LL.txt`<br>(`BOOK.txt`, 기존 `.py` 하위호환) | • `=== META ===`, `=== CONCEPT ===`, `=== TARGET_CODE ===`, `=== TEST_CODE ===` 등 사람이 읽기 쉬운 섹션형 텍스트 IR<br>• 실습용 코드 변환(예: R→Python) 및 실행 보강은 이 단계에서만 수행 | 파이썬 실행 모듈(`.py`)에 정적 데이터를 하드코딩하는 관행 폐기 | `verify_content_inclusion` (원문 `.md` 토큰·코드·표·수식·도해 포함률 $\ge 99\%$) + `hc validate` |

---

## 2. Stage 2 선택적 이미지 재참조 감사 추적 명세 (`visual_consult_log`)

Stage 2는 원칙적으로 **이미지 없이 `page_NNNN.vlm.txt` 텍스트만으로** 마크다운 구조를 조립하며, 아래 3대 구조적 모호성 트리거가 감지된 문단에서만 페이지 이미지를 보조 참조합니다(글자 수정 권한은 없음).

### 2.1 이미지 재참조 허용 트리거 (`trigger_code`)
1. `TRIGGER_VISUAL_TOPOLOGY`: `.vlm.txt`에 그림/차트 캡션이나 시각 라벨 군집이 존재하여, 노드 간 연결 방향(`A -> B`), 좌표축(`x_axis`/`y_axis`), 범례 매핑을 확인해야 할 때
2. `TRIGGER_SPAN_TABLE_GRID`: 탭(`\t`) 구분 행들의 열 개수가 행마다 불일치하여 다중 행/열 병합(`rowspan`/`colspan`) 또는 셀 내부 중첩 서브테이블 경계를 확인해야 할 때
3. `TRIGGER_2D_MULTILINE_MATH`: 여러 줄에 걸친 조각 수식(`cases`)이나 행렬의 괄호 묶음 범위를 평문만으로 확정할 수 없을 때

### 2.2 감사 로그 스키마 (`page_NNNN.md.eval.json` 및 도서별 `_visual_consult_manifest.json`)
이미지를 참조한 모든 경우, **언제 · 어디서 · 어느 맥락의 어느 문단에서 · 왜** 참조했는지를 빠짐없이 기록합니다:

```json
{
  "visual_consulted": true,
  "visual_consult_count": 1,
  "visual_consult_log": [
    {
      "timestamp": "2026-11-12T19:10:04+09:00",
      "stage_pass": "stage2_initial",
      "where": {
        "book": "파이썬-머신러닝-완벽-가이드",
        "page": 142,
        "vlm_txt_line_span": [18, 31],
        "target_md_block_index": 4
      },
      "context": {
        "section_path": "03장 평가 > 03.3 정밀도와 재현율",
        "paragraph_id": "p0142_u02",
        "preceding_text_preview": "오차 행렬(Confusion Matrix)은 이진 분류의 예측 오류가 얼마인지와 더불어...",
        "target_text_preview": "[그림 3-4] 예측 클래스 Actual Class Negative Positive TN FP FN TP"
      },
      "why": {
        "trigger_code": "TRIGGER_SPAN_TABLE_GRID",
        "ambiguity_detail": "vlm.txt 18~24행 탭 구분 열 수가 [2, 3, 3]으로 불균일하여 상단 헤더 병합(Predicted Class 2열 병합) 경계 확인이 필요함",
        "resolution_summary": "원문 토큰 변경(0건) 없이 2단 헤더 마크다운/HTML 표 구조로 조립 완료"
      }
    }
  ]
}
```

> [!NOTE]
> 동일하게 Stage 2에서 `R6(SyntaxError)`나 `R8(수식 괄호 불일치)`의 원인이 `.vlm.txt` 자체의 기호 오독(`:`↔`;` 등)으로 판명되어 Stage 1-B로 역추적할 때에도 `escalation_log`(`timestamp`, `where`, `context`, `suspected_span`, `syntax_error_detail`, `stage1b_diff`)를 기록합니다.

---

## 3. 단계별 검증 · 재실험 · 마이그레이션 로드맵

### Phase 1 — 구형 실험 코드 비활성화(`.legacy`) 및 대응표본 파일럿 재실험 (`flash_round1`, 20쪽)
- **구형 단일패스 실험 스크립트 영구 비활성화 (동작 차단)**:
  이전 단일 호출(`Image + OCR -> .md`) 실험에 쓰였던 아래 스크립트들이 다시 임포트되거나 실행되지 않도록 파일 뒤쪽에 `.legacy` 확장자를 붙이고 실행 비트를 해제(`chmod -x`)합니다:
  1. [exp_round0.py](file:///Users/coralstay/githubs/freeride/handcrafted-python/scripts/handcrafted/exp_round0.py) → `exp_round0.py.legacy`
  2. [exp_round0_pro.py](file:///Users/coralstay/githubs/freeride/handcrafted-python/scripts/handcrafted/exp_round0_pro.py) → `exp_round0_pro.py.legacy`
  3. [exp_round0_flash.py](file:///Users/coralstay/githubs/freeride/handcrafted-python/scripts/handcrafted/exp_round0_flash.py) → `exp_round0_flash.py.legacy`
  4. [exp_rounds.py](file:///Users/coralstay/githubs/freeride/handcrafted-python/scripts/handcrafted/exp_rounds.py) → `exp_rounds.py.legacy`
  5. [sample_cli.py](file:///Users/coralstay/githubs/freeride/handcrafted-python/scripts/handcrafted/sample_cli.py) → `sample_cli.py.legacy`
  6. [sample.py](file:///Users/coralstay/githubs/freeride/handcrafted-python/scripts/sample.py) → `sample.py.legacy` (`chmod -x`, `hc sample`은 신규 2단 실험 엔진으로만 연결)
  7. 기존 보고서 [FINAL_EXPERIMENT_REPORT.md](file:///Users/coralstay/githubs/freeride/handcrafted-python/sample/FINAL_EXPERIMENT_REPORT.md) → `FINAL_EXPERIMENT_REPORT.md.legacy` 보관 후 신규 실험 보고서로 전면 재작성
- **대상 신규 코드**: [vlm_prompts.py](file:///Users/coralstay/githubs/freeride/handcrafted-python/scripts/handcrafted/vlm_prompts.py), [verify_rules.py](file:///Users/coralstay/githubs/freeride/handcrafted-python/scripts/handcrafted/verify_rules.py), 신규 2단 실험 오케스트레이터(`scripts/handcrafted/exp_two_stage.py`)
- **비교 방법**: `flash_round1`(20쪽)에 보존된 기존 1단계(`vlm_strict_clean.md`) 결과와 동일 이미지·동일 OCR 힌트 조건에서 1:1 대조:
  1. `Stage 1-B (.vlm.txt)` 전처리 합격률(`R1~R5`) 및 서식 노이즈가 제거된 순수 OCR 오타 베낌률(Copy-Risk)
  2. `Stage 2 (.md)` 최종 9대 규칙 합격률, `.vlm.txt -> .md` 원문 글자 보존율(`100%` 목표), `visual_consult_log` 및 `escalation_log` 발생 빈도
  3. 페이지당 총 토큰·호출 횟수·지연 시간 비교 (`E13~E19` 판정기 위양성 패치 동시 검증)

### Phase 2 — 100쪽 본검증 완주 및 신규 실험 리포트(`FINAL_EXPERIMENT_REPORT.md`) 전면 재작성
- **100쪽 본검증 확장**: Phase 1 파일럿 통과 즉시 `flash_round1` ~ `flash_round5` 총 **100쪽 전체 대응표본 실험**을 완주하고 통계 검정(McNemar / Wilcoxon)을 산출합니다.
- **신규 실험 리포트 전면 재작성 (`sample/FINAL_EXPERIMENT_REPORT.md` & [README.md](file:///Users/coralstay/githubs/freeride/handcrafted-python/README.md))**:
  1. **기존 단일패스 실험 파이프라인의 5대 구조적 문제점 기록**:
     - ① 단일 VLM 호출에 *지각(글자 판독) + 구문 조립(마크다운) + 코드 번역(R→Python)* 3중 책임을 결합해 마크다운 조립 실패(`E8`, `E10`, `E11`, `E15`, `E16`)를 유발함
     - ② 평문 `.txt` 힌트와 마크다운 `.md` 출력을 직접 비교해 서식 차이(`#`, ```` ``` ````, `|---|`)가 실제 OCR 오타 베낌률(Copy-Risk) 측정을 오염시킴
     - ③ 단일 `R1~R9` 통합 판정만 존재해 지각 실패와 마크다운 문법 실패를 구분한 핀포인트 피드백 라우팅이 불가능했음
     - ④ R→Python 번역 코드와 도해 설명문이 `.md` 본문에 혼입되어 원문 글자 보존 불변식(`Lexical Diff == 100%`)을 기계적으로 강제할 수 없었음
     - ⑤ 시각 도해·병합표에서 언제·어디서·어느 문단에서·왜 이미지를 참조했는지 감사 추적(`visual_consult_log`)이 전혀 남지 않았음
  2. **신규 2단 분리 파이프라인의 설계 개선점 및 20쪽→100쪽 1:1 실측 성적표**:
     - 기존 1단계 대조군 vs 신규 2단 분리(`ocr.txt → vlm.txt → .md`)의 전처리 합격률, 구조 합격률, 순수 Copy-Risk, `Lexical Diff` 보존율, `visual_consult_log` / `escalation_log` 통계, 비용·속도 비교 수록

### Phase 3 — `handcrafted-python` 프로덕션 전환 및 기존 코퍼스 무비용 마이그레이션
- **코어 모듈 개편**:
  - [ingest.py](file:///Users/coralstay/githubs/freeride/handcrafted-python/scripts/handcrafted/ingest.py): `page_NNNN.ocr.txt` 기본 출력 (기존 `page_NNNN.txt` 하위호환 폴백)
  - [vlm_pipeline.py](file:///Users/coralstay/githubs/freeride/handcrafted-python/scripts/handcrafted/vlm_pipeline.py): `Stage 1-B (.vlm.txt)` + `Stage 2 (.md)` + `visual_consult_log` + 1회 `Escalation` 통합 (`hc vlm`, `hc structure` 분리/연속 실행 지원)
  - [structurer.py](file:///Users/coralstay/githubs/freeride/handcrafted-python/scripts/handcrafted/structurer.py) & [loader.py](file:///Users/coralstay/githubs/freeride/handcrafted-python/scripts/handcrafted/loader.py): `content_data/<도서>/<도서>_PPP_LL.txt` (`=== META / CONCEPT / TARGET_CODE / TEST_CODE ===`) 섹션형 텍스트 IR 입출력 구현 (기존 `.py` 하위호환 유지)
- **기존 자산 마이그레이션 (API 비용 최소화)**:
  1. 기존 7,344쪽의 `page_NNNN.txt` → `page_NNNN.ocr.txt` 일괄 리네임 및 기합격 `page_NNNN.md`에서 서식 역제거로 `page_NNNN.vlm.txt` 무비용 백필 (기존 `.failed`·누락 페이지만 새 2단 VLM 실행)
  2. 기존 15권 **18,179개 문항(감소 0건)** 의 `content_data/<도서>/*.py`를 섹션형 `.txt` IR로 일괄 변환 및 무결성 검증

### Phase 4 — `doctree` 컨트롤러 승격 및 `freeride` 전 레포 표준 통합
- [pdf_page_ingestor.py](file:///Users/coralstay/githubs/freeride/doctree/src/doctree/pdf_threat_audit/pdf_page_ingestor.py), [practice_kata_builder.py](file:///Users/coralstay/githubs/freeride/doctree/src/doctree/content_taxonomy/practice_kata_builder.py), [project_scaffolder.py](file:///Users/coralstay/githubs/freeride/doctree/src/doctree/runtime_env/project_scaffolder.py), [project_layout_profiles.yaml](file:///Users/coralstay/githubs/freeride/doctree/config/project_layout_profiles.yaml)의 폐기된(`decision-1`) 구형 파이프라인을 새 4단계 규격(`ocr.txt → vlm.txt → .md → content_data/*.txt`)으로 교체하고 `doctree` 100% 테스트 스위트 및 하위 워크스페이스(`math`, `handcrafted-ts` 등) 템플릿을 동기화합니다.


---

## 4. 최종 완료 현황 (2026-11-17 KST)

| 항목 | 결과 |
| :--- | :--- |
| 구형 실험 코드 6종 + 구 보고서 `.legacy` 전환 · `chmod a-x` | ✅ 완료 (import/실행 영구 차단, A-7 테스트 검증) |
| Phase 1 파일럿 (`flash_round1`, 20쪽) | ✅ Stage 1-B `20/20 (100.0%)` · Stage 2 `20/20 (100.0%)` · Zero-Vision `15/20 (75.0%)` |
| Phase 2 본검증 (`flash_round1~5`, 100쪽) & 신규 `FINAL_EXPERIMENT_REPORT.md` | ✅ Stage 1-B `100/100 (100.0%)` · Stage 2 `100/100 (100.0%)` · Lexical Diff `100/100 (99.96%)` · Zero-Vision `66/100 (66.0%)` · 선택적 이미지 참조 `34쪽(43건)` · 역추적 `1쪽(F02-002 해결)` |
| Phase 3 프로덕션 전환 (`ingest` · `vlm_pipeline` · `loader` · `structurer` · `newbook` · `generator`) | ✅ `.ocr.txt` → `.vlm.txt` → `.md` → 섹션형 `content_data/*.txt` 전환 + `ruff` 0경고 + `pytest` 43/43 통과 |
| 코퍼스 무손실 마이그레이션 (`contents/.ocr/` & `content_data/`) | ✅ `7,344`쪽 `.ocr.txt` 리네임 & `.vlm.txt` 백필 + `18,179`개 `.py` → `.txt` IR 변환(불일치 `0건`, 문항 `18,179개` 불변, 위반 `0건`) |
| Phase 4 `freeride` 전 레포 표준 통합 (`doctree`, `coding-style`, `databases`, `handcrafted-cpp`) | ✅ `doctree` 중간결과물 `.txt` 전환(`282 passed`), sibling 3개 레포 `.ocr.txt` 전환 + `233 + 5,559` 캐시 리네임 + 바이너리 재빌드 |
| 15권 20회 반복 도서-맥락 전수 검증 (서브에이전트 `bb0e58c6`) | ✅ 고정점 수렴(`MODIFY 0 / KEEP 18,179`) & [audit_20_passes_report.md](file:///Users/coralstay/.gemini/antigravity-cli/brain/d7d7085d-2361-43d5-be03-2844675c99ac/audit_20_passes_report.md) 완료 |
