# eBPF-WireToCode-Tracer: 통합 아키텍처 명세서 및 마스터 프롬프트 (Single Source of Truth)

> [!IMPORTANT]
> **프로젝트의 존재 이유 (Core Raison d'être) 및 문서 활용 안내**
> - **존재 이유 (Why This Project Exists)**: **"오직 eBPF만을 사용하여 데이터가 입출력(Network/Storage I/O)을 통해 시스템에 들어온 순간부터 커널 네트워크 스택, 소켓 버퍼, 시스템콜/메모리 복사(Page Fault/Block I/O), 스레드 락(Futex) 및 CPU 스케줄러 런큐(Runqueue)를 거쳐 실제 연산장치(CPU Execution Core / ALU)에 들어가기 직전(Pre-Compute Gate)과 연산 후 출력으로 빠져나갈 때까지의 모든 계층에 대해 100% 가시성을 확보하고 검증한다."**
> - 본 문서는 이 핵심 철학을 중심으로, 레퍼런스 검증 근거, **Map-Driven 무재컴파일(Zero-Recompile) & BPF CO-RE 호환 커널 런타임**, **입출력~연산장치 진입 직전(Wire-to-PreCompute-to-Wire) 7대 계층 검증 엔진**, **MCP 서버(`--serve mcp`) 및 REST API(`--serve rest`) 서비스 게이트웨이**, **사람을 위한 대화형 인터페이스(웹 대시보드 & 터미널 TUI)**, **AI 에이전트 자율 진단/패치 검증 루프**, 그리고 **12대 자동 검증 기준**을 **단 하나의 파일로 통합한 마스터 명세서(Single Source of Truth)**입니다.
> - **사람(개발자·아키텍트·SRE)**: **Part 1 ~ Part 4**를 순서대로 읽으면 입출력부터 연산장치 진입 직전까지의 전 계층 검증 원리, 웹/TUI/REST/MCP 사용법, 커널 내부 설계 및 검증 방법을 한눈에 이해할 수 있습니다.
> - **AI 코딩 에이전트**: **Part 3(상세 기술 명세)**, **Part 4(검증 기준)**, **Part 5(통합 마스터 프롬프트)**를 그대로 참조하여 추측 없이 100% 동작하는 프로덕션 코드를 구현할 수 있습니다.

---

## 목차 (Table of Contents)

- **[PART 1. 프로젝트 개요 및 실제 사용 워크플로우 (Human & Agent Guide)](#part-1-프로젝트-개요-및-실제-사용-워크플로우-human--agent-guide)**
  - [1.1 프로젝트의 존재 이유: 입출력(I/O)부터 연산장치(CPU Core) 진입 직전까지 전 계층 가시성 확보](#11-프로젝트의-존재-이유-입출력io부터-연산장치cpu-core-진입-직전까지-전-계층-가시성-확보)
  - [1.2 멀티모달 인터페이스 아키텍처 (Web UI / TUI / REST API / MCP Server)](#12-멀티모달-인터페이스-아키텍처-web-ui--tui--rest-api--mcp-server)
  - [1.3 입출력(I/O) ↔ 연산장치 진입 직전(Pre-Compute) 7대 계층 전수 검증 매트릭스](#13-입출력io--연산장치-진입-직전pre-compute-7대-계층-전수-검증-매트릭스)
  - [1.4 유저의 실제 사용 흐름 (3-Step Workflow)](#14-유저의-실제-사용-흐름-3-step-workflow)
  - [1.5 AI 에이전트의 자율 진단 및 패치 검증 루프 (MCP & Closed-Loop Workflow)](#15-ai-에이전트의-자율-진단-및-패치-검증-루프-mcp--closed-loop-workflow)
- **[PART 2. 레퍼런스 교차 검증 및 런타임 아키텍처 고도화 내역 (Engineering Rationale)](#part-2-레퍼런스-교차-검증-및-런타임-아키텍처-고도화-내역-engineering-rationale)**
  - [2.1 핵심 레퍼런스 문헌, 타겟 머신 및 커널 소스 매핑](#21-핵심-레퍼런스-문헌-타겟-머신-및-커널-소스-매핑)
  - [2.2 초기 프롬프트 원문 보존 (Original Baseline Prompt)](#22-초기-프롬프트-원문-보존-original-baseline-prompt)
  - [2.3 기존 프롬프트의 10대 기술적 단절(Gap) 및 차세대 런타임 해법](#23-기존-프롬프트의-10대-기술적-단절gap-및-차세대-런타임-해법)
  - [2.4 차세대 런타임 아키텍처 비교: 문자열 치환 재컴파일 vs Map-Driven + BPF CO-RE](#24-차세대-런타임-아키텍처-비교-문자열-치환-재컴파일-vs-map-driven--bpf-co-re)
  - [2.5 엔드투엔드 시스템 & 서비스 런타임 아키텍처 다이어그램](#25-엔드투엔드-시스템--서비스-런타임-아키텍처-다이어그램)
- **[PART 3. 컴포넌트별 상세 기술 명세서 (Component-Level Technical Blueprint)](#part-3-컴포넌트별-상세-기술-명세서-component-level-technical-blueprint)**
  - [3.1 공유 64바이트 이진 텔레메트리 프로토콜 (`struct kray_event_t`) & 동적 설정 구조체 (`struct kray_runtime_cfg_t`)](#31-공유-64바이트-이진-텔레메트리-프로토콜-struct-kray_event_t--동적-설정-구조체-struct-kray_runtime_cfg_t)
  - [3.2 커널 영역: Map-Driven & CO-RE 호환 7-Layer (Wire-to-PreCompute-to-ALU) 수집기 (`tracer_kernel.c`)](#32-커널-영역-map-driven--co-re-호환-7-layer-wire-to-precompute-to-alu-수집기-tracer_kernelc)
  - [3.3 유저 영역: 통합 런타임 엔진, 7대 계층 분석기, 3단계 심볼리케이터 & AI 진단기 (`tracer_agent.py`)](#33-유저-영역-통합-런타임-엔진-7대-계층-분석기-3단계-심볼리케이터--ai-진단기-tracer_agentpy)
  - [3.4 시각화 파이프라인: 4-Tier Graphviz DOT & 히트맵 생성기](#34-시각화-파이프라인-4-tier-graphviz-dot--히트맵-생성기)
  - [3.5 휴먼 인터페이스 상세 명세 (Interactive Web Dashboard & Terminal TUI)](#35-휴먼-인터페이스-상세-명세-interactive-web-dashboard--terminal-tui)
  - [3.6 서비스 게이트웨이 상세 명세: MCP 서버 (`--serve mcp`) & REST/SSE API (`--serve rest`)](#36-서비스-게이트웨이-상세-명세-mcp-서버---serve-mcp--restsse-api---serve-rest)
  - [3.7 테스트 대상 멀티스레드 서버 및 Stripped 공유 라이브러리 (`mock_server.cpp`, `libcrypto_mock.cpp`)](#37-테스트-대상-멀티스레드-서버-및-stripped-공유-라이브러리-mock_servercpp-libcrypto_mockcpp)
- **[PART 4. 전 기능 동작 보장 및 12대 자동 검증 매트릭스 (Verification & Guarantee Matrix)](#part-4-전-기능-동작-보장-및-12대-자동-검증-매트릭스-verification--guarantee-matrix)**
  - [4.1 12대 필수 자동 검증 항목 (`test_verification_suite.py`)](#41-12대-필수-자동-검증-항목-test_verification_suitepy)
  - [4.2 엔드투엔드 원클릭 실행 시나리오 (`test_harness.sh` & `Dockerfile`)](#42-엔드투엔드-원클릭-실행-시나리오-test_harnesssh--dockerfile)
- **[PART 5. AI 에이전트 주입용 최종 마스터 프롬프트 (Copy-Ready Master Prompt)](#part-5-ai-에이전트-주입용-최종-마스터-프롬프트-copy-ready-master-prompt)**

---

# PART 1. 프로젝트 개요 및 실제 사용 워크플로우 (Human & Agent Guide)

## 1.1 프로젝트의 존재 이유: 입출력(I/O)부터 연산장치(CPU Core) 진입 직전까지 전 계층 가시성 확보

> **"입출력을 제대로 이해하기 위해, 데이터가 네트워크·스토리지 입출력(I/O)으로 들어온 순간부터 실제 연산장치(CPU 코어/ALU)에 들어가기 직전(Pre-Compute Gate)까지 모든 계층의 가시성을 확보하고 검증한다 — 이것이 이 프로젝트의 존재 이유다."**

데이터가 네트워크 카드(NIC)나 스토리지(Disk/Block)에서 들어왔다고 해서 곧바로 CPU 연산장치(ALU/레지스터)에서 계산되는 것이 아닙니다. 실제 연산장치에 도달하기 직전까지 데이터는 수많은 하드웨어·커널·메모리·스케줄러 관문을 통과하며, 현업의 성능 병목은 순수 연산보다 **"연산장치에 들어가기 직전까지의 입출력·메모리·런큐 대기 구간"**에서 발생하는 경우가 훨씬 많습니다.

- **eBPF-WireToCode-Tracer**는 애플리케이션 코드 수정 없이 오직 **eBPF**만으로 **물리 와이어(L2 DMA/SoftIRQ) → 커널 네트워크 스택(L3 IP / L4 TCP) → 소켓 버퍼(L4.5 `sk_rcvbuf`/`sk_sndbuf`) → 시스템콜·커널/유저 메모리 복사·페이지 폴트·블록 스토리지 I/O(L5 VFS/MM/Block) → 연산장치 진입 직전 게이트인 스레드 락(Futex) 경합 및 CPU 스케줄러 런큐 대기(`runqlat`: `sched_wakeup -> sched_switch`)·코어 마이그레이션(L6 Pre-Compute Scheduler Gate) → 실제 CPU 연산장치 On-CPU 실행(L7 Binary / Stripped `.so`)** 및 역방향 출력까지의 **7대 계층 전 구간을 단일 `req_id`로 꿰어 완벽한 가시성과 검증(`PASS` / `WARN` / `BOTTLENECK`)을 제공**합니다.

| 가시성 확보 영역 | 기존 도구들의 사각지대 (Blind Spot) | `eBPF-WireToCode-Tracer`의 전 계층 가시성 해법 |
| :--- | :--- | :--- |
| **1. 네트워크·스토리지 입출력(I/O) 전 계층 대칭 검증** | 수신(RX) 패킷, 커널 큐, 디스크 블록 I/O, 송신(TX) 패킷이 서로 다른 도구에 흩어져 있음 | **입력(`L2 RX → L3 → L4 → Socket → Syscall/Memory/Block I/O`)**과 **출력(`Syscall → Socket → L4 → L3 → L2 TX`)**의 모든 계층을 단일 `req_id`로 묶어 바이트·헤더·큐 대기 시간을 1:1 대칭 검증 |
| **2. 연산장치(CPU Core) 진입 직전 게이트 가시성 (`Pre-Compute Gate`)** | 데이터가 소켓에서 읽혔는데도 왜 함수가 늦게 실행되었는지(락 경합인지, CPU 런큐 대기인지, 코어 이동으로 인한 캐시 미스인지) 알 수 없음 | **연산장치 진입 직전 3대 관문 계측**: ① 스레드 락/Futex 대기(`futex_wait_ms`), ② CPU 런큐 스케줄링 대기(`runq_wait_ms`: `sched_wakeup` → `sched_switch`), ③ 물리 CPU 코어 배치 및 코어 마이그레이션(`CPU #0 -> CPU #2`, L1/L2 캐시 로컬리티) 추적 |
| **3. 순수 연산장치(On-CPU) vs 입출력/대기(Off-CPU) 완전 분리** | 함수 소요 시간(`20ms`)이 실제 CPU ALU 연산 때문인지, 중간에 스토리지 I/O나 스케줄러 선점 때문인지 구분 불가 | 각 유저 함수 및 Stripped `.so` 오프셋(`libcrypto_mock.so+0x1140`)마다 **`pure_on_cpu_compute_ms`(순수 연산장치 실행 시간)**와 **`pre_compute_and_io_wait_ms`(연산 전/중 입출력·런큐·락 대기 시간)**를 분리 산출하고 C++ 소스(`file:line`)/어셈블리(`objdump`)와 직결 |
| **4. 무중단·무재컴파일 동적 타겟 검증 (`0ms` Hot-Reload)** | 타겟이 바뀔 때마다 C 코드를 재컴파일하면 수 초가 걸려 실시간 에이전트 연동 불가 | 커널 `runtime_config_map`을 통해 **재컴파일 없이(`0ms`)** 타겟 `PID`/`Port`/계층 필터를 즉시 전환하며, 웹 UI·TUI·MCP·REST API로 실시간 제공 |

---

## 1.2 멀티모달 인터페이스 아키텍처 (Web UI / TUI / REST API / MCP Server)

단일 코어 런타임 엔진(`TracerRuntimeEngine`) 위에서 **사람을 위한 2가지 대화형 인터페이스**와 **AI 에이전트 및 외부 시스템을 위한 2가지 서비스 프로토콜**을 모두 제공합니다.

### ① [Human] 인터랙티브 웹 대시보드 (`--ui web` 및 독립 실행형 `trace_dashboard.html`)
브라우저(`http://localhost:8090` 또는 생성된 `trace_dashboard.html` 파일 열기)에서 모든 기능을 마우스 클릭으로 조작하는 비주얼 통합 환경입니다.
- **인터랙티브 4-Tier SVG 토폴로지 캔버스 & 7대 계층 필터 바 (`All | L2 | L3 | L4 | Socket | Syscall/IO | Sched/Pre-Compute | L7`)**:
  - 상단 계층 필터 버튼(`L2 NIC/XDP`, `L3 IP`, `L4 TCP`, `L4.5 Socket Queue`, `L5 Syscall/Mem/Block I/O`, `L6 Pre-Compute Sched Gate`, `L7 App ALU`)을 클릭해 원하는 계층만 하이라이트하거나 필터링할 수 있습니다.
  - 마우스 휠 확대/축소/드래그를 지원하며, **유저 함수 노드(`execute_storage_query`, `libcrypto_mock.so+0x1140`)를 클릭하면 우측 인스펙터에 C++ 소스 코드(`mock_server.cpp:94`) 또는 Stripped 어셈블리(`objdump`)가 나타나고, 커널/네트워크/스케줄러 노드(`XDP_INGRESS`, `ip_rcv`, `tcp_v4_rcv`, `tcp_recvmsg`, `skb_copy_datagram_iovec`, `sched_switch`, `ip_output`, `net_dev_xmit`)를 클릭하면 해당 계층의 패킷 헤더 디코딩 결과(MAC/Ifindex, IPv4 Tuple/TTL/Len, TCP Flags `PSH|ACK`/Retransmit, Socket Queue Dwell Time, Runqueue Latency `runqlat`, CPU Migration `CPU#0->#2`)와 타겟 커널(`5.14.0-687.10.1.el9_8.0.1.aarch64`) 원본 소스 위치 및 eBPF 훅 코드가 즉시 표시**됩니다.
- **원클릭 액션 & 적응형 Zoom-In 컨트롤 바**:
  - 상단 버튼 클릭만으로 `[Baseline 트레이스 실행]`, `[최적화(Fast) 모드 실행]`, `[링버퍼 오버플로우 경고 테스트]`를 즉시 전환할 수 있고, 클릭한 노드에서 바로 `[이 함수/오프셋만 Zoom-In 프로빙]`을 실행할 수 있습니다.
- **3대 하단 분석 탭 (`6-Layer Waterfall` / `7-Layer Pre-Compute & I/O Matrix` / `Before vs After Compare`)**:
  - **Tab 1 (`Waterfall`)**: 6개 매크로 계층과 스레드 핸드오프(`TID 10421 -> TID 10425`) 구간을 시간축 간트(Gantt) 바로 시각화합니다.
  - **Tab 2 (`7-Layer Pre-Compute & I/O Matrix`)**: 패킷이 수신(Ingress: `L2 -> L3 -> L4 -> Socket -> Syscall/MM/Block -> L6 Pre-Compute Sched Gate`)되어 연산장치(`L7 ALU`)를 거쳐 송신(Egress: `Syscall -> Socket -> L4 -> L3 -> L2`)될 때까지 **7대 계층별 소요 시간($\text{ms}$), RTT 비중(`%`), 패킷 길이/플래그, 소켓 버퍼 체류 시간, 커널↔유저 메모리 복사/블록 I/O, CPU 런큐 대기(`runqlat`)·코어 마이그레이션, Qdisc 큐 지연**을 대칭 매트릭스로 보여줍니다.
  - **Tab 3 (`Before vs After Compare`)**: 패치 전(`Baseline`)과 패치 후(`Patched`)의 계층별·함수별 응답 시간 단축량($\Delta\text{ms}$)과 개선율(`%`)을 나란히 비교 차트로 보여줍니다.

### ② [Human] 대화형 터미널 TUI 콘솔 (`--ui tui`)
SSH로 원격 리눅스 서버(`rocky-dev` 또는 AWS EC2 `t4g.large`)에 접속해 브라우저를 열 수 없는 환경에서, 키보드 숫자키(`[1]~[7]`)만으로 모든 기능을 대화형으로 실행하는 콘솔 메뉴 대시보드입니다.
```text
╔══════════════════════════════════════════════════════════════════════════════╗
║        eBPF-WireToCode-Tracer : Interactive Terminal Control Console         ║
╠══════════════════════════════════════════════════════════════════════════════╣
║  Target Host   : Rocky Linux 9.8 aarch64 (5.14.0-687.10.1.el9_8.0.1.aarch64) ║
║  Target Binary : ./mock_server (PID: 10420) | Port: 8080 | Mode: LIVE/SIM    ║
║  Runtime State : Map-Driven Hot-Reload Ready (0ms Recompile, CO-RE BTF)      ║
║  Last Trace    : ReqID 0x8f3a21000001 | RTT: 24.85 ms | Bottleneck: 72.0%    ║
╠══════════════════════════════════════════════════════════════════════════════╣
║  [1] Run Full Wire-to-PreCompute-to-Code Trace (Waterfall + SVG + AI JSON)   ║
║  [2] Inspect Bottleneck C++ Source Code & Stripped ASM (Interactive Viewer)  ║
║  [3] Inspect 7 Layers (L2 NIC->L3 IP->L4 TCP->Socket->Syscall->Sched->L7)    ║
║  [4] Adaptive Zoom-In Probe (--focus-symbol / --uprobe-offset)               ║
║  [5] Run Before vs After Patch Benchmark Comparison (--compare)              ║
║  [6] Simulate Ring Buffer Overflow Alert Banner (drop_count > 0)             ║
║  [7] Export & Launch Interactive Web Dashboard (trace_dashboard.html)        ║
║  [q] Quit                                                                    ║
╚══════════════════════════════════════════════════════════════════════════════╝
Select action [1-7, q]:
```

### ③ [AI Agent] MCP (Model Context Protocol) 서버 (`--serve mcp`)
Claude Desktop, Cursor, Antigravity 등 AI 에이전트가 표준 JSON-RPC 2.0(`stdio` 또는 HTTP `/mcp`)을 통해 직접 호출할 수 있는 **6대 MCP Tools**를 내장합니다:
1. `ebpf_configure_target`: **재컴파일 없이(`0ms`)** 커널 `runtime_config_map`의 타겟 `pid`, `port`, `iface`를 즉시 변경
2. `ebpf_capture_trace`: 전 계층 트레이스 캡처 및 병목 진단 번들(`ai_diagnosis.json` 스키마) 반환
3. `ebpf_inspect_network_layers`: **7대 계층별(`all`, `l2`, `l3`, `l4`, `socket`, `syscall`, `sched`, `l7`) 지연 시간, 패킷 헤더 메타데이터(IPv4, TCP Flags, 패킷 크기), 소켓 버퍼 대기 시간, 커널↔유저 메모리 복사/페이지 폴트/블록 I/O, 연산장치 진입 직전 CPU 런큐 대기(`runqlat`)/락 대기/코어 마이그레이션, 재전송/드롭 상태 상세 조회**
4. `ebpf_inspect_code_or_asm`: 특정 함수 심볼 또는 Stripped 오프셋(`module+0xoffset`)의 실제 C++ 소스 코드 / 어셈블리 블록 즉시 반환
5. `ebpf_compare_patches`: 패치 전/후 두 트레이스 간 RTT 및 계층/함수별 성능 개선율(`%`) 정량 비교
6. `ebpf_render_topology`: 4-Tier Graphviz `.dot` / `.svg` 시각화 다이어그램 렌더링 및 반환

### ④ [External Systems] REST & SSE API 서버 (`--serve rest`)
외부 관제 시스템, CI/CD 파이프라인, 웹 프론트엔드가 HTTP로 제어할 수 있는 `/api/v1/*` 엔드포인트(`/api/v1/network-layers` 포함)를 제공합니다.

---

## 1.3 입출력(I/O) ↔ 연산장치 진입 직전(Pre-Compute) 7대 계층 전수 검증 매트릭스

데이터가 시스템에 들어와서 **실제 연산장치(CPU Core / ALU)에 들어가기 직전(`L6 Pre-Compute Gate`)**을 거쳐 다시 외부로 나갈 때까지, **7개의 하드웨어·커널·메모리·스케줄러·연산 계층**을 타겟 머신(**Rocky Linux 9.8 `5.14.0-687.10.1.el9_8.0.1.aarch64`**)의 실제 커널 심볼 및 트레이스포인트에 1:1로 매핑하여 대칭 검증합니다.

| 계층 코드 (`--net-layer`) | 검증 계층 명칭 | **입력 및 연산장치 진입 경로 (Ingress -> Pre-Compute) eBPF 훅 (Rocky 9.8 `5.14.0-687.10.1` 검증됨)** | **연산 완료 및 출력 경로 (Compute -> Egress) eBPF 훅 (Rocky 9.8 `5.14.0-687.10.1` 검증됨)** | **계층별 가시성 확보 항목 및 검증 판정 기준 (`Verdict`)** |
| :--- | :--- | :--- | :--- | :--- |
| **`l2`**<br>(`OSI_L2_DATALINK = 2`) | **L2 하드웨어 NIC DMA / SoftIRQ & Qdisc** | `xdp_ingress_filter` (`BPF_PROG_TYPE_XDP`) + `tracepoint:irq:softirq_entry` (`vec=NET_RX_SOFTIRQ`) + `tracepoint:net:netif_receive_skb` ([`net.h:155`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/net.h#L155)) | `tracepoint:net:net_dev_queue` ([`net.h:71`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/net.h#L71)) → `tracepoint:net:net_dev_xmit` ([`net.h:99`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/net.h#L99)) | • **Input 가시성**: 수신 NIC 인터페이스(`iface`), 처리 CPU 코어(`rx_cpu_id`), 프레임 길이(`rx_pkt_bytes`), `XDP_PASS` 확인<br>• **Output 가시성**: 송신 프레임 길이(`tx_pkt_bytes`), **Qdisc 큐 대기 시간(`qdisc_delay_ms`)**, 드라이버 송신 결과(`rc == 0`) |
| **`l3`**<br>(`OSI_L3_IP = 3`) | **L3 네트워크 / IPv4 라우팅 & Netfilter** | `kprobe:ip_rcv` (`PARM1 = struct sk_buff *skb`, [`ip_input.c:552`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/ip_input.c#L552)) → `kprobe:ip_rcv_finish` | `kprobe:ip_output` (`PARM1 = net`, `PARM2 = sk`, **`PARM3 = skb`**, [`ip_output.c:426`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/ip_output.c#L426)) | • **Input 가시성**: 수신 IPv4 헤더(`src_ip -> dst_ip`, `ihl=20B`, `ttl`), L2→L3 라우팅/Netfilter 통과 지연($\Delta t_{\text{L3\_in}}$)<br>• **Output 가시성**: 송신 IPv4 역방향 튜플 일치 여부 및 L4→L3 출력 라우팅 지연($\Delta t_{\text{L3\_out}}$) |
| **`l4`**<br>(`OSI_L4_TCP = 4`) | **L4 전송 / TCP·UDP 프로토콜 상태** | `kprobe:tcp_v4_rcv` (`PARM1 = struct sk_buff *skb`, [`tcp_ipv4.c:1945`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/tcp_ipv4.c#L1945)) | `kprobe:__tcp_transmit_skb` (`PARM1 = sk`, `PARM2 = skb`, [`tcp_output.c:1238`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/tcp_output.c#L1238)) + `tracepoint:tcp:tcp_retransmit_skb` + `tracepoint:skb:kfree_skb` ([`skb.h:24`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/skb.h#L24)) | • **Input 가시성**: 포트(`src_port -> dst_port`), TCP 플래그(`[PSH,ACK]`), 소켓 상태(`TCP_ESTABLISHED`), L3→L4 지연($\Delta t_{\text{L4\_in}}$)<br>• **Output 가시성**: 응답 세그먼트 TCP 플래그, **재전송(`retransmits == 0`) 및 커널 SKB 드롭(`skb_drops == 0`, `enum skb_drop_reason`) 무결성 검증** |
| **`socket`**<br>(`OSI_L4_SOCKET = 5`) | **L4.5 커널 소켓 버퍼 큐 (`sk_rcvbuf` / `sk_sndbuf`)** | `kprobe:tcp_recvmsg` (`PARM1 = struct sock *sk`, `PARM3 = size_t len`, [`tcp.c:2742`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/tcp.c#L2742)) | `kprobe:tcp_sendmsg` (`PARM1 = struct sock *sk`, `PARM3 = size_t size`, [`tcp.c:1510`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/tcp.c#L1510)) | • **Input 가시성**: **소켓 수신 버퍼(`sk_rcvbuf`) 체류 시간($\Delta t_{\text{sock\_in}} = t_{\text{recvmsg}} - t_{\text{tcp\_rcv}}$)** 및 SoftIRQ 4-Tuple ↔ 유저 `PID/TID` 바인딩<br>• **Output 가시성**: **소켓 송신 버퍼(`sk_sndbuf`) → TCP/IP 스택 전달 지연($\Delta t_{\text{sock\_out}}$)** |
| **`syscall`**<br>(`OSI_L5_SYSCALL_MEM = 6`) | **L5 시스템콜 / 커널↔유저 메모리 복사 / 페이지 폴트 / 스토리지 Block I/O** | `tracepoint:syscalls:sys_enter_read` + `tracepoint:skb:skb_copy_datagram_iovec` ([`skb.h:76`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/skb.h#L76)) / `kprobe:skb_copy_datagram_iter` ([`datagram.c:531`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/core/datagram.c#L531)) + `kprobe:handle_mm_fault` ([`memory.c:5313`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/mm/memory.c#L5313)) + `tracepoint:kmem:mm_page_alloc` + `tracepoint:block:block_rq_issue` ([`block.h:222`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/block.h#L222)) | `tracepoint:block:block_rq_complete` ([`block.h:186`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/block.h#L186)) + `tracepoint:syscalls:sys_enter_write` / `sys_enter_sendto` | • **메모리·스토리지 I/O 가시성 (*BPF 성능 분석 도구* 7·8·9장)**: 커널 소켓 버퍼에서 유저 가상 메모리(`iov_iter`)로의 복사 지연(`copy_to_user`), `aarch64` 호환 유저 메모리 **페이지 폴트(`handle_mm_fault` / `mm_page_alloc`)**, 스토리지/디스크 **블록 I/O 대기 시간(`storage_block_io_ms`)** 및 소켓 `read`/`write` 시스템콜 경계 확인 |
| **`sched`**<br>(`OSI_L6_PRE_COMPUTE = 8`) | **L6 연산장치 진입 직전 게이트 (`Pre-Compute Gate`: Futex Lock + CPU Runqueue + Core Dispatch)** | `tracepoint:syscalls:sys_enter_futex` → `tracepoint:sched:sched_wakeup` ([`sched.h:174`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/sched.h#L174)) → **`tracepoint:sched:sched_switch` ([`sched.h:222`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/sched.h#L222), On-CPU Dispatch 직전!)** | `tracepoint:sched:sched_switch` (`prev_pid == tid`, Off-CPU 전환 시점) | • **[핵심] 연산장치(CPU 코어) 들어가기 직전 가시성 (*BPF 성능 분석 도구* 6·14장)**:<br>  1) **락/뮤텍스 대기(`lock_wait_ms`)**: 스레드 풀 조건변수/Futex 경합 대기 시간<br>  2) **CPU 런큐 대기(`runq_latency_ms = t_sched_switch - t_sched_wakeup`)**: 깨어난 스레드가 실제 물리 CPU 코어 연산장치에 배정될 때까지 런큐(`rq`)에서 기다린 시간<br>  3) **CPU 코어 마이그레이션 & 캐시 로컬리티(`prev_cpu -> target_cpu`)**: `CPU #0 -> CPU #2` 코어 이동 여부 및 L1/L2 캐시 로컬리티 상태 |
| **`l7`**<br>(`OSI_L7_APP = 7`) | **L7 연산장치(CPU Core / ALU) On-CPU 실행 & 모듈/Stripped `.so` 코드** | `uprobe` (함수/오프셋 연산 시작) | `uretprobe` (함수/오프셋 연산 종료) | • **On-CPU 연산 vs Off-CPU 대기 분리 검증**: 전체 함수 소요 시간 중 **순수 CPU 연산장치 실행 시간(`pure_on_cpu_compute_ms`)**과 **연산 전/중 I/O·런큐·락 대기 시간(`off_cpu_io_wait_ms`)**을 분리하고, C++ 소스 코드(`file:line`) 및 Stripped 어셈블리(`objdump`) 명령어와 직결 |

#### 터미널 CLI에서 입출력(I/O) ~ 연산장치 진입 직전(Pre-Compute) 7대 계층 전수 검증 예시 (`--net-layer {all,l2,l3,l4,socket,syscall,sched,l7}`)
```text
$ python3 tracer_agent.py --binary ./mock_server --port 8080 --net-layer all
┌───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│              eBPF Wire-to-PreCompute-to-ALU 7-Layer Visibility & Verification Matrix (Input <-> Pre-Compute <-> Output)       │
├──────────┬──────────────────┬──────────────────────────┬────────────┬──────────┬─────────┬────────────────────────────────────┤
│ Layer    │ Stage / Direction│ Kernel / User eBPF Hook  │ Latency    │ % of RTT │ Verdict │ Pre-Compute & I/O Telemetry Proof  │
├──────────┼──────────────────┼──────────────────────────┼────────────┼──────────┼─────────┼────────────────────────────────────┤
│ L2 (NIC) │ INPUT  (DMA/RX)  │ xdp_ingress_filter       │   0.042 ms │    0.17% │ [PASS]  │ iface=lo cpu=#0 rx=184B XDP_PASS   │
│ L3 (IP)  │ INPUT  (ROUTE)   │ kprobe:ip_rcv            │   0.038 ms │    0.15% │ [PASS]  │ 127.0.0.1->127.0.0.1 ihl=20B ttl=64│
│ L4 (TCP) │ INPUT  (PROTO)   │ kprobe:tcp_v4_rcv        │   0.065 ms │    0.26% │ [PASS]  │ 54322->8080 flags=[PSH,ACK] drop=0 │
│ SOCKET   │ INPUT  (RCVBUF)  │ kprobe:tcp_recvmsg       │   0.195 ms │    0.78% │ [PASS]  │ sk_rcvbuf dwell=0.195ms PID=10420  │
│ SYSCALL  │ INPUT  (MEM/VFS) │ sys_enter_read+skb_copy  │   0.025 ms │    0.10% │ [PASS]  │ copy_to_user=184B mm_faults=0      │
│ SCHED/L6 │ PRE-COMPUTE GATE │ futex+wakeup+sched_switch│   0.180 ms │    0.72% │ [PASS]  │ runq=0.065ms lock=0.115ms CPU#0->#2│
│ L7 (ALU) │ ON-CPU + STORAGE │ uprobe/uretprobe (4 fns) │  24.075 ms │   96.88% │ [BOTTL] │ On-CPU=19.8ms | BlockIOWait=4.27ms │
│ SYSCALL  │ OUTPUT (MEM/VFS) │ tp:sys_enter_write       │   0.022 ms │    0.09% │ [PASS]  │ copy_from_user=256B TID=10425      │
│ SOCKET   │ OUTPUT (SNDBUF)  │ kprobe:tcp_sendmsg       │   0.066 ms │    0.27% │ [PASS]  │ sk_sndbuf->TCP tx=256B req_id match│
│ L4/L3    │ OUTPUT (TCP/IP)  │ __tcp_transmit+ip_output │   0.072 ms │    0.29% │ [PASS]  │ 8080->54322 flags=[PSH,ACK] retr=0 │
│ L2 (NIC) │ OUTPUT (QDISC/TX)│ tp:net_dev_xmit          │   0.070 ms │    0.28% │ [PASS]  │ iface=lo qdisc_delay=0.018ms rc=0  │
├──────────┴──────────────────┴──────────────────────────┴────────────┴──────────┴─────────┴────────────────────────────────────┤
│ VERIFICATION SUMMARY: Wire-to-PreCompute Gate (6/6 PASS, runqlat=0.065ms, CPU#0->#2) -> L7 Compute Unit (BOTTLENECK: 72.0%)   │
└───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### 1.3.1 타겟 머신(`Rocky Linux 9.8`) 내 다중 프로토콜(`--proto`) 및 전 포트 대역(`0 ~ 65535`, `--discover-ports`) 탐색·검증 매트릭스

타겟 머신인 **Rocky Linux 9.8 (`5.14.0-687.10.1.el9_8.0.1.aarch64`)** 위에서는 단일 TCP 포트(`8080`)만 동작하는 것이 아니라, **다양한 프로토콜(`TCP`, `UDP`, `IPv4`, `IPv6`, `ICMP`, `ARP`, `UNIX Domain Socket`, `TLS`)**과 **`0 ~ 65535`번 전 대역의 다양한 포트들(Well-Known `1..1023`, Registered `1024..49151`, Ephemeral `32768..65535`)**이 동시에 통신합니다. 본 시스템은 이를 모두 찾아내고(`--discover-ports`) 프로토콜별·포트별로 추적합니다.

| 프로토콜 분류 (`--proto`) | 해당 포트 대역 / 대표 포트 (`0 ~ 65535`) | Rocky Linux 9.8 (`5.14.0-687.10.1`) 검증된 커널/유저 eBPF 훅 (원본 소스 및 `/proc/kallsyms` 확인 완료) | 프로토콜 및 포트 대역별 핵심 검증 항목 |
| :--- | :--- | :--- | :--- |
| **`tcp`**<br>(IPv4 & IPv6 연결 지향) | • **Well-Known (`1..1023`)**: `:22`(sshd), `:80`/`:443`(nginx), `:111`(rpcbind)<br>• **Registered (`1024..49151`)**: `:3000`(Next.js), `:5432`(PostgreSQL), `:6379`(Redis), `:8080`(Spring/C++)<br>• **Ephemeral (`32768..65535`)**: 아웃바운드 클라이언트 포트([`af_inet.c:1865`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/af_inet.c#L1865)) | • `kprobe:tcp_v4_rcv` ([`tcp_ipv4.c:1945`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/tcp_ipv4.c#L1945)) / `kprobe:tcp_v6_rcv` ([`tcp_ipv6.c`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv6/tcp_ipv6.c))<br>• `kprobe:tcp_recvmsg` ([`tcp.c:2742`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/tcp.c#L2742)) ↔ `kprobe:tcp_sendmsg` ([`tcp.c:1510`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/tcp.c#L1510))<br>• `kprobe:__tcp_transmit_skb` ([`tcp_output.c:1238`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/tcp_output.c#L1238)) | • 3-Way Handshake, `sk_rcvbuf`/`sk_sndbuf` 체류 지연, 재전송(`tcp_retransmit_skb`), 멀티 포트 서비스 체인(`:80 -> :3000 -> :8080 -> :5432`) 및 Ephemeral 포트 고갈 검증 |
| **`udp`**<br>(IPv4 & IPv6 비연결 데이터그램) | • **Well-Known (`1..1023`)**: `:53`(DNS), `:111`(rpcbind), `:123`/`:323`(chronyd NTP), `:443`(HTTP/3 QUIC)<br>• **Dynamic/Ephemeral (`1024..65535`)**: `:60698` 등 동적 UDP 소켓 | • `kprobe:udp_rcv` ([`udp.c:2672`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/udp.c#L2672))<br>• `kprobe:udp_recvmsg` ([`udp.c:1868`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/udp.c#L1868)) ↔ `kprobe:udp_sendmsg` ([`udp.c:1069`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/udp.c#L1069))<br>• `tracepoint:skb:kfree_skb` ([`skb.h:24`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/skb.h#L24)) | • 비연결 UDP 데이터그램의 소켓 수신 큐 오버플로우 드롭(`RcvbufErrors`) 및 DNS(`:53`)/NTP(`:323`) 응답 지연 검증 |
| **`ipv4` / `ipv6`**<br>(L3 듀얼 스택) | • IPv4 (`0.0.0.0:0..65535`)<br>• IPv6 (`[::]:0..65535`, IPv4-mapped `[::ffff:127.0.0.1]`) | • IPv4: `kprobe:ip_rcv` ([`ip_input.c:552`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/ip_input.c#L552)) ↔ `kprobe:ip_output` ([`ip_output.c:426`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/ip_output.c#L426))<br>• IPv6: `kprobe:ipv6_rcv` ([`ip6_input.c:302`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv6/ip6_input.c#L302)) ↔ `kprobe:ip6_output` ([`ip6_output.c:220`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv6/ip6_output.c#L220)) | • IPv4 vs IPv6 라우팅/Netfilter 통과 지연 비교 및 Java/Node의 IPv6-mapped IPv4 소켓(`::ffff:`) 매핑 검증 |
| **`icmp` / `arp`**<br>(L2/L3 제어 프로토콜) | • 포트 없음 (`Port 0`으로 인코딩, `ICMP Echo/Reply`, `ARP Request/Reply`) | • `kprobe:icmp_rcv` ([`icmp.c:1200`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/icmp.c#L1200))<br>• `kprobe:arp_rcv` (`net/ipv4/arp.c`) | • 유저 소켓을 거치지 않는 순수 커널 L2/L3 네트워크 왕복 베이스라인 지연 및 ARP 캐시 미스 지연 검증 |
| **`unix`**<br>(`AF_UNIX` 로컬 IPC) | • Inode 번호 기반 로컬 소켓 (`/run/systemd/*`, `/run/dbus/*`, `podman.sock`, `/tmp/.s.PGSQL.5432`) | • `kprobe:unix_stream_recvmsg` ([`af_unix.c:2733`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/unix/af_unix.c#L2733)) ↔ `kprobe:unix_stream_sendmsg` ([`af_unix.c:2053`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/unix/af_unix.c#L2053)) | • TCP/IP 스택(L2~L4)을 우회하는 로컬 프로세스 간 메모리 직결 IPC 지연 및 연산장치 진입 직전(`L6`) 스케줄링 검증 |
| **`tls`**<br>(L7 OpenSSL 암호화) | • `:443`(HTTPS), `:8443`, `:5432`(DB TLS) 등 `libssl.so` 사용 전 포트 | • `uprobe:libssl.so:SSL_read` / `uretprobe:SSL_read`<br>• `uprobe:libssl.so:SSL_write` / `uretprobe:SSL_write` | • 암호화 트래픽의 TLS 복호화/암호화 CPU 연산 시간과 평문 페이로드 바이트 수 검증 |

---

## 1.4 유저의 실제 사용 흐름 (3-Step Workflow)

### Step 1. 원하는 인터페이스 모드로 실행
```bash
# 방법 A: 인터랙티브 웹 대시보드 & REST API 서버 실행 (http://localhost:8090)
python3 tracer_agent.py --ui web --ui-port 8090 --binary ./mock_server --port 8080

# 방법 B: SSH 원격 서버용 대화형 터미널 TUI 콘솔 실행
python3 tracer_agent.py --ui tui --binary ./mock_server --port 8080

# 방법 C: 특정 네트워크 계층(all, l2, l3, l4, socket, l7) 정밀 분석 출력
python3 tracer_agent.py --binary ./mock_server --port 8080 --net-layer all

# 방법 D: AI 코딩 에이전트 연동용 MCP 서버 실행 (stdio JSON-RPC 2.0)
python3 tracer_agent.py --serve mcp --binary ./mock_server --port 8080

# 방법 E: 원클릭 빌드 + 전 기능 데모 + 12대 자동 검증 테스트 실행
./test_harness.sh
```

### Step 2. 트래픽 발생 (웹 UI 버튼 클릭, MCP 호출, 또는 `curl`)
웹 대시보드의 **`[Run Trace]`** 버튼을 클릭하거나, 터미널에서 `curl http://localhost:8080/api/order`를 호출합니다.

### Step 3. 네트워크 계층별 진단 및 원인 코드 핀포인트 확인
1. **네트워크 계층별 진단 (`Network Stack Layers` 탭 또는 `--net-layer all`)**: L2(XDP/Qdisc), L3(IP 라우팅), L4(TCP 상태/재전송), Socket Queue(`sk_rcvbuf` 대기 시간)가 각각 `0.2ms` 미만으로 정상임을 먼저 확인하여 네트워크/커널 혐의를 1초 만에 배제합니다.
2. **터미널 워터폴 테이블**에서 전체 RTT(`24.85ms`) 중 L7 유저 구간의 `execute_storage_query()`가 `72.0%`(`17.90ms`), Stripped 라이브러리인 `libcrypto_mock.so+0x1140`이 `19.5%`(`4.85ms`)를 차지함을 즉시 확인합니다.
3. **웹 대시보드(`trace_dashboard.html`)**에서 빨간색 병목 노드를 클릭하여 우측 패널에 자동 추출된 `mock_server.cpp`의 실제 병목 루프 코드와 `libcrypto_mock.so`의 어셈블리 명령어를 바로 확인합니다 (또는 네트워크 노드를 클릭해 L2/L3/L4 패킷 헤더 정보를 확인합니다).
4. 코드 최적화 후 **Before vs After 비교 뷰**를 열어 응답 시간이 `24.85ms -> 7.95ms`(`68.0%` 단축)로 개선되었음을 시각적으로 검증합니다.

---

## 1.5 AI 에이전트의 자율 진단 및 패치 검증 루프 (MCP & Closed-Loop Workflow)

AI 코딩/SRE 에이전트는 MCP 도구 호출(또는 CLI JSON 출력)만으로 사람의 개입 없이 다음 4단계 자율 루프를 수행합니다:
1. **1차 스캔 & 네트워크 계층 분리 (`ebpf_capture_trace` & `ebpf_inspect_network_layers`)**:
   - 전체 트레이스를 실행하고 **L2(NIC/Qdisc) → L3(IP) → L4(TCP 재전송/드롭) → L4.5(소켓 수신 버퍼 체류 시간) → L7(유저 애플리케이션)** 중 어느 계층에서 지연이 발생했는지 정확히 분리합니다.
2. **코드/어셈블리 자동 확보 (`ebpf_inspect_code_or_asm` / `ai_diagnosis.json`)**:
   - 심볼이 있는 병목 함수는 DWARF(`addr2line`/심볼 매핑)를 통해 **정확한 소스 파일 경로와 라인 번호(`mock_server.cpp:94`) 및 전후 `±10줄`의 C++ 소스 스니펫**을 즉시 받습니다.
   - 심볼이 제거된 Stripped 오프셋(`libcrypto_mock.so+0x1140`)은 자동으로 추출된 **15줄의 `objdump -d` ELF 어셈블리 명령어 블록**을 즉시 받습니다.
3. **적응형 Zoom-In 프로빙 (`--focus-symbol` / `--uprobe-offset`)**: 의심되는 하위 함수나 Stripped 오프셋만 핀포인트로 좁혀 오버헤드 없이 재계측합니다.
4. **코드 패치 및 정량 검증 (`ebpf_compare_patches` / `--compare`)**: 병목 코드를 수정한 뒤 패치 전/후 트레이스를 비교해 RTT 개선율(`%`)을 수학적으로 증명합니다.

---

# PART 2. 레퍼런스 교차 검증 및 런타임 아키텍처 고도화 내역 (Engineering Rationale)

## 2.1 핵심 레퍼런스 문헌, 타겟 머신 및 커널 소스 매핑

본 명세서의 모든 커널 훅, 맵 타입, 헬퍼 제약 조건, 함수 시그니처, 그리고 CO-RE 런타임 설계는 프로젝트 내 다음 **3대 레퍼런스(공식 문서, 전문 서적, 그리고 실제 타겟 머신인 Rocky Linux 9.8 커널 `5.14.0-687.10.1.el9_8.0.1.aarch64` 원본 소스 코드)**에 엄격히 근거합니다.

1. **`docs.ebpf.io` 공식 레퍼런스 ([`references/ebpf-docs-master/docs/`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/ebpf-docs-master/docs/))**:
   - [`BPF_PROG_TYPE_XDP.md`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/ebpf-docs-master/docs/linux/program-type/BPF_PROG_TYPE_XDP.md): `struct xdp_md` 컨텍스트(`data`, `data_end`, `data_meta`), Ingress 전용 제약, Driver 모드(`XDP_FLAGS_DRV_MODE`) 및 Generic/SKB 모드(`XDP_FLAGS_SKB_MODE`), 반환 액션(`XDP_PASS`)
   - [`BPF_PROG_TYPE_SCHED_CLS.md`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/ebpf-docs-master/docs/linux/program-type/BPF_PROG_TYPE_SCHED_CLS.md): `tc clsact` Ingress/Egress, `direct-action`(`da`) 모드, `TC_ACT_OK`
   - [`BPF_PROG_TYPE_KPROBE.md`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/ebpf-docs-master/docs/linux/program-type/BPF_PROG_TYPE_KPROBE.md) & [`BPF_PROG_TYPE_TRACEPOINT.md`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/ebpf-docs-master/docs/linux/program-type/BPF_PROG_TYPE_TRACEPOINT.md): `kprobe`/`kretprobe`, `uprobe`/`uretprobe`, `PT_REGS_PARM1`, `PT_REGS_IP`, `PT_REGS_RC`
   - [`BPF_MAP_TYPE_RINGBUF.md`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/ebpf-docs-master/docs/linux/map-type/BPF_MAP_TYPE_RINGBUF.md) & [`bpf_ringbuf_reserve.md`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/ebpf-docs-master/docs/linux/helper-function/bpf_ringbuf_reserve.md): 다중 CPU 공유 MPSC 링버퍼의 전역 순서 보장 및 Reserve/Submit 프로토콜
   - [`BPF_MAP_TYPE_LRU_HASH.md`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/ebpf-docs-master/docs/linux/map-type/BPF_MAP_TYPE_LRU_HASH.md): 커널 자동 LRU Eviction을 통한 해시맵 고갈 방지
   - [`bpf_get_current_pid_tgid.md`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/ebpf-docs-master/docs/linux/helper-function/bpf_get_current_pid_tgid.md): 프로그램 타입별 호출 허용 여부(커널 v6.10 미만 XDP/TC 호출 불가)
   - [`concepts/core.md`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/ebpf-docs-master/docs/concepts/core.md) & [`ebpf-library/libbpf/index.md`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/ebpf-library/libbpf/index.md): BPF CO-RE(Compile Once – Run Everywhere), BTF 재배치, 런타임 Clang 의존성 제거 아키텍처
   - [`concepts/verifier.md`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/ebpf-docs-master/docs/concepts/verifier.md): 512바이트 BPF 스택 제한, 포인터 경계 검사, 유한 루프 제약
2. **Brendan Gregg, *BPF 성능 분석 도구 (BPF Performance Tools)* ([`references/BPF-성능-분석-도구.pdf`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/BPF-성능-분석-도구.pdf))**:
   - **2장 기술 배경 (p.43–95)**: 동적 계측(`kprobe`, `uprobe`)과 정적 계측(`tracepoint`)의 선택 기준 및 오버헤드 특성
   - **6장 CPUs, 7장 메모리, 8·9장 파일/디스크 I/O & 14장 커널 (p.205–450, p.645–690)**: `sched:sched_wakeup`, `sched:sched_switch`, `sched:sched_process_fork`, `kprobe:handle_mm_fault`(`kmem:mm_page_alloc`), `block:block_rq_issue`/`block:block_rq_complete`를 이용한 연산장치(CPU 코어) 진입 직전 런큐 대기(`runqlat`), 락 경합, 페이지 폴트, 블록 I/O 추적
   - **10장 네트워킹 (p.451–556)**: 리눅스 네트워크 스택 계층도(그림 10-1), 네트워크 이벤트 근원(표 10-1), **10.1.4 흔히 저지르는 트레이싱 실수(SoftIRQ 컨텍스트에서 `PID` 참조 오류, p.458)**
   - **12장 프로그래밍 언어 (p.587–605)**: 컴파일 언어 바이너리의 `.symtab` vs `.dynsym` 구조, Stripped 바이너리 오프셋 해석, `uprobe` 선택적 부착을 통한 오버헤드 제어
3. **타겟 머신 (Rocky Linux 9.8 `aarch64`, 커널 `5.14.0-687.10.1.el9_8.0.1.aarch64`) 원본 소스 코드 및 BTF 헤더 ([`references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/))**:
   - **타겟 호스트 환경**: `simple-react-next-spring-app`(`react-next-spring-postgresql-terraform-aws`)의 로컬 UTM VM(`rocky-dev`, 4 vCPU, 5 GiB RAM) 및 AWS EC2 `t4g.large` 호스트 OS인 **Rocky Linux 9.8 (Blue Onyx) `aarch64`**
   - **타겟 커널 BTF 헤더 및 `libbpf` 헤더**:
     - [`btf-and-headers/vmlinux.h`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/btf-and-headers/vmlinux.h): `rocky-dev` VM의 `/sys/kernel/btf/vmlinux`에서 직접 덤프한 2.7MB CO-RE BTF 타입 정의 헤더
     - [`btf-and-headers/bpf/`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/btf-and-headers/bpf/): 타겟 VM의 `/usr/include/bpf/` (`bpf_helpers.h`, `bpf_tracing.h` — `#define __TARGET_ARCH_arm64` 레지스터 매핑 [`bpf_tracing.h:199`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/btf-and-headers/bpf/bpf_tracing.h#L199), `bpf_core_read.h`, `bpf_endian.h`)
     - [`btf-and-headers/kernel-aarch64-rhel.config`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/btf-and-headers/kernel-aarch64-rhel.config) & [`btf-and-headers/kernel.spec`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/btf-and-headers/kernel.spec)
   - **타겟 커널 원본 소스 트리 ([`linux-5.14.0-687.10.1.el9_8/`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/)) 및 `/proc/kallsyms` 검증 완료된 7-Layer eBPF 훅 실제 시그니처 매핑**:
     - **L2 Ingress/Egress**: [`include/trace/events/net.h#L71-L155`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/net.h#L71-L155) — `netif_receive_skb(struct sk_buff *skb)`, `net_dev_queue(struct sk_buff *skb)`, `net_dev_xmit(struct sk_buff *skb, int rc, struct net_device *dev, unsigned int skb_len)`
     - **L3 IP Ingress**: [`net/ipv4/ip_input.c#L552`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/ip_input.c#L552) — `int ip_rcv(struct sk_buff *skb, struct net_device *dev, struct packet_type *pt, struct net_device *orig_dev)` (`PT_REGS_PARM1 = skb`)
     - **L4 TCP Ingress/Egress & Drop/Retransmit**:
       - [`net/ipv4/tcp_ipv4.c#L1945`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/tcp_ipv4.c#L1945) — `int tcp_v4_rcv(struct sk_buff *skb)` (`PT_REGS_PARM1 = skb`)
       - [`net/ipv4/tcp_output.c#L1238`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/tcp_output.c#L1238) — `static int __tcp_transmit_skb(struct sock *sk, struct sk_buff *skb, int clone_it, gfp_t gfp_mask, u32 rcv_nxt)` (**주의**: 래퍼 함수인 `tcp_transmit_skb` [`tcp_output.c:1420`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/tcp_output.c#L1420)는 컴파일러에 의해 인라인되어 `/proc/kallsyms`에 없으므로 반드시 실제 심볼인 **`__tcp_transmit_skb`**에 부착하며, `PT_REGS_PARM1 = sk`, `PT_REGS_PARM2 = skb`)
       - [`include/trace/events/skb.h#L24-L36`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/skb.h#L24-L36) — `TRACE_EVENT(kfree_skb, TP_PROTO(struct sk_buff *skb, void *location, enum skb_drop_reason reason, struct sock *rx_sk))` (RHEL/Rocky 9.8에 백포트된 `skb_drop_reason` 및 `rx_sk` 포함)
     - **L4.5 Socket Queue Ingress/Egress**: [`net/ipv4/tcp.c#L2742`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/tcp.c#L2742) — `int tcp_recvmsg(struct sock *sk, struct msghdr *msg, size_t len, int nonblock, int flags, int *addr_len)` (`PT_REGS_PARM1 = sk`, `PT_REGS_PARM3 = len`) 및 [`net/ipv4/tcp.c#L1510`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/tcp.c#L1510) — `int tcp_sendmsg(struct sock *sk, struct msghdr *msg, size_t size)` (`PT_REGS_PARM1 = sk`, `PT_REGS_PARM3 = size`)
     - **L5 Syscall / Kernel-to-User Memory Copy / Page Fault / Block Storage I/O**:
       - [`net/core/datagram.c#L531-L535`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/core/datagram.c#L531-L535) & [`include/trace/events/skb.h#L76-L88`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/skb.h#L76-L88) — `skb_copy_datagram_iter(const struct sk_buff *skb, int offset, struct iov_iter *to, int len)` 내부에서 `trace_skb_copy_datagram_iovec(skb, len)` 호출
       - [`mm/memory.c#L5313`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/mm/memory.c#L5313) & [`vmlinux.h#L118284`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/btf-and-headers/vmlinux.h#L118284) — `aarch64`에는 x86 전용인 `exceptions:page_fault_user` 트레이스포인트가 없으므로 `/proc/kallsyms`에 존재하는 `vm_fault_t handle_mm_fault(struct vm_area_struct *vma, unsigned long address, unsigned int flags, struct pt_regs *regs)` (`kprobe:handle_mm_fault`) 및 `tracepoint:kmem:mm_page_alloc`을 사용
       - [`include/trace/events/block.h#L186-L246`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/block.h#L186-L246) — `tracepoint:block:block_rq_issue` 및 `tracepoint:block:block_rq_complete`
     - **L6 Pre-Compute Scheduler Gate**: [`include/trace/events/sched.h#L174-L238`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/sched.h#L174-L238) — `sched_wakeup(struct task_struct *p)` 및 `TRACE_EVENT(sched_switch, TP_PROTO(bool preempt, struct task_struct *prev, struct task_struct *next, unsigned int prev_state))`
     - **L3 IP Egress**: [`net/ipv4/ip_output.c#L426`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/ip_output.c#L426) — `int ip_output(struct net *net, struct sock *sk, struct sk_buff *skb)` (**주의**: `ip_rcv`와 달리 세 번째 인자인 **`PT_REGS_PARM3 = skb`**가 패킷 포인터임)

---

## 2.2 초기 프롬프트 원문 보존 (Original Baseline Prompt)

히스토리 추적 및 요구사항 누락 방지를 위해 초기 프롬프트 원문을 아래에 그대로 보존합니다.

<details>
<summary><b>초기 프롬프트 원문 전체 보기 (클릭하여 펼치기)</b></summary>

```markdown
# PROJECT NAME: eBPF-WireToCode-Tracer
# ROLE & OBJECTIVE
You are a Principal Systems Engineer and Linux Kernel Developer specializing in eBPF (Extended Berkeley Packet Filter), high-performance networking, and low-level runtime observability. 
Your task is to build a "Zero-Touch End-to-End Visual Performance Diagnostics Engine" named **eBPF-WireToCode-Tracer**. This engine automatically maps and visualizes the complete execution lifecycle of a request: from the moment a network packet hits the wire (NIC), passes through the Linux kernel network stack, enters the user-space application layer (Java, Python, Rust, C++), flows through modular function calls, and exits back out through the network card.
The architecture must rely SOLELY on a unified eBPF plumbing pipeline to bypass language-specific runtimes, optimized for AI-driven dynamic configuration and maximum kernel safety.

---

# ARCHITECTURAL PARADIGM & SYSTEM END-TO-END FLOW

eBPF-WireToCode-Tracer must trace and correlate data across the entire system topology sequentially:
1. Inbound Network Entry (Ingress NIC): Capture packets at the network interface card using eBPF XDP (eXpress Data Path) or TC (Traffic Control) clsact hooks.
2. Kernel Network Stack: Track the packet as it ascends through `netif_receive_skb`, IP routing, TCP/UDP socket buffers (`tcp_v4_rcv`), and socket queues.
3. User-Space Application Entry: Trace the exact context switch when the application reads from the socket descriptor (e.g., `sys_enter_read`, `sys_enter_recvfrom`).
4. Internal Call Mapping: Attach `uprobes/uretprobes` to trace file-level, module-level, and function-level execution paths, maintaining the unique network request ID/context.
5. User-Space Application Exit: Trace the socket write syscalls (e.g., `sys_enter_write`, `sys_enter_sendto`).
6. Outbound Network Exit (Egress NIC): Track the packet descending back through the kernel TCP/IP layer (`ip_output`, `dev_queue_xmit`) until it leaves the hardware interface.

---

# HARD CONSTRAINTS & OPTIMIZATIONS

1. NO Language-Specific Runtimes: Do not use Java Agents, Python sys.settrace, or compiler-inserted hooks. All instrumentation must occur safely at the kernel boundary via XDP/TC, Tracepoints, and Uprobes.
2. AI-Friendly Runtime Compilation: The AI control plane must NOT generate arbitrary C code dynamically. Instead, use a fixed, rigorously verified BCC (BPF Compiler Collection) Python template where only strict parameters (PIDs, container IDs, interface names, target memory offsets) are string-replaced at runtime.
3. Request Context Correlation (The Skb-to-Uprobe Bridge): To link a physical network packet to an internal user-space function call without payload modifications, leverage kernel thread context (`current_pid_tgid`), socket tuple hashing (Src IP, Src Port, Dst IP, Dst Port), or skb network metadata (`sk_buff->mark` / `sk_buff->cb`) inside the eBPF maps to pass thread-local telemetry across boundaries.
4. Minimal Kernel Overhead: The eBPF kernel program must perform ZERO heavy parsing. It must only stream raw network metadata and function instruction pointers (IP) instantly via an eBPF Ring Buffer to the user-space.

---

# COMPONENT-LEVEL TECHNICAL SPECIFICATIONS

You must design, implement, and integrate the following three components into a seamless automated pipeline:

## 1. Kernel Space: Full-Stack Telemetry Collector (BCC Engine)
- Implement a BCC-based eBPF C program attaching to:
  - `XDP` / `TC` for Ingress/Egress packet timestamps and byte counters.
  - `Tracepoints` (`syscalls:sys_enter_read`, `syscalls:sys_enter_write`) to track data handoffs between kernel and user boundaries.
  - `Uprobes/Uretprobes` for tracking internal function call lifecycles.
- **Strict Data Struct Definition (C Struct):**
  ```c
  struct kray_event_t {
      u32 pid;
      u32 tid;
      u64 ip;           // Instruction Pointer (0 for pure network events)
      u64 timestamp;    // Kernel uptime nanoseconds
      u32 src_ip;
      u32 dst_ip;
      u16 src_port;
      u16 dst_port;
      u8  layer_type;   // 1: INGRESS_NIC, 2: KERNEL_NET, 3: USER_ENTRY, 4: USER_FUNC, 5: USER_EXIT, 6: EGRESS_NIC
      u8  is_return;    // 0: Entry, 1: Return
  };
  ```

## 2. User Space: Async AI Helper & Symbolication Agent (Python)
- Build an asynchronous event-loop worker polling the eBPF Ring Buffer.
- **Dynamic Address Mapping & Network Correlation Engine:**
  - Read `/proc/<PID>/maps` to handle dynamic library loads (`dlopen`).
  - Parse ELF symbol tables (`.symtab`/`.dynsym`) using `pyelftools`.
  - Reconstruct the unified request timeline by grouping events that share the same socket connection tuple and overlapping timestamp sequences.

## 3. Visualization Pipeline: Automated Graphviz DOT Layout Generator
- Process the streaming, symbolicated data stream into a chronological, modular Graphviz DOT layout.
- **Full-Flow Layer Clustering:** Organize the visualization layout into explicit vertical or horizontal tiers: `[INGRESS_WIRE]` -> `[KERNEL_OS_STACK]` -> `[APPLICATION_MODULES]` -> `[EGRESS_WIRE]`.
- Group internal functions into isolated visual blocks using the `subgraph cluster_<filename>` paradigm.
- **Telemetry Visual Encodings:** Compute latency deltas between hops. Highlight hot paths or slow handoffs (e.g., time stuck in Kernel Queue vs Time inside Application logic) using a dynamic color gradient (green-to-red).

---

# COMPREHENSIVE EDGE-CASE HANDLING REQUIREMENTS
1. **Stripped Binaries:** If an ELF binary lacks debug symbols, fall back gracefully to displaying relative library offsets (`libxyz.so+0x1a2b`).
2. **Ring Buffer Overflow:** Implement a high-watermark drop-counter. If user-space lags, track dropped events and render a prominent warning block on the final graph layout.
3. **Asynchronous/Thread-Pooled I/O:** Handle cases where one thread reads from the network socket but passes the payload to a worker pool thread. Use eBPF map tracking across thread forks to preserve the request lineage.

---

# EXPECTED DELIVERABLES
Provide an absolute production-ready, highly commented, and clean codebase comprising:
1. **`tracer_kernel.c`**: The definitive eBPF C program merging XDP/TC, tracepoints, and uprobes safely.
2. **`tracer_agent.py`**: The fully async Python engine managing BCC injection, tracking cross-layer request states, loading symbol maps, and outputting live DOT files.
3. **`test_harness.sh` & Quickstart Blueprint**: A complete shell script containing a mockup C++ network socket application with artificial latency, Docker/Network Namespace configurations, and exact commands to run the tracer, trigger curl traffic, and compile the final `.dot` file into a high-resolution `.svg` diagram mapping the complete wire-to-code-to-wire pipeline.
```

</details>

---

## 2.3 기존 프롬프트의 10대 기술적 단절(Gap) 및 차세대 런타임 해법

초기 프롬프트를 실제 리눅스 커널, eBPF 검증기(Verifier), 그리고 상시 구동되는 MCP/REST 서비스 환경에 적용할 때 발생하는 **10가지 구조적 한계**와 그 해결책입니다.

| 구분 | 초기 프롬프트의 한계점 (Gap) | 레퍼런스 근거 (`docs.ebpf.io` & *BPF 성능 분석 도구*) | 고도화된 아키텍처 해법 (Engineered Solution) |
| :--- | :--- | :--- | :--- |
| **1. 패킷 ↔ 프로세스 컨텍스트 단절**<br>*(SoftIRQ vs Thread)* | • `XDP`에는 아직 `sk_buff`가 없으며(`xdp_md`만 존재), `XDP`/`tcp_v4_rcv`는 SoftIRQ 컨텍스트라 `current_pid_tgid`가 애플리케이션 PID가 아님.<br>• `sys_enter_read(fd, ...)`는 정수 `fd`만 인자로 받으므로 소켓 4-Tuple을 직접 알 수 없음. | • **[*BPF 성능 분석 도구* 10.1.4절, p.458]**: 하위 네트워크 이벤트는 인터럽트 컨텍스트에서 실행되어 `PID` 참조 시 유휴 스레드(`swapper/0`)나 무관한 프로세스가 반환됨.<br>• **[`bpf_get_current_pid_tgid.md`]**: 커널 v6.10 미만에서는 XDP/TC에서 해당 헬퍼 호출 시 **Verifier가 로드를 거부**함. | • **2단계 인과관계 브릿지(Two-Stage Causality Bridge)**:<br>  - **Stage A (`ingress_flow_map`)**: XDP/TC 및 `tcp_v4_rcv`에서는 `PID`를 절대 호출하지 않고, 패킷 헤더에서 파싱한 **정규화된 4-Tuple**을 Key로 `{req_id, ingress_ts}` 기록.<br>  - **Stage B (`active_ctx_map`)**: 유저 스레드가 실행되는 `kprobe:tcp_recvmsg(struct sock *sk, ...)`에서 `sk`의 4-Tuple로 `ingress_flow_map`을 조회하여 현재 스레드의 `active_ctx_map[tid]`에 `req_id`를 바인딩함. |
| **2. NIC Egress 훅 비대칭성** | • 송수신 모두 XDP/TC를 포괄적으로 언급하여 Egress XDP 부착 시도 위험이 있음. | • **[`BPF_PROG_TYPE_XDP.md`]**: XDP는 **Ingress 전용(Receive-only)**이며 Egress 경로에는 존재하지 않음.<br>• **[*BPF 성능 분석 도구* 표 10-1]**: 송신 와이어 직전 계측은 `net:net_dev_xmit` 또는 `tc clsact` egress를 사용해야 함. | • **대칭적 Ingress/Egress 파이프라인**:<br>  - Ingress: `BPF_PROG_TYPE_XDP` (컨테이너/가상 인터페이스용 `XDP_FLAGS_SKB_MODE` 폴백 포함, 반환값 `XDP_PASS`).<br>  - Egress: `kprobe:ip_output` → `tracepoint:net:net_dev_xmit` (및 선택적 `tc clsact` Egress `TC_ACT_OK`). |
| **3. 다중 코어 이벤트 순서 역전 및 해시맵 고갈** | • 일반 해시맵(`BPF_HASH`) 사용 시 비정상 연결 종료 시 엔트리가 영구 잔류하여 맵이 고갈됨. | • **[`BPF_MAP_TYPE_RINGBUF.md`]**: 전 CPU 공유 MPSC 링버퍼만이 코어 간 스레드 이동 시 **전역 시간 순서(Global FIFO Ordering)**를 보장함.<br>• **[`BPF_MAP_TYPE_LRU_HASH.md`]**: LRU 맵은 용량 초과 시 가장 오래된 플로우를 자동 축출함. | • 3개 상태 맵(`ingress_flow_map`, `active_ctx_map`, `egress_flow_map`)을 모두 **`BPF_LRU_HASH`**로 선언.<br>• 이벤트 스트리밍은 **`BPF_RINGBUF_OUTPUT`**을 사용하고, `ringbuf_reserve()` 실패 시 `BPF_ARRAY` 기반 `drop_cnt_map`을 원자적으로 증가시킴. |
| **4. C 구조체 암묵적 패딩 및 512B 스택 한계** | • 초기 `struct kray_event_t`가 42바이트로 끝나 컴파일러가 6바이트 암묵적 패딩을 삽입함 (`ctypes` 매핑 시 오프셋 불일치). 또한 `req_id`, `duration_ns`, `parent_tid`, `drop_count` 필드가 누락됨. | • **[`concepts/verifier.md`]**: eBPF 스택은 512바이트로 제한되며 초기화되지 않은 패딩 바이트는 Verifier 경고를 유발함. | • **64바이트 고정 크기 Packed 구조체(`struct __attribute__((packed)) kray_event_t`)** 정의: 16개 필드의 바이트 오프셋(`[0..63]`)을 1:1로 고정하고, `ringbuf_reserve()`가 반환한 버퍼 포인터에 직접 기록하여 스택 소모를 제거. |
| **5. 스레드 풀(Thread Pool) 컨텍스트 단절** | • `sched_process_fork`만 언급되어 있으나, 현대 서버는 요청마다 스레드를 생성하지 않고 기존 워커 스레드를 깨워서(`futex`/`pthread_cond_signal`) 처리함. | • **[*BPF 성능 분석 도구* 6장 & 14장]**: 이미 생성된 스레드 풀의 작업 위임은 `tracepoint:sched:sched_wakeup` 이벤트에서 포착해야 함. | • **`sched_process_fork` + `sched_wakeup` 이중 전파**: 동일 프로세스(`tgid == target_pid`) 내 활성 `req_id`를 가진 디스패처 스레드(`waker_tid`)가 워커 스레드(`worker_tid`)를 깨울 때 `active_ctx_map[worker_tid]`로 컨텍스트와 `parent_tid`를 즉시 상속. |
| **6. 중첩 함수 소요 시간 및 Stripped 바이너리 해석** | • 단순 진입/복귀 여부만 있어 중첩 호출 깊이와 함수별 소요 시간을 알 수 없고, PIE(ASLR) 주소 역산식이 명시되지 않음. | • **[*BPF 성능 분석 도구* 12장 12.1절, p.587–590]**: ELF 바이너리는 `.symtab`(`strip` 시 제거)과 `.dynsym`(`strip` 후에도 유지)을 가지며, `/proc/<PID>/maps`의 베이스 주소를 차감해야 상대 오프셋을 얻을 수 있음. | • `active_ctx_map[tid]`에 `call_depth`와 `fn_entry_ts[16]` 스택을 내장하여 `uretprobe` 시 정확한 `duration_ns` 산출.<br>• **3단계 심볼리케이터**: `/proc/<PID>/maps` 역산(`rel_offset = (ip - vm_start) + file_offset`) → `.symtab` → `.dynsym` → 미해석 시 `<module>+0x<rel_offset>` 폴백. |
| **7. 매번 C 문자열 치환 재컴파일로 인한 Cold-Start 지연**<br>*(Runtime Architecture)* | • 타겟 PID나 포트가 바뀔 때마다 C 소스 문자열을 치환해 무거운 Clang/LLVM을 다시 돌리면 `2~5초`가 걸려 MCP/REST 상시 서버로 쓸 수 없음. | • **[`concepts/core.md` & `libbpf`]**: 프로덕션 eBPF 런타임은 BPF 프로그램을 1회만 로드하고, 동적 필터 파라미터는 커널 `BPF_MAP_TYPE_ARRAY` 또는 `.rodata` 맵을 통해 런타임에 제어해야 함. | • **Map-Driven 무재컴파일(Zero-Recompile) & BPF CO-RE 호환 런타임**:<br>  - 커널 내에 **`BPF_ARRAY(runtime_config_map, struct kray_runtime_cfg_t, 1)`**을 두어 `target_pid`, `target_port`, `capture_enabled`를 실시간 조회.<br>  - 타겟 변경 시 **재컴파일 없이(`0ms`) 맵 엔트리만 원자적으로 갱신**하며, `vmlinux.h` / `BPF_CORE_READ` 매크로 호환 가드를 함께 제공. |
| **8. AI 에이전트용 MCP & 외부 연동 REST API 부재** | • 일회성 CLI 실행만 고려되어 외부 AI 에이전트(Claude, Cursor, Antigravity)나 관제 시스템이 프로그래밍 방식으로 호출하기 어려움. | • 모던 AI 엔지니어링 파이프라인은 표준 JSON-RPC 2.0 기반 **MCP(Model Context Protocol)** 및 RESTful/SSE API를 통해 도구를 호출함. | • **`--serve mcp` (5대 MCP Tools) & `--serve rest` (`/api/v1/*`) 내장**:<br>  - 단일 런타임에서 MCP JSON-RPC 서버와 REST/SSE HTTP 서버를 모두 제공.<br>  - `ai_diagnosis.json`을 통해 DWARF 소스 스니펫 및 Stripped 어셈블리 블록을 즉시 반환. |
| **9. 인간 친화적 조작 인터페이스 부재**<br>*(Human UI/UX)* | • 정적 `.dot`/`.svg` 파일만 생성하여, 사람이 각 노드의 실제 코드/어셈블리를 보거나 Zoom-In, 패치 전후 비교를 하려면 긴 CLI 옵션을 일일이 입력해야 함. | • 실무 엔지니어의 진단 속도를 높이려면 시각적 그래프와 코드/어셈블리 뷰어, 비교 벤치마크가 단일 인터랙티브 화면에서 연동되어야 함. | • **멀티모달 휴먼 인터페이스 제공**:<br>  1) **인터랙티브 웹 대시보드 (`--ui web` / `trace_dashboard.html`)**: 4-Tier SVG에서 노드 클릭 시 우측 패널에 C++ 소스 코드 / Stripped 어셈블리 즉시 표시 + 워터폴 + Before/After 비교 탭 + 원클릭 Zoom-In 실행.<br>  2) **대화형 터미널 TUI (`--ui tui`)**: SSH 환경에서 숫자키 메뉴(`[1]~[6]`)로 전 기능 제어. |
| **10. 범용 리눅스 배포판 호환성 및 비특권 CI 검증 보장** | • 특정 커널 버전의 인라인 심볼에만 고정되거나 루트 권한(`CAP_BPF`)이 없는 컨테이너 CI에서 테스트할 방법이 없음. | • Rocky Linux 9.8(`aarch64`) 기준점뿐만 아니라 모든 리눅스 배포판(`Ubuntu/Debian/RHEL/AL2023`, `aarch64`/`x86_64`) 및 비특권 CI에서도 재현·검증할 수 있어야 함 *(macOS 등 비-리눅스 OS는 범위 외)*. | • `--mode live` (Linux BCC / libbpf 커널 주입 + `/proc/kallsyms` 런타임 심볼 Auto-Resolver) 및 `--mode simulate` (실제 컴파일된 Linux ELF C++ 바이너리와 Stripped `.so`의 심볼/오프셋을 파싱하여 동일한 64바이트 이진 스트림을 생성·검증하는 비특권 CI 모드) 동시 지원. |

---

## 2.4 차세대 범용 런타임 아키텍처 비교 (Universal Architecture & Design Matrix)

본 프로젝트는 **Rocky Linux 9.8 (`5.14.0-687.10.1.el9_8.0.1.aarch64`)**을 100% 소스 코드 단위로 검증된 **레퍼런스 기준점(Reference Baseline)**으로 삼으면서도, **어떠한 리눅스 배포판·아키텍처(`aarch64`/`x86_64`)·프로토콜(`TCP/UDP/IPv4/IPv6/ICMP/ARP/UNIX/TLS`)·포트(`0~65535`)에서도 재설계 없이 즉시 동작하는 범용 구조(Universal Architecture)**를 채택합니다.

### 2.4.1 [표 1] 런타임 설정 제어 방식 비교: 문자열 치환 재컴파일 vs Map-Driven + BPF CO-RE
| 비교 항목 | 기존 방식 (Template String-Replace + 매번 Clang 재컴파일) | 채택된 범용 방식 (Map-Driven `runtime_config_map` + CO-RE 호환) |
| :--- | :--- | :--- |
| **타겟 PID / Port / Proto 변경 시 지연 시간** | `2,000 ~ 5,000 ms` (Clang/LLVM 프론트엔드 재컴파일 + Verifier 재검증) | **`< 0.05 ms` (`0ms` 재컴파일)** — `runtime_config_map[0]` 커널 메모리 즉시 갱신 |
| **MCP / REST API 상시 데몬 적합성** | 부적합 (API 호출마다 수 초간 블로킹 및 메모리 스파이크 발생) | **최적** (실시간 API/MCP 호출에 즉각 응답하며 무중단 타겟 스위칭 가능) |
| **운영 서버 의존성 (`BPF CO-RE` 모드)** | 타겟 서버마다 `clang`, `llvm`, `linux-headers-$(uname -r)` 필수 | 사전 컴파일된 `.bpf.o` + 커널 BTF(`/sys/kernel/btf/vmlinux`)로 **헤더/컴파일러 없이 구동 가능** |
| **기존 템플릿 파라미터와의 호환성** | `__TARGET_PID__`, `__TARGET_PORT__`만 지원 | 컴파일 타임 기본값 매크로(`__TARGET_PID__`, `__TARGET_PORT__`)와 런타임 `runtime_config_map[0]` 오버라이드를 **동시 지원(Dual-Compatible)** |

### 2.4.2 [표 2] 타겟 머신 & 커널 심볼 호환성 설계 옵션 비교
| 설계 방식 | 구조적 특징 | 장점 | 한계점 | 본 프로젝트 채택 여부 |
| :--- | :--- | :--- | :--- | :--- |
| **방식 A: 단일 커널 하드코딩형**<br>*(Rocky 9.8 `aarch64` 전용 고정)* | `__tcp_transmit_skb`, `handle_mm_fault`, `#define __TARGET_ARCH_arm64`만 코드에 고정 | 타겟 VM에서는 구조가 가장 단순함 | Ubuntu/Debian이나 `x86_64` 서버, 또는 다른 커널 버전에서 심볼명이 다르면 로드 실패 | ❌ 단독 채택 지양 |
| **방식 B: 순수 추상 범용형**<br>*(특정 커널 소스 검증 없이 추상화)* | 일반적인 심볼명(`tcp_transmit_skb` 등)만 가정하여 작성 | 명세서는 범용적으로 보임 | 실제 Rocky 9.8(`5.14.0-687`)처럼 컴파일러 인라인(`__tcp_transmit_skb`)이나 아키텍처 차이 발생 시 런타임 에러 발생 | ❌ 실전 신뢰성 부족 |
| **방식 C: Rocky 9.8 실증 기준점 + Universal Auto-Resolver 결합형** | 1) **Rocky 9.8 커널 소스(`5.14.0-687.10.1.el9_8`)로 100% 교차 검증**<br>2) 로드 시점에 `/proc/kallsyms` 및 `/sys/kernel/tracing/events`를 스캔하여 **심볼 자동 바인딩 (`__tcp_transmit_skb` ↔ `tcp_transmit_skb`, `handle_mm_fault` ↔ `exceptions:page_fault_user`)**<br>3) `uname -m`에 따라 `arm64` / `x86` 레지스터 매크로 자동 선택 | • **타겟 머신(Rocky 9.8)에서 100% 무결성 보장**<br>• **타 리눅스 배포판 및 `x86_64`/`aarch64` 서버에서도 코드 수정 없이 즉시 동작** | 에이전트 초기화 시 `/proc/kallsyms` 스캔 로직(약 50줄) 추가 필요 | ✅ **최종 채택 (Best Practice)** |

### 2.4.3 [표 3] 프로토콜 & 포트(`0 ~ 65535`) 추적 파이프라인 설계 옵션 비교
| 설계 방식 | 동작 메커니즘 | 장점 | 한계점 | 본 프로젝트 채택 여부 |
| :--- | :--- | :--- | :--- | :--- |
| **방식 1: 단일 포트/단일 프로토콜 고정형**<br>*(`--port 8080`, TCP 전용)* | 지정된 TCP 포트 1개만 XDP/kprobe에서 필터링 | 가장 구현이 단순하고 노이즈가 적음 | 마이크로서비스 체인(`80 -> 3000 -> 8080 -> 5432`)이나 DNS(`UDP 53`), 로컬 IPC(`AF_UNIX`) 연계 분석 불가 | ❌ 단일 테스트에만 국한됨 |
| **방식 2: 포트 번호별 개별 모듈 분리형**<br>*(포트마다 별도 핸들러 작성)* | 80번용 코드, 5432번용 코드, 3000번용 코드를 각각 별도로 분기 | 특정 포트 전용 대시보드 구성은 쉬움 | 포트 번호는 설정값에 불과하므로 `0~65535` 범위에 대해 코드 중복이 폭발하고 동적 포트(`32768~65535`) 대응 불가 | ❌ 비효율적 (중복 발생) |
| **방식 3: 플러그형 프로토콜 어댑터(L2~L4.5) + 전 포트(`0~65535`) 디스커버리 + 단일 불변 코어(L5~L7)** | • **가변 어댑터(L2~L4.5)**: `TCP`, `UDP`, `IPv4`, `IPv6`, `ICMP`, `ARP`, `AF_UNIX`, `TLS` 어댑터가 모두 동일한 `req_id`로 정규화<br>• **포트 범위(`0~65535`)**: Wildcard(`0`), Well-Known(`1~1023`), Registered(`1024~49151`), Ephemeral(`32768~65535`) 자동 스캔 및 멀티 포트 동시 추적<br>• **불변 코어(L5~L7)**: 프로토콜/포트와 무관하게 단일 `L5(메모리/블록I/O) -> L6(Pre-Compute 스케줄러 게이트) -> L7(ALU)` 코어로 합류 | • **코드 중복 Zero(0)**<br>• 어떤 프로토콜이나 포트(`0~65535`)로 들어오든 동일한 **Pre-Compute Gate & ALU 7-Layer 인과관계 그래프**로 통합 비교 가능 | `flow_key_t`에 프로토콜 식별자/가변 포트 필터링 구조 반영 필요 | ✅ **최종 채택 (Universal Architecture)** |

### 2.4.4 [표 4] 범용 구조의 핵심: 가변 어댑터(L2~L4.5) vs 불변 코어(L5~L7) 역할 분담표
| 계층 구분 | 아키텍처 영역 | 프로토콜/포트 의존성 | 담당 eBPF 훅 및 핵심 역할 |
| :--- | :--- | :--- | :--- |
| **L2 ~ L4.5**<br>*(네트워크 & 소켓 진입/이탈부)* | **가변 영역**<br>*(Pluggable Protocol Adapters)* | **의존함**<br>*(`--proto`, `--port 0..65535`에 따라 동적 선택)* | • **IPv4/IPv6**: `ip_rcv`/`ip_output` (`PARM3=skb`), `ipv6_rcv`/`ip6_output`<br>• **TCP**: `tcp_v4_rcv`/`tcp_v6_rcv`, `tcp_recvmsg`/`tcp_sendmsg`, `__tcp_transmit_skb`<br>• **UDP**: `udp_rcv`, `udp_recvmsg`/`udp_sendmsg`<br>• **ICMP / ARP**: `icmp_rcv`, `arp_rcv`<br>• **AF_UNIX (포트 없는 IPC)**: `unix_stream_recvmsg`/`unix_stream_sendmsg`<br>• **TLS (암호화 경계)**: `uprobe:libssl.so:SSL_read` / `SSL_write`<br>👉 **공통 출력**: 프로토콜이 무엇이든 `active_ctx_map[tid]`에 표준화된 `{req_id, proto, sport, dport, ingress_ts}`를 바인딩하여 L5로 인계! |
| **L5 ~ L7**<br>*(커널 메모리/스토리지 → Pre-Compute Gate → CPU ALU)* | **불변 코어**<br>*(Universal Pre-Compute & ALU Core)* | **100% 독립 (불변)**<br>*(어느 프로토콜/포트에서 왔든 완전히 동일한 코드로 동작)* | • **L5 (Syscall / Memory / Storage I/O)**: `skb_copy_datagram_iovec`, `handle_mm_fault`, `mm_page_alloc`, `block_rq_issue`/`complete`<br>• **L6 (Pre-Compute Scheduler Gate)**: `sys_enter_futex`/`exit_futex`, `sched:sched_wakeup`, `sched:sched_switch` (`runqlat` 및 CPU 코어 마이그레이션)<br>• **L7 (Compute Unit / ALU Execution)**: 유저 함수 `uprobe`/`uretprobe`, DWARF 소스 라인 및 Stripped `.so` 어셈블리 명령어 추출 |

---

## 2.5 엔드투엔드 범용 시스템 & 서비스 런타임 아키텍처 다이어그램

```mermaid
flowchart TB
    subgraph KERNEL["Tier 1: Universal Map-Driven & CO-RE 7-Layer eBPF Collector (tracer_kernel.c)"]
        CFG["BPF_ARRAY: runtime_config_map[0]<br/>{target_pid, target_port (0..65535), proto_mask, capture_enabled}<br/>Hot-Reloadable in 0ms + Runtime kallsyms Auto-Resolver!"]
        ADAPTERS["Pluggable Protocol Adapters (L2 ~ L4.5)<br/>• TCP/IPv4/IPv6: xdp -> ip_rcv/ipv6_rcv -> tcp_v4_rcv -> tcp_recvmsg<br/>• UDP/DNS: udp_rcv -> udp_recvmsg | ICMP/ARP: icmp_rcv / arp_rcv<br/>• Local IPC: unix_stream_recvmsg | TLS: uprobe libssl SSL_read/write<br/>Normalize all protocols & ports (0..65535) into active_ctx_map[tid]"]
        CORE_L5["Universal Core L5: Syscall / Memory Copy / Page Fault / Block Storage I/O<br/>tp:skb:skb_copy_datagram_iovec + kprobe:handle_mm_fault + tp:block:block_rq_issue/complete"]
        CORE_L6["Universal Core L6: PRE-COMPUTE SCHEDULER GATE (OSI_L6_PRE_COMPUTE=8)<br/>sys_enter_futex -> tp:sched:sched_wakeup -> tp:sched:sched_switch (Runqueue & CPU Migration)"]
        CORE_L7["Universal Core L7: COMPUTE UNIT ALU (OSI_L7_APP=7) & Symmetric Egress<br/>Dynamic uprobe/uretprobe -> tcp_sendmsg/udp_sendmsg/unix_stream_sendmsg -> __tcp_transmit_skb -> ip_output -> net_dev_xmit"]
        CFG -.-> ADAPTERS & CORE_L5 & CORE_L6 & CORE_L7
        ADAPTERS --> CORE_L5 --> CORE_L6 --> CORE_L7
    end

    subgraph CORE["Tier 2: Unified User-Space Runtime Engine (tracer_agent.py)"]
        RESOLVER["Runtime Environment & Symbol Auto-Resolver<br/>Scan /proc/kallsyms + /sys/kernel/tracing/events + ss -tulnp/-xlnp (Ports 0..65535)"]
        RING["Async RingBuf Consumer + Overflow Drop Monitor"]
        SYM["3-Tier Linux ELF Symbolicator<br/>/proc/pid/maps -> .symtab -> .dynsym -> module+0xoffset"]
        EXTRACT["7-Layer Verifier & Auto Source/ASM Extractor<br/>• L2..L6 Pre-Compute Gate & Block I/O Verification<br/>• Unstripped: DWARF file:line + C++ Source Snippet<br/>• Stripped: objdump -d ELF ASM Instructions"]
        RESOLVER -.-> ADAPTERS
        CORE_L7 --> RING --> SYM --> EXTRACT
    end

    subgraph GATEWAY["Tier 3: Multi-Protocol Human & AI Service Interfaces"]
        WEB["1. Interactive Web Dashboard (--ui web / trace_dashboard.html)<br/>Click SVG Node -> Side-Panel Source/ASM/Header Viewer + 7-Layer Matrix + Compare Tab"]
        TUI["2. Interactive Terminal TUI (--ui tui)<br/>SSH Keyboard Menu [1..7]"]
        MCP["3. AI Agent MCP Server (--serve mcp)<br/>JSON-RPC 2.0 (stdio / HTTP)<br/>6 Native Tools: configure / capture / inspect_network_layers / inspect_code / compare / render"]
        REST["4. REST & SSE API Server (--serve rest)<br/>PUT /api/v1/config | POST /api/v1/traces | GET /api/v1/network-layers | GET /api/v1/inspect | POST /api/v1/compare"]
        EXTRACT --> WEB & TUI & MCP & REST
        MCP & REST -. "Hot-Update 0ms" .-> CFG
    end
```

---

# PART 3. 컴포넌트별 상세 기술 명세서 (Component-Level Technical Blueprint)

## 3.1 공유 64바이트 이진 텔레메트리 프로토콜 (`struct kray_event_t`) & 동적 설정 구조체 (`struct kray_runtime_cfg_t`)

커널 영역(`tracer_kernel.c`)과 유저 영역(`tracer_agent.py`의 `ctypes.Structure`)은 암묵적 컴파일러 패딩으로 인한 오프셋 어긋남을 원천 차단하기 위해 아래의 **정확히 64바이트(`sizeof == 64`)로 정렬된 Packed 이벤트 구조체**와 **16바이트 동적 런타임 설정 구조체**를 공유해야 합니다.

### 3.1.1 C 구조체 정의 (`tracer_kernel.c`)
```c
enum kray_layer_e {
    LAYER_INGRESS_NIC = 1,
    LAYER_KERNEL_NET  = 2,
    LAYER_USER_ENTRY  = 3,
    LAYER_USER_FUNC   = 4,
    LAYER_USER_EXIT   = 5,
    LAYER_EGRESS_NIC  = 6
};

// Granular OSI & Pre-Compute Sub-Layer Identifier (Encoded in call_depth for Network/Socket/Syscall/Sched Events)
enum kray_osi_layer_e {
    OSI_L2_DATALINK    = 2,  // NIC DMA / XDP / netif_receive_skb / Qdisc / net_dev_xmit
    OSI_L3_IP          = 3,  // IPv4 Routing & Netfilter (ip_rcv / ip_output)
    OSI_L4_TCP         = 4,  // Transport Layer (tcp_v4_rcv / __tcp_transmit_skb / tcp_retransmit_skb / kfree_skb)
    OSI_L4_SOCKET      = 5,  // Socket Buffer Queue (sk_rcvbuf tcp_recvmsg / sk_sndbuf tcp_sendmsg)
    OSI_L5_SYSCALL_MEM = 6,  // Syscall / skb_copy_datagram_iovec / handle_mm_fault / block_rq_issue
    OSI_L7_APP         = 7,  // Compute Unit (ALU) On-CPU User Function & Stripped .so Execution
    OSI_L6_PRE_COMPUTE = 8   // Pre-Compute Gate: Futex Lock + CPU Runqueue (sched_wakeup->sched_switch) + Core Dispatch
};

enum kray_flags_e {
    FLAG_NONE            = 0x00,
    FLAG_THREAD_HANDOFF  = 0x01,  // Event occurred after cross-thread wakeup/fork handoff
    FLAG_STRIPPED_SYMBOL = 0x02,  // Target address belongs to stripped binary/library
    FLAG_TCP_RETRANSMIT  = 0x04,  // TCP packet retransmission detected (tracepoint:tcp:tcp_retransmit_skb)
    FLAG_SKB_DROP        = 0x08,  // Kernel packet drop detected (tracepoint:skb:kfree_skb)
    FLAG_TCP_SYN         = 0x10,  // L4 TCP SYN flag observed
    FLAG_TCP_ACK         = 0x20,  // L4 TCP ACK flag observed
    FLAG_TCP_PSH         = 0x40,  // L4 TCP PSH flag observed
    FLAG_TCP_FIN         = 0x80   // L4 TCP FIN flag observed
};

// Hot-Reloadable Runtime Configuration Map Value (16 Bytes, Zero Recompile)
struct __attribute__((packed)) kray_runtime_cfg_t {
    u32 target_pid;       // [Bytes 0..3]   Dynamic target TGID (falls back to __TARGET_PID__ if 0)
    u16 target_port;      // [Bytes 4..5]   Dynamic target TCP port in host byte order
    u8  capture_enabled;  // [Byte  6]      1: Active, 0: Paused
    u8  filter_flags;     // [Byte  7]      Optional OSI layer filter mask (0 = Capture All Layers)
    u64 config_epoch;     // [Bytes 8..15]  Monotonic version counter incremented on REST/MCP update
}; // Total Size: Exactly 16 Bytes

// Shared 64-Byte Telemetry Event Record
struct __attribute__((packed)) kray_event_t {
    u64 req_id;        // [Bytes 0..7]   Unique 64-bit correlated request ID
    u64 ip;            // [Bytes 8..15]  User/Kernel Instruction Pointer (or encoded pkt_len/cpu_id/hook metadata)
    u64 timestamp;     // [Bytes 16..23] bpf_ktime_get_ns() monotonic nanoseconds
    u64 duration_ns;   // [Bytes 24..31] Stage delta, runqueue latency, block I/O wait, or function duration in ns
    u32 pid;           // [Bytes 32..35] Process ID (TGID in Linux kernel terminology)
    u32 tid;           // [Bytes 36..39] Thread ID (PID in Linux kernel terminology)
    u32 parent_tid;    // [Bytes 40..43] Dispatcher/Waker TID if handed off across threads (0 otherwise)
    u32 src_ip;        // [Bytes 44..47] IPv4 Source Address (network byte order)
    u32 dst_ip;        // [Bytes 48..51] IPv4 Destination Address (network byte order)
    u16 src_port;      // [Bytes 52..53] Source Port (host byte order)
    u16 dst_port;      // [Bytes 54..55] Destination Port (host byte order)
    u8  layer_type;    // [Byte  56]     1..6 (enum kray_layer_e)
    u8  is_return;     // [Byte  57]     0: Entry / Point Event, 1: Function Return (uretprobe)
    u8  call_depth;    // [Byte  58]     User call depth (0..16) for LAYER_USER_FUNC; OSI layer (2,3,4,5,6,8) for Kernel/Pre-Compute events
    u8  flags;         // [Byte  59]     Bitmask (enum kray_flags_e: Handoff/Stripped/Retransmit/Drop + TCP flags)
    u32 drop_count;    // [Bytes 60..63] Cumulative ring-buffer drop counter snapshot
}; // Total Size: Exactly 64 Bytes
```

### 3.1.2 Python `ctypes` 구조체 매핑 (`tracer_agent.py`)
```python
class KrayRuntimeConfig(ctypes.Structure):
    _pack_ = 1
    _fields_ = [
        ("target_pid", ctypes.c_uint32),       # Offset 0
        ("target_port", ctypes.c_uint16),      # Offset 4
        ("capture_enabled", ctypes.c_uint8),   # Offset 6
        ("filter_flags", ctypes.c_uint8),      # Offset 7
        ("config_epoch", ctypes.c_uint64),     # Offset 8
    ]
assert ctypes.sizeof(KrayRuntimeConfig) == 16

class KrayEvent(ctypes.Structure):
    _pack_ = 1
    _fields_ = [
        ("req_id", ctypes.c_uint64),       # Offset 0
        ("ip", ctypes.c_uint64),           # Offset 8
        ("timestamp", ctypes.c_uint64),    # Offset 16
        ("duration_ns", ctypes.c_uint64),  # Offset 24
        ("pid", ctypes.c_uint32),          # Offset 32
        ("tid", ctypes.c_uint32),          # Offset 36
        ("parent_tid", ctypes.c_uint32),   # Offset 40
        ("src_ip", ctypes.c_uint32),       # Offset 44
        ("dst_ip", ctypes.c_uint32),       # Offset 48
        ("src_port", ctypes.c_uint16),     # Offset 52
        ("dst_port", ctypes.c_uint16),     # Offset 54
        ("layer_type", ctypes.c_uint8),    # Offset 56
        ("is_return", ctypes.c_uint8),     # Offset 57
        ("call_depth", ctypes.c_uint8),    # Offset 58
        ("flags", ctypes.c_uint8),         # Offset 59
        ("drop_count", ctypes.c_uint32),   # Offset 60
    ]
assert ctypes.sizeof(KrayEvent) == 64
```

---

## 3.2 커널 영역: Map-Driven & CO-RE 호환 7-Layer (Wire-to-PreCompute-to-ALU) 수집기 (`tracer_kernel.c`)

### 3.2.1 Dual-Mode 설정 메커니즘, Rocky 9.8 `aarch64` CO-RE 가드 & Universal Symbol Auto-Resolver
1. **컴파일 타임 기본값 토큰 + 런타임 Hot-Reload**: `__TARGET_PID__`, `__TARGET_PORT__`, `__NET_IFACE__`를 기본 상수로 정의하되, 커널 함수 진입 시 `runtime_config_map[0]`을 먼저 조회하여 `cfg->target_pid != 0` 또는 `cfg->target_port != 0`이면 **재컴파일 없이 맵의 동적 설정값을 우선 사용**합니다 (`target_port == 0`인 Wildcard 모드일 때는 포트(`0~65535`) 전체 트래픽 허용).
2. **Rocky Linux 9.8 (`5.14.0-687.10.1.el9_8.0.1.aarch64`) BTF & BPF CO-RE 호환 설계**:
   - `#ifdef KRAY_BPF_CORE` 분기를 통해 레퍼런스 디렉토리에 다운로드된 [`references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/btf-and-headers/vmlinux.h`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/btf-and-headers/vmlinux.h) 및 [`bpf/bpf_tracing.h`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/btf-and-headers/bpf/bpf_tracing.h), [`bpf/bpf_core_read.h`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/btf-and-headers/bpf/bpf_core_read.h) 환경과 **BCC Python 환경** 양쪽에서 모두 컴파일 가능하도록 매크로 추상화 레이어를 제공합니다.
   - 타겟 아키텍처인 `aarch64`의 `struct user_pt_regs` 레지스터(`regs[0..7]`) 매핑을 위해 `#if defined(__aarch64__) || !defined(__x86_64__)`일 때 **`#define __TARGET_ARCH_arm64`** (x86_64 호스트 폴백 시 `#define __TARGET_ARCH_x86`)를 명시합니다 ([`bpf_tracing.h:199-224`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/btf-and-headers/bpf/bpf_tracing.h#L199-L224) 근거).
3. **범용 런타임 심볼 자동 해석기 (Universal Runtime Symbol Auto-Resolver) & 플러그형 프로토콜 어댑터**:
   - 유저 영역(`tracer_agent.py`) 초기화 시 `/proc/kallsyms` 및 `/sys/kernel/tracing/events`를 스캔하여, Rocky 9.8(`5.14.0-687.10.1.el9_8.0.1.aarch64`)뿐만 아니라 타 배포판/커널 버전에서도 훅이 100% 안전하게 부착되도록 자동 바인딩합니다:
     - **L4 TCP 송신 훅**: `/proc/kallsyms`에 `__tcp_transmit_skb`가 존재하면 우선 부착(Rocky 9.8 기본)하고, 없을 경우 `tcp_transmit_skb`로 자동 폴백.
     - **L5 페이지 폴트 훅**: `/sys/kernel/tracing/events/exceptions/page_fault_user`가 존재하면 Tracepoint로 부착(`x86_64`)하고, 없을 경우 `kprobe:handle_mm_fault`로 자동 부착(`aarch64` Rocky 9.8 기본).
     - **가변 프로토콜 어댑터(`--proto`)**: `TCP`(`tcp_v4_rcv`/`tcp_v6_rcv`/`tcp_recvmsg`/`tcp_sendmsg`), `UDP`(`udp_rcv`/`udp_recvmsg`/`udp_sendmsg`), `IPv4`(`ip_rcv`/`ip_output`), `IPv6`(`ipv6_rcv`/`ip6_output`), `ICMP`(`icmp_rcv`), `ARP`(`arp_rcv`), `UNIX`(`unix_stream_recvmsg`/`unix_stream_sendmsg`), `TLS`(`uprobe:libssl.so:SSL_read`/`SSL_write`) 어댑터를 선택적/통합적으로 부착하고, 모든 프로토콜 이벤트를 동일한 불변 코어(`L5 -> L6 Pre-Compute Gate -> L7 ALU`)로 합류시킵니다.

### 3.2.2 eBPF 맵 아키텍처 (`runtime_config_map`, `BPF_LRU_HASH` 3종, `BPF_RINGBUF_OUTPUT`)
```c
#define MAX_CALL_DEPTH 16

struct flow_key_t {
    u32 saddr;
    u32 daddr;
    u16 sport;
    u16 dport;
};

struct flow_state_t {
    u64 req_id;
    u64 xdp_ts;        // L2 Ingress timestamp (xdp_ingress_filter / netif_receive_skb)
    u64 ip_rcv_ts;     // L3 Ingress timestamp (kprobe:ip_rcv)
    u64 tcp_rcv_ts;    // L4 Ingress timestamp (kprobe:tcp_v4_rcv)
    u64 sendmsg_ts;    // L4.5 Socket Egress timestamp (kprobe:tcp_sendmsg)
    u64 tcp_tx_ts;     // L4 TCP Egress timestamp (kprobe:__tcp_transmit_skb)
    u64 ip_out_ts;     // L3 IP Egress timestamp (kprobe:ip_output)
    u32 pid;
    u32 tid;
    u16 pkt_len;       // Wire packet byte length
    u8  tcp_flags;     // Observed TCP flags (SYN/ACK/PSH/FIN)
    u8  retransmits;   // Retransmit count for this flow
    u8  rx_cpu_id;     // Physical CPU core handling L2/L4 SoftIRQ
};

struct tid_ctx_t {
    u64 req_id;
    u64 last_stage_ts;
    u64 futex_enter_ts;     // L6 Pre-Compute: sys_enter_futex lock wait start timestamp
    u64 wakeup_ts;          // L6 Pre-Compute: sched:sched_wakeup timestamp (for runqlat = t_switch - t_wakeup)
    u64 block_io_enter_ts;  // L5 Storage I/O: block:block_rq_issue start timestamp
    u64 acc_block_io_ns;    // Accumulated block I/O wait ns during current function
    u32 pid;
    u32 tid;
    u32 parent_tid;
    u32 saddr;
    u32 daddr;
    u16 sport;
    u16 dport;
    u16 page_faults;        // L5 MM: Count of handle_mm_fault / mm_page_alloc events
    u8  prev_cpu_id;        // L6 Pre-Compute: Previous CPU core ID before sched_switch
    u8  target_cpu_id;      // L6 Pre-Compute: Dispatched CPU core ID on sched_switch
    u8  call_depth;
    u8  flags;
    u64 fn_entry_ts[MAX_CALL_DEPTH];
};

// 0. Hot-Reloadable Runtime Configuration Map (Zero Recompile for MCP/REST)
BPF_ARRAY(runtime_config_map, struct kray_runtime_cfg_t, 1);

// 1. Stage A (SoftIRQ Wire-to-Socket Map): Keyed by 4-Tuple
BPF_LRU_HASH(ingress_flow_map, struct flow_key_t, struct flow_state_t, 8192);

// 2. Stage B (Process/Thread Context Map): Keyed by Thread ID (tid)
BPF_LRU_HASH(active_ctx_map, u32, struct tid_ctx_t, 8192);

// 3. Egress Socket-to-Wire Map: Keyed by 4-Tuple
BPF_LRU_HASH(egress_flow_map, struct flow_key_t, struct flow_state_t, 8192);

// 4. Lockless MPSC Ring Buffer (64 Pages = 256 KB) & Overflow Drop Counter
BPF_RINGBUF_OUTPUT(events, 1 << 16);
BPF_ARRAY(drop_cnt_map, u64, 1);
```

### 3.2.3 6개 매크로 Layer 및 7대 세부 계층별 필수 커널 훅 명세 (Rocky Linux 9.8 `5.14.0-687.10.1.el9_8.0.1.aarch64` 기준)

| 매크로 Layer / 7대 세부 계층 | 커널 훅 이름 및 실제 커널 소스 위치 | 실행 컨텍스트 | 핵심 수행 로직, 레지스터 인자 매핑 및 Verifier 안전 규칙 |
| :--- | :--- | :--- | :--- |
| **Layer 1**<br>`INGRESS_NIC`<br>**(`OSI_L2_DATALINK = 2`)** | `xdp_ingress_filter` (`BPF_PROG_TYPE_XDP`)<br>+ `tracepoint:net:netif_receive_skb` ([`net.h:155`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/net.h#L155)) | NAPI SoftIRQ | • `void *data = (void *)(long)ctx->data; void *data_end = (void *)(long)ctx->data_end;`<br>• `ethhdr` → `iphdr`(가변 헤더 길이 `ihl * 4` 검증) → `tcphdr` 순차 파싱 시 매 단계 `if ((void *)(hdr + 1) > data_end) return XDP_PASS;` 강제.<br>• `get_target_port()` (`runtime_config_map[0]` 우선, 없으면 `__TARGET_PORT__`)와 `bpf_ntohs(tcp->dest)` 비교.<br>• 고유 `req_id` 생성, `rx_cpu_id = bpf_get_smp_processor_id()`, 패킷 길이(`pkt_len`) 및 TCP 플래그 추출 후 `ingress_flow_map[key]` 저장.<br>• `call_depth = OSI_L2_DATALINK (2)`로 설정하여 `LAYER_INGRESS_NIC` 이벤트 방출.<br>• **절대 금지**: `bpf_get_current_pid_tgid()` 호출 금지. 반환값은 항상 `XDP_PASS`. |
| **Layer 2**<br>`KERNEL_NET`<br>**(`OSI_L3_IP = 3` & `OSI_L4_TCP = 4`)** | `kprobe__ip_rcv` ([`ip_input.c:552`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/ip_input.c#L552))<br>`kprobe__tcp_v4_rcv` ([`tcp_ipv4.c:1945`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/tcp_ipv4.c#L1945))<br>`tracepoint:tcp:tcp_retransmit_skb`<br>`tracepoint:skb:kfree_skb` ([`skb.h:24`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/skb.h#L24)) | SoftIRQ | • **L3 (`kprobe__ip_rcv`)**: 시그니처 `int ip_rcv(struct sk_buff *skb, ...)`이므로 `struct sk_buff *skb = (struct sk_buff *)PT_REGS_PARM1(ctx);`에서 IPv4 헤더(`saddr`, `daddr`, `tot_len`, `ttl`) 추출, `state->ip_rcv_ts = now`, `call_depth = OSI_L3_IP (3)` 설정.<br>• **L4 (`kprobe__tcp_v4_rcv`)**: 시그니처 `int tcp_v4_rcv(struct sk_buff *skb)`이므로 `PT_REGS_PARM1(ctx)`에서 IP/TCP 4-Tuple 및 TCP 플래그(`SYN/ACK/PSH/FIN`) 추출.<br>• `ingress_flow_map.lookup(&key)`로 `flow_state_t` 조회 (XDP 미경유 루프백 패킷인 경우 여기서 신규 `req_id` 생성하여 폴백 보장).<br>• `duration_ns = now - state->ip_rcv_ts`, `state->tcp_rcv_ts = now`, `call_depth = OSI_L4_TCP (4)` 설정 후 `LAYER_KERNEL_NET` 방출 (재전송 시 `FLAG_TCP_RETRANSMIT`, `kfree_skb` 드롭 시 `FLAG_SKB_DROP` 세트). |
| **Layer 3**<br>`USER_ENTRY`<br>**(`OSI_L4_SOCKET = 5` & `OSI_L5_SYSCALL_MEM = 6`)** | `kprobe__tcp_recvmsg` ([`tcp.c:2742`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/tcp.c#L2742))<br>`tracepoint:syscalls:sys_enter_read`<br>`tracepoint:skb:skb_copy_datagram_iovec` ([`skb.h:76`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/skb.h#L76)) / `kprobe__skb_copy_datagram_iter` ([`datagram.c:531`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/core/datagram.c#L531))<br>`kprobe__handle_mm_fault` ([`memory.c:5313`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/mm/memory.c#L5313)) | **User Thread**<br>(`current_pid_tgid` 유효) | • **[핵심 브릿지 & 소켓 버퍼 대기 계측 (`OSI_L4_SOCKET = 5`)]**: `tcp_recvmsg(struct sock *sk, struct msghdr *msg, size_t len, ...)`에서 `struct sock *sk = (struct sock *)PT_REGS_PARM1(ctx);` 및 `bpf_get_current_pid_tgid()` 획득.<br>• `sk->__sk_common`에서 소켓 4-Tuple을 읽어 `ingress_flow_map.lookup(&key)` 조회 후 `active_ctx_map[tid]`에 `req_id` 바인딩. **소켓 수신 버퍼(`sk_rcvbuf`) 대기 시간(`duration_ns = now - state->tcp_rcv_ts`)**과 `call_depth = OSI_L4_SOCKET (5)`로 `LAYER_USER_ENTRY` 방출.<br>• **[커널→유저 메모리 복사 & 페이지 폴트 계측 (`OSI_L5_SYSCALL_MEM = 6`)]**: `skb_copy_datagram_iovec(skb, len)`에서 커널 소켓 버퍼→유저 메모리 복사 바이트/지연을 기록하고, `kprobe__handle_mm_fault` (`tracepoint:kmem:mm_page_alloc`)에서 `ctx->page_faults++` 집계 후 `call_depth = OSI_L5_SYSCALL_MEM (6)` 이벤트 방출. |
| **Layer 4**<br>`PRE-COMPUTE GATE & USER_FUNC`<br>**(`OSI_L6_PRE_COMPUTE = 8` & `OSI_L7_APP = 7`)** | `tracepoint:syscalls:sys_enter_futex`<br>`tracepoint:sched:sched_process_fork`<br>`tracepoint:sched:sched_wakeup` ([`sched.h:174`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/sched.h#L174))<br>`tracepoint:sched:sched_switch` ([`sched.h:222`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/sched.h#L222))<br>`tracepoint:block:block_rq_issue` & `block_rq_complete` ([`block.h:186`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/block.h#L186))<br>`trace_uprobe_entry` / `trace_uprobe_return` | **Scheduler & User Thread** | • **[L6 연산장치 진입 직전 게이트 (`OSI_L6_PRE_COMPUTE = 8`)]**:<br>  1) `sched_process_fork` 및 `sched_wakeup`에서 `waker_tid`가 활성 `req_id` 보유 시 `active_ctx_map[target_tid]`로 컨텍스트 복사, `parent_tid = waker_tid`, `wakeup_ts = now`, `prev_cpu_id = bpf_get_smp_processor_id()`, `flags \|= FLAG_THREAD_HANDOFF` 설정.<br>  2) **`sched_switch(preempt, prev, next, prev_state)`**: `next->pid == target_tid`로 스레드가 물리 CPU 코어 연산장치(ALU)에 진입하는 바로 그 순간, **CPU 런큐 대기 시간(`runq_latency_ns = now - ctx->wakeup_ts`)**, 락 대기 시간(`lock_wait_ns = ctx->wakeup_ts - ctx->futex_enter_ts`), 코어 이동(`prev_cpu_id -> bpf_get_smp_processor_id()`)을 계산하여 `call_depth = OSI_L6_PRE_COMPUTE (8)` 이벤트 방출.<br>• **[L7 On-CPU 연산 & 스토리지 Block I/O 분리 (`OSI_L7_APP = 7`)]**: `block_rq_issue`~`block_rq_complete` 구간으로 스토리지 I/O 대기(`acc_block_io_ns`)를 누적하고, `uprobe`/`uretprobe`에서 `duration_ns = now - ctx->fn_entry_ts[depth]`와 함께 `LAYER_USER_FUNC` 방출. |
| **Layer 5**<br>`USER_EXIT`<br>**(`OSI_L5_SYSCALL_MEM = 6` & `OSI_L4_SOCKET = 5`)** | `tracepoint:syscalls:sys_enter_write`<br>+ `kprobe__tcp_sendmsg` ([`tcp.c:1510`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/tcp.c#L1510)) | **User Thread** | • `active_ctx_map.lookup(&tid)`에서 현재 스레드의 활성 `req_id` 조회.<br>• `tcp_sendmsg(struct sock *sk, struct msghdr *msg, size_t size)`의 `PT_REGS_PARM1(ctx)`(`sk`)에서 송신 4-Tuple을 읽어 `egress_flow_map[egress_key]`에 `{req_id, sendmsg_ts = now, pid, tid, pkt_len = PT_REGS_PARM3(ctx)}`를 바인딩하고 `call_depth = OSI_L4_SOCKET (5)`로 `LAYER_USER_EXIT` 방출. |
| **Layer 6**<br>`EGRESS_NIC`<br>**(`OSI_L4_TCP = 4`, `OSI_L3_IP = 3` & `OSI_L2_DATALINK = 2`)** | `kprobe____tcp_transmit_skb` ([`tcp_output.c:1238`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/tcp_output.c#L1238))<br>`kprobe__ip_output` ([`ip_output.c:426`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/net/ipv4/ip_output.c#L426))<br>`tracepoint:net:net_dev_queue` ([`net.h:71`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/net.h#L71))<br>`tracepoint:net:net_dev_xmit` ([`net.h:99`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/linux-5.14.0-687.10.1.el9_8/include/trace/events/net.h#L99)) | SoftIRQ / Process | • **L4 Egress (`kprobe____tcp_transmit_skb`)**: `PARM1 = struct sock *sk`, `PARM2 = struct sk_buff *skb`에서 `state->tcp_tx_ts = now` 기록 (`tcp_transmit_skb`는 인라인이므로 반드시 `__tcp_transmit_skb` 사용).<br>• **L3 Egress (`kprobe__ip_output`)**: 시그니처 `int ip_output(struct net *net, struct sock *sk, struct sk_buff *skb)`이므로 **`struct sk_buff *skb = (struct sk_buff *)PT_REGS_PARM3(ctx);`** 에서 4-Tuple 조회 후 L4→L3 송신 라우팅 시간(`state->ip_out_ts = now`) 기록 (`call_depth = OSI_L3_IP`).<br>• **L2 Egress (`tracepoint:net:net_dev_xmit`)**: Qdisc 큐 대기 시간을 포함한 최종 `LAYER_EGRESS_NIC`(`call_depth = OSI_L2_DATALINK`, `rc == 0` 확인) 이벤트 방출 후 `egress_flow_map.delete(&egress_key)` 수행. |

---

## 3.3 유저 영역: 통합 런타임 엔진, 7대 계층 분석기, 3단계 심볼리케이터 & AI 진단기 (`tracer_agent.py`)

### 3.3.1 지원 CLI 및 서버 실행 플래그 명세
- `--mode {live,simulate}`: Linux BCC/libbpf 실커널 주입 모드(`live`) 또는 실바이너리 ELF/심볼 파싱 기반 시뮬레이션 모드(`simulate`)
- `--ui {none,web,tui}`: 기본 콘솔 출력(`none`), 인터랙티브 웹 대시보드 서버 및 HTML 생성(`web`), 또는 대화형 터미널 TUI 콘솔(`tui`)
- `--serve {none,mcp,rest}`: **[서비스 런타임 모드]** AI 에이전트용 MCP JSON-RPC 2.0 서버(`mcp`) 또는 외부 연동용 REST/SSE API 서버(`rest`) 구동
- `--net-layer {all,l2,l3,l4,socket,syscall,sched,l7}`: **[입출력~연산장치 진입 직전 7대 계층별 확인 및 필터링]** 지정한 계층(`all`이면 `L2 / L3 / L4 / SOCKET / SYSCALL / SCHED / L7` 전 계층 매트릭스)의 패킷 헤더 메타데이터, 소켓 큐 대기 시간, 커널↔유저 메모리 복사/블록 I/O, 연산장치 진입 직전 CPU 런큐 대기(`runqlat`)/코어 마이그레이션, 홉 지연 시간을 상세 분석하여 테이블 및 JSON으로 출력
- `--proto {all,tcp,udp,icmp,arp,ipv4,ipv6,unix,tls}`: **[다중 프로토콜 필터링 및 비교 검증]** 타겟 머신(Rocky Linux 9.8)에서 동작하는 특정 프로토콜(`tcp`, `udp`, `icmp`, `arp`, `ipv4`, `ipv6`, `unix` 도메인 소켓, `tls` 암호화) 또는 전 프로토콜(`all`)의 커널/유저 경로 추적
- `--discover-ports`: **[전 포트 대역(`0 ~ 65535`) 및 프로토콜 자동 탐색]** 타겟 머신에서 열려 있거나 활성 통신 중인 모든 포트(`0` Wildcard, `1..1023` Well-Known 특권 포트, `1024..49151` Registered 서비스 포트, `32768..65535` Ephemeral 임시 포트)와 프로토콜(`TCP/UDP/IPv4/IPv6/UNIX/TLS`), 소유 프로세스(`PID`/`comm`)를 전수 스캔하여 분류 테이블 및 JSON(`port_protocol_inventory`)으로 출력
- `--ui-port <INT>`: `--ui web` 또는 `--serve rest` 실행 시 내장 HTTP 서버 포트 번호 (기본값: `8090`)
- `--html-out <PATH>`: 독립 실행형 인터랙티브 웹 대시보드 HTML 파일 저장 경로 (기본값: `trace_dashboard.html`)
- `--pid <INT>`: 추적 대상 프로세스 PID (`0`이면 포트/프로토콜 기준 전 프로세스 추적)
- `--binary <PATH>`: 추적 대상 실행 파일 경로 (예: `./mock_server`)
- `--lib <PATH>`: 동적 로드 공유 라이브러리 경로 (예: `./libcrypto_mock.so`)
- `--port <PORT_SPEC>`: 추적 대상 포트 번호 (`8080`, `0` 또는 `all`이면 `0..65535` 전 포트 대역, 또는 `80,443,3000,5432,8080` 멀티 포트 체인)
- `--iface <STR>`: 네트워크 인터페이스 이름 (기본값: `lo` 또는 `eth0`)
- `--out <PREFIX>`: 출력 Graphviz 파일 접두사 (`<PREFIX>.dot`, `<PREFIX>.svg`)
- `--ai-report <PATH>`: AI 에이전트용 진단 번들 JSON 저장 경로 (예: `ai_diagnosis.json` — 내부에 `network_layer_diagnostics` 섹션 포함)
- `--focus-symbol <REGEX>`: **[적응형 Zoom-In]** 특정 함수 심볼 정규식에만 `uprobe`를 선택적으로 부착
- `--uprobe-offset <MODULE:0xOFFSET>`: **[Stripped Zoom-In]** 심볼이 제거된 바이너리의 특정 상대 오프셋에 직접 `uprobe` 부착 (예: `libcrypto_mock.so:0x1140`)
- `--simulate-drops <INT>`: 링버퍼 오버플로우(`drop_count > 0`) 경고 배너 검증을 위한 드롭 카운트 주입 값
- `--fast-mode`: 최적화된 서버 실행 경로 시뮬레이션/검증 플래그
- `--compare <BASELINE_JSON> <PATCHED_JSON>`: 패치 전/후 두 `ai_diagnosis.json` 파일을 비교하여 정량적 성능 개선 리포트 출력

### 3.3.2 3단계 메모리 맵 & ELF 심볼 해석 엔진 (*BPF 성능 분석 도구* 12장 근거)
1. **가상 메모리 매핑 테이블 구축 (`/proc/<PID>/maps`)**:
   - 프로세스의 실행 가능한 메모리 세그먼트(`r-xp`)를 파싱하여 `[vm_start, vm_end)`, `file_offset`, `module_path` 리스트를 유지합니다.
   - 명령어 포인터(`ip`)를 파일 내 상대 오프셋(`rel_offset`)으로 변환하는 수식:
     $$\text{rel\_offset} = (\text{ip} - \text{vm\_start}) + \text{file\_offset}$$
2. **3단계 심볼 테이블 탐색 (`.symtab` → `.dynsym` → `module+0xoffset`)**:
   - **Tier 1 (`.symtab` & 디버그 심볼)**: `pyelftools`(및 Linux `nm`/`objdump`/`addr2line` ELF 파서)로 함수를 찾고 C++ Demangling을 수행합니다.
   - **Tier 2 (`.dynsym` / `.plt` 폴백)**: `.symtab`이 없을 경우 동적 링커용 `.dynsym` 테이블을 검색합니다.
   - **Tier 3 (Stripped Binary Offset 폴백)**: 어떤 심볼 테이블에도 매칭되지 않는 내부/정적 함수는 **`<module_basename>+0x<rel_offset:x>`** (예: `libcrypto_mock.so+0x1140`) 형식으로 반환하고 `FLAG_STRIPPED_SYMBOL`을 설정합니다.

### 3.3.3 입출력(I/O) ~ 연산장치 진입 직전(Pre-Compute) 7대 계층 검증 엔진 (`network_layer_diagnostics` 스키마)
`tracer_agent.py`는 수집된 이벤트를 **7대 하드웨어·커널·메모리·스케줄러·연산 계층(`L2`, `L3`, `L4`, `SOCKET`, `SYSCALL`, `SCHED`, `L7`)**으로 집계하여 `ai_diagnosis.json` 내 `network_layer_diagnostics` 필드에 다음 구조로 저장합니다:
- `target_kernel`: `"5.14.0-687.10.1.el9_8.0.1.aarch64 (Rocky Linux 9.8 Blue Onyx)"`
- `symmetric_io_verified`: `true` (전 계층 Input ↔ Pre-Compute ↔ Output 연속성 및 `req_id` 무결성 통과 여부)
- `pre_compute_total_ms`: 데이터가 NIC에 도착한 순간부터 연산장치(CPU 코어)에 진입하기 직전까지 걸린 총 시간($\text{L2}+\text{L3}+\text{L4}+\text{SOCKET}+\text{SYSCALL}+\text{SCHED}$)
- `layers`:
  - `L2`: `{ "osi_layer": "L2_DATALINK_DMA", "rx_latency_ms": ..., "tx_latency_ms": ..., "total_ms": ..., "pct_of_rtt": ..., "iface": "lo", "rx_cpu_id": 0, "eth_proto": "0x0800 (IPv4)", "rx_pkt_bytes": 184, "tx_pkt_bytes": 256, "xdp_verdict": "XDP_PASS", "qdisc_delay_ms": ..., "input_verdict": "PASS", "output_verdict": "PASS", "hooks": ["xdp_ingress_filter", "tracepoint:net:netif_receive_skb", "tracepoint:net:net_dev_xmit"], "status": "HEALTHY" }`
  - `L3`: `{ "osi_layer": "L3_NETWORK_IP", "rx_latency_ms": ..., "tx_latency_ms": ..., "total_ms": ..., "pct_of_rtt": ..., "src_ip": "127.0.0.1", "dst_ip": "127.0.0.1", "ihl_bytes": 20, "ttl": 64, "input_verdict": "PASS", "output_verdict": "PASS", "hooks": ["kprobe:ip_rcv", "kprobe:ip_output"], "status": "HEALTHY" }`
  - `L4`: `{ "osi_layer": "L4_TRANSPORT_TCP", "rx_latency_ms": ..., "tx_latency_ms": ..., "total_ms": ..., "pct_of_rtt": ..., "src_port": ..., "dst_port": 8080, "proto": "TCP", "tcp_flags": ["PSH", "ACK"], "tcp_state": "TCP_ESTABLISHED", "retransmits": 0, "skb_drops": 0, "input_verdict": "PASS", "output_verdict": "PASS", "hooks": ["kprobe:tcp_v4_rcv", "kprobe:__tcp_transmit_skb", "tracepoint:skb:kfree_skb"], "status": "HEALTHY" }`
  - `SOCKET`: `{ "osi_layer": "L4_5_SOCKET_QUEUE", "rx_sock_dwell_ms": ..., "tx_sock_dwell_ms": ..., "total_ms": ..., "pct_of_rtt": ..., "bound_pid": ..., "bound_tid": ..., "input_verdict": "PASS", "output_verdict": "PASS", "hooks": ["kprobe:tcp_recvmsg", "kprobe:tcp_sendmsg"], "status": "HEALTHY" }`
  - `SYSCALL`: `{ "osi_layer": "L5_SYSCALL_MEM_BLOCK_IO", "rx_latency_ms": ..., "tx_latency_ms": ..., "total_ms": ..., "pct_of_rtt": ..., "copy_to_user_bytes": 184, "copy_from_user_bytes": 256, "page_faults": 0, "storage_block_io_ms": ..., "input_verdict": "PASS", "output_verdict": "PASS", "hooks": ["tracepoint:syscalls:sys_enter_read", "tracepoint:skb:skb_copy_datagram_iovec", "kprobe:handle_mm_fault", "tracepoint:block:block_rq_issue", "tracepoint:syscalls:sys_enter_write"], "status": "HEALTHY" }`
  - `SCHED`: `{ "osi_layer": "L6_PRE_COMPUTE_SCHED_GATE", "runq_latency_ms": ..., "lock_wait_ms": ..., "total_ms": ..., "pct_of_rtt": ..., "prev_cpu_id": 0, "target_cpu_id": 2, "cpu_migrated": true, "l1_cache_locality": "COLD_MIGRATED", "input_verdict": "PASS", "hooks": ["tracepoint:syscalls:sys_enter_futex", "tracepoint:sched:sched_wakeup", "tracepoint:sched:sched_switch"], "status": "HEALTHY" }`
  - `L7`: `{ "osi_layer": "L7_COMPUTE_UNIT_ALU", "total_ms": ..., "pure_on_cpu_compute_ms": ..., "off_cpu_io_wait_ms": ..., "pct_of_rtt": ..., "function_count": ..., "thread_handoffs": 1, "primary_hotspot": "execute_storage_query", "io_verdict": "BOTTLENECK", "status": "BOTTLENECK" }`

---

## 3.4 시각화 파이프라인: 4-Tier Graphviz DOT & 히트맵 생성기

생성되는 `.dot` 파일(및 `dot -Tsvg`로 자동 컴파일되는 `.svg`)은 다음 레이아웃 및 시각 인코딩 규칙을 엄격히 준수해야 합니다:

1. **최상위 링버퍼 오버플로우 경고 배너 (`drop_count > 0` 일 때만 렌더링)**:
   - 그래프 최상단에 `subgraph cluster_alert_overflow` 블록을 생성하고, 배경색 `#ffebee`, 테두리 `#c0392b`(`penwidth=3`), 굵은 진홍색 텍스트로 `"⚠️ WARNING: BPF RING BUFFER OVERFLOW DETECTED (Dropped Events: N)"`를 표시합니다.
2. **4-Tier 아키텍처 클러스터 계층 구조**:
   - `subgraph cluster_tier_ingress`: `[TIER 1: INGRESS WIRE (OSI L2 NIC / XDP)]`
   - `subgraph cluster_tier_kernel`: `[TIER 2: LINUX KERNEL NETWORK STACK (OSI L3 IP -> L4 TCP -> Socket Queue)]`
   - `subgraph cluster_tier_app`: `[TIER 3: USER-SPACE APPLICATION & WORKER THREAD POOL (OSI L7)]` (내부에 `subgraph cluster_mod_<sanitized_filename>` 블록으로 바이너리/라이브러리별 모듈 분리)
   - `subgraph cluster_tier_egress`: `[TIER 4: EGRESS WIRE (Socket -> L4/L3 IP -> L2 NIC)]`
3. **동적 병목 히트맵 컬러 그라데이션**:
   - **정상 구간 (`pct < 10%`)**: 초록색 (`#2ecc71` 테두리/엣지, `#eafaf1` 노드 배경)
   - **주의 구간 (`10% <= pct <= 35%`)**: 주황색 (`#f39c12` 테두리/엣지, `#fef9e7` 노드 배경)
   - **병목 구간 (`pct > 35%`)**: 진홍색 (`#e74c3c` 테두리/엣지, `#fdedec` 노드 배경, `penwidth=2.8`)
4. **스레드 핸드오프 & Stripped 심볼 시각 표식**:
   - 스레드 전환 엣지(`TID A -> TID B`): `color="#2980b9", style="dashed,bold", label="Thread Handoff (TID A -> TID B) | +Δt ms"`
   - Stripped 바이너리 오프셋 노드: 보라색 테두리(`color="#8e44ad"`)와 `[STRIPPED ELF OFFSET]` 배지 표시

---

## 3.5 휴먼 인터페이스 상세 명세 (Interactive Web Dashboard & Terminal TUI)

### 3.5.1 인터랙티브 웹 대시보드 (`trace_dashboard.html` & `--ui web`)
1. **상단 인터랙티브 컨트롤, Hot-Reload 설정 & 7대 계층 필터 툴바**:
   - 타겟 `PID`, `Port`, `Interface` 실시간 변경 입력창 (`PUT /api/v1/config` 호출로 `0ms` 무재컴파일 핫리로드 수행).
   - 프리셋 실행 버튼: `[Run Baseline Trace]`, `[Run Optimized (--fast-mode) Trace]`, `[Simulate RingBuf Overflow (128 Drops)]`.
   - **7대 계층 필터 버튼 바 (7-Layer Filter Pills)**: **`[All Layers]`, `[L2: NIC / XDP]`, `[L3: IP Routing]`, `[L4: TCP Transport]`, `[Socket Queue]`, `[L5: Syscall / Mem / Block I/O]`, `[L6: Pre-Compute Sched Gate]`, `[L7: App ALU]`** 클릭 시 SVG 노드 및 하단 테이블을 해당 계층으로 즉시 필터링/하이라이트.
   - 적응형 Zoom-In 입력창: `--focus-symbol` 정규식 및 `--uprobe-offset` 오프셋 입력란 + `[Apply Zoom-In Probe]` 버튼.
2. **좌측 메인 뷰 — 인터랙티브 4-Tier SVG 아키텍처 캔버스**:
   - 인라인 렌더링된 4-Tier Graphviz SVG 다이어그램.
   - **SVG 노드 클릭 이벤트 연동**: 다이어그램 내 유저 함수 노드나 커널/네트워크/스케줄러 계층 노드를 마우스로 클릭하면 우측 인스펙터 패널이 즉시 해당 노드의 상세 정보로 전환됩니다.
3. **우측 드로어 — 소스 코드 / Stripped 어셈블리 / 커널 훅 & 패킷 헤더 딥다이브 인스펙터**:
   - 선택된 노드의 메타데이터(`OSI/Pre-Compute Layer`, `TID`, `parent_tid`, `Module/Hook`, `Duration ms`, `% of RTT`, `Category Badge`) 표시.
   - **커널/네트워크/스케줄러 노드(`L2`, `L3`, `L4`, `SOCKET`, `SYSCALL`, `SCHED`) 선택 시**: 해당 계층의 **패킷 헤더 및 커널 진단 카드**(`iface`, `eth_proto`, `src_ip -> dst_ip`, `ihl/ttl`, `src_port -> dst_port`, `tcp_flags=[PSH,ACK]`, `sk_rcvbuf dwell time`, `copy_to_user_bytes`, `handle_mm_fault`, `runq_latency_ms`, `CPU#0 -> CPU#2`, `qdisc delay`)와 함께 타겟 커널(`5.14.0-687.10.1.el9_8.0.1.aarch64`) 원본 소스 경로 및 대응하는 `tracer_kernel.c`의 eBPF 훅 C 코드를 하이라이트하여 표시.
   - **Unstripped 유저 함수 선택 시**: 추출된 실제 C++ 소스 파일(`mock_server.cpp:line`)과 줄 번호가 매겨진 소스 코드 블록 표시.
   - **Stripped 오프셋(`libcrypto_mock.so+0x1140`) 선택 시**: 자동 추출된 `objdump -d` ELF 역어셈블리 명령어 블록 표시.
   - 원클릭 버튼: **`[Zoom-In Probe This Function/Offset]`**.
4. **하단 멀티 탭 — `6-Layer Waterfall`, `7-Layer Pre-Compute & I/O Matrix` & `Before vs After Patch Compare`**:
   - **Tab 1 (`6-Layer Chronological Waterfall`)**: 각 홉의 시작 시각, 소요 시간 막대(Gantt Bar), 스레드 핸드오프를 시간순으로 시각화.
   - **Tab 2 (`7-Layer Pre-Compute & I/O Matrix`)**: `L2 Data Link` → `L3 IP` → `L4 TCP` → `L4.5 Socket Queue` → `L5 Syscall/MM/Block I/O` → `L6 Pre-Compute Sched Gate` → `L7 Application ALU` 각 계층의 Ingress/Egress 지연 시간, 패킷 헤더 배지, 큐 대기 시간, CPU 런큐 대기(`runqlat`) 및 코어 이동을 계층별로 한눈에 비교하는 전용 인스펙터 뷰.
   - **Tab 3 (`Before vs After Patch Comparison`)**: 최적화 전(`Baseline`)과 최적화 후(`Patched`)의 총 RTT 감소율(`%`), 계층별/함수별 개선 폭($\Delta\text{ms}$) 비교 차트.

### 3.5.2 대화형 터미널 TUI 콘솔 (`--ui tui`)
SSH 원격 접속 환경을 위해 숫자키(`[1]~[7]`, `q`) 기반 대화형 루프 메뉴를 제공하여 터미널 안에서도 전체 트레이스(`[1]`), 노드별 C++ 소스/어셈블리 조회(`[2]`), **7대 계층별(`L2 / L3 / L4 / Socket / Syscall / Sched / L7`) 상세 확인(`[3]`)**, Zoom-In 프로빙(`[4]`), 패치 전후 비교(`[5]`), 오버플로우 시뮬레이션(`[6]`), HTML 대시보드 내보내기(`[7]`)를 모두 수행합니다.

---

## 3.6 서비스 게이트웨이 상세 명세: MCP 서버 (`--serve mcp`) & REST/SSE API (`--serve rest`)

### 3.6.1 AI 에이전트용 MCP Server (`--serve mcp`)
표준 JSON-RPC 2.0 (`initialize`, `tools/list`, `tools/call`) 프로토콜을 구현하며 다음 **6대 MCP Tools**를 노출합니다:

| MCP Tool 이름 | 입력 파라미터 (JSON Schema) | 반환 데이터 및 동작 설명 |
| :--- | :--- | :--- |
| **`ebpf_configure_target`** | `{"pid": int, "port": int, "iface": str, "capture_enabled": bool}` | **재컴파일 없이(`0ms`)** 커널 `runtime_config_map[0]`을 즉시 갱신하고 갱신된 `config_epoch` 및 상태 반환 |
| **`ebpf_capture_trace`** | `{"mode": "baseline\|fast\|overflow", "focus_symbol": str, "uprobe_offset": str, "simulate_drops": int}` | 전 계층 트레이스를 실행하고 `ai_diagnosis.json` 전체 페이로드(병목 분류, 7대 계층 진단, 소스/어셈블리 스니펫, 홉 타임라인) 반환 |
| **`ebpf_inspect_network_layers`** | `{"req_id": str, "layer": "all\|l2\|l3\|l4\|socket\|syscall\|sched\|l7"}` | **지정한 계층(`all`, `l2`, `l3`, `l4`, `socket`, `syscall`, `sched`, `l7`)의 Ingress/Egress 소요 시간, 패킷 헤더(IP/Port/TCP Flags/Len), 소켓 버퍼 대기 시간, 커널↔유저 메모리 복사/페이지 폴트/블록 I/O, 연산장치 진입 직전 CPU 런큐 대기(`runqlat`)/락 대기/코어 마이그레이션, 재전송/드롭 상태 반환** |
| **`ebpf_inspect_code_or_asm`** | `{"req_id": str, "target": str}` | 특정 심볼명(예: `execute_storage_query`) 또는 Stripped 오프셋(예: `libcrypto_mock.so+0x1140`)의 DWARF C++ 소스 코드 또는 `objdump` 어셈블리 블록 반환 |
| **`ebpf_compare_patches`** | `{"baseline_path": str, "patched_path": str}` | 패치 전/후 두 트레이스를 비교하여 총 RTT 단축률(`%`), 계층별/함수별 지연 시간 차이($\Delta\text{ms}$), 병목 해소 여부 반환 |
| **`ebpf_render_topology`** | `{"req_id": str, "format": "svg\|dot\|html"}` | 4-Tier Graphviz `.dot`, `.svg` 또는 인터랙티브 `trace_dashboard.html`을 생성하고 파일 경로 및 요약 반환 |

### 3.6.2 REST & SSE API Server (`--serve rest` / `--ui web`)
내장 HTTP 서버(`http://localhost:8090`)에서 다음 엔드포인트를 제공합니다:
- `GET /` : 인터랙티브 웹 대시보드 (`trace_dashboard.html`) 렌더링
- `GET /api/v1/health` : 런타임 상태, 타겟 커널 버전(`5.14.0-687.10.1.el9_8.0.1.aarch64`), 현재 `runtime_config_map[0]` 설정(`target_pid`, `target_port`, `config_epoch`), 로드된 모듈 목록 반환
- `PUT /api/v1/config` : `runtime_config_map[0]` 무재컴파일 핫리로드 업데이트 (`0ms`)
- `POST /api/v1/traces` : 새로운 트레이스 캡처 실행 (`baseline`, `fast`, `overflow`, `zoom-in`) 및 결과 JSON + 인라인 SVG 반환
- `GET /api/v1/traces/latest` : 가장 최근 캡처된 진단 번들(`ai_diagnosis.json`) 및 SVG 반환
- `GET /api/v1/network-layers?layer=<all|l2|l3|l4|socket|syscall|sched|l7>` : **7대 계층별 패킷 헤더 메타데이터, 소켓 큐 대기 시간, 커널↔유저 메모리 복사/블록 I/O, CPU 런큐 대기(`runqlat`)·코어 마이그레이션, Ingress/Egress 지연 시간 상세 반환**
- `GET /api/v1/inspect?target=<symbol_or_offset>` : 지정한 함수/오프셋의 C++ 소스 코드 또는 Stripped 역어셈블리 반환
- `POST /api/v1/compare` : Baseline vs Patched 비교 분석 결과 JSON 반환
- `POST /mcp` : HTTP POST 기반 MCP JSON-RPC 2.0 엔드포인트 (`stdio`와 동일한 6대 MCP Tools 처리)

---

## 3.7 테스트 대상 멀티스레드 서버 및 Stripped 공유 라이브러리 (`mock_server.cpp`, `libcrypto_mock.cpp`)

1. **`libcrypto_mock.cpp` → `libcrypto_mock.so` (Stripped Shared Library)**:
   - 외부 진입 함수와 내부 정적/비가시 연산 함수(`verify_hmac_signature_internal`)를 포함하여 공유 라이브러리로 컴파일한 뒤 **`strip -x` (또는 `strip --strip-unneeded`)**를 실행해 로컬 심볼을 제거합니다.
2. **`mock_server.cpp` → `mock_server` (Multi-Threaded C++ TCP Server)**:
   - `dlopen("./libcrypto_mock.so", RTLD_NOW)`로 공유 라이브러리를 동적 로드합니다.
   - **I/O 스레드 (`TID 1`)**: 소켓 수신 → `parse_http_request()` → `validate_auth_header()` 내부에서 `libcrypto_mock.so` 호출 → 작업 큐에 요청을 넣고 `std::condition_variable::notify_one()`으로 워커 스레드를 깨움(`sched_wakeup`).
   - **워커 스레드 (`TID 2`)**: 깨어난 후 `execute_storage_query()` 실행(기본 모드에서는 약 `18ms` 지연, `--fast-storage` 플래그 활성화 시 `1.2ms`로 단축) → `format_http_response()` 호출 → 소켓 `send()`로 응답 송신.

---

# PART 4. 전 기능 동작 보장 및 12대 자동 검증 매트릭스 (Verification & Guarantee Matrix)

## 4.1 12대 필수 자동 검증 항목 (`test_verification_suite.py`)

프롬프트의 모든 요구사항과 네트워크 계층별 진단, 휴먼/AI/MCP/REST 인터페이스가 빠짐없이 실제 코드로 동작함을 보장하기 위해, `pytest` 기반의 `test_verification_suite.py`를 통해 다음 **12가지 하드 어서션(Hard Assertions)**을 강제 검증합니다.

| 검증 ID | 검증 대상 세부 기능 | 자동화 테스트 검증 로직 및 합격 기준 (Pass Criteria) |
| :--- | :--- | :--- |
| **TEST-01** | **C ↔ Python 64B 이벤트 & 16B 설정 구조체 ABI 일치** | `clang++`로 실제 C `struct kray_event_t`(`64B`) 및 `struct kray_runtime_cfg_t`(`16B`)의 `sizeof`와 전 필드 `offsetof()`를 출력하는 바이너리를 컴파일·실행하여 Python `ctypes` 오프셋과 **100% 일치(`assert c_offsets == py_offsets`)** 검증. |
| **TEST-02** | **eBPF C 커널 코드, Rocky 9.8 `aarch64` 레퍼런스 심볼 일치 & CO-RE 안전성** | `tracer_kernel.c` 내 ① `runtime_config_map` 기반 무재컴파일 동적 설정 로직, `#define __TARGET_ARCH_arm64` 및 [`references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/btf-and-headers/vmlinux.h`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/btf-and-headers/vmlinux.h) CO-RE 가드 존재, ② 인라인되어 존재하지 않는 `tcp_transmit_skb`나 x86 전용 `page_fault_user` 대신 실제 `/proc/kallsyms` 및 커널 소스에 존재하는 **`__tcp_transmit_skb`**, **`handle_mm_fault`**, **`skb_copy_datagram_iovec`**, **`ip_output`(`PT_REGS_PARM3=skb`)** 사용 확인, ③ XDP 훅 내 `bpf_get_current_pid_tgid()` 호출 부재 및 `data_end` 포인터 경계 검사 존재, ④ 3대 `BPF_LRU_HASH` 맵 및 `BPF_RINGBUF_OUTPUT` 선언 무결성 검증. |
| **TEST-03** | **6-Layer 상관관계 & 다중 요청 격리** | 동시에 인터리빙된 다중 요청(`req_id #1`, `req_id #2`) 이벤트 스트림을 주입했을 때, 각 요청이 섞이지 않고 Layer 1 → 2 → 3 → 4 → 5 → 6 순서로 정확히 재조립되는지 검증. |
| **TEST-04** | **워커 스레드 풀 핸드오프 (`TID A -> TID B`)** | 실제 `mock_server` 실행 및 트레이싱 결과에서 I/O 스레드(`TID A`)와 워커 스레드(`TID B`) 간 `parent_tid == TID A` 계보 전파 및 Graphviz `.dot` 내 파란색 점선(`Thread Handoff`) 엣지 생성 여부 검증. |
| **TEST-05** | **Stripped `.so` 오프셋 폴백 (`module+0xoffset`)** | 실제로 `strip -x` 처리된 `libcrypto_mock.so`에 대해 심볼리케이터가 크래시 없이 `libcrypto_mock.so+0x<hex_offset>` 형식의 상대 오프셋으로 정확히 변환하는지 검증. |
| **TEST-06** | **링버퍼 오버플로우 경고 배너 (`drop_count > 0`)** | `--simulate-drops 42` 실행 시 생성된 `.dot` 및 `.svg` 파일 최상단에 `cluster_alert_overflow` 서브그래프와 `42`건 유실 경고 문구가 포함되는지 검증. |
| **TEST-07** | **4-Tier 클러스터, 히트맵 컬러링 & `.svg` 컴파일** | `.dot` 파일 내에 4개 Tier 클러스터(`cluster_tier_ingress/kernel/app/egress`)와 모듈별 서브그래프(`cluster_mod_*`), 3단계 색상 코드(`#2ecc71`, `#f39c12`, `#e74c3c`)가 모두 존재하며, `dot -Tsvg` 실행 시 유효한 `.svg` XML 파일이 생성되는지 검증. |
| **TEST-08** | **AI 진단 번들 (`ai_diagnosis.json`) 소스 & 어셈블리 추출** | 생성된 `ai_diagnosis.json` 내부에 ① `execute_storage_query`의 실제 `mock_server.cpp` 줄 번호 및 C++ 코드 스니펫이 포함되어 있고, ② Stripped 오프셋(`libcrypto_mock.so+0x...`)의 실제 디스어셈블리 명령어 블록(`objdump -d`)이 비어 있지 않은지 검증. |
| **TEST-09** | **적응형 Zoom-In (`--focus-symbol`, `--uprobe-offset`) & 패치 전/후 비교 (`--compare`)** | ① `--focus-symbol` 지정 시 매칭된 함수만 추적되는지 검증.<br>② 패치 전(`ai_diagnosis_baseline.json`)과 최적화 플래그 적용 후(`ai_diagnosis_patched.json`)를 `--compare`로 비교했을 때 RTT 단축률(`> 50%` 개선)과 병목 해소 판정이 정확히 출력되는지 검증. |
| **TEST-10** | **휴먼 인터페이스 검증 (Interactive Web Dashboard & Terminal TUI)** | ① 생성된 `trace_dashboard.html`에 인라인 SVG 다이어그램, 노드 클릭 연동 C++ 소스/어셈블리/패킷 헤더 인스펙터, 7대 계층 필터, Before/After 비교 뷰가 모두 포함되어 있는지 검증.<br>② `--ui tui` 대화형 콘솔 메뉴 명령 실행이 정상 동작하는지 검증. |
| **TEST-11** | **MCP 서버 (`--serve mcp`) 6대 Tools & REST API (`/api/v1/*`) 핫리로드 검증** | ① `--serve mcp`에 JSON-RPC 2.0 `tools/list` 및 6대 Tools(`ebpf_configure_target`, `ebpf_capture_trace`, `ebpf_inspect_network_layers`, `ebpf_inspect_code_or_asm`, `ebpf_compare_patches`, `ebpf_render_topology`) 요청을 보내 정상 응답 및 `0ms` 설정 핫리로드(`config_epoch` 증가) 검증.<br>② REST API 서버(`GET /api/v1/health`, `PUT /api/v1/config`, `POST /api/v1/traces`, `GET /api/v1/network-layers`, `GET /api/v1/inspect`, `POST /api/v1/compare`) 전 엔드포인트 정상 동작 검증. |
| **TEST-12** | **입출력(I/O) ~ 연산장치 진입 직전(Pre-Compute Gate) 7대 계층 & 다중 프로토콜/전 포트(`0..65535`) 전수 검증** | ① `ai_diagnosis.json` 내 `network_layer_diagnostics`에 `symmetric_io_verified == True`, `pre_compute_total_ms`, 7대 계층(`L2`, `L3`, `L4`, `SOCKET`, `SYSCALL`, `SCHED`, `L7`)의 입력/출력 판정(`PASS`), 패킷 바이트(`rx_pkt_bytes`, `tx_pkt_bytes`), 소켓 큐 체류 시간(`rx_sock_dwell_ms`), 커널↔유저 메모리 복사/블록 스토리지 I/O(`copy_to_user_bytes`, `storage_block_io_ms`), **연산장치 진입 직전 CPU 런큐 대기(`runq_latency_ms`)·락 대기(`lock_wait_ms`)·코어 마이그레이션(`prev_cpu_id -> target_cpu_id`)**, 그리고 **순수 On-CPU 연산 시간(`pure_on_cpu_compute_ms`) vs Off-CPU 대기 시간(`off_cpu_io_wait_ms`)**이 정확히 산출되는지 검증.<br>② `--discover-ports` 및 `--proto {all,tcp,udp,icmp,arp,ipv4,ipv6,unix,tls}` 실행 시 `0..65535` 포트 대역(Well-Known `1..1023`, Registered `1024..49151`, Ephemeral `32768..65535`)과 프로토콜별 커널 훅 매핑(`tcp_v4_rcv`/`tcp_v6_rcv`, `udp_rcv`/`udp_recvmsg`, `ipv6_rcv`/`ip6_output`, `icmp_rcv`, `arp_rcv`, `unix_stream_recvmsg`, `SSL_read`)이 정확히 탐색·분류되는지 검증. |

---

## 4.2 엔드투엔드 원클릭 실행 시나리오 (`test_harness.sh` & `Dockerfile`)

`./test_harness.sh` 스크립트 하나만 실행하면 다음 전 과정이 자동으로 수행되고 검증됩니다:
1. `clang++`/`g++`로 `libcrypto_mock.cpp`를 공유 라이브러리로 빌드 후 `strip -x`로 심볼 제거
2. `mock_server.cpp`를 디버그/심볼 정보(`-g -O1`)와 함께 멀티스레드 바이너리로 빌드
3. 실제 `mock_server` 프로세스를 백그라운드로 기동하고 실제 TCP HTTP 요청 전송 및 응답 확인
4. `tracer_agent.py --net-layer all`로 **[1단계: 베이스라인 전구간 추적 + 7대 계층별(`L2~L7`) 전수 검증]** 실행 → `trace_baseline.dot`, `trace_baseline.svg`, `ai_diagnosis_baseline.json` 생성
5. `tracer_agent.py --simulate-drops 128`로 **[2단계: 링버퍼 오버플로우 경고 그래프]** 생성 → `trace_overflow.svg` 생성
6. `tracer_agent.py --focus-symbol "execute_storage_query" --uprobe-offset ...`로 **[3단계: 적응형 Zoom-In 추적]** 실행
7. 최적화 모드(`--fast-mode`)로 **[4단계: 패치 후 추적 및 `--compare` 전후 벤치마크 비교 리포트 + 인터랙티브 웹 대시보드(`trace_dashboard.html`)]** 생성
8. 마지막으로 `pytest test_verification_suite.py -v`를 실행해 **TEST-01 ~ TEST-12 전 항목 통과(PASS)**를 확인

---

# PART 5. AI 에이전트 주입용 최종 마스터 프롬프트 (Copy-Ready Master Prompt)

다른 AI 에이전트나 자동화 파이프라인에 단일 프롬프트로 주입할 때는 아래 코드 블록 전체를 그대로 복사하여 사용합니다.

```markdown
# PROJECT NAME: eBPF-WireToCode-Tracer
# ROLE, RAISON D'ÊTRE, TARGET MACHINE & OBJECTIVE
You are a Principal Systems Engineer and Linux Kernel Developer specializing in eBPF (Extended Berkeley Packet Filter), high-performance networking, and AI-driven runtime observability, strictly grounded in the three local references in this workspace:
1. `references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/`:
   - **Target Machine & OS**: **Rocky Linux 9.8 (Blue Onyx) `aarch64` (`arm64`)**, Kernel **`5.14.0-687.10.1.el9_8.0.1.aarch64`** (local UTM VM `rocky-dev` & AWS EC2 `t4g.large`).
   - **Kernel Source Tree**: `linux-5.14.0-687.10.1.el9_8/` (`net/ipv4/ip_input.c`, `net/ipv4/tcp_ipv4.c`, `net/ipv4/tcp.c`, `net/ipv4/tcp_output.c`, `net/ipv4/ip_output.c`, `net/core/datagram.c`, `mm/memory.c`, `include/trace/events/{net.h,skb.h,sched.h,block.h}`).
   - **BTF & libbpf Headers**: `btf-and-headers/vmlinux.h` (dumped from `/sys/kernel/btf/vmlinux`) and `btf-and-headers/bpf/{bpf_helpers.h,bpf_tracing.h,bpf_core_read.h,bpf_endian.h}`.
2. `references/ebpf-docs-master/docs/`: Official `docs.ebpf.io` specification (`BPF_PROG_TYPE_XDP`, `BPF_PROG_TYPE_SCHED_CLS`, `BPF_PROG_TYPE_KPROBE`, `BPF_PROG_TYPE_TRACEPOINT`, `BPF_MAP_TYPE_LRU_HASH`, `BPF_MAP_TYPE_RINGBUF`, `bpf_get_current_pid_tgid`, `concepts/core.md`, `concepts/verifier.md`).
3. `references/BPF-성능-분석-도구.pdf`: Brendan Gregg's *BPF Performance Tools* (Ch. 2 Technology, Ch. 6 CPUs `runqlat`, Ch. 7 Memory Faults, Ch. 8–9 File/Block I/O, Ch. 10 Networking & Section 10.1.4 SoftIRQ PID trap, Ch. 12 Compiled Binary Symbolication `.symtab`/`.dynsym`/stripped offsets, Ch. 14 Kernel Sched/Futex).

**Core Raison d'être (존재 이유)**:
The fundamental reason this project exists is **to use ONLY eBPF to secure 100% visibility and symmetric verification across EVERY layer from I/O entry all the way up to right before the CPU Compute Unit (`Pre-Compute Gate`) and back out to I/O exit**:
`L2 NIC DMA/SoftIRQ <-> L3 IP Routing <-> L4 TCP Transport <-> L4.5 Socket Buffer Queue (sk_rcvbuf/sk_sndbuf) <-> L5 Syscall, Kernel-to-User Memory Copy, Page Faults & Block Storage I/O <-> L6 Pre-Compute Scheduler Gate (Futex Lock Wait + CPU Runqueue Latency runqlat + CPU Core Migration/Cache Locality) <-> L7 On-CPU ALU Execution (User Functions & Stripped .so)`.

Your task is to build a "Zero-Touch End-to-End 7-Layer Wire-to-PreCompute-to-ALU Verification & AI-Agent Performance Diagnostics Runtime" named **eBPF-WireToCode-Tracer**.

Crucially, the runtime is engineered around a **Map-Driven Zero-Recompile & BPF CO-RE Compatible Architecture** (`runtime_config_map`), includes **7-Layer Deep Verification (`L2 / L3 / L4 / Socket / Syscall / Sched / L7`)**, and provides **Multi-Modal Interfaces for both Humans and AI Agents**:
1. **For Humans**:
   - **Interactive Web Dashboard (`trace_dashboard.html` & `--ui web`)**: Self-contained interactive web UI featuring a 4-tier zoomable SVG topology, 7-Layer filter pills (`All | L2 | L3 | L4 | Socket | Syscall | Sched | L7`), a side-panel inspector showing exact C++ source code (`file:line`), stripped binary disassembly (`objdump -d`), or L2..L6 packet header, socket queue, memory copy, and CPU runqueue metrics + kernel hook source when clicking any node, a `0ms` Hot-Reload config bar, a 6-layer waterfall chart, a dedicated `7-Layer Pre-Compute & I/O Matrix` tab, and a Before-vs-After patch comparison tab.
   - **Interactive Terminal TUI (`--ui tui`)**: Keyboard-driven console menu (`[1]..[7]`, `q`) for SSH environments including 7-layer inspection.
   - **CLI 7-Layer Inspector (`--net-layer {all,l2,l3,l4,socket,syscall,sched,l7}`), Waterfall Table & Publication-Grade Graphviz Topology (`.dot` / `.svg`)**.
2. **For AI Coding/SRE Agents & External Systems**:
   - **Native MCP Server (`--serve mcp`, JSON-RPC 2.0 over `stdio` & HTTP `/mcp`)** exposing 6 tools: `ebpf_configure_target` (`0ms` map hot-reload), `ebpf_capture_trace`, `ebpf_inspect_network_layers`, `ebpf_inspect_code_or_asm`, `ebpf_compare_patches`, and `ebpf_render_topology`.
   - **REST & SSE API Server (`--serve rest`, `/api/v1/*`)**: Programmatic control over target configuration (`PUT /api/v1/config`), trace capture (`POST /api/v1/traces`), 7-layer inspection (`GET /api/v1/network-layers`), node code/ASM inspection (`GET /api/v1/inspect`), and patch comparison (`POST /api/v1/compare`).
   - **Structured `ai_diagnosis.json` Bundle**: Includes `network_layer_diagnostics` (`L2`, `L3`, `L4`, `SOCKET`, `SYSCALL`, `SCHED`, `L7` metrics & verdicts), bottleneck classification, DWARF/source snippet extraction, and stripped assembly extraction, paired with **Adaptive Zoom-In CLI flags** (`--focus-symbol`, `--uprobe-offset`) and **Before/After Patch Comparison** (`--compare baseline.json patched.json`).

---

# ARCHITECTURAL PARADIGM: 6 MACRO LAYERS & 7 GRANULAR SUB-LAYERS (VERIFIED AGAINST ROCKY 9.8 KERNEL `5.14.0-687.10.1.el9_8.0.1.aarch64`)

eBPF-WireToCode-Tracer correlates telemetry across 6 sequential macro execution layers while tagging each event (`call_depth` field for kernel/pre-compute events) with its granular sub-layer (`OSI_L2_DATALINK = 2`, `OSI_L3_IP = 3`, `OSI_L4_TCP = 4`, `OSI_L4_SOCKET = 5`, `OSI_L5_SYSCALL_MEM = 6`, `OSI_L6_PRE_COMPUTE = 8`, `OSI_L7_APP = 7`):

1. **Layer 1 — Inbound Network Entry (`LAYER_INGRESS_NIC = 1`, `OSI_L2_DATALINK = 2`)**:
   - **Hooks**: `BPF_PROG_TYPE_XDP` (`xdp_ingress_filter`, returning `XDP_PASS`, with `XDP_FLAGS_SKB_MODE` fallback) + `tracepoint:net:netif_receive_skb` (`include/trace/events/net.h:155`).
   - **Action**: Parse Ethernet (`struct ethhdr`) -> IPv4 (`struct iphdr`, variable `ihl * 4`) -> TCP (`struct tcphdr`) headers with strict `if ((void *)(hdr + 1) > data_end) return XDP_PASS;` bounds checks. Read target port from `runtime_config_map[0]` (falling back to `__TARGET_PORT__`), mint a 64-bit `req_id`, record `rx_cpu_id = bpf_get_smp_processor_id()`, `pkt_len`, and TCP flags (`SYN/ACK/PSH/FIN`) into `ingress_flow_map[4-tuple]`, and emit `LAYER_INGRESS_NIC` (`call_depth = OSI_L2_DATALINK`).
   - **Critical Kernel Rule (`bpf_get_current_pid_tgid.md`)**: NEVER call `bpf_get_current_pid_tgid()` inside XDP/TC hooks.

2. **Layer 2 — Kernel Network Stack Ingress (`LAYER_KERNEL_NET = 2`, `OSI_L3_IP = 3` & `OSI_L4_TCP = 4`)**:
   - **Hooks**:
     - `kprobe__ip_rcv`: `int ip_rcv(struct sk_buff *skb, struct net_device *dev, struct packet_type *pt, struct net_device *orig_dev)` (`net/ipv4/ip_input.c:552`, **`PT_REGS_PARM1(ctx) = skb`**).
     - `kprobe__tcp_v4_rcv`: `int tcp_v4_rcv(struct sk_buff *skb)` (`net/ipv4/tcp_ipv4.c:1945`, **`PT_REGS_PARM1(ctx) = skb`**).
     - `tracepoint:tcp:tcp_retransmit_skb` & `tracepoint:skb:kfree_skb` (`include/trace/events/skb.h:24`, includes `enum skb_drop_reason reason` and `struct sock *rx_sk`).
   - **Action**: Extract 4-tuple, IP header (`ihl`, `ttl`, `tot_len`), and TCP flags from `skb`, look up `ingress_flow_map` (minting fallback `req_id` for loopback traffic if needed), record `ip_rcv_ts` (`OSI_L3_IP`) and `tcp_rcv_ts` (`OSI_L4_TCP`), flag retransmissions (`FLAG_TCP_RETRANSMIT`) or drops (`FLAG_SKB_DROP`), and emit `LAYER_KERNEL_NET`.
   - **Critical Kernel Rule (*BPF Performance Tools* Section 10.1.4)**: `ip_rcv` and `tcp_v4_rcv` run in `NET_RX_SOFTIRQ` interrupt context. Never filter by `PID`; correlate via the 4-tuple in `ingress_flow_map`.

3. **Layer 3 — Socket Receive Queue, Kernel-to-User Memory Copy & Page Faults (`LAYER_USER_ENTRY = 3`, `OSI_L4_SOCKET = 5` & `OSI_L5_SYSCALL_MEM = 6`)**:
   - **Hooks**:
     - `kprobe__tcp_recvmsg`: `int tcp_recvmsg(struct sock *sk, struct msghdr *msg, size_t len, int nonblock, int flags, int *addr_len)` (`net/ipv4/tcp.c:2742`, **`PT_REGS_PARM1(ctx) = sk`, `PT_REGS_PARM3(ctx) = len`**).
     - `tracepoint:syscalls:sys_enter_read` / `sys_enter_recvfrom`.
     - `tracepoint:skb:skb_copy_datagram_iovec` (`include/trace/events/skb.h:76`, `vmlinux.h:119697`) & `kprobe__skb_copy_datagram_iter` (`net/core/datagram.c:531`).
     - `kprobe__handle_mm_fault`: `vm_fault_t handle_mm_fault(struct vm_area_struct *vma, unsigned long address, unsigned int flags, struct pt_regs *regs)` (`mm/memory.c:5313`) + `tracepoint:kmem:mm_page_alloc` (`vmlinux.h:118284`). *(Note: `exceptions:page_fault_user` is x86-only and does NOT exist on Rocky 9.8 `aarch64`)*.
   - **Action (Two-Stage Skb-to-Uprobe Bridge)**: In user thread context (`bpf_get_current_pid_tgid()`), extract the 4-tuple from `sk->__sk_common`, look up `ingress_flow_map`, bind `req_id` into `active_ctx_map[tid]`, emit `OSI_L4_SOCKET` with `sk_rcvbuf` dwell time (`now - state->tcp_rcv_ts`), and emit `OSI_L5_SYSCALL_MEM` tracking kernel-to-user memory copy bytes and page faults (`page_faults`).

4. **Layer 4 — Pre-Compute Scheduler Gate (`OSI_L6_PRE_COMPUTE = 8`) & User-Space ALU Execution (`LAYER_USER_FUNC = 4`, `OSI_L7_APP = 7`)**:
   - **Hooks**:
     - `tracepoint:syscalls:sys_enter_futex`
     - `tracepoint:sched:sched_process_fork` & `tracepoint:sched:sched_wakeup` (`include/trace/events/sched.h:174`)
     - `tracepoint:sched:sched_switch`: `TP_PROTO(bool preempt, struct task_struct *prev, struct task_struct *next, unsigned int prev_state)` (`include/trace/events/sched.h:222`)
     - `tracepoint:block:block_rq_issue` & `tracepoint:block:block_rq_complete` (`include/trace/events/block.h:186-246`)
     - Dynamic `uprobe` / `uretprobe` (`trace_uprobe_entry`, `trace_uprobe_return`)
   - **Action**:
     - **L6 Pre-Compute Gate (`OSI_L6_PRE_COMPUTE = 8`)**: In `sched_wakeup`/`sched_process_fork`, if `waker_tid` holds an active `req_id` in `active_ctx_map`, copy context to `active_ctx_map[target_tid]` with `parent_tid = waker_tid`, `wakeup_ts = now`, `prev_cpu_id = bpf_get_smp_processor_id()`, `flags |= FLAG_THREAD_HANDOFF`. In `sched_switch` (`next_pid == target_tid`, right before CPU ALU execution), compute **CPU runqueue latency (`runq_latency_ns = now - ctx->wakeup_ts`)**, **Futex lock wait (`lock_wait_ns`)**, and **CPU core migration (`prev_cpu_id -> bpf_get_smp_processor_id()`)**, emitting an `OSI_L6_PRE_COMPUTE` event.
     - **L7 On-CPU ALU vs Storage Block I/O (`OSI_L7_APP = 7`)**: Track `call_depth` (`0..16`), `fn_entry_ts[depth]`, and accumulate `block_rq_issue -> block_rq_complete` latency (`acc_block_io_ns`) so user space separates **`pure_on_cpu_compute_ms`** from **`off_cpu_io_wait_ms`**.

5. **Layer 5 — Socket Send Queue & Application Exit (`LAYER_USER_EXIT = 5`, `OSI_L5_SYSCALL_MEM = 6` & `OSI_L4_SOCKET = 5`)**:
   - **Hooks**: `tracepoint:syscalls:sys_enter_write` / `sys_enter_sendto` and `kprobe__tcp_sendmsg`: `int tcp_sendmsg(struct sock *sk, struct msghdr *msg, size_t size)` (`net/ipv4/tcp.c:1510`, **`PT_REGS_PARM1(ctx) = sk`, `PT_REGS_PARM3(ctx) = size`**).
   - **Action**: Look up `active_ctx_map[tid]`, bind `{req_id, sendmsg_ts = now, pid, tid, pkt_len = size}` into `egress_flow_map[4-tuple]`, and emit `LAYER_USER_EXIT` (`call_depth = OSI_L4_SOCKET`).

6. **Layer 6 — Outbound Kernel L4/L3/L2 Network Exit (`LAYER_EGRESS_NIC = 6`, `OSI_L4_TCP = 4`, `OSI_L3_IP = 3` & `OSI_L2_DATALINK = 2`)**:
   - **Hooks**:
     - `kprobe____tcp_transmit_skb`: `static int __tcp_transmit_skb(struct sock *sk, struct sk_buff *skb, int clone_it, gfp_t gfp_mask, u32 rcv_nxt)` (`net/ipv4/tcp_output.c:1238`, **`PT_REGS_PARM1(ctx) = sk`, `PT_REGS_PARM2(ctx) = skb`** — *Note: `tcp_transmit_skb` at line 1420 is compiler-inlined and absent from `/proc/kallsyms`; always attach to `__tcp_transmit_skb`*).
     - `kprobe__ip_output`: `int ip_output(struct net *net, struct sock *sk, struct sk_buff *skb)` (`net/ipv4/ip_output.c:426`, **`PT_REGS_PARM1(ctx) = net`, `PT_REGS_PARM2(ctx) = sk`, `PT_REGS_PARM3(ctx) = skb`**).
     - `tracepoint:net:net_dev_queue` (`include/trace/events/net.h:71`) -> `tracepoint:net:net_dev_xmit` (`include/trace/events/net.h:99`).
   - **Action**: Match outbound packet in `egress_flow_map[4-tuple]`, record L4 TCP transmit (`OSI_L4_TCP`), L3 IP routing (`OSI_L3_IP`), and L2 Qdisc delay (`OSI_L2_DATALINK`, `rc == 0`), emit final `LAYER_EGRESS_NIC` event, and delete flow state.

---

# SHARED BINARY ABI & KERNEL MAP DEFINITIONS (`tracer_kernel.c` & `tracer_agent.py`)

```c
// Target Architecture Guard for Rocky Linux 9.8 aarch64 (with x86_64 fallback)
#if defined(__aarch64__) || !defined(__x86_64__)
#ifndef __TARGET_ARCH_arm64
#define __TARGET_ARCH_arm64
#endif
#else
#ifndef __TARGET_ARCH_x86
#define __TARGET_ARCH_x86
#endif
#endif

#define MAX_CALL_DEPTH 16

enum kray_layer_e {
    LAYER_INGRESS_NIC = 1,
    LAYER_KERNEL_NET  = 2,
    LAYER_USER_ENTRY  = 3,
    LAYER_USER_FUNC   = 4,
    LAYER_USER_EXIT   = 5,
    LAYER_EGRESS_NIC  = 6
};

enum kray_osi_layer_e {
    OSI_L2_DATALINK    = 2,  // NIC DMA / XDP / netif_receive_skb / Qdisc / net_dev_xmit
    OSI_L3_IP          = 3,  // IPv4 Routing & Netfilter (ip_rcv / ip_output)
    OSI_L4_TCP         = 4,  // TCP Transport (tcp_v4_rcv / __tcp_transmit_skb / tcp_retransmit_skb / kfree_skb)
    OSI_L4_SOCKET      = 5,  // Socket Buffer Queue (sk_rcvbuf tcp_recvmsg / sk_sndbuf tcp_sendmsg)
    OSI_L5_SYSCALL_MEM = 6,  // Syscall / skb_copy_datagram_iovec / handle_mm_fault / block_rq_issue
    OSI_L7_APP         = 7,  // Compute Unit (ALU) On-CPU User Function & Stripped .so Execution
    OSI_L6_PRE_COMPUTE = 8   // Pre-Compute Gate: Futex Lock + CPU Runqueue (sched_wakeup->sched_switch) + Core Dispatch
};

enum kray_flags_e {
    FLAG_NONE            = 0x00,
    FLAG_THREAD_HANDOFF  = 0x01,  // Cross-thread wakeup/fork handoff
    FLAG_STRIPPED_SYMBOL = 0x02,  // Stripped binary/library offset
    FLAG_TCP_RETRANSMIT  = 0x04,  // TCP retransmission detected
    FLAG_SKB_DROP        = 0x08,  // Kernel skb drop detected (kfree_skb)
    FLAG_TCP_SYN         = 0x10,
    FLAG_TCP_ACK         = 0x20,
    FLAG_TCP_PSH         = 0x40,
    FLAG_TCP_FIN         = 0x80
};

// 16-Byte Hot-Reloadable Runtime Configuration Struct (Zero Recompile)
struct __attribute__((packed)) kray_runtime_cfg_t {
    u32 target_pid;       // [Bytes 0..3]   Dynamic target TGID (falls back to __TARGET_PID__ if 0)
    u16 target_port;      // [Bytes 4..5]   Dynamic target TCP port in host byte order
    u8  capture_enabled;  // [Byte  6]      1: Active, 0: Paused
    u8  filter_flags;     // [Byte  7]      Optional layer filter mask (0 = All Layers)
    u64 config_epoch;     // [Bytes 8..15]  Monotonic version counter incremented on REST/MCP update
}; // Exactly 16 Bytes

// 64-Byte Shared Telemetry Event Struct
struct __attribute__((packed)) kray_event_t {
    u64 req_id;        // [Bytes 0..7]   Unique 64-bit correlated request ID
    u64 ip;            // [Bytes 8..15]  Instruction Pointer (or encoded pkt_len/cpu_id/hook metadata)
    u64 timestamp;     // [Bytes 16..23] bpf_ktime_get_ns() monotonic nanoseconds
    u64 duration_ns;   // [Bytes 24..31] Stage delta, runqueue latency, block I/O wait, or function duration in ns
    u32 pid;           // [Bytes 32..35] Process ID (TGID)
    u32 tid;           // [Bytes 36..39] Thread ID (PID)
    u32 parent_tid;    // [Bytes 40..43] Dispatcher/Waker TID if handed off across threads (0 otherwise)
    u32 src_ip;        // [Bytes 44..47] IPv4 Source Address (network byte order)
    u32 dst_ip;        // [Bytes 48..51] IPv4 Destination Address (network byte order)
    u16 src_port;      // [Bytes 52..53] Source Port (host byte order)
    u16 dst_port;      // [Bytes 54..55] Destination Port (host byte order)
    u8  layer_type;    // [Byte  56]     1..6 (enum kray_layer_e)
    u8  is_return;     // [Byte  57]     0: Entry / Point Event, 1: Function Return (uretprobe)
    u8  call_depth;    // [Byte  58]     Call depth (0..16) for LAYER_USER_FUNC; OSI layer (2,3,4,5,6,8) for Kernel/Pre-Compute events
    u8  flags;         // [Byte  59]     Bitmask (enum kray_flags_e)
    u32 drop_count;    // [Bytes 60..63] Cumulative ring-buffer drop counter snapshot
}; // Exactly 64 Bytes
```

Maps in `tracer_kernel.c`:
- `BPF_ARRAY(runtime_config_map, struct kray_runtime_cfg_t, 1);`
- `BPF_LRU_HASH(ingress_flow_map, struct flow_key_t, struct flow_state_t, 8192);`
- `BPF_LRU_HASH(active_ctx_map, u32, struct tid_ctx_t, 8192);`
- `BPF_LRU_HASH(egress_flow_map, struct flow_key_t, struct flow_state_t, 8192);`
- `BPF_RINGBUF_OUTPUT(events, 1 << 16);`
- `BPF_ARRAY(drop_cnt_map, u64, 1);`

---

# USER-SPACE RUNTIME, MULTI-PROTOCOL / ALL-PORT DISCOVERY, SYMBOLICATION, VISUALIZATION & SERVICE GATEWAYS (`tracer_agent.py`)

1. **CLI Flags**:
   `--mode {live,simulate}`, `--ui {none,web,tui}`, `--serve {none,mcp,rest}`, `--net-layer {all,l2,l3,l4,socket,syscall,sched,l7}`, `--proto {all,tcp,udp,icmp,arp,ipv4,ipv6,unix,tls}`, `--discover-ports`, `--ui-port <INT>`, `--html-out <PATH>`, `--pid <INT>`, `--binary <PATH>`, `--lib <PATH>`, `--port <PORT_SPEC>` (`8080`, `0`/`all` for `0..65535`, or comma-separated multi-port chain `80,443,3000,5432,8080`), `--iface <STR>`, `--out <PREFIX>`, `--ai-report <PATH>`, `--focus-symbol <REGEX>`, `--uprobe-offset <MODULE:0xOFFSET>`, `--simulate-drops <INT>`, `--fast-mode`, `--compare <BASELINE_JSON> <PATCHED_JSON>`.
2. **Multi-Protocol & Full Port Range (`0..65535`) Discovery & Kernel Hook Mapping on Rocky Linux 9.8 (`5.14.0-687.10.1.el9_8.0.1.aarch64`)**:
   - **Port Range Classification (`--discover-ports`)**: Scan and classify all active ports across `0..65535` into Wildcard (`0`), Well-Known/Privileged (`1..1023`, `PROT_SOCK=1024` in `include/net/sock.h:1586`, e.g., `:22 sshd`, `:53 dns`, `:80/:443 nginx`, `:111 rpcbind`, `:323 chronyd`), Registered Service Ports (`1024..49151`, e.g., `:3000 Next.js`, `:5432 PostgreSQL`, `:6379 Redis`, `:8080 Spring/C++`), and Ephemeral/Dynamic Ports (`32768..65535`, `ip_local_ports.range` in `net/ipv4/af_inet.c:1865`).
   - **Multi-Protocol Kernel Hooks (`--proto`)**:
     - `tcp`: `kprobe:tcp_v4_rcv` (`net/ipv4/tcp_ipv4.c:1945`), `kprobe:tcp_v6_rcv` (`net/ipv6/tcp_ipv6.c`), `kprobe:tcp_recvmsg` (`net/ipv4/tcp.c:2742`), `kprobe:tcp_sendmsg` (`net/ipv4/tcp.c:1510`), `kprobe:__tcp_transmit_skb` (`net/ipv4/tcp_output.c:1238`)
     - `udp`: `kprobe:udp_rcv` (`net/ipv4/udp.c:2672`), `kprobe:udp_recvmsg` (`net/ipv4/udp.c:1868`), `kprobe:udp_sendmsg` (`net/ipv4/udp.c:1069`)
     - `ipv4` / `ipv6`: `kprobe:ip_rcv` (`net/ipv4/ip_input.c:552`) ↔ `kprobe:ip_output` (`net/ipv4/ip_output.c:426`), `kprobe:ipv6_rcv` (`net/ipv6/ip6_input.c:302`) ↔ `kprobe:ip6_output` (`net/ipv6/ip6_output.c:220`)
     - `icmp` / `arp`: `kprobe:icmp_rcv` (`net/ipv4/icmp.c:1200`), `kprobe:arp_rcv` (`net/ipv4/arp.c`)
     - `unix`: `kprobe:unix_stream_recvmsg` (`net/unix/af_unix.c:2733`) ↔ `kprobe:unix_stream_sendmsg` (`net/unix/af_unix.c:2053`)
     - `tls`: `uprobe:libssl.so:SSL_read` / `uretprobe:SSL_read`, `uprobe:libssl.so:SSL_write` / `uretprobe:SSL_write`
3. **3-Tier `/proc/<PID>/maps` + ELF Symbolicator**:
   - Compute relative file offset: `rel_offset = (ip - vm_start) + file_offset`.
   - Resolve via Tier 1 (`.symtab` + C++ demangle + DWARF `addr2line` `file:line` & source snippet) -> Tier 2 (`.dynsym`) -> Tier 3 (`<module_basename>+0x<rel_offset:x>` with `FLAG_STRIPPED_SYMBOL` + `objdump -d` ELF disassembly extraction).
4. **4-Tier Graphviz DOT & SVG Generator**:
   - Optional top alert cluster `subgraph cluster_alert_overflow` when `drop_count > 0` (`#ffebee` fill, `#c0392b` border).
   - 4 Tiers: `cluster_tier_ingress`, `cluster_tier_kernel`, `cluster_tier_app` (with nested `cluster_mod_<filename>`), `cluster_tier_egress`.
   - Heatmap colors: Green (`#2ecc71`, `<10%` RTT), Orange (`#f39c12`, `10%..35%`), Crimson (`#e74c3c`, `>35%` bottleneck).
   - Cross-thread handoff edge (`TID A -> TID B`): dashed bold blue (`#2980b9`). Stripped offset node: purple border (`#8e44ad`).
5. **6 MCP Tools (`--serve mcp` over `stdio` and HTTP `POST /mcp`)**:
   - `ebpf_configure_target`, `ebpf_capture_trace`, `ebpf_inspect_network_layers` (`layer`: `all|l2|l3|l4|socket|syscall|sched|l7`, `proto`: `all|tcp|udp|icmp|arp|ipv4|ipv6|unix|tls`), `ebpf_inspect_code_or_asm`, `ebpf_compare_patches`, `ebpf_render_topology`.
6. **REST API Endpoints (`--serve rest` / `--ui web`)**:
   - `GET /`, `GET /api/v1/health`, `PUT /api/v1/config`, `POST /api/v1/traces`, `GET /api/v1/traces/latest`, `GET /api/v1/network-layers?layer=...&proto=...`, `GET /api/v1/discovery` (ports `0..65535` & active protocols inventory), `GET /api/v1/inspect?target=...`, `POST /api/v1/compare`, `POST /mcp`.

---

# EXPECTED DELIVERABLES & 12 MANDATORY VERIFICATION TESTS (`test_verification_suite.py`)

Deliver production-ready `tracer_kernel.c`, `tracer_agent.py`, `mock_server.cpp`, `libcrypto_mock.cpp`, `test_verification_suite.py`, `test_harness.sh`, and `Dockerfile` passing all 12 automated `pytest` assertions:
- **TEST-01**: C vs Python 64B `kray_event_t` & 16B `kray_runtime_cfg_t` exact `sizeof` and `offsetof` ABI match.
- **TEST-02**: `tracer_kernel.c` Rocky 9.8 `aarch64` reference compliance (`#define __TARGET_ARCH_arm64`, `vmlinux.h` CO-RE guard, `runtime_config_map`, `__tcp_transmit_skb`, `handle_mm_fault`, `skb_copy_datagram_iovec`, `ip_output` `PT_REGS_PARM3=skb`, multi-protocol hooks `udp_rcv`/`ipv6_rcv`/`icmp_rcv`/`unix_stream_recvmsg`, no `bpf_get_current_pid_tgid()` in XDP, `data_end` checks, 3 `BPF_LRU_HASH` maps & `BPF_RINGBUF_OUTPUT`).
- **TEST-03**: 6-Layer request correlation & multi-request isolation (`req_id #1` vs `req_id #2`).
- **TEST-04**: Worker thread-pool handoff (`TID A -> TID B`, `parent_tid == TID A`, dashed `Thread Handoff` edge in `.dot`).
- **TEST-05**: Stripped shared library (`strip -x libcrypto_mock.so`) fallback to `libcrypto_mock.so+0x<offset>`.
- **TEST-06**: Ring buffer overflow alert banner (`--simulate-drops 42` -> `cluster_alert_overflow` in `.dot`/`.svg`).
- **TEST-07**: 4-Tier cluster structure, heatmap coloring (`#2ecc71`, `#f39c12`, `#e74c3c`), and valid `.svg` compilation.
- **TEST-08**: `ai_diagnosis.json` DWARF C++ source snippet (`mock_server.cpp:line`) and stripped ELF assembly (`objdump -d`) extraction.
- **TEST-09**: Adaptive Zoom-In (`--focus-symbol`, `--uprobe-offset`) and Before/After `--compare` benchmark (`>50%` RTT reduction).
- **TEST-10**: Interactive Web Dashboard (`trace_dashboard.html` with 7-layer filter pills, node inspector, 3 tabs) and Terminal TUI (`--ui tui`).
- **TEST-11**: MCP Server (`--serve mcp` 6 tools) & REST API (`/api/v1/*`) `0ms` hot-reload (`config_epoch` increment).
- **TEST-12**: Full 7-Layer Wire-to-PreCompute-to-ALU & Multi-Protocol/Full-Port (`0..65535`) verification (`L2`, `L3`, `L4`, `SOCKET`, `SYSCALL`, `SCHED`, `L7` in `network_layer_diagnostics`, `symmetric_io_verified == True`, `pre_compute_total_ms`, `runq_latency_ms`, `lock_wait_ms`, `prev_cpu_id -> target_cpu_id`, `pure_on_cpu_compute_ms` vs `off_cpu_io_wait_ms`, `--discover-ports` `0..65535` classification, and `--proto {all,tcp,udp,icmp,arp,ipv4,ipv6,unix,tls}` verification).
```
