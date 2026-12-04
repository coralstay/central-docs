# 15권(18,179문항) 교안 20회 반복 도서-맥락 전수 검증 및 무결성 게이트 최종 리포트

> [!IMPORTANT]
> **핵심 불변식 및 최종 수렴 결과 요약**
> - **대상 규모**: 전체 **15권 도서 · 총 18,179문항** (원서 OCR/VLM 코퍼스 **7,344페이지** 전후 맥락 대조)
> - **문항 수 보존성**: 기준선 **18,179문항** $\rightarrow$ 최종 **18,179문항** (**감소·누락 0건**, 도서별 100% 일치)
> - **기계적 스텁 잔여량**: **`0건`** (`review_paragraph_concepts`, `evaluate_formula_terms`, `summarize_table` 전량 제거 완료)
> - **고정점 수렴(Fixed-Point Convergence)**: 20회차(`수정 5건 / 유지 18,174건`) 직후 목차 인덱스 동기화, 심화 트랙 38문항 `pitfalls` 영속화, 시스템 날짜(`datetime.now`/`localtime`) 의존 3문항 결정론화까지 반영한 추가 수렴 패스(21회차 확인)에서 **`수정 0건 / 유지 18,179건`** 완전 수렴 달성
> - **전체 무결성 게이트**: `hc validate`(`위반 0건`), 전 문항 실행·출력 대조(`불일치 0건`), `hc frontmatter`(`91,229개 파일 정규화`), `hc audit`(`데이터 오류·누락·구문 오류·린트 경고·테스트 실패·데이터 외 항목 모두 0건`), `pytest`(`6 passed`) 전 항목 통과

---

## 1. 15권 도서별 기준선 vs 최종 문항 수 및 감사(`hc audit`) 결과 비교표

모든 도서에서 단 1개의 문항도 삭제하거나 병합하지 않고 기준선 문항 수를 100% 보존하면서 도서 맥락 맞춤형 실습 패키지로 고도화했습니다.

| # | 도서 식별자 (`practice/<도서>/`) | 기준선 문항 수 | 최종 문항 수 | 증감 | 스키마 위반 (`hc validate`) | 구문/린트/누락 (`hc audit`) | 기계적 스텁 잔여 |
|---:|:---|---:|---:|:---:|:---:|:---:|:---:|
| 1 | `ADP-필기-데이터-분석-전문가` | 3,032 | **3,032** | `0` | 0 | 0 | 0 |
| 2 | `flunt-python` | 2,632 | **2,632** | `0` | 0 | 0 | 0 |
| 3 | `95가지-파이썬-알고리즘-인터뷰` | 1,831 | **1,831** | `0` | 0 | 0 | 0 |
| 4 | `파이썬-머신러닝-완벽가이드` | 1,648 | **1,648** | `0` | 0 | 0 | 0 |
| 5 | `파이썬-한권으로-끝내기-ADP-빅분기-실기대비` | 1,287 | **1,287** | `0` | 0 | 0 | 0 |
| 6 | `Deep-Learning-from-Scratch-3` | 1,234 | **1,234** | `0` | 0 | 0 | 0 |
| 7 | `LLM을-활용한-실전-AI-애플리케이션-개발` | 1,222 | **1,222** | `0` | 0 | 0 | 0 |
| 8 | `빅데이터분석기사-실기-파이썬` | 944 | **944** | `0` | 0 | 0 | 0 |
| 9 | `쓰면서-익히는-알고리즘과-자료구조` | 944 | **944** | `0` | 0 | 0 | 0 |
| 10 | `Doing-Data-Science` | 901 | **901** | `0` | 0 | 0 | 0 |
| 11 | `통계와-머신러닝-파이썬-코드북` | 878 | **878** | `0` | 0 | 0 | 0 |
| 12 | `초보자를-위한-파이썬-200제` | 817 | **817** | `0` | 0 | 0 | 0 |
| 13 | `Deep-Learning-from-scratch` | 770 | **770** | `0` | 0 | 0 | 0 |
| 14 | `파이토치-넘파이-판다스-사이킷런-핸드크래프티드` | 21 | **21** | `0` | 0 | 0 | 0 |
| 15 | `CPython-앤-AI-툴콜링-핸드크래프티드` | 18 | **18** | `0` | 0 | 0 | 0 |
| **합계** | **총 15권 전체** | **18,179** | **18,179** | **`0` (불변)** | **`0건`** | **`0건`** | **`0건`** |

---

