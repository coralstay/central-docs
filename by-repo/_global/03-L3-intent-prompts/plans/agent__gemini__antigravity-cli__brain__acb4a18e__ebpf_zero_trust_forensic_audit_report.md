# eBPF-WireToCode-Tracer 제로트러스트(Zero-Trust) 실커널 & 코드 전수 감사 보고서

> [!IMPORTANT]
> **최종 감사 판정 (2026-12-09 Round 4 최종 재검증 완료): `PASS`**
> - **2026-11-12 초기 감사 당시 판정**: `FAIL` (`CRITICAL-1 ~ CRITICAL-4`, `HIGH-5` 및 테스트 착시 4종 적발 — 아래 §1~§2 보존 기록 참조)
> - **2026-12-09 최종 실커널 재검증 판정**: `ebpf` 구현 세션(`step 5097`)의 최종 보완 3건을 포함하여 **커널 eBPF C 코어 6개 모듈(`54`개 BPF 프로그램: 정적 커널 훅 `48`개 부착 + 동적/스킵 `6`개, 전 모듈 `<= 320B` 스택), 데몬 `.eh_frame` 언와인드 안전 Uprobe(`S1`), 소켓 역할 분리(`P7`), 20-스레드 뮤텍스 핸드오프(`S3`, `64`-슬롯 링), REST UID 격리(`P6`), 스트립 커스텀 바이너리 역어셈블리(Gate 1), macOS 콜드 스타트 `< 500ms` SLA(Gate 2: `75.04ms`), 원격 커스텀 C++ 바이너리 3회 연속 라이브 추적(Gate 3: `3/3 rc=0`), 전체 회귀 게이트(`all-100 --live` `100/100`), `D·A·B·C` 4계층 테스트 피라미드 전 항목 `PASS` 확정.**
> - *(보존 주의)* 아래 §1~§2의 코드 줄 번호 링크는 **2026-11-12 초기 적발 시점 스냅샷** 기준이며, 이후 단일 파일 [tracer_kernel.c](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_kernel.c)(당시 2,555줄 → 현재 34줄 모듈 래퍼) 분할 및 [tracer_agent.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py)(당시 2,695줄 → 현재 4,553줄) 확장으로 줄 번호가 이동했습니다. 항목별 해결 매핑은 §4를 참조하십시오.

---

## 1. 왜 기존 테스트 스위트는 모두 `PASS`라고 보고했는가?

구현 세션의 테스트들이 위 결함들을 잡아내지 못한 구조적 원인은 다음 4가지입니다.

