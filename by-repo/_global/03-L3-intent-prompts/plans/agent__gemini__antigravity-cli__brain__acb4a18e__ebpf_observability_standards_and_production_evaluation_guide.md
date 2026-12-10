# 🧭 eBPF Wire-to-Code Tracer: 프로젝트 목적 기반 차기 검증 지표·국제 표준·프로덕션 한계 종합 가이드

> **작성 시각**: 2026-12-10  
> **대상 프로젝트**: [ebpf-wire-to-code-tracer](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer) (`kray`)  
> **프로젝트 본질(Raison d'Être)**: *"언어 런타임의 시계가 켜지기 전(L2 NIC 도착 ~ L5 `sk_rcvbuf` 대기 ~ L6 Futex/스케줄러 런큐)과 꺼진 뒤(L5 `sk_sndbuf` ~ Qdisc ~ `kfree_skb`/재전송), 그리고 함수 실행 중 숨은 Off-CPU 선점/페이지 폴트/블록 I/O까지 단일 `req_id`로 나노초 단위로 꿰뚫어 유령 지연(Phantom Latency)을 규명한다."*

---

## 1. 이 프로젝트의 목적에 비추어 적용해야 할 5대 국제 표준·업계 가이드라인

현재 저장소의 테스트(기능 정합성·단일 VM E2E·기본 오버헤드)를 넘어, **상용 관측성 엔진(Cilium Hubble, Grafana Beyla/OBI, Pixie, Tetragon)** 및 **커널·네트워크 엔지니어링 표준**에서 요구하는 검증 기준과 측정 도구는 다음 5개 축으로 정리됩니다.

| 평가 축 | 핵심 표준 / 가이드라인 / 레퍼런스 | 측정해야 할 핵심 지표 (Metrics) | 리눅스 / 업계 표준 측정 도구 |
| :--- | :--- | :--- | :--- |
| **① 커널 eBPF 자체 비용 & Verifier 복잡도** | Linux Upstream `selftests/bpf` & Kernel BPF Runtime Stats; ARM64/x86 BPF JIT 가이드 | - 훅별 평균 실행 시간(`avg_run_ns = Δrun_time_ns / Δrun_cnt`)<br>- 전체 CPU 점유율(`Δrun_time_ns / wall_ns`, **업계 SLA `< 1% ~ 3%`**)<br>- 하드웨어 PMU 기준 **명령어당 사이클(IPC) 및 LLC 캐시 미스율**<br>- Verifier 탐색 상태 수(`states`), 명령어 수(`insns`), JIT 바이트 크기<br>- `kretprobe` 인스턴스 풀 고갈 누락 카운터(**`nmissed`**) | - `veristat` (`tools/bpf/veristat`)<br>- `sysctl kernel.bpf_stats_enabled=1` + `bpftop`<br>- `bpftool prog profile id <id> cycles instructions llc_misses`<br>- `/sys/kernel/debug/kprobes/list` / `kprobe_profile` |
| **② 네트워크·전송 계층 지연 & 마이크로버스트** | **IETF RFC 8239** (데이터센터 마이크로버스트·혼잡 벤치마킹)<br>**IETF RFC 5481 / RFC 3393** (패킷 지연 변이 PDV / 지터)<br>**IETF RFC 6349 & ITU-T Y.1567** (부하 상태 지연 *Latency Under Load*) | - 유휴(Idle) 지연이 아닌 **포화 부하 하 지연(Working Latency under Load)**<br>- 계층별 평균이 아닌 **PDV(Packet Delay Variation, `p99 - p50` 지터)**<br>- 최대 무손실 이벤트 처리율(**Zero-Drop PPS / RPS 한계치**): RingBuf 드롭(`drop_count > 0`)이 최초 발생하는 임계 트래픽 속도 | - `tc netem` + `iperf3` / 패킷 제너레이터<br>- `ethtool -S` / `/proc/net/softnet_stat` (`time_squeeze`, `dropped`) |
| **③ 꼬리 지연(Tail Latency) 통계 무결성** | **Coordinated Omission 교정 원칙** (Gil Tene)<br>**HdrHistogram** 표준 분위수 집계 | - 폐쇄 루프(응답 후 다음 요청 전송) 왜곡을 제거한 **개방 루프(Open-Loop 일정 도착률)** 하에서의 `p50 / p95 / p99 / p99.9 / max`<br>- 트레이서 부착 전후 **꼬리 지연 증폭률(`Δp99.9`)** | - `wrk2` (`-R <constant_rps>`), ` vegeta`, `HdrHistogram` |
| **④ 시각 동기화 & 물리 와이어 도착 정밀도** | **IEEE 1588 PTP** / Linux **`SO_TIMESTAMPING`**<br>Linux 6.3+ **`bpf_xdp_metadata_rx_timestamp`** | - 소프트웨어 `bpf_ktime_get_ns()`(`CLOCK_MONOTONIC`, NAPI 폴링 시점)와 **실제 NIC MAC/PHY 하드웨어 수신 시각(PHC)** 사이의 **Pre-XDP IRQ/NAPI 큐잉 지연** | - `ethtool -T` (하드웨어 타임스탬프 지원 확인)<br>- `SO_TIMESTAMPING` / `bpf_xdp_metadata` |
| **⑤ 분산 추적 상호운용성 & 에이전트 자원 SLA** | **W3C Trace Context** (`traceparent` / `tracestate`)<br>**CNCF OpenTelemetry Semantic Conventions** (`network.*`, `system.*`, **OTel Profiles Signal**)<br>**Brendan Gregg USE & Tom Wilkie RED Method** | - 에이전트 자체의 **Meta-USE**: 고정 커널 메모리(`bpftool map show` `bytes_memlock`) + 유저 데몬 RSS (**상용 에이전트 SLA `< 80 ~ 250 MB`**)<br>- 드롭 발생 시 텔레메트리 신뢰 불가 구간 표시(**Data Tainting**)<br>- 커널 64비트 `req_id` ↔ 상위 128비트 W3C `trace-id` 매핑 정합성 | - `bpftool map show` / `/sys/fs/cgroup/memory.current`<br>- OTLP Exporter / `pprof` 호환 스키마 검증 |

---

## 2. 현재 코드베이스를 프로젝트 목적과 대조했을 때 드러나는 6가지 핵심 고려사항 (구조적 사각지대)

문서와 현재 구현된 기능 범위는 모두 `PASS`이나, **"실제 운영 서버의 유령 지연을 무중단·고정밀로 잡는다"** 는 본래 목적에 비추어 다음 단계에서 반드시 고려해야 할 코드·아키텍처 상의 실제 한계 6가지입니다.

### 2.1 [메모리 SLA 사각지대] 기본 `256 MB` 고정 커널 RingBuf 할당 vs `64 MB` Cgroup 가드의 불일치
- **코드 실측 근거**:
  - [kray_common.h](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/progs/kray_common.h#L354)의 `BPF_RINGBUF_OUTPUT(events, 1 << 16)`은 [kray_bpf_core_compat.h](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/kray_bpf_core_compat.h#L77-L81)에서 `(1 << 16) * 4096 = 268,435,456 Bytes` (**`256 MB` 스왑 불가 커널 메모리**)로 전개됩니다(상용 에이전트 권장치는 `256 KB ~ 4 MB`).
  - 반면 [tracer_daemon.c](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/tracer_daemon.c#L330-L340)의 `if (s_cgroup_low_headroom)` 가드는 여유 메모리가 `64 MB` 미만일 때 7개 `BPF_LRU_HASH`만 `2048` 엔트리로 줄일 뿐, 정작 가장 큰 **`__bpf_rb_events`(`256 MB`)의 크기는 전혀 줄이지 않습니다(`bpf_map__set_max_entries` 미호출)**.
- **영향**: 메모리 제한이 `128 MB ~ 256 MB`인 쿠버네티스 사이드카/데몬셋 컨테이너에서는 `s_cgroup_low_headroom`이 켜지더라도 `tracer_kernel_bpf__load()` 단계에서 즉시 `ENOMEM` 실패 또는 컨테이너 OOM-Kill이 발생합니다.

### 2.2 [현대 프로토콜 다중화 한계] HTTP/2 · gRPC 단일 소켓 멀티플렉싱 & GRO/GSO 패킷 병합
- **구조적 원인**: 현재 [`sock_req_map`](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/progs/kray_common.h#L352)은 소켓 포인터(`u64 sk`) 1개당 활성 `req_id` 1개를 매핑합니다.
- **영향**:
  - **HTTP/1.1 순차 요청**에서는 완벽히 동작하지만, **HTTP/2 및 gRPC**처럼 단일 TCP 연결(`sk` 1개) 위에 수십 개의 `Stream ID`가 동시에 인터리빙되면 나중 프레임의 `req_id`가 이전 스트림의 `sock_req_map[sk]`를 덮어씁니다.
  - 고속 NIC에서 **GRO(Generic Receive Offload)** 가 켜져 있으면 여러 요청 패킷이 커널 진입 시 단일 `sk_buff`로 병합되고, 송신 시 **TSO/GSO**로 64KB 메가 `sk_buff` 하나가 `net_dev_xmit`를 통과한 뒤 NIC 하드웨어에서 분할되므로 와이어 프레임 수와 커널 `skb` 수가 1:1이 아니게 됩니다(`skb_shinfo(skb)->gso_segs` 고려 필요).

### 2.3 [언어 런타임 확장성 한계] Go Goroutine · Rust Tokio · Java 21 Virtual Thread (M:N 코루틴 스케줄러)
- **구조적 원인**: 프로젝트 목적(README §1)은 Java NIO/Netty, Go `netpoll`, Node.js `libuv`, Rust `Tokio`의 사각지대 해소를 표방하지만, 현재 L6/L7 컨텍스트 맵([`active_ctx_map`](file:///Users/coralstay/githubs/dev-tools/ebpf-wire-to-code-tracer/progs/kray_common.h#L339))의 키는 **커널 스레드 `TID`** 입니다.
- **영향**: C++ 스레드 풀(`1 Request = 1 Worker TID` 또는 `futex`/`sched_waking` 핸드오프)에서는 `100%` 정확하지만, M:N 유저 공간 스케줄러(Go의 `runtime.g` `goid`, JVM `VirtualThread`, Rust `Tokio` 워커 스틸링)에서는 하나의 OS `TID`가 수백 개 코루틴을 마이크로초 단위로 번갈아 실행하므로 커널 `sched_switch` 없이도 동일 `TID` 위에서 `req_id`가 섞일 수 있습니다(Go TLS `g` 오프셋 또는 비동기 프레임 포인터 추적 필요).

### 2.4 [커널 프로브 메커니즘 한계] ARM64 `kprobe`(`BRK` 트랩) & `kretprobe` `maxactive` 유실 vs `fentry`/`fexit`
- **구조적 원인**:
  - 현재 48개 커널 훅 중 다수가 `kprobe`/`kretprobe`를 사용합니다. ARM64에서 `kprobe`는 하드웨어 브레이크포인트 예외(`BRK`)를 유발해 무대기 요청 기준 왕복 약 `+257 µs`의 비용이 발생합니다.
  - 더 중요한 점은 **`kretprobe`(`tcp_recvmsg`, `tcp_sendmsg`, `udp_recvmsg`, `skb_copy_datagram_iter`)의 `maxactive` 풀 한계**입니다. 수백 개의 연결이 동시에 `tcp_recvmsg` 내부 `sk_wait_data()`에서 블로킹 대기 중일 때 커널 기본 `maxactive` 한도를 넘기면 반환 이벤트가 **조용히 누락(`nmissed` 증가)** 되어 `active_sk_ptr` 정리가 지연될 수 있습니다.
- **방향**: Rocky 9.8(`5.14` ARM64)에서는 `kretprobe` `maxactive` 모니터링(`/sys/kernel/debug/kprobes/list` 또는 `tracepoint:syscalls:sys_exit_*` 보완)을 검증하고, 커널 `6.0+` ARM64 / `5.5+` x86_64 환경에서는 BTF 트램펄린 기반 **`fentry`/`fexit`**(직접 함수 호출, `kprobe` 대비 5~10배 저오버헤드, `maxactive` 누락 없음) 이중 지원을 고려해야 합니다.

### 2.5 [Pre-XDP 시각 정밀도 한계] `bpf_ktime_get_ns()`와 실제 물리 와이어 도착 사이의 SoftIRQ 격차
- **구조적 원인**: `xdp_ingress_filter`에서 찍는 `bpf_ktime_get_ns()`는 패킷이 광케이블/랜선으로 NIC PHY에 닿은 시각이 아니라, **하드웨어 IRQ 이후 NAPI 폴링 루프가 RX 링 디스크립터를 꺼내 XDP BPF를 호출한 시각**입니다.
- **영향**: CPU 코어가 인터럽트 폭주나 SoftIRQ 기아(`/proc/net/softnet_stat`의 `time_squeeze` 증가)를 겪으면 NIC RX 큐에서 NAPI 폴링까지 수백 µs~수 ms가 지연되는데, 소프트웨어 시계만으로는 이 **Pre-XDP DMA/IRQ 대기 시간**이 `0ns`로 숨겨집니다(고정밀 환경에서는 NIC 하드웨어 타임스탬프 `bpf_xdp_metadata_rx_timestamp` 및 `softnet_stat` 카운터 병행 확인 필요).

### 2.6 [운영 관측 방식의 확장] 단발성 요청 스냅샷(`1 req_id`) → 커널 내 상시 히스토그램 + 꼬리 지연 Exemplar 추출
- **구조적 원인**: 현재 `tracer_agent.py`는 캡처 윈도우 중 대표 트랜잭션 1개(또는 지정 이벤트 캡)를 골라 타임라인과 SVG를 그립니다.
- **영향**: 초당 50,000 요청을 처리하는 실서버에서 모든 요청의 64B 이벤트를 계층마다 유저 공간으로 스트리밍하면 RingBuf 대역폭과 CPU를 소모합니다. Brendan Gregg의 지연 분석 가이드라인과 OpenTelemetry Exemplar 표준에 따르면, **평상시에는 커널 BPF 배열 맵 안에서 계층별 `log2` 지연 히스토그램(L2~L7 `p50/p99/p99.9`)만 `O(1)`로 집계**하고(링버퍼 전송 `0 B`), **`duration_ns > p99_threshold (-m)`를 초과한 이상 스파이크 요청(Exemplar)만 7계층 전체 이벤트를 링버퍼로 방출**하는 2단 아키텍처가 가장 이상적입니다(현재 `tracer_daemon`의 `-m <min_latency_us>` 플래그가 이 기초를 이미 갖추고 있으므로 커널 내 히스토그램 맵과 결합하면 완성됨).