## 2. 1~20회차(+마무리 고정점 확인) 반복 전수 검증 이력

검증 엔진([courseware_audit_20.py](file:///Users/coralstay/githubs/freeride/handcrafted-python/scripts/handcrafted/courseware_audit_20.py))과 도메인 합성기([context_exercises.py](file:///Users/coralstay/githubs/freeride/handcrafted-python/scripts/handcrafted/context_exercises.py))를 통해 매 회차 18,179문항 전체를 순회하며 수정(`MODIFY`) 또는 유지(`KEEP`) 판정을 수행했습니다(원시 로그: [_audit_20_passes_report.json](file:///Users/coralstay/githubs/freeride/handcrafted-python/contents/_audit_20_passes_report.json)).

| 회차 | 점검 및 교정 목적 | 전수 검증 수 | 수정 (`MODIFY`) | 유지 (`KEEP`) | 비고 / 인덱스 갱신 | 소요 시간 |
|:---:|:---|---:|---:|---:|:---|---:|
| **01회차** | 원문 페이지 매핑 검증 & 절단·오염 제목 복원 및 비수식 각주(`$^{gloss}$`) 정리 | 18,179 | 2,419 | 15,760 | 목차 점선·코드펜스 오염 제목 복원 | 10.56s |
| **02회차** | 장·절 계층 제목(`section_title`) 도서 목차 헤딩 정합성 전수 교정 | 18,179 | 8,088 | 10,091 | 동일 `section_dir` 내 정규 장 제목 통일 | 28.41s |
| **03회차** | 인접 페이지(`p.N-1~N+1`) 예제·그림·수식·콜아웃(❶~❾) 전후 맥락(`problem`) 연결 | 18,179 | 18,140 | 39 | 원문 참조 태그 포함 문제 지문 보강 | 52.93s |
| **04회차** | 수식(`Formula`) 문단 전수 검증 — 기계적 숫자 합산 제거 및 실제 수학 수식 구현 전환 | 18,179 | 1,203 | 16,976 | `evaluate_formula_terms` 전량 교체 | 6.09s |
| **05회차** | 표(`Table`) 문단 전수 검증 — 빈 워크시트 제거 및 구조화 레코드·평가지표 구현 전환 | 18,179 | 1,134 | 17,045 | `summarize_table` 전량 교체 | 6.16s |
| **06회차** | 알고리즘·자료구조 2권(2,775문항) 도서 맥락 맞춤형 자료구조·탐색 실습 전환 | 18,179 | 2,140 | 16,039 | 투 포인터·이진탐색·힙·그래프 구현 | 10.09s |
| **07회차** | 파이썬 코어·데이터모델 2권(3,449문항) 도서 맥락 맞춤형 파이썬 관용구 실습 전환 | 18,179 | 2,895 | 15,284 | 데이터 모델·이터레이터·데코레이터 구현 | 14.37s |
| **08회차** | 딥러닝 2권(2,004문항) 계산그래프·합성곱·퍼셉트론 수치 구현 전환 | 18,179 | 1,565 | 16,614 | 역전파·소프트맥스·고차미분 수치 검증 | 7.81s |
| **09회차** | 머신러닝·통계·빅분기·데이터사이언스 5권(5,658문항) 실제 라이브러리 실습 전환 | 18,179 | 4,329 | 13,850 | `sklearn`·`scipy`·`pandas` 실전 코드 | 23.72s |
| **10회차** | ADP-필기(3,032문항) & LLM 실전 개발(1,222문항) RAG·양자화·가설검정·거버넌스 전환 | 18,179 | 3,148 | 15,031 | `review_paragraph_concepts` 잔여분 완전 소거 | 15.38s |
| **11회차** | R 원문 변환 코드 정합성 및 비결정론 출력(`Time:` 시각·네트워크 데이터셋) 전수 교정 | 18,179 | 50 | 18,129 | 외부 네트워크·메모리 주소 의존 제거 | 0.58s |
| **12회차** | 원문 스니펫 내 미실행 핵심 통계·ML API(`friedman`/`chi2`/`f_oneway`/`ttest`) 직접 연동 보강 | 18,179 | 4 | 18,175 | 원문 통계 검정 API 1:1 정밀 매칭 | 0.26s |
| **13회차** | 실전 학습 주의사항(`## 주의할 점` / `pitfalls`) 코드·도메인 맞춤형 전수 보강 | 18,179 | 1,710 | 16,469 | 라이브러리·알고리즘별 함정 해설 보강 | 5.28s |
| **14회차** | 단계별 타이핑 가이드(`steps`) AST 함수·임포트 기반 구체화 전수 교정 | 18,179 | 18,140 | 39 | 실제 구현 대상 함수명·출력값 명시 | 49.12s |
| **15회차** | pytest 검증 코드(`test_main.py`) 약한 단언문(`test_module_loads`) 출력 검증 보강 | 18,179 | 865 | 17,314 | `capsys` 기반 실제 표준출력 일치 검증 | 2.99s |
| **16회차** | 마크다운·코드 위생 교정 — 워터마크 잔재 정리 및 `SyntaxWarning` 이스케이프 수리 | 18,179 | 25 | 18,154 | 정규식 백슬래시 이스케이프 경고 제거 | 3.17s |
| **17회차** | 원문 핵심 문단(`concept`) 무손실 포함성 대조 검증 및 공백 해설 복원 | 18,179 | 0 | 18,179 | 전 문항 원문 핵심 문단 무손실 확인 | 0.16s |
| **18회차** | 18,179개 전 문항 `target_code` 실제 실행 검증 & `expected_output` 100% 일치 보증 | 18,179 | 20 | 18,159 | 샌드박스 실행 및 출력 일치 확정 | 16.35s |
| **19회차** | 도서·장 목차 인덱스(`README.md`) 및 `.skeleton/main.py` · `PITFALLS.md` 정합성 동기화 | 18,179 | 0 | 18,179 | 도서·장 목차 `README.md` 298건 동기화 | 10.80s |
| **20회차** | 최종 20회차 전수 고정점 수렴 검증 (`Fixed-Point Convergence` & 문항 수 불변 확인) | 18,179 | 5 | 18,174 | 잔여 경계 케이스 5건 최종 교정 | 12.28s |
| **마무리 확인** | 20회차 직후 목차 3건 동기화 · 심화 트랙 38건 `pitfalls` 영속화 · 시스템 날짜 의존 3건 고정 후 재검증 | **18,179** | **`0`** | **`18,179`** | **완전 고정점(`MODIFY = 0`) 수렴 확정** | 28.98s |

> [!NOTE]
> **마무리 단계에서 추가로 포착·해결한 달력 날짜 비결정론 3건**
> 실행 일자가 변경(11월 12일 $\rightarrow$ 11월 17일)된 환경에서 전체 실행 대조를 수행한 덕분에 `datetime.now().date()` 및 무인자 `time.localtime()` 호출로 실행 당일 날짜를 출력하던 3개 문항([ADP-필기-데이터-분석-전문가_340_06.py](file:///Users/coralstay/githubs/freeride/handcrafted-python/content_data/ADP-필기-데이터-분석-전문가/ADP-필기-데이터-분석-전문가_340_06.py), [초보자를-위한-파이썬-200제_258_06.py](file:///Users/coralstay/githubs/freeride/handcrafted-python/content_data/초보자를-위한-파이썬-200제/초보자를-위한-파이썬-200제_258_06.py), [초보자를-위한-파이썬-200제_259_08.py](file:///Users/coralstay/githubs/freeride/handcrafted-python/content_data/초보자를-위한-파이썬-200제/초보자를-위한-파이썬-200제_259_08.py))을 전수 스캔으로 포착하여, 학습 개념(`strftime`, `struct_time`, `tm_yday`, `tm_wday`)은 그대로 유지하면서 기준일(`date(2026, 11, 12)`, `strptime('2026-11-12', '%Y-%m-%d')`) 기반으로 결정론화했습니다.

---

## 3. 주요 도서별 실제 `README.md` 개선 전·후 사례

기계적 플레이스홀더 스텁 3종(`evaluate_formula_terms`, `summarize_table`, `review_paragraph_concepts`)을 원서 해당 페이지의 수식·표·본문 맥락에 직결되는 실행 가능한 파이썬 구현과 도메인 주의사항(`pitfalls`)으로 전환했습니다.

### 사례 1. 수식(`Formula`) 문단 개선 — 《Deep Learning from scratch》 3장 p.91 소프트맥스 수식
- **대상 파일**: [README.md](file:///Users/coralstay/githubs/freeride/handcrafted-python/practice/Deep-Learning-from-scratch/03_신경망/068_한편_분류에서_사용하는_소프트맥스_함수_sup_softmax_fu/README.md)
- **개선 전 (기계적 스텁)**: 수식 내 숫자 리터럴만 단순 합산하는 `evaluate_formula_terms()` 플레이스홀더 코드 및 범용 안내 문구
- **개선 후 (도서 맥락 맞춤형 구현)**: 원서 p.91 `[식 3.10]` $y_k = \frac{\exp(a_k)}{\sum_{i=1}^{n}\exp(a_i)}$ 수식과 인접 페이지의 오버플로 문제를 반영하여 `x - np.max(x)` 수치 안정화 소프트맥스 함수와 `pytest` 검증·주의사항을 수록

```python
import numpy as np


def stable_softmax(logits: list[float]) -> tuple[list[float], float]:
    """최댓값 차감(max-shift)으로 지수 오버플로를 방지한 소프트맥스 확률 분포를 계산한다."""
    x = np.asarray(logits, dtype=np.float64)
    shifted = x - np.max(x)
    exp_x = np.exp(shifted)
    probs = exp_x / np.sum(exp_x)
    return [round(float(p), 4) for p in probs], round(float(np.sum(probs)), 4)
```
- **맞춤형 주의사항(`## 주의할 점`)**: *"큰 입력값(예: 1000)에 곧바로 exp()를 취하면 inf 오버플로가 발생하므로 반드시 최댓값을 먼저 빼야 합니다."*

---

### 사례 2. 표(`Table`) 문단 개선 — 《Fluent Python》 2장 p.120 리스트 vs `deque` 메서드 비교표
- **대상 파일**: [README.md](file:///Users/coralstay/githubs/freeride/handcrafted-python/practice/flunt-python/02_시퀀스의_배열/154_역순_연산자는_16장에서_설명한다/README.md)
- **개선 전 (기계적 스텁)**: 표의 행·열 개수만 세거나 빈 셀만 반환하던 `summarize_table()` 스텁
- **개선 후 (도서 맥락 맞춤형 구현)**: 원서 p.120의 `list`와 `collections.deque` 특별 메서드(`s.__getitem__(p)`, `s.index(e)`, `s.insert(p, e)`, `s.__iter__()`) 비교표를 `dict(zip(headers, row))` 레코드 구조로 변환·집계하는 코드 및 열 길이 정합성 주의사항으로 전환

```python
def query_book_reference_table() -> tuple[list[str], str, int]:
    """원문 표 데이터를 딕셔너리 레코드 리스트로 변환하고 첫 행 대표 키값과 유효 셀 개수를 집계한다."""
    headers = ['메서드', '리스트', '덱', '설명']
    rows = [
        ["'s.__getitem__(p)'", '•', '•', "'s[p]': p 위치의 항목을 가져온다."],
        ["'s.index(e)'", '•', '', '처음 e가 나타난 위치를 반환한다.'],
        ["'s.insert(p, e)'", '•', '', 'p 위치의 항목 앞에 e 요소를 추가한다.'],
        ["'s.__iter__()'", '•', '•', '반복자를 가져온다.'],
    ]
    records = [dict(zip(headers, row)) for row in rows]
    filled_cells = sum(1 for rec in records for val in rec.values() if val.strip())
    return headers, records[0]['메서드'], filled_cells
```

---

### 사례 3. 알고리즘·자료구조 본문 개선 — 《쓰면서 익히는 알고리즘과 자료구조》 1장 p.14 이진 탐색
- **대상 파일**: [README.md](file:///Users/coralstay/githubs/freeride/handcrafted-python/practice/쓰면서-익히는-알고리즘과-자료구조/01_본문_실습/025_Ideas_문제_풀이_접근_방법/README.md)
- **개선 전 (기계적 스텁)**: 본문 키워드 문자열 길이만 확인하던 `review_paragraph_concepts()` 스텁
- **개선 후 (도서 맥락 맞춤형 구현)**: 원문 문단(*"정렬된 배열이라면 이진 탐색을 진행할 수도 있다"*)의 풀이 접근법에 맞추어 `bisect_left` 기반 $O(\log N)$ 탐색과 미존재 원소(`999 -> -1`) 경계 조건 테스트를 구현

```python
from bisect import bisect_left


def binary_search_index(sorted_nums: list[int], target: int) -> int:
    """정렬된 배열에서 이진 검색으로 target의 인덱스를 O(log N)에 탐색한다."""
    idx = bisect_left(sorted_nums, target)
    if idx < len(sorted_nums) and sorted_nums[idx] == target:
        return idx
    return -1
```
- **맞춤형 주의사항(`## 주의할 점`)**: *"bisect_left는 원소가 없을 때도 삽입 위치 인덱스를 반환하므로 반드시 경계 검사(idx < len)와 값 일치 여부를 함께 확인해야 합니다."*

---

### 사례 4. 통계 가설검정·데이터 분석 개선 — 《빅데이터분석기사 실기 파이썬》 p.201 & 《ADP 필기》 p.28
- **대상 파일**:
  - [README.md](file:///Users/coralstay/githubs/freeride/handcrafted-python/practice/빅데이터분석기사-실기-파이썬/02_통계적_가설_검정_기법_실습/011_두_독립표본의_평균_중앙값_차이_검정/README.md) (비모수 순위 검정 `scipy.stats.friedmanchisquare`)
  - [README.md](file:///Users/coralstay/githubs/freeride/handcrafted-python/practice/ADP-필기-데이터-분석-전문가/01_본문_실습/160_정의와_특징/README.md) (범주형 분할표 독립성 검정 `scipy.stats.chi2_contingency`)
- **개선 후 핵심 특징**: `scipy.stats`의 실제 검정 통계량·자유도(`dof`)·유의수준($p < 0.05$) 판정을 코드로 직접 계산하며, 기대빈도 5 미만 셀 비율에 따른 피셔 정확검정(`fisher_exact`) 전환 기준 및 비모수 순위 검정의 검정력 특성을 `## 주의할 점`에 명시

---

### 사례 5. LLM 엔지니어링 개선 — 《LLM을 활용한 실전 AI 애플리케이션 개발》 RAG 검색 & INT8 양자화
- **대상 파일**:
  - [README.md](file:///Users/coralstay/githubs/freeride/handcrafted-python/practice/LLM을-활용한-실전-AI-애플리케이션-개발/01_본문_실습/001_LLM의_기본부터_모델_학습_임베딩_벡터_데이터베이스로_만드는_R/README.md) (`retrieve_rag_context`: L2 정규화 내적 기반 코사인 유사도 Top-1 검색)
  - [README.md](file:///Users/coralstay/githubs/freeride/handcrafted-python/practice/LLM을-활용한-실전-AI-애플리케이션-개발/05_단일_GPU_효율적으로_활용하기_179/002_모델_가볍게_만들기/README.md) (`absmax_int8_quantize`: FP32 가중치의 대칭 Absmax `INT8[-127, 127]` 양자화 및 복원 오차 검증)
- **개선 후 핵심 특징**: 외부 API 키나 GPU 없이도 로컬 CPU에서 결정론적으로 실행되는 `numpy` 기반 벡터 검색·양자화 핵심 수식 구현과 이상치 채널(Outlier feature)에 의한 스케일 왜곡 주의사항을 함께 제공

---

## 4. 무결성 게이트(`hc validate` · 실행 대조 · `hc audit` · `pytest`) 최종 통과 요약

파이프라인 코어 모듈(`vlm_pipeline.py`, `ingest.py`, `loader.py` 등) 및 테스트 스위트는 일절 변경하지 않고 오직 도서 데이터(`content_data/`)와 실습 패키지(`practice/`) 정합성만으로 전 게이트 무결성을 달성했습니다.

| 검증 게이트 | 실행 명령 / 방식 | 검사 대상 | 최종 결과 |
|:---|:---|:---|:---|
| **스키마·구문 검증** | `.venv/bin/hc validate` | 15권 전체 `content_data` (`18,179`문항) | **총 항목 18,179개 · 위반 `0건`** (PASS) |
| **전 문항 실행·출력 대조** | 인프로세스/샌드박스 전수 실행 대조 | `18,179`개 `target_code` vs `expected_output`/`cases` | **실행 실패 `0건` · 출력 불일치 `0건`** (PASS) |
| **프론트매터 정규화** | `.venv/bin/hc frontmatter` | `practice/` 내 전체 `.py`·`.md` (`91,229`개 파일) | **`@file`/`@path`/`@book` 배너 100% 정규화** (PASS) |
| **전수 패키지·린트 감사** | `.venv/bin/hc audit` & `ruff check practice/` | 15권 `practice/` 패키지 (필수 파일·구문·`ruff`·미추적 항목) | **데이터 오류 `0` · 누락 `0` · 구문 오류 `0` · 린트 경고 `0` · 데이터 외 항목 `0`** ([audit_report.txt](file:///Users/coralstay/githubs/freeride/handcrafted-python/audit_report.txt)) |
| **시나리오 회귀 테스트** | `.venv/bin/pytest -q scripts/tests/test_scenarios.py` | 파이프라인 E2E 13대 시나리오 스위트 | **`6 passed` (실패 `0건`)** |
