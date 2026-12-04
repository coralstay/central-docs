# 계획: doctree 종속은 그대로 두고, cpp 자체 파이프라인은 handcrafted-python에 의도적으로 복제

> [!IMPORTANT]
> 확인 전에는 구현하지 않습니다. 수정 범위는 **handcrafted-python만**입니다.

## 1. 원칙
- **doctree 종속은 유지**: handcrafted-cpp가 doctree에 맡기는 일은 handcrafted-python도 똑같이 doctree에 맡깁니다. 이 부분은 복제하지 않습니다.
- **나머지는 복제**: handcrafted-cpp `scripts/`가 직접 하는 일은 handcrafted-python에 자체 사본으로 둡니다. 중복을 일부러 허용합니다.
  - 진입 스크립트 이름은 cpp와 똑같이 맞춥니다. 두 프로젝트에서 같은 명령을 쓰기 위해서입니다.
  - 실제 로직은 `scripts/handcrafted/` 모듈에 둡니다. 모듈화는 이 프로젝트 안에서만 합니다.

## 2. doctree에 그대로 맡기는 것 (복제 안 함)
| 기능 | doctree 명령 | handcrafted-cpp에서의 사용 |
|---|---|---|
| 6개 디렉토리·필수 파일 | `doctree scaffold handcrafted` | 같음 |
| PDF 가져오기 | `doctree pull <도서> handcrafted-python` | 같음 |
| PDF → 페이지 마크다운 | `doctree parse` | 같음 |
| `PITFALLS.md`·`.skeleton/` 보강, 4대 파일 검사 | `doctree practice <프로젝트>`, `--check` | cpp 실습 폴더의 PITFALLS·.skeleton이 이 명령으로 만들어짐 |
| 스니펫 | `doctree snippet` (`scripts/snippets.sh`) | 같음 |
| 초기화 | `scripts/reset.sh` (doctree scaffold 템플릿 그대로) | 같음 |

## 3. handcrafted-python에 복제하는 것 (cpp 이름 그대로)
| cpp 파일 | python 진입 파일 | 내부 모듈 (`scripts/handcrafted/`) | 파이썬에 맞게 바꾸는 점 |
|---|---|---|---|
| `_init_paths.py` | `_init_paths.py` | `paths.py` | — |
| `new_content.py` | `new_content.py` | `newbook.py` | 도서 경로 = PDF 파일명 |
| `validate_content_data.py` | `validate_content_data.py` | `schema.py`, `loader.py`, `catalog.py` | `--compile` → 파이썬 구문검사, `--run` 실행 결과와 예상 출력 대조 |
| `generate_content_0N.py` 등 도서별 생성기 | `generate.py <도서>\|--all` (도서별 파일 대신 하나) | `generator.py`, `render.py` | README·main.py·test.py 생성 |
| 도서별 생성기의 고유 기능 | (같은 생성기) | `generator.py` | ITEMS 선택 필드 `cases`(.in/.out), `problem`, `refs`, `source_files`, `extra_files` |
| `apply_file_frontmatter.py` | `apply_file_frontmatter.py` | `frontmatter.py` | `@book`은 하드코딩 대신 `BOOK` 메타데이터에서 읽음 |
| `sync_all.sh` | `sync_all.sh` | — | frontmatter → 목차 트리 검증 |
| `locate.py` / `locate.sh` | `locate.py` / `locate.sh` | `locate.py` | 트랙 하드코딩 대신 데이터에서 읽음 |
| `audit_and_verify_all.py` | `audit_and_verify_all.py` | `audit.py` | 컴파일 검사 → 구문검사 + 테스트 실행, `audit_report.txt` 저장 |
| `run.sh` / `test.sh` | `run.sh` / `test.sh` | `runner.py` | `python3 main.py` / `python3 test.py` |
| `build_all.sh` (전체 빌드) | `build_all.sh` | `runner.py` | 전체 `test.py` 실행 |
| `man.sh` (오프라인 매뉴얼) | `man.sh` | `docs.py` | `pydoc` 오프라인 문서 |
| `ocr_pdf.swift` | `ocr_pdf.swift` + `ocr.py` | `ingest.py` | 출력: `contents/<도서>/.ocr/page_NNNN.txt` |
| `generate_external_libs_index.py` | `generate_external_libs_index.py` | `extlibs.py` | practice 코드가 import하는 표준·외부 패키지 소스 위치 → `EXTERNAL_LIBRARIES.md` (`external_libs/` 디렉토리는 만들지 않음) |
| `help.sh` | `help.sh` | — | — |

**복제하지 않는 것**
- C++ 전용 도구: `cxx_wrapper.sh`, `linux_run.sh`
- 생성기 안에 들어 있는 C++ 도서 데이터
- `snippets.py`: cpp에서도 `snippets.sh`가 doctree를 먼저 호출하므로 doctree 쪽에 둡니다.

## 4. 전체 흐름
```mermaid
flowchart TD
    P["doctree pull"] --> O["ocr_pdf (선택)"]
    O --> N["new_content.py"] --> W["content_data ITEMS 작성"]
    W --> V["validate_content_data.py"] --> G["generate.py"]
    G --> D["doctree practice: PITFALLS · .skeleton"]
    D --> F["sync_all.sh: frontmatter + 목차"]
    F --> R["run.sh · test.sh · reset.sh"]
    R --> A["audit_and_verify_all.py · build_all.sh · locate · doctree snippet · extlibs"]
```

## 5. 이미 만든 초안에서 바꾸는 것
- `generator.py`가 PITFALLS.md와 `.skeleton/`을 직접 만들던 부분을 빼고, `doctree practice`에 맡깁니다.
- `reset.sh`를 doctree scaffold 템플릿으로 되돌립니다.
- `hc` 단일 CLI를 없애고, 3장의 cpp 이름 진입 파일로 바꿉니다.
- `runner.py`의 reset 기능은 삭제합니다 (doctree 템플릿이 담당).

## 6. 주의할 점
`doctree practice <프로젝트>`는 `content_data/<도서>/index.json`(`doctree parse` 결과)이 있는 도서에 대해 `practice/<도서>/<장>/<절>/` 실습도 만듭니다. 같은 도서에 `parse`와 `generate.py`를 둘 다 쓰면 `practice/<도서>/` 아래에 두 방식의 폴더가 섞일 수 있습니다. handcrafted-cpp도 같은 구조입니다.

## 7. 검증과 작업 순서
- `scripts/tests/`에 unittest를 둡니다. 임시 프로젝트에서 실제 `doctree practice`, `doctree practice --check`까지 포함해 전체 흐름을 실행합니다.
- 매번 ruff 검사와 `doctree scaffold handcrafted --check` 통과를 확인합니다.

| 순서 | 작업 |
|:---:|---|
| 1 | 초안 정리 (5장) + cpp 이름 진입 파일 |
| 2 | 생성기 선택 필드 5개 |
| 3 | `apply_file_frontmatter.py`, `sync_all.sh`, `audit_and_verify_all.py`, `build_all.sh` |
| 4 | `ocr_pdf.swift`/`ocr.py`, `man.sh` |
| 5 | `generate_external_libs_index.py` |
| 6 | 문서 갱신 (README, PROJECT_STRUCTURE, PRACTICE_GUIDE, help.sh) |