| 테스트 파일 | 테스트가 놓친 구조적 맹점(Masking Pattern) |
| :--- | :--- |
| [test_all_command_scenarios.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/test_all_command_scenarios.py#L621-L643) | `test_scen_111`이 `./krayctl verify all-100` 호출 시 **`--live` 플래그를 누락**하여 커널 실행 없이 텍스트 목록(`CATALOG SPECIFICATION ONLY (NOT EXECUTED)`)만 출력하고 성공 처리함. |
| [host_ops.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/host_ops.py#L345-L398) | `./krayctl run-all`(`make vmtest`) 파이프라인에 `verify all-100 --live` 및 `tracer_agent.py --mode live` 실행 단계가 아예 포함되어 있지 않음. |
| [test_live_packets.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/test_live_packets.py#L710-L727) | `sudo -n ./tracer_daemon` 실행이 실패하거나 수집 이벤트가 0건이면 예외를 발생시키는 대신 **조용히 C 시뮬레이터(`run_c_harness_wire_to_code_pipeline`) 결과로 폴백**하여 `[PASS]`를 반환함. |
| [kernel_sim_harness.c](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kernel_sim_harness.c#L8-L9) | 모든 Python 단위 테스트는 단일 파일 [tracer_kernel.c](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_kernel.c) 시뮬레이터만 로드하며, 실제 VM 데몬이 링크하는 모듈형 [progs/*.bpf.c](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/progs/Makefile#L19)나 라이브 JSON 스트림을 검증하지 않음. |

---

## 2. 핵심 결함 상세 및 실커널 재현 증거

### [CRITICAL-1] Linux VM에서 `tracer_agent.py --mode live` 실행 시 100% 결정론적 크래시 (`ZeroDivisionError`)

- **실커널 재현 (`ebpf-vm`)**: 일반 계정 및 `sudo` 루트 권한 모두에서 동일하게 즉시 비정상 종료(`exit code 1`)됩니다.
  ```text
  $ ssh ebpf-vm sudo python3 ebpf-wire-to-code-tracer/tracer_agent.py --mode live
  Traceback (most recent call last):
    File ".../tracer_agent.py", line 2695, in <module>
      main()
    File ".../tracer_agent.py", line 2643, in main
      diag = run_tracer_pipeline(...)
    File ".../tracer_agent.py", line 1875, in run_tracer_pipeline
      "pct_of_rtt": round(((l2_in_ms + l2_out_ms) / total_rtt_ms) * 100.0, 2),
  ZeroDivisionError: float division by zero
  ```
- **원인 규명**:
  1. **라이브 어태치 레이스로 인한 0 이벤트 수집**: [run_c_harness_wire_to_code_pipeline](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L952-L964)이 `tracer_daemon` 기동 후 `time.sleep(1.5)`만 대기한 뒤 단 1회의 HTTP 요청만 전송합니다. `ebpf-vm`에서 47개 BPF 프로그램 BTF 로드 + 42개 훅 어태치 + 네이티브 XDP 실패 후 Generic XDP 폴백 + ELF 심볼 해석 완료 전에 요청이 먼저 지나가 `events == []` → `total_rtt_ms = 0.0`이 됩니다(추가로 [L988](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L988)의 `except Exception: pass`가 모든 예외를 은폐함).
  2. **0 나눗셈 가드 누락**: 바로 위 [tracer_agent.py#L1837](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L1837)에는 `if total_rtt_ms > 0 else 0.0` 가드를 넣어놓고, 정작 7계층 진단 딕셔너리([L1875](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L1875), [L1893](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L1893), [L1908](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L1908), [L1926](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L1926), [L1939](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L1939), [L1961](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L1961), [L1981](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L1981))에서는 무방비로 `total_rtt_ms`로 나눕니다.

---

### [CRITICAL-2] 라이브 이벤트를 주입해도 병목 함수를 엉뚱한 `.so`로 허위 지목 + 가짜 하드코딩 텔레메트리 출력

macOS 호스트에서 `python3 tracer_agent.py --mode live`를 실행하면([L999-L1030](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L999-L1030) 원격 `krayctl trace -j` 경유) 크래시는 피하지만, **실제 45.029ms 병목인 `mock_server`의 `execute_storage_query`(`0x403200`)를 `libcrypto_mock.so+0x538`로 완전히 오진**합니다.

```text
Scope Filter: Layer=ALL | Proto=ALL | RingBuf Drops=0 | Primary: libcrypto_mock.so+0x538
[L7     ] L7_COMPUTE_UNIT_ALU          | Total:  45.029 ms (96.19%) | Status: BOTTLENECK
```

산출된 라이브 JSON을 포렌식 대조한 결과 **6가지 데이터 변조/손상 버그**가 동시에 발생하고 있습니다.

1. **가짜 심볼 오프셋 하드코딩 & 무조건적 `.so` 심볼 덮어쓰기**:
   - [correlate_and_symbolicate_sim_events](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L809-L830)는 `target_pid == 0`일 때 타깃 프로세스가 아닌 파이썬 자신의 `/proc/self/maps`를 읽으며, `symbol_table`에 시뮬레이터 전용 가짜 오프셋(`0x1100`, `0x1180`, `0x1240`, `0x1320`)만 하드코딩해 두었습니다.
   - 실제 `ebpf-vm`의 `execute_storage_query` 런타임 주소 `0x403200`(`rel_offset = 0x3200`)이 테이블에 없자 [resolve_runtime_ip](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L671-L677)가 `module="mock_server", stripped=True`를 반환하고, 이어서 [run_tracer_pipeline](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L1700)의 `sym_name = stripped_sym_key if fn_hop["stripped"] else ...` 코드가 `stripped=True`인 모든 함수를 로컬 macOS Mach-O PLT 스텁 오프셋(`libcrypto_mock.so+0x538`)으로 강제 덮어씁니다.
2. **C++ 소스 코드 추출기의 주석 오매칭**:
   - [extract_cpp_source_evidence](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L555-L558)가 `if symbol_name in line and "(" in line:`이라는 단순 문자열 매칭을 사용하여 실제 함수 정의([mock_server.cpp#L113](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/mock_server.cpp#L113))가 아니라 **파일 상단 주석 7번 줄**([mock_server.cpp#L7](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/mock_server.cpp#L7))과 `#include` 헤더 블록을 `"source_code_evidence"`로 출력합니다.
3. **48비트 `req_id` 상위 16비트 절삭**:
   - [tracer_agent.py#L1627](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L1627)에서 `int(req_id_int) & 0xFFFFFFFF`로 마스킹하여 커널이 발행한 48비트 `req_id`(예: `0xe11e1c0d9830`)의 상위 16비트를 잘라버립니다.
4. **가짜 PID(`10420`/`10425`) 하드코딩 및 소켓 메모리 복사를 디스크 Block I/O로 오분류**:
   - [tracer_agent.py#L1610-L1611](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L1610-L1611)이 `--pid 0`일 때 `effective_pid = 10420`을 고정합니다. 그 결과 [L1668-L1671](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L1668-L1671)에서 실제 커널 TID(`345334`) != `10420`이 되어 소켓 수신 복사(`skb_copy_datagram_iter`, `0.002ms`)가 `sys_in_ms = 0.0`으로 빠지고 `storage_block_io_ms = 0.002`로 허위 기록됩니다. 또한 타임라인 홉 절반은 가짜 TID `10420`/`10425`, L7 홉만 실제 TID `345335`로 뒤섞입니다.
5. **실제 RingBuf 드롭 및 패킷 드롭 플래그 무시**:
   - [tracer_agent.py#L1856](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L1856)이 `final_drop_count = int(simulate_drops)`만 대입하여 실제 커널 이벤트의 `ev.drop_count`, `FLAG_SKB_DROP`, `FLAG_TCP_RETRANSMIT`을 전량 무시합니다.
6. **진단 매트릭스 주요 필드 상수 하드코딩**:
   - [tracer_agent.py#L1877-L2025](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L1877-L2025)에서 `src_port: 54322`, `rx_pkt_bytes: 184`, `tx_pkt_bytes: 256`, `prev_cpu_id: 0`, `target_cpu_id: 2`, `cpu_migrated: True`, `page_faults: 0`, `root_cause` 설명문이 실측 이벤트와 무관하게 상수로 고정되어 있습니다.

---

### [CRITICAL-3] `ebpf-vm` 실커널 100개 시나리오 전수 실행 결과: **11개 시나리오 실시간 실패 (89 PASS / 11 FAIL)**

조기 종료(`return 1`) 없이 [catalog_100.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/catalog_100.py)의 1~100번 시나리오 전체를 `ebpf-vm` 커널에서 전수 실행한 결과, **정확히 11개 시나리오가 실패**했습니다.

| 실패 시나리오 ID | 실패 원인 분류 | 실커널 실패 로그 및 코드 위치 |
| :--- | :--- | :--- |
| **#005, #013, #014, #039** (4건) | L4 이벤트 캡(`-c 5` / `-c 6`) 조기 종료 | `inet_sock_set_state` 훅이 TCP 3-way 핸드셰이크만으로 5개 L4 상태 전이 이벤트를 먼저 방출하여 [catalog_100.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/catalog_100.py#L55) (#5 [L55](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/catalog_100.py#L55), #13 [L132](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/catalog_100.py#L132), #14 [L141](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/catalog_100.py#L141), #39 [L375](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/catalog_100.py#L375))의 `-c 5`/`-c 6` 한도에 걸려 응답 송신(`L4:TCP_TRANSMIT`, 7번째 이벤트) 도달 전에 데몬이 종료됨. |
| **#032, #034, #036, #041, #051, #052, #053** (7건) | `test_progs` 출력 규격 불일치 | [test_progs.c](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/test_progs.c#L352-L369)를 `#1/7 l2_xdp: OK` / `Summary: 7/7 PASSED` 형식으로 변경해 놓고, [remote_target.py#L612](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/remote_target.py#L612)는 `"0/" not in res.stdout`을 검사하고 [catalog_100.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/catalog_100.py#L313-L510)는 구버전 문자열(`"[PASS] L2 NIC"`, `"ALL KERNEL BPF SELFTESTS PASSED"`)을 요구하여 커널 셀프테스트 시나리오 7건 전원이 실패함. |

- **추가 시나리오 실행기 결함**:
  - **단독 실행 오프셋 불일치**: 배치 실행기([remote_target.py#L533-L537](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/remote_target.py#L533-L537))는 `nm`으로 오프셋을 재계산해 우회하지만, 사용자가 직접 `./krayctl verify 54 --live`를 실행하면 [verify_scenarios.py#L56-L57](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/verify_scenarios.py#L56-L57)이 하드코딩된 `-o 0x3180`(실제 `execute_storage_query` 오프셋은 `0x3200`)을 그대로 전달합니다. 또한 [_resolve_elf_hex_offset](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/remote_target.py#L472-L487)은 ELF 섹션 헤더(`st_value - sh_addr + sh_offset`) 대신 단순 `val -= 0x400000` 뺄셈만 수행하여 PIE/64KB 정렬 공유 라이브러리에서 깨질 위험이 있습니다.
  - **`--live` 무시 시뮬레이션 실행**: [verify_scenarios.py#L65-L67](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/verify_scenarios.py#L65-L67)의 `kind == "agent"`(#11, #91~#95)는 `--live` 플래그를 전달해도 항상 `--mode simulate`로만 실행됩니다.

---

### [CRITICAL-4] 실제 커널 eBPF 텔레메트리 스트림에서 확인된 5가지 측정/상관관계 결함

`ebpf-vm`에서 `tracer_daemon -p 8080 -i lo -j`로 캡처한 124개 실제 커널 이벤트를 정밀 분석하여 적발한 커널/데몬 버그입니다.

1. **Acceptor 스레드 유령(Ghost) `req_id` 오염 (Context Bleed)**:
   - [kretprobe__tcp_sendmsg](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/progs/tracer_l5_syscall.bpf.c#L434-L435)는 응답을 송신한 워커 스레드(`worker_tid`)의 `active_ctx_map`만 삭제하고, 최초 `tcp_recvmsg`를 수행했던 `acceptor_tid`의 `active_ctx_map`을 정리하지 않습니다.
   - 실측 로그에서 요청 #1(`0xe11e1c0d9830`)이 완전히 종료된 지 300ms 뒤 요청 #2가 들어올 때, `acceptor_tid`(`344951`)가 깨어나면서 **이미 끝난 요청 #1의 `req_id`를 달고 유령 `L6:PRE_COMPUTE` 이벤트를 방출**했습니다.
2. **`net_dev_xmit`의 타임스탬프 덮어쓰기로 인한 `sk_sndbuf` 블로킹 지연 소멸**:
   - [net_dev_xmit](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/progs/tracer_l2_xdp.bpf.c#L330-L333)이 `tcp_sendmsg` 호출 스택 내부에서 동기적으로 실행되며 `tctx->last_stage_ts = now`를 덮어씁니다.
   - 직후 반환되는 [kretprobe__tcp_sendmsg](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/progs/tracer_l5_syscall.bpf.c#L412-L414)는 `tcp_sendmsg` 진입 시점이 아니라 마지막 패킷 전송 시점과의 차이(`now_ret - now_xmit`, 약 79µs)만 계산하여, Slow Consumer로 인해 수십 ms 동안 `sk_stream_wait_memory()`에서 블로킹된 시간이 사라집니다.
3. **Egress 인과 순서 역전으로 인한 [RequestCorrelator.ingest](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L412-L413) 조기 마감 & JSON Hex 파싱 크래시**:
   - 커널은 `net_dev_queue`(`OSI_L2_DATALINK`, `is_ret=0`) → `net_dev_xmit`(`OSI_L2_DATALINK`, `is_ret=1`) → `kretprobe__tcp_sendmsg`(`LAYER_USER_EXIT`) 순으로 이벤트를 내보냅니다. 코릴레이터가 첫 `net_dev_queue` 도착 즉시 트레이스를 마감(`_finalize_request`)하여 후속 Qdisc 지연과 `tcp_sendmsg` 반환 이벤트가 분리/유실됩니다.
   - 또한 [_coerce_event](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L370-L376)는 `int(ev.get("req_id", 0))`를 호출하므로 `tracer_daemon -j`가 출력하는 `"0xe11e..."` 문자열 dict를 직접 주입하면 `ValueError`가 발생합니다.
4. **L2 계층 IPv6/비-TCP 패킷 전면 누락 및 루프백 L2 지연시간 항상 `0`**:
   - [tracer_l2_xdp.bpf.c](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/progs/tracer_l2_xdp.bpf.c#L41-L58) 및 [L182-L188](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/progs/tracer_l2_xdp.bpf.c#L182-L188)이 `0x0800`(IPv4) + `IPPROTO_TCP`가 아니면 즉시 종료하여 IPv6, UDP, ARP, ICMP 패킷의 L2 가시성이 전무합니다. 또한 루프백(`-i lo`) 캡처 시 요청당 단일 L2 이벤트(`duration_ns: 0`)만 기록됩니다.
5. **`payload_bytes`에 L3+L4 헤더 크기(+52B) 과다 합산**:
   - [daemon_formatter.h](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/daemon/daemon_formatter.h#L157-L163) 및 [L183](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/daemon/daemon_formatter.h#L183)이 `iph.tot_len`(`158B` = 20B IP + 32B TCP + 106B HTTP)을 `"payload_bytes"` 및 `[HTTP Req: 158 B]`로 표기하여 실제 HTTP 페이로드(`106B`)보다 52바이트 부풀려 출력합니다.

---

### [HIGH-5] 3중 빌드 Split-Brain 및 작동하지 않는 CLI / TUI / MCP 기능

1. **3중 빌드 Split-Brain 및 컴파일 경고**:
   - *(2026-11-12 스냅샷)* 루트 [Makefile](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/Makefile#L45-L65)은 단일 파일 [tracer_kernel.c](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_kernel.c)(당시 2,555줄; 현재 34줄 모듈 `#include` 래퍼로 통합됨)로 `tracer_kernel_bpf.o`를 빌드하며(`daemon/*.h` 헤더 변경 시 `tracer_daemon` 재빌드 의존성도 누락됨), 컴파일 시 구 `tracer_kernel.c` L2358-L2485 구간에서 `-Waddress-of-packed-member` 경고 4건과 [tracer_daemon.c](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_daemon.c#L6) `-Wcomment` 경고가 발생했습니다.
   - 반면 [remote_target.py#L65-L85](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/remote_target.py#L65-L85)(`krayctl build`)는 모듈형 [progs/*.bpf.c](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/progs/Makefile#L19)를 `bpftool gen object`로 묶어 `tracer_kernel_bpf.o`를 덮어씁니다. 어느 경로로 빌드했는지에 따라 커널에 로드되는 바이너리가 달라집니다.
2. **죽은 CLI 플래그 (`--ui web`, `--serve rest`, `--ui-port`)**:
   - [tracer_agent.py#L2616-L2691](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L2616-L2691)에서 `--ui web`과 `--serve rest` 옵션을 받아놓고 [start_background_rest_server](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L2478)를 한 번도 호출하지 않은 채 콘솔 표만 찍고 즉시 종료합니다.
3. **가짜 TUI 메뉴 & 시뮬레이터 고정 MCP 게이트웨이**:
   - [run_interactive_tui](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L2597-L2603)의 메뉴 `5`(패치 전후 비교)와 `6`(오버플로 시뮬레이션)은 하드코딩된 고정 문장만 출력하며, 메뉴 `7`(HTML 내보내기)은 실제 파일 쓰기 없이 완료 메시지만 출력합니다.
   - [MCPGatewayServer.capture_trace](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L2216-L2230)는 `mode="live"`, `pid`, `iface` 인자를 전달하지 않아 MCP 클라이언트가 호출할 때 언제나 시뮬레이터 모드로만 동작합니다.


---

## 3. [2026-11-22 ~ 2026-12-08 업데이트] Round 1~3 재검증 및 4계층 테스트 피라미드(`D·A·B·C`) 최종 실측 요약

> [!IMPORTANT]
> **최종 감사 상태 갱신 (2026-12-08)**: 위 초기 감사의 `CRITICAL-1 ~ HIGH-5` 및 Round 1~3 레드팀 결함(`P1~P8`, `S1~S3`)에 대해 **커널 eBPF C 코어 6개 모듈(`<= 320B` 스택), 데몬 `.eh_frame` 언와인드 안전 Uprobe, 소켓 역할 분리(`P7`), 20-스레드 뮤텍스 핸드오프(`S3`), REST UID 격리(`P6`), 그리고 `D·A·B·C` 실전 테스트 피라미드 전 계층(10,000패킷 JIT 퍼징 217ns/pkt, `netns+veth+tc netem` 실재전송 37건, 무수정 OpenSSL `libcrypto.so.3` 1,124/1,124 대칭 포착, 관측 오버헤드 `+2.7%` & 3,700B 정답지 오차 0B)은 모두 `PASS` 확정**되었습니다.
> 현재 남은 마감 항목은 유저스페이스 [tracer_agent.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py)의 **3건**(① `extract_stripped_disassembly`의 `self.lib_path` 하드코딩, ② macOS `TEST-11` `POST /api/v1/traces < 500ms` 10회 중 8회 통과 스폰 지터, ③ macOS 원격 `--mode live` 직렬 SSH `6.0s`/`35.0s` 타임아웃)뿐입니다.

- **전체 실험 데이터 및 테스트 피라미드 상세 보존 본문**: [04_zero_trust_redteam_and_test_pyramid_report.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/experiment_archives/04_zero_trust_redteam_and_test_pyramid_report.md)
- **실행 스크립트 원본 보존 경로**: [scratch/](file:///Users/coralstay/.gemini/antigravity-cli/brain/acb4a18e-9233-4ccc-8397-1d48a31f7df9/scratch) (`full_reverify_round3.py`, `master_experiment_validity_audit.py`, `macos_exp_sla_and_p8c_breakdown.py`, `p4_agent_fair_recheck.py`, `pyramid_abcd_suite.py`, `check_openssl_l7.py`, `final_round4_live_reverify.py`, `gate4_only_reverify.py`, `finish_all100_and_abab.py`)

---

## 4. [2026-12-09 최종 업데이트] Round 4 (`ebpf` `step 5097`) 독립 실커널 재검증 및 초기 결함 완결 매핑

### 4.1 최종 잔여 3건(Gate 1~3) 및 전체 회귀 게이트(Gate 4) 독립 재실행 실측치

| 검증 게이트 | 검증 내용 및 조건 | 실측 결과 | 판정 |
| :--- | :--- | :--- | :---: |
| **SHA-256 동기화 & 무수정 보존** | macOS 호스트 ↔ `ebpf-vm` 핵심 소스 7종 SHA-256 일치 및 검증 전후 `git status`/`git diff` 해시 불변 확인 | `all_matched = True (7/7)`, `repo_untouched_bit_exact = True` (`c1a448f5...`) | **PASS** |
| **Gate 1 (Bug 1)** | `strip --strip-all` 커스텀 C++ 바이너리(`/tmp/v_r4_strip`, 포트 `19471`, `--uprobe-offset 0x9d0`) 로컬 Linux VM & 원격 `macOS → ebpf-vm` 양방향 `--mode live` 실행 | 두 경로 모두 `rc = 0`, 서버 생존(`server_alive = True`), `stripped_assembly_evidence` 키 `["v_r4_strip+0x9d0"]` (`libcrypto_mock.so` 혼입 `0`건), 추출 명령어 12줄(`4009d0: stp x29, x30, [sp, #-48]!` 등) 실제 `objdump -d`와 정확 일치 | **PASS** |
| **Gate 2 (Bug 2)** | macOS 디스크 캐시(`/tmp/kray_cache_uid*`) 완전 삭제 후 신규 서브프로세스에서 `POST /api/v1/traces` 10회 연속 교차 호출(`baseline` / `fast` / `overflow`) + `test_11` 콜드 서브프로세스 5회 연속 실행 | [test_verification_suite.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/test_verification_suite.py#L984)의 `< 500.0ms` 기준 완화 없음 확인. 콜드 1회차 **`75.04 ms`**, 10회 최대 **`75.04 ms` (`10/10 < 500ms`)**, `overflow` 직후 `GET /` SVG 오버플로 배너 정상 렌더링(`overflow_html_ok = True`), `test_11` `5/5 rc=0` | **PASS** |
| **Gate 3 (Bug 3)** | SSH `ControlMaster` 소켓 삭제 상태에서 `macOS → ebpf-vm` 원격 커스텀 C++ 바이너리(`/tmp/v_r4_custom`, 포트 `19481`) `--mode live` 3회 연속 실행 | 1회차(콜드 SSH) `24.54s`, 2회차 `20.51s`, 3회차 `26.60s` — **`3/3 rc = 0`**, 타깃 서버 무중단 생존(`True`), 원격 ELF 심볼 **`custom_order_engine`** 3회 모두 정확 해석 | **PASS** |
| **Gate 4 (전체 회귀)** | macOS & `ebpf-vm` 6개 BPF 모듈 `-Wall -Werror -Wframe-larger-than=320` 컴파일 및 전 스위트 순차 실행 | macOS: BPF `6/6`, `test_verification_suite` `24/24`(`11.38s`), `test_failure_conditions` `8/8`(`2.72s`), `test_live_packets` `23/23`(`1.17s`), `unittest` `68/68`(`264.49s`)<br>`ebpf-vm`: 라이브 BTF BPF `6/6`, `test_progs all` `7/7`(`24.54s`, `Attached: 48 hooks, Deferred: 6 dynamic hooks`), `test_live_packets` `23/23`(`16.93s`), `test_failure_conditions` `8/8`(`10.75s`), `test_verification_suite` `24/24`(`36.59s`), `unittest` `68/68`(`173.98s`), `krayctl verify all-100 --live` **`100/100`(`705.22s`)**.<br>잔류 프로세스 `0`, 방화벽 DROP 규칙 `0/0`, `ROOT_DIR/mcp_*` 잔류 파일 `0` | **PASS** |

### 4.2 워밍업 편향을 제거한 교차(`ABABAB`) 관측 오버헤드 재측정 및 물리적 해석

기존 `2026-12-08` 실험([04_zero_trust_redteam_and_test_pyramid_report.md](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/references/experiment_archives/04_zero_trust_redteam_and_test_pyramid_report.md#L50-L53))에서 `OFF×3` 직후 `ON×3` 블록 순서로 실행해 발생했던 워밍업 착시(`Tracer ON` RPS가 `+18.29%` 높게 측정된 역설)를 교정하기 위해, **무대기(`0-sleep`) 순수 C 소켓 서버(`bench_handler`)** 를 대상으로 워밍업 300요청 폐기 후 **`OFF_1 → ON_1 → OFF_2 → ON_2 → OFF_3 → ON_3`**(각 300요청, 동시성 10, `ON` 구간은 48개 커널 훅 + `lo` XDP + `bench_handler` Uprobe 활성) 교차 실험을 수행했습니다.

- **순수 커널+Uprobe 요청당 중앙값(`p50`) 절대 비용**:
  - `Tracer OFF` 중앙값 `p50 = 0.247 ms` (`p95 = 3.868 ms`) vs `Tracer ON` 중앙값 `p50 = 0.504 ms` (`p95 = 4.141 ms`)
  - 아무 연산 대기(`usleep`)가 없는 초경량 로컬 루프백 TCP 연결+HTTP 왕복+종료 트랜잭션(`247 µs`) 기준, **48개 커널 훅 + XDP + 유저 공간 Uprobe 진입/복귀 트랩 2회의 순수 절대 관측 비용은 요청당 약 `+0.257 ms`(`~257 µs`)** 입니다(`~1.3 ms` 작업 부하 서버에서는 상대 오버헤드 `+2.7%` 수준으로 수렴).
- **단기 마이크로 배치(`N=300`, 총 `30~65ms`)에서 총 벽시계 기반 `RPS` 지표의 통계적 한계**:
  - `300`개 초단기 요청은 전체 실행 시간이 `29~67ms`에 불과하여 Python `ThreadPoolExecutor(10)` GIL 경합·단일 `p99` 꼬리 지연(`12.08ms`) 1~2건에 의해 `N / wall_time` RPS가 `4,496 ~ 10,403 RPS` 사이로 크게 출렁입니다(예: `OFF_3`는 `p50 = 0.219ms`로 전 라운드 중 가장 빨랐음에도 `p99 = 12.08ms` 스파이크 때문에 배치 RPS는 `4,738.1`로 기록됨). 따라서 단기 배치에서는 배치 벽시계 `RPS` 대신 **요청별 지연 분포 중앙값(`p50`/`p95`) 또는 수 초 이상의 정적 부하(`wrk`/C 클라이언트) 처리량**을 판정 지표로 사용해야 합니다.

### 4.3 초기 감사 결함(`CRITICAL-1 ~ HIGH-5`) 최종 해결 대조표

| 초기 결함 ID (§2) | 핵심 해결 메커니즘 (현재 코드 기준) | 최종 상태 |
| :--- | :--- | :---: |
| **`CRITICAL-1`** (`--mode live` 0 나눗셈 크래시 & 어태치 레이스) | [tracer_daemon.c](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_daemon.c#L561)에서 모든 커널 훅·XDP·Uprobe 부착 완료 후 마지막에 `/sys/fs/bpf/kray_runtime_config_map` 핀 생성 + [tracer_agent.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L1988-L2003) 핀 폴링 대기 + 0 이벤트 시 명시적 Fail-Closed(`RuntimeError`) 및 전 레이어 `total_rtt_ms > 0` 가드 적용 | **해결 완료** |
| **`CRITICAL-2`** (`libcrypto_mock.so` 오진, 주석 오매칭, 48비트 `req_id` 절삭, 상수 하드코딩) | 원격/로컬 실측 `/proc/<PID>/maps` + ELF `.text` `STT_FUNC` 심볼 테이블(`readelf -SW/-sW`, `nm -C/-D`), 주석 제외 DWARF `addr2line` 추출([tracer_agent.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L767-L875)), 64비트 전체 `req_id` 보존([L2848](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L2848)), 실제 커널 이벤트 기반 바이트/CPU/드랍 집계 및 타깃별 역어셈블리([L877-L1007](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L877-L1007))로 교체 | **해결 완료** |
| **`CRITICAL-3`** (`all-100 --live` 11건 실패 & `--mode simulate` 고정) | TCP 상태 전이 캡 분리, [test_progs.c](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/test_progs.c#L353-L372) 출력 정합화, ELF 섹션 베이스(`st_value - sh_addr + sh_offset`) 오프셋 계산([remote_target.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/remote_target.py#L646-L677)), [verify_scenarios.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray/verify_scenarios.py#L67-L70) `--live` 시 `--mode live` 강제 전환으로 `100/100 PASS` | **해결 완료** |
| **`CRITICAL-4`** (Acceptor 유령 `req_id`, `send_enter_ts` 덮어쓰기, Egress 조기 마감, IPv6/UDP L2 누락, 헤더 `+52B` 과산) | `origin_tid` 동시 정리, 전용 `send_enter_ts` 필드([kray_common.h](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/progs/kray_common.h#L243)), Egress 유예 윈도우(`grace_window_ns`), IPv4/IPv6/VLAN/QinQ/UDP/ICMP/ARP L2 파서 확장, L3/L4 헤더 차감 순수 페이로드 계산 적용 | **해결 완료** |
| **`HIGH-5`** (3중 빌드 Split-Brain 및 미연결 `--serve rest` / TUI / MCP) | [tracer_kernel.c](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_kernel.c)를 `progs/*.bpf.c` 단일 소스(`#include`) 래퍼로 통합, [tracer_agent.py](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_agent.py#L4485-L4548)에서 `--serve rest`/`--serve mcp`/`--ui web`/`--ui tui` 전 기능 실제 연결 | **해결 완료** |
