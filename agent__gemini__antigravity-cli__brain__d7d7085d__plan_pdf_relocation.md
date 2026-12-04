# 구현 계획: `contents/` 바로 아래 놓인 PDF를 도서 디렉토리로 옮기기

> [!IMPORTANT]
> 아직 아무것도 구현하지 않았습니다. 아래 계획을 확인해 주시면 그대로 진행합니다.

## 목표
`<프로젝트>/contents/<파일명>.pdf` → `<프로젝트>/contents/<파일명>/<파일명>.pdf`

`doctree pull`이 새로 받는 PDF에 적용하는 규칙(b안)과 같은 규칙을, **이미 받아 둔 PDF**에도 CLI로 적용합니다.

## 만들 위치: `doctree` CLI 새 하위 명령

```
doctree organize <프로젝트>            # 기본: 미리보기만 (파일 변경 없음)
doctree organize <프로젝트> --apply    # 실제로 옮김
```

| 파일 | 변경 |
|---|---|
| `src/doctree/drive_sync/workspace_sync_engine.py` | `plan_contents_relocation()`, `apply_contents_relocation()` 추가 |
| `src/doctree/doctree_cli/command_dispatcher.py` | `organize` 하위 명령, 도움말 |
| `tests/drive_sync/test_workspace_sync_engine.py` | 단위·CLI 테스트 |
| `README.md` | 명령 설명 한 줄 |

## 동작 규칙
1. **대상**: `contents/` **바로 아래** 있는 `*.pdf`만 옮깁니다. 하위 디렉토리, PDF가 아닌 파일, `content_data/`, `practice/`는 건드리지 않습니다.
2. **디렉토리 이름**: PDF 파일명에서 확장자를 뺀 이름입니다. `pull`과 같은 규칙이고 슬러그 변환은 없습니다.
3. **충돌**: `contents/<파일명>/<파일명>.pdf`가 이미 있으면 그 파일은 건너뛰고 충돌로 보고합니다. 덮어쓰지 않습니다.
4. **옮기는 방식**: 같은 파일 시스템 안에서 `rename`으로 옮깁니다. 복사 후 삭제를 하지 않으므로 중간 상태가 남지 않습니다.
5. **해시 캐시**: `--apply` 뒤에 `snapshots/.local_contents_cache.json`을 다시 스캔해서 `doctree sync` 결과가 바로 맞게 합니다.
6. **출력 예시 (미리보기)**:
   ```
   📦 handcrafted-python: 옮길 PDF 13개 · 충돌 0개
   - contents/파이썬-머신러닝-완벽가이드.pdf ➔ contents/파이썬-머신러닝-완벽가이드/파이썬-머신러닝-완벽가이드.pdf
   ...
   (미리보기입니다. 실제로 옮기려면 --apply)
   ```

## 테스트
- 미리보기 모드에서는 파일이 하나도 바뀌지 않는지 확인
- `--apply` 후 경로·내용(SHA-256)이 그대로이고 캐시가 갱신되는지 확인
- 충돌이 나면 기존 파일을 보존하는지 확인
- 하위 디렉토리 PDF, PDF가 아닌 파일, 다른 디렉토리를 건드리지 않는지 확인
- 잘못된 프로젝트 경로(`../` 등)를 차단하는지 확인

## 실행 순서 (승인 후)
1. 구현과 테스트를 작성하고 전체 테스트와 ruff 검사를 통과시킵니다.
2. `doctree organize handcrafted-python`으로 **미리보기 결과만** 보여드립니다.
3. 실제 이동(`--apply`)은 미리보기를 보신 뒤 지시하실 때만 실행합니다.

## 결정이 필요한 것
1. **명령 이름**: `organize`로 할까요? (다른 후보: `relocate`, `pull --fix-layout`)
2. **scaffold 검사 연동**: `doctree scaffold handcrafted --check`도 `contents/` 바로 아래 PDF를 레이아웃 위반으로 실패 처리할까요? 아니면 `organize`만 알려주게 할까요?
3. **적용 범위**: 이번에 handcrafted-python만 처리할까요, 워크스페이스의 다른 handcrafted 프로젝트도 미리보기를 같이 보여드릴까요?
