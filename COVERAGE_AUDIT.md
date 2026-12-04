# 🛡️ 완전성 검증 & 누락 감사 리포트 (`COVERAGE_AUDIT`)

- **검증 일시**: `2026-12-04 15:30:11`
- **종합 판정**: **⚠️ WARN (1건 확인 필요)**
- **Claude 세션 보존 정책**: 미설정 (Claude 기본 30일 자동 삭제 — 단, Append-only 병합으로 아카이브 영구 보존 활성)

## 1. 단조 증가 불변식 (Monotonicity Guard)

| 지표 | 이전 스냅샷 | 현재 스냅샷 | 변화 | 판정 |
| :--- | ---: | ---: | ---: | :---: |
| 총 수집 파일 | 1,838 | 1,838 | +0 | ✅ |
| 핵심 결정·메모리·규칙·플랜 | 411 | 411 | +0 | ✅ |
| 영구 보존 프롬프트 (Append-only) | 4,770 | 4,801 | +31 | ✅ |
| 이전 아카이브에서 영구 승계된 프롬프트 | - | 100 | - | ✅ |
| 저장소 Git 커밋 이력 (수동+AI) | - | 883 (22개 저장소) | - | ✅ |

## 2. 워크스페이스 문서 커버리지 감사

- **의도적 제외 (시크릿/차단 파일)**: `26개` (보안·저작권 불변식 유지)
- **의도적 제외 (노이즈·서적 실습·local 디렉터리 진입 차단)**: `62개` 폴더
- **미분류/잠재 누락 문서 (`.md/.adoc/.rst/.org`)**: **1건**

## 3. 공개 대비 다계층 민감정보 · 법적위험 정화 감사 (Public Redaction Summary)

- **총 정화·치환 건수**: **15,867건** *(원본 파일은 무수정 보존, 수집본·프롬프트에만 적용)*

| 필터 카테고리 | 치환 건수 |
| :--- | ---: |
| `GDRIVE_PRIVATE_URL` | 1 |
| `GENERIC_KEY_ASSIGN` | 4 |
| `HARDWARE_MAC` | 5 |
| `LEGACY_ACCOUNT_HANDLE` | 92 |
| `LOCAL_HOST_USER` | 15,493 |
| `LOCAL_VM_UUID` | 6 |
| `PII_CERT_NO` | 15 |
| `PII_EMAIL` | 101 |
| `PII_PHONE` | 1 |
| `PRIVATE_IPV4` | 24 |
| `PROFANITY` | 9 |
| `TARGET_OR_PAST_ORG` | 77 |
| `THIRD_PARTY_REAL_NAME` | 36 |
| `URL_BASIC_AUTH` | 3 |

## ⚠️ 경고 목록

- 미분류 문서 파일 1건 발견 (확인 필요)

### 미분류 문서 상세 (상위 50건)

- `githubs/upkeep/backlog/tasks/task-10 - 주석-4절-적용-scripts-7-·-runbook-소스-2-·-테스트-3-에-헤더-·-왜-동작-확인-한계-tests-를-lint-대상에-포함.md`
