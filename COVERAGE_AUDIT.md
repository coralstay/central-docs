# 🛡️ 완전성 검증 & 누락 감사 리포트 (`COVERAGE_AUDIT`)

- **검증 일시**: `2026-12-10 16:30:12`
- **종합 판정**: **⚠️ WARN (1건 확인 필요)**
- **Claude 세션 보존 정책**: 미설정 (Claude 기본 30일 자동 삭제 — 단, Append-only 병합으로 아카이브 영구 보존 활성)

## 1. 단조 증가 불변식 (Monotonicity Guard)

| 지표 | 이전 스냅샷 | 현재 스냅샷 | 변화 | 판정 |
| :--- | ---: | ---: | ---: | :---: |
| 총 수집 파일 | 9,374 | 9,374 | +0 | ✅ |
| 핵심 결정·메모리·규칙·플랜 | 413 | 413 | +0 | ✅ |
| 영구 보존 프롬프트 (Append-only) | 5,106 | 5,107 | +1 | ✅ |
| 이전 아카이브에서 영구 승계된 프롬프트 | - | 120 | - | ✅ |
| 영구 보존 L4 세션 실행 궤적 (Append-only) | - | 61개 세션 (57,890 스텝) | - | ✅ |
| 저장소 Git 커밋 이력 (수동+AI) | - | 1,085 (24개 저장소) | - | ✅ |

## 2. 워크스페이스 문서 커버리지 감사

- **의도적 제외 (시크릿/차단 파일)**: `759개` (보안·저작권 불변식 유지)
- **의도적 제외 (노이즈·서적 실습·local 디렉터리 진입 차단)**: `78개` 폴더
- **미분류/잠재 누락 문서 (`.md/.adoc/.rst/.org`)**: **6855건**

## 3. 공개 대비 다계층 민감정보 · 법적위험 정화 감사 (Public Redaction Summary)

- **총 정화·치환 건수**: **50,157건** *(원본 파일은 무수정 보존, 수집본·프롬프트에만 적용)*

| 필터 카테고리 | 치환 건수 |
| :--- | ---: |
| `API_SECRET` | 7 |
| `BEARER_JWT` | 1 |
| `GDRIVE_PRIVATE_URL` | 15 |
| `GENERIC_KEY_ASSIGN` | 37 |
| `HARDWARE_MAC` | 122 |
| `LEGACY_ACCOUNT_HANDLE` | 722 |
| `LOCAL_HOST_USER` | 45,369 |
| `LOCAL_VM_UUID` | 45 |
| `PII_CERT_NO` | 29 |
| `PII_EMAIL` | 1,969 |
| `PII_PHONE` | 2 |
| `PRIVATE_IPV4` | 1,299 |
| `PRIVATE_KEY` | 3 |
| `PROFANITY` | 27 |
| `TARGET_OR_PAST_ORG` | 441 |
| `THIRD_PARTY_REAL_NAME` | 61 |
| `URL_BASIC_AUTH` | 8 |

## ⚠️ 경고 목록

- 미분류 문서 파일 6855건 발견 (확인 필요)

### 미분류 문서 상세 (상위 50건)

- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/Contributing.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/Errata.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/README.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-boot/chapter05/CHAPTER05.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-boot/chapter06/CHAPTER06-JOOQ.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-boot/chapter07/CHAPTER07.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-boot/chapter08/CHAPTER08.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-boot/chapter09-mongo/CHAPTER09-MONGO.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-boot/chapter09/CHAPTER09.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-boot/chapter10-mongo/CHAPTER10-MONGO.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-boot/chapter10-r2dbc/CHAPTER10.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-boot/chapter13-reactive/CHAPTER13-REACTIVE.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-boot/chapter13/CHAPTER13.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-boot/chapter14/CHAPTER14.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-boot/chapter16/CHAPTER16.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-boot/chapter17-kafka/CHAPTER17-KAFKA-BOOT.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-boot/chapter18/CHAPTER18-BOOT.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-boot/chapter19-ai/CHAPTER19-AI.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-boot/chapter19-graphql/CHAPTER19-GRAPHQL-BOOT.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-boot/chapter19-kotlin/CHAPTER19-KOTLIN-BOOT.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-boot/chapter19-modulith/CHAPTER19-MODULITH.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-classic/chapter05/CHAPTER05.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-classic/chapter06-jooq/CHAPTER06-JOOQ.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-classic/chapter06/CHAPTER06.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-classic/chapter07/CHAPTER07.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-classic/chapter08/CHAPTER08.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-classic/chapter09-mongo/CHAPTER09-MONGO.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-classic/chapter09/CHAPTER09.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-classic/chapter10-mongo/CHAPTER10-MONGO.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-classic/chapter10-r2dbc/CHAPTER10.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-classic/chapter11/CHAPTER11.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-classic/chapter13-fct/CHAPTER13-FCT.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-classic/chapter13/CHAPTER13.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-classic/chapter14/CHAPTER14.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-classic/chapter16/CHAPTER16.adoc`
- `githubs/freeride/.opensource/Pro-Spring-7/main-e34aba3cda43/pro-spring-7-classic/chapter18/CHAPTER18.adoc`
- `githubs/freeride/.opensource/bpftrace/v0.22.1/man/adoc/bpftrace.adoc`
- `githubs/freeride/.opensource/cpython/v3.12.13/Doc/README.rst`
- `githubs/freeride/.opensource/cpython/v3.12.13/Doc/about.rst`
- `githubs/freeride/.opensource/cpython/v3.12.13/Doc/bugs.rst`
- `githubs/freeride/.opensource/cpython/v3.12.13/Doc/c-api/abstract.rst`
- `githubs/freeride/.opensource/cpython/v3.12.13/Doc/c-api/allocation.rst`
- `githubs/freeride/.opensource/cpython/v3.12.13/Doc/c-api/apiabiversion.rst`
- `githubs/freeride/.opensource/cpython/v3.12.13/Doc/c-api/arg.rst`
- `githubs/freeride/.opensource/cpython/v3.12.13/Doc/c-api/bool.rst`
- `githubs/freeride/.opensource/cpython/v3.12.13/Doc/c-api/buffer.rst`
- `githubs/freeride/.opensource/cpython/v3.12.13/Doc/c-api/bytearray.rst`
- `githubs/freeride/.opensource/cpython/v3.12.13/Doc/c-api/bytes.rst`
- `githubs/freeride/.opensource/cpython/v3.12.13/Doc/c-api/call.rst`
- `githubs/freeride/.opensource/cpython/v3.12.13/Doc/c-api/capsule.rst`
