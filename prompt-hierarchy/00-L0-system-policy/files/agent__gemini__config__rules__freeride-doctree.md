# freeride 워크스페이스 도구 및 category_tree.yaml 상시 강제 규칙 (doctree)

`~/githubs/freeride` 및 그 하위 트랙에서 디렉토리 생성·뼈대 초기화·도서 동기화/정리·OCR/VLM 전사·`content_data` 검증·`practice` 실습 생성·스니펫 관리·PDF/트랙 감사를 수행할 때는 일회성 스크립트를 새로 짜지 않고 `doctree` CLI(`~/githubs/bin/doctree`) 또는 `doctree` MCP 도구(`doctree_verify_category_tree`)를 사용한다.

- 도서와 코퍼스를 나누는 유일한 분류 기준은 `doctree/config/category_tree.yaml` 분류 그래프다.
- `~/githubs/freeride` 관련 응답을 작성하기 전에는 반드시 `doctree_verify_category_tree` MCP 도구 또는 `~/githubs/bin/doctree audit --tree --fast --strict`를 실행해 `category_tree.yaml` 분류 그래프 일치 여부를 확인하고, 매 응답 최상단에 실행된 결과 배너(`🔧 [doctree 툴콜링 완료] category_tree.yaml 분류 그래프 ...`)를 항상 명시적으로 출력한다.
- 관련 작업을 시작할 때 먼저 `doctree` 스킬(`SKILL.md`)을 읽어 표준 절차와 안전 수칙을 따른다.
- 세부 옵션이 확실하지 않으면 추측하지 말고 `doctree help <명령>`을 먼저 실행해 확인한다.
- `scaffold --reset`이나 `organize`처럼 파일을 이동·삭제하는 명령은 반드시 `--apply` 없이 미리보기(Dry-run) 결과를 먼저 확인한 뒤 반영한다.
