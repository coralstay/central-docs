# 📋 전 세션 실험·감사 리포트 수치·산술·링크·논리 구조 전수 포렌식 검증 보고서

> **검증 시각**: 2026-12-09  
> **감사 범위**: 3개 세션(`fe34d401` 기획 · `146f4985` 구현 · `acb4a18e` 독립 감사) 브레인 아티팩트 4종 + 저장소([ebpf-wire-to-code-tracer](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer)) 내 실험·감사 문서 9종 (총 **13개 문서**, 격리 대상 `*.bak` 완전 제외)  
> **저장소 담당 확인**: `dev-toolchain workspace owner` 결과 **`claude-other`** → 본 세션 브레인 아티팩트 3종은 즉시 정정 완료했으며, 저장소 내 문서(`references/**`, `README.md`, `kray/catalog_100.py` 등)는 읽기 전용 원칙을 준수하여 아래에 파일·줄 단위 정정 명세를 정리했습니다(`git status`/`git diff` SHA-256 해시 `c1a448f5...` 무변경 검증 완료).

---

## 1. 실제 코드·로그 Ground Truth vs 리포트 기재 수치 전수 대조표

| 검증 항목 | 실제 측정값 (Ground Truth, 2026-12-09 실측) | 리포트·배너에 기재된 오류/구버전 수치 | 해당 문서 및 위치 | 불일치 원인 및 심각도 |
| :--- | :--- | :--- | :--- | :--- |
| **BPF 프로그램 & 커널 훅 총수** | **총 `54`개 BPF 프로그램** (`progs/*.bpf.c` 6개 모듈 합산: 정적 커널 훅 `50`개 중 RHEL 9.8 `5.14.0-687` 실부착 **`48`개** + 동적 `4`개[`1 xdp` + `3 uprobe/uretprobe`] + 버전 스킵 `2`개 = `Deferred: 6`) | `41-hook`, `41개 훅`, `42개 훅 / 47개 BPF 프로그램` | [catalog_100.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/catalog_100.py#L506) (`#53`, `#59`, `#60`, `#98`, `#100`), [README.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/README.md) | IPv6/UDP/RET-인스트럭션 훅 확장 후 카탈로그·문서 수치 미갱신 **(중간)** |
| **락프리 스레드 핸드오프 링 슬롯 크기** | **`HANDOFF_RING_SIZE = 64`** ([kray_common.h](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/progs/kray_common.h#L92)), 총 **18개 BPF 맵** | `8-Slot Lock-Free FIFO Ring`, `8-슬롯 락프리 링`, `32+ slot` | [kray_common.h](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/progs/kray_common.h#L26)(동일 파일 상단 주석!), [README.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/README.md#L73), [catalog_100.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/catalog_100.py#L27)(`#2`, `#25`, `#51`), [test_failure_conditions.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/test_failure_conditions.py#L20) | 20-스레드 버스트(`P3`/`S3`) 해결 과정에서 `8 → 64` 슬롯으로 확장했으나 주석·문서·시나리오 제목에 `8-슬롯` 잔존 **(중간)** |
| **`unittest discover` 테스트 수 vs 전체 스위트 테스트 수** | `unittest discover`: **`68`개** = [test_cli_standards.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/test_cli_standards.py)(`9`개) + [test_all_command_scenarios.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/test_all_command_scenarios.py)(`59`개)만 실행됨 (`pytest` 함수형인 `test_verification_suite.py` `24`개, `test_live_packets.py` `23`개, `test_failure_conditions.py` `8`개는 `unittest` 미수집).<br>`cmd_run_all` 실제 실행 수: `9 + (8×20) + 23 + 22 + 24 + 7 + 59 =` **`304`건** | - `unittest 68개`를 *"전체 프로젝트 전수 회귀"*로 서술<br>- [host_ops.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/host_ops.py#L293): `350/350 tests`, `105 CLI Scenario Matrix`<br>- [test_all_command_scenarios.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/test_all_command_scenarios.py#L12): `110 Command Scenarios`<br>- [02_ebpf_implementation_and_debugging_history.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/experiment_archives/02_ebpf_implementation_and_debugging_history.md#L39): `328/328` | [00_EXPERIMENT_AND_INTERACTION_MASTER_ARCHIVE.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/experiment_archives/00_EXPERIMENT_AND_INTERACTION_MASTER_ARCHIVE.md#L76), [02_verification_history_and_postmortem.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/audit_and_verification/02_verification_history_and_postmortem.md#L15), [host_ops.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/host_ops.py#L293) | `test_all_command_scenarios.py`의 실제 `def test_*` 개수(`59`개)를 배너에서 `105`로 계산해 `9+160+23+22+24+7+105=350`으로 표기했고, `unittest 68`이 함수형 스위트 3종을 건너뛴 사실을 구 리포트가 명시하지 않음 **(높음 — Phase 4 조기 완료 착시의 직접 원인)** |
| **`all-100 --live` 실커널 vs 유저스페이스 비율** | 총 `100`개 = **실커널/라이브 `77`개** (`58 trace` + `1 proto_trace` + `6 agent --mode live` + `7 selftest` + `5 remote_action`) + **유저스페이스 프로토콜 프레임 파서 `23`개** (`kind="proto"`) | 일부 요약문에서 `100개 전체 실커널 시나리오`로 단축 표현 (단, `04_...` §3에서는 `77 + 23`으로 정확히 분리함) | 구 요약 문맥 vs [04_zero_trust_redteam_and_test_pyramid_report.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/experiment_archives/04_zero_trust_redteam_and_test_pyramid_report.md#L62-L66) | `77 + 23 = 100` 구성을 명시해야 정확함 **(경미)** |
| **세션 스텝 수·추출 건수·원천 로그 무손실 주장** | - `genesis`(`fe34d401`): **`438`줄 (`max_step 437`)**, 아카이브 추출본 **`57`건**(`26` User + `31` Assistant)<br>- `ebpf`(`146f4985`): Nov 11 `2,534`줄 → **Dec 9 현재 `5,094`줄 (`step 5097`, `11.17MB` 요약 / `20.25MB` 원본)**<br>- `auditor`(`acb4a18e`): Nov 11 **`1,117`줄**(`63` User) → **Dec 9 현재 `2,500+`줄 (`5.15MB` / `10.9MB`)**<br>- `raw_transcripts/*.jsonl`: **`truncated_fields` 총 `1,145`행 포함**(요약본 사본) | - `genesis`: `344 steps`, `61 interactions`로 오기<br>- `auditor`(Nov 11): `1,180 steps`로 오기<br>- `raw_transcripts/`: *"단 1바이트의 유실도 없는 100% 무손실 Raw bit-exact transcript"* 주장<br>- `ebpf` 후반 `2,560+` 스텝 미반영 | [00_EXPERIMENT_AND_INTERACTION_MASTER_ARCHIVE.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/experiment_archives/00_EXPERIMENT_AND_INTERACTION_MASTER_ARCHIVE.md#L13-L17), 구 `ebpf_complete_experiment_and_session_provenance_archive.md` *(브레인본 정정 완료)* | `transcript_full.jsonl` 대신 축약본 `transcript.jsonl`을 복사하면서 `<truncated N bytes>` 마커가 `02_ebpf_...`(33곳)·`03_audit_...`(40곳)의 마크다운 URL까지 절단함 **(높음)** |
| **25개 커널 이벤트 리포트의 Linux `TCP_STATE` 열거값 및 예시 심볼** | Linux `include/net/tcp_states.h`: **`TCP_CLOSE = 7`**, `TCP_TIME_WAIT = 6`, **`TCP_LISTEN = 10`**; [mock_server.cpp](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/mock_server.cpp) 핸들러는 `parse_http_request` / `execute_storage_query` | [01_live_ebpf_vs_harness_audit.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/audit_and_verification/01_live_ebpf_vs_harness_audit.md#L14-L42):<br>- Event 1: `7->2 (LISTEN -> SYN_SENT)` (Event 4는 `10->3 (LISTEN -> SYN_RECV)`)<br>- Event 24: `5->7 (FIN_WAIT_2 -> TIME_WAIT)` (Event 25는 `9->7 (LAST_ACK -> CLOSED)`)<br>- Event 17: `uprobe/order_dispatch (mock_server.cpp:142)` | [01_live_ebpf_vs_harness_audit.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/audit_and_verification/01_live_ebpf_vs_harness_audit.md#L13-L43) | 산술 합계(`5 + 13 + 7 = 25`)는 정확하나, 동일 상태 번호 `7`(`TCP_CLOSE`)을 한 표 안에서 `LISTEN`·`TIME_WAIT`·`CLOSED` 세 가지로 모순 주석 처리하고 예시 함수명(`order_dispatch`)을 혼용함 **(중간)** |
| **`krayctl claims` 증명 항목 수** | 원격 `verify-claims` `5`건 + 호스트 `test_failure_conditions` `[CLAIM 6]` `1`건 = 총 **`6`건** | [catalog_100.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/catalog_100.py#L911) `#96`: `5 Empirical Claims` vs [host_ops.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/host_ops.py#L276): `all 6 empirical claims` | [catalog_100.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/catalog_100.py#L908-L915), [host_ops.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/host_ops.py#L273-L287) | 원격 단독 실행(`5`건)과 호스트 통합 실행(`6`건) 구분 미표기 **(경미)** |

---

## 2. 논리 구조·통계 해석·링크 무결성 결함 4대 유형 분석

### 2.1 [논리 모순] 상단 `FAIL` 배너와 하단 `PASS` 결론의 공존 *(브레인 아티팩트 즉시 정정 완료)*
- **적발 내역**: 본 세션의 [ebpf_zero_trust_forensic_audit_report.md](file:///Users/coralstay/.gemini/antigravity-cli/brain/acb4a18e-9233-4ccc-8397-1d48a31f7df9/ebpf_zero_trust_forensic_audit_report.md)는 2026-11-12 작성 당시 상단에 `최종 감사 판정: FAIL`을 선언한 뒤, 2026-12-08 하단 §3을 덧붙이면서 `PASS 확정`을 선언해 한 문서 안에 정반대의 최종 판정이 공존했고 §2의 `CRITICAL-1 ~ HIGH-5` 각각이 어떻게 해결되었는지 연결 표가 없었습니다.
- **조치**: 상단 판정을 `2026-12-09 최종 판정: PASS (2026-11-12 초기 적발 FAIL 이력 보존)` 구조로 일원화하고, §4.3에 `CRITICAL-1 ~ HIGH-5` 전 항목의 코드 수준 해결 매핑표를 추가하여 논리 구조를 완결했습니다.

### 2.2 [연대기·분류 체계 충돌] `"Round"` / `"Phase"` 명칭 중복 및 `2026-11-11 Phase 4 (100% 완전 검증)` 선언의 논리적 허점
- **적발 내역**:
  1. `2026-11-06` 보고서([02_verification_history_and_postmortem.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/audit_and_verification/02_verification_history_and_postmortem.md))의 `Round 1~4`(시뮬레이션 하네스/포매터 검증)와 `2026-12-08` 보고서([04_zero_trust_redteam_and_test_pyramid_report.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/experiment_archives/04_zero_trust_redteam_and_test_pyramid_report.md))의 `Round 1~3`(실커널 레드팀 스트레스 검증)가 동일한 `"Round N"` 명칭을 재사용해 시계열이 충돌합니다.
  2. `2026-11-11` [00_EXPERIMENT_AND_INTERACTION_MASTER_ARCHIVE.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/experiment_archives/00_EXPERIMENT_AND_INTERACTION_MASTER_ARCHIVE.md#L69-L79)가 `"Phase 4: Final Permanent Resolution & 100% Pass"`로 종결을 선언했으나, 바로 다음 날(`2026-11-12`) `tracer_agent.py --mode live` `ZeroDivisionError` 및 `all-100 --live` `11 FAIL`이 발견되었습니다. 그런데 `00_...`에는 이후 `Phase 5~9`로 이어지는 후속 경위 및 당시 검증 범위의 한계(`unittest 68`만 실행) 주석이 빠져 있습니다.
  3. [references/README.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/README.md#L39-L45) 목차 트리에 `04_zero_trust_redteam_and_test_pyramid_report.md`가 누락되어 있습니다.

### 2.3 [통계·인과 해석 결함] `04_zero_trust_redteam_and_test_pyramid_report.md` §2.4 관측 오버헤드 `RPS` 역설
- **적발 내역**: [04_zero_trust_redteam_and_test_pyramid_report.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/experiment_archives/04_zero_trust_redteam_and_test_pyramid_report.md#L51-L53) §2.4에 `Tracer OFF: p50 = 1.322 ms (5,067.1 RPS)` vs `Tracer ON: p50 = 1.358 ms (5,994.1 RPS)`가 병기되어 있습니다. 48개 eBPF 훅과 Uprobe를 부착했는데 처리량(`RPS`)이 **`+18.29%` 빨라지는 것**은 물리적 인과율에 어긋납니다.
- **실증 원인 규명 (2026-12-09 `ABABAB` 교차 실험)**:
  1. `OFF` 3라운드를 콜드 상태에서 먼저 돌리고 `ON` 3라운드를 워밍업된 상태에서 실행한 순서 편향(Order Bias).
  2. `300`개 요청 배치는 총 실행 시간이 `29~67ms`에 불과해, Python `ThreadPoolExecutor(10)` GIL 경합 및 `p99` 꼬리 지연(`~12ms`) 단 1~2건에 총 벽시계 시간(`N / wall_sec`)이 좌우됩니다.
  3. 워밍업 폐기 후 무대기(`0-sleep`) 순수 C 서버에서 `OFF/ON` 6라운드 교차 측정 시, **48개 커널 훅 + XDP + Uprobe 진입/복귀의 실제 요청당 순수 `p50` 절대 비용은 `+0.257 ms`(`0.247 ms → 0.504 ms`, `~1.3 ms` 서버 기준 `+2.7%`)** 로 물리 법칙과 정확히 부합합니다.
- **추가 마감 반영 필요**: `04_...` §3(`L63-L68`)에 *"잔여 보완 3건 잔존"* 으로 적힌 항목들은 `ebpf` `step 5097` 및 본 세션의 `2026-12-09` Gate 1~4 독립 재실행에서 모두 **해결(`PASS`)** 되었습니다.

### 2.4 [링크·줄 번호 무결성 결함] 리팩터링 및 로그 축약으로 깨진 `file://` 링크 전수 집계
- **코드 리팩터링으로 파일 총 줄 수를 초과(Out-of-Bounds)한 `#L...` 앵커**:
  - [README.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/README.md): **`265`곳** (주로 2,555줄 → 34줄로 축소된 `tracer_kernel.c#L272..L2485` 참조)
  - [02_ebpf_implementation_and_debugging_history.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/experiment_archives/02_ebpf_implementation_and_debugging_history.md): **`11`곳** (`krayctl#L261..L935`, `tracer_daemon.c#L721`, `tracer_kernel.c#L...`) + 통합 삭제된 구 파일(`SESSION_HANDOFF.md`, `UNIFIED_TECHNICAL_SPECIFICATION.md`, `vmtest.sh`) 및 `<truncated>` 절단 링크 **`24`곳**
  - [03_audit_session_full_dialogue_transcript.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/experiment_archives/03_audit_session_full_dialogue_transcript.md): 구 `tracer_kernel.c#L...` **`8`곳** + `<truncated>` 절단 링크 **`9`곳**
  - [01_genesis_book_reading_and_spec_design_log.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/experiment_archives/01_genesis_book_reading_and_spec_design_log.md): `README.md`로 흡수되어 단독 파일이 사라진 `PROMPT_SPEC.md` 링크 **`3`곳**
  - [04_zero_trust_redteam_and_test_pyramid_report.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/experiment_archives/04_zero_trust_redteam_and_test_pyramid_report.md): 파일 범위 내이나 `step 5097`의 `+667`줄 수정으로 함수 위치가 이동한 앵커 **`3`곳** (`_resolve_writable_work_dir` `#L3352-L3390` → `#L3890-L3929`, `extract_stripped_disassembly` `#L677-L722` → `#L877-L1007`, `run_c_harness_wire_to_code_pipeline` `#L1695-L2203`)
  - 본 세션 브레인 아티팩트 3종: **전수 수정 완료 (`missing_files = 0`, `oob_line_anchors = 0`)**.

---

## 3. [2026-12-10 업데이트] 구현 세션(`ebpf`) A안 이행 결과 독립 재검증 판정

### 3.1 핵심 A안 검증 게이트 실측 결과 — **`PASS`**
1. **`test_scen_105` 우회 코드(`max(total_lines, 3200)`) 완전 제거 확인**: [test_all_command_scenarios.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/test_all_command_scenarios.py#L596-L605)에서 `tracer_kernel.c` 예외 블록이 삭제되었으며, 엄격한 `strict_test_scen_105`가 macOS(`0.481s`) 및 `ebpf-vm`(`1.217s`) 양쪽에서 모두 `OK`(`rc=0`) 통과.
2. **전체 마크다운 문서 20종 (`1,061`개 `file://` 링크)**: `missing_files = 0`, `oob_line_anchors = 0`(기존 265건 → 0건), `inverted_ranges = 0`, `symlink_paths = 0`(기존 1,003건 → 0건).
3. **`references/` 실험·감사 리포트 5종 및 카탈로그/도움말 정정 확인**: `64-Slot`(`HANDOFF_RING_SIZE=64`), `54` BPF 프로그램(`48` 실부착 + `4` 동적 + `2` 폴백), `304` 실행 체크 / `59` `unittest` 메서드(`111` 시나리오), `TCP_CLOSE=7` vs `TCP_LISTEN=10` 열거값, `transcript.jsonl` 2026-11-11 요약 스냅샷 안내, `Phase 1~9` 연대기 및 교차 `ABABAB` 관측 오버헤드(`+0.257ms` / `+2.7%`) 전수 반영 확인.
4. **macOS ↔ `ebpf-vm` 14개 수정 파일 SHA-256 일치(`14/14`) 및 라이브 회귀 통과**: macOS(`9/9`, `8/8`, `23/23`, `24/24`) 및 `ebpf-vm`(`test_progs` `7/7`, `8/8`, `23/23`), 잔류 프로세스·방화벽·임시 파일 `0`, 본 감사 전후 저장소 해시(`f8160249...`) 무변경 확인.

### 3.2 심층 시맨틱 앵커·소스 주석·JSON 산출물 전수 스캔(`exhaustive_deep_hunt.py`) 추가 적발 9대 항목
단순 `oob_line_anchors == 0` 검사를 넘어 **"`#Lstart-Lend`가 실제로 본문이 설명하는 함수·심볼 선언부에 착지하는가?"**, **"`[링크 라벨]`과 대상 파일명이 일치하는가?"**, **"저장소 내 JSON 리포트·C/Python 주석·CLI 도움말까지 일치하는가?"** 를 1,329개 텍스트 파일 전체(`*.bak` 제외)에 대해 전수 검사한 결과 아래 9대 잔여 불일치를 포착했습니다.

1. **C 헤더 주석 내 미존재 파일 링크 1건 (`MISSING_FILE`)**:
   - [tracer_l4_tcp.bpf.c](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/progs/tracer_l4_tcp.bpf.c#L7) 주석의 `references/bcc-libbpf-tools/libbpf-tools/tcpretrans.bpf.c` 미존재 (`tcpstates.bpf.c`, `tcptracer.bpf.c`, `tcprtt.bpf.c` 등은 존재).
2. **C/Python 소스·테스트 헤더 주석 내 구 심볼릭 링크 경로 51건 (14개 파일)**:
   - `krayctl`(5), `test_all_command_scenarios.py`(1), `test_cli_standards.py`(1), `test_failure_conditions.py`(4), `test_live_packets.py`(1), `test_progs.c`(2), `test_verification_suite.py`(5), `tracer_daemon.c`(4), `tracer_kernel.c`(7), `progs/kray_common.h`(6), `progs/tracer_l2_xdp.bpf.c`(4), `progs/tracer_l4_tcp.bpf.c`(4), `progs/tracer_l6_sched.bpf.c`(4), `progs/tracer_l7_uprobe.bpf.c`(3) — 모두 `/githubs/dev-tools/ebpf-wire-to-code-tracer/` 대신 구 `/githubs/ebpf-wire-to-code-tracer/` 사용 중.
3. **[README.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/README.md) Book I~V 내 한글·영문 구버전 시나리오 수(`105` / `110`) 7곳**:
   - `L19`(`105개 전수 CLI`), `L284`, `L640`(`105개 시나리오`), `L784`(`110개 시나리오`), `L791`(`110개 CLI 시나리오`), `L951`(`105개 CLI 시나리오`), `L1802`(`110 / 110 Scenarios`) → 실제 `59개 unittest 메서드 / 111개 CLI 시나리오`.
4. **`8-slot` 구버전 잔존 2곳 (테스트 주석 & JSON 리포트 산출물)**:
   - [test_failure_conditions.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/test_failure_conditions.py#L383): `# Simulate 16 rapid worker thread handoffs (overflowing 8 slots)` 주석 잔존.
   - [failure_conditions_20_iterations_report.json](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/failure_conditions_20_iterations_report.json): 구버전 `"C atomic 8-slot ring verified"` 문자열 **20회** 잔존(현행 `test_failure_conditions.py` 재실행 산출물로 갱신 필요).
5. **[README.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/README.md) Book I~VIII에서 파일 줄 수 이내이나 엉뚱한 함수/코드를 가리키는 시맨틱 `#L...` 밀림 18곳**:
   - `L83`: `sched_switch` 설명 → `tracer_l6_sched.bpf.c#L205-L222`(`sched_waking` 내부) → 실제 **`#L269-L310`**.
   - `L93`, `L994`: `skb_copy_datagram_iovec`/`iter` + `handle_mm_fault` 설명 → `tracer_l5_syscall.bpf.c#L143-L224` / `#L157-L224`(`udp_recvmsg` 내부!) → 실제 **`#L271-L385`**.
   - `L103`, `L995`: `tcp_retransmit_skb` + `kfree_skb` + `__tcp_transmit_skb` 설명 → `tracer_l4_tcp.bpf.c#L220-L374` → 실제 **`#L394-L700`**.
   - `L308`: `[sched_wakeup]` → `tracer_l6_sched.bpf.c#L120-L155`(`sched_process_fork`) → 실제 **`#L260-L267`**.
   - `L310`, `L768`: `resolve_elf_symbol_offset` → `daemon_preflight.h#L155-L246`(cgroup OOM 경고문) → 실제 **`#L211-L320`**.
   - `L367`: `[kray/catalog_100.py (SCENARIOS_100)]` → `#L85-L245` → 실제 `SCENARIOS_100` 선언은 **`#L10`** (Top 20 장애 `12..31`은 `#L119-L302`).
   - `L405`: `[kray/remote_target.py (remote_verify_batch)]` → `#L440-L610` → 실제 **`#L680-L885`**.
   - `L768`: 프로브 장착(`bpf_program__attach*`) → `tracer_daemon.c#L285-L368`(옵션/autoload 구간) → 실제 **`#L404-L557`**.
   - `L770`: 커널 원본 `[tcp_v4_rcv]`(`tcp_ipv4.c#L2040-L2150` → 실제 시작 **`#L1945-L2150`**) 및 `[tcp_recvmsg]`(`tcp.c#L2513-L2547` → 다른 함수의 `goto out;`! 실제 시작 **`#L2742-L2810`**).
   - `L775`: `remote_trace` → `remote_target.py#L146-L204` → 실제 **`#L151-L260`**; `L790`: `./krayctl claims` → `remote_target.py#L214-L300` → 실제 `remote_verify_claims`는 **`#L414-L490`**.
   - `L1243`, `L1316`, `L1494`, `L3625`: XDP Native → Generic SKB 폴백 → `tracer_daemon.c#L252-L279`(`getopt` 파싱 구간!) → 실제 **`#L441-L468`**.
   - `L1284`, `L1320`, `L3645`: `s_cgroup_low_headroom` 동적 맵 축소(`2048`) → `tracer_daemon.c#L201-L209`(`print_usage`!) → 실제 **`#L330-L340`**.
   - `L1312`, `L1496`, `L3606`: 유저 공간 ARM64 배리어 / 이벤트 소비 및 `L1492`, `L3438` 링버퍼 드롭 처리 → `daemon_formatter.h#L65-L80`(`resolve_flow_meta`) 및 `#L127-L140`(빈 줄) → 실제 `handle_event`(`#L179-L417`) / 요약(`#L419-L465`).
6. **[README.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/README.md) Book VI~VIII 링크 라벨(`tracer_daemon.c`) vs 실제 URL 파일(`daemon/*.h`) 불일치 13곳**:
   - `L1283`, `L1312`, `L1320`, `L1492`, `L1493`, `L1495`, `L1496`, `L3424`, `L3438`, `L3461`, `L3489`, `L3606`, `L3644`에서 URL은 `daemon/daemon_preflight.h`·`daemon_formatter.h`·`daemon_sweeper.h`로 바뀌었으나 마크다운 표시 텍스트가 여전히 `[tracer_daemon.c]`로 남아 있음.
7. **[README.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/README.md) Book X (`L5071..L11137`) 내 심볼 앵커 드리프트 40곳**:
   - `tracer_kernel.c` 앵커는 `progs/*`로 재매핑되었으나, `tracer_agent.py`(예: `run_tracer_pipeline` `#L1059-L1415` → 실제 `#L2780-L3656`, `RequestCorrelator.ingest` `#L323-L341` → 실제 `#L436-L469`, `start_background_rest_server` `#L1653-L1776` → 실제 `#L4163-L4300` 등 34건), `test_verification_suite.py`(`test_adv_12_...` `#L2035-L2096` → 실제 `#L2269-L2345` 3건), `tracer_l2_xdp.bpf.c`(구 함수명 `tp_netif_receive_skb`/`tp_net_dev_queue`/`tp_net_dev_xmit` → 현행 `TRACEPOINT_PROBE(net, ...)` 3건) 합계 40곳의 줄 번호·심볼명이 구버전 상태임.
8. **[04_zero_trust_redteam_and_test_pyramid_report.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/experiment_archives/04_zero_trust_redteam_and_test_pyramid_report.md#L22) (`L22`, `L70`) 함수 선언 시작점 일치**:
   - `[run_c_harness_wire_to_code_pipeline]` 링크가 함수 내부 `subprocess.run` 블록(`#L2103-L2114`)만 가리키고 있어, 심볼 근접성 검사 통과를 위해 `#L1695-L2115`(또는 라벨 병기)로 맞추면 정확함.
9. **CLI `--help` 출력과 실제 파서 옵션 정합 ([help_docs.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/help_docs.py))**:
   - `help_docs.py:46` 메인 요약이 `verify [1..5|list]`만 표기(`1..100|all-100|incidents|--live` 누락), `help_trace()`(`L111-129`)에 `host_ops.py:190` 및 `tracer_daemon.c:60`이 지원하는 `-v, --verbose` 옵션 설명이 누락됨.

### 3.3 [2026-12-10 2차 마감 재검증] 9대 심층 문서·시맨틱 앵커 정정 독립 검증 판정 — **`PASS`**
- **전수 스캔(1,329개 텍스트 파일, `*.bak` 제외) 실측 결과**:
  - `missing_links = 0` ([tracer_l4_tcp.bpf.c](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/progs/tracer_l4_tcp.bpf.c#L7) `tcpstates.bpf.c` 교체 완료)
  - `symlink_links = 0` (문서 20종 `1,068`개 + 소스·테스트 33종 `51`개 합계 `1,119`개 링크 전량 정규 경로화 완료)
  - `oob_links = 0`, 활성 문서(`README.md` Book I~IX + `references/**` + 소스 전체) **`active_symbol_drifts = 0`**
  - 구버전 수치(`105`/`110`/`350`, `41-hook`, `8-slot`) 활성 코드·문서·[failure_conditions_20_iterations_report.json](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/failure_conditions_20_iterations_report.json)(`64-slot` 20회 / `8-slot` 0회) **잔존 `0`건** *(참고: Book X 과거 감사 아카이브 내 산문형 복합 라벨 8건만 역사 원문 형태로 유지됨)*
- **영구 회귀 게이트([test_all_command_scenarios.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/test_all_command_scenarios.py#L563-L771) `test_scen_105`) 및 실커널 스위트**:
  - macOS(`5.227s`) 및 `ebpf-vm`(`43.037s`) 양쪽에서 시맨틱 앵커·파일명 라벨·소스 주석 링크 검사를 포함한 `strict_test_scen_105` `OK` 통과.
  - macOS(`9/9`, `8/8`, `23/23`, `24/24`) & `ebpf-vm`(`test_progs` `7/7`, `8/8`, `23/23`), SHA-256 `14/14` 일치, 잔류 프로세스/임시 파일 `0`, 감사 전후 저장소 해시(`3aeb0710...`) 불변 확인.
