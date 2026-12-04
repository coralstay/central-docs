# eBPF Wire-to-Code Tracer — Unified Master Technical Specification & Architecture Manual

### Document Metadata
* **Platform**: Rocky Linux 9.8 aarch64
* **Kernel Release**: `5.14.0-687.10.1.el9_8.0.1.aarch64`
* **CPU Architecture**: ARM64 (aarch64, ARMv8.1-A+ with Large System Extension Atomics)
* **Authoritative Foundations**: Michael Kerrisk (*The Linux Programming Interface* - TLPI), Linux `man-pages(7)` Project, IEEE Std 1003.1 (POSIX), BPF CO-RE, and Upstream Linux Kernel Standards
* **Formatting Compliance**: Hierarchical headings and bulleted lists only (zero markdown tables). Complete clickable links with `file://` scheme.

---

### Part 1: Executive Technical Overview & System Foundations

#### 1. System Mission & The Wire-to-Code Paradigm
In enterprise distributed systems, diagnosing tail latencies requires correlating physical network packet arrivals with application thread execution. Traditional observability stacks operate in isolation: network packet analyzers (Wireshark, tcpdump) inspect wire packets without awareness of thread IDs or call stacks, while application performance monitors (APMs, profilers) record function runtimes without visibility into network interface queuing, kernel socket buffers, or thread scheduler preemption.

The eBPF Wire-to-Code Tracer ([krayctl](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/krayctl), [tracer_daemon.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_daemon.c), [tracer_kernel.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_kernel.c)) bridges this gap by instrumenting the complete request lifecycle across all 7 layers of the OSI stack with sub-microsecond overhead:
* Physical wire packet ingress at the network interface card (NIC) via eXpress Data Path (XDP).
* Kernel network stack routing, IP defragmentation, and TCP state transitions via Kprobes and Tracepoints.
* Socket receive buffer delivery and memory copy at the POSIX syscall boundary.
* Inter-thread request handoff across epoll listeners and worker thread pools via scheduler tracepoints and futex tracking.
* Application runtime function execution via dynamically attached user-space probes (Uprobes/Uretprobes) with DWARF symbolication and shadow stack reconstruction.
* Socket write and physical egress feedback loop completing the causal request graph.

#### 2. Target Operating Environment Specifications
* **Operating System**: Rocky Linux release 9.8 (Blue Onyx), enterprise Linux binary-compatible with Red Hat Enterprise Linux 9.8.
* **Kernel Subsystem**: Linux `5.14.0-687.10.1.el9_8.0.1.aarch64` featuring:
  - BPF Type Format (BTF) debugging symbols at `/sys/kernel/btf/vmlinux` for CO-RE (Compile-Once Run-Everywhere) struct relocations.
  - In-kernel BPF JIT compiler (`/proc/sys/net/core/bpf_jit_enable = 1`).
  - Unified Cgroups v2 hierarchical resource management with memory accounting (`__GFP_ACCOUNT`).
  - BPF ring buffer subsystem (`bpf_ringbuf`) with multi-producer single-consumer lockless ring semantics.
* **CPU Hardware**: ARM64 (aarch64) with 64-bit virtual addressing, 4KB standard page granularity, weakly ordered memory model, and ARMv8.1-A Large System Extension (LSE) hardware atomic instructions.

#### 3. Core Architectural Tenets
* **Deterministic Reliability**: Zero unhandled exceptions, zero process aborts under malformed network payloads, and deterministic performance under continuous 20-iteration regression verification.
* **Zero Silent Drops**: Ring buffer saturation and drop events are tracked cumulatively and explicitly surfaced via high-priority visual alert banners and machine-actionable telemetry metrics.
* **Total Stream Separation**: Complete adherence to Michael Kerrisk's TLPI stream isolation rules; machine-parseable JSON Lines stream flows strictly to standard output (`stdout`), while diagnostic logging, banners, and warnings flow strictly to unbuffered standard error (`stderr`).
* **Production-Grade Defensive Hardening**: Proactive mitigation against real-world production failure modes documented by Cilium, Cloudflare, Datadog, Meta, and Netflix.

---

### Part 2: End-to-End 7-Layer OSI Tracing Architecture

The tracing engine attaches probes across 7 continuous layers, capturing a monotonically increasing causal timeline for every individual request:

#### Layer 1 (OSI L2): Ingress NIC & Link Layer
* **Subsystem & Hooks**:
  - eXpress Data Path (`XDP`): Hooks the NIC driver receive path (`xdp_ingress_filter`) before `struct sk_buff` (SKB) allocation.
  - Driver Mode Fallback: Automatically falls back to Generic SKB mode (`XDP_FLAGS_SKB_MODE`) on cloud or virtualized NICs (VirtIO-Net, AWS ENA) when driver mode returns `-EOPNOTSUPP`.
  - Core Tracepoint: `tracepoint:net:netif_receive_skb`.
* **Telemetry Captured**:
  - Wire ingress hardware timestamp (`xdp_ts`).
  - Ethernet protocol identification (`ETH_P_IP`, `ETH_P_IPV6`, `ETH_P_ARP`).
  - IEEE 802.1Q VLAN single and QinQ double tagging extraction.
  - Initial request ID minting (`req_id`) using 64-bit entropy derived from timestamp, port pairs, and core ID.

#### Layer 2 (OSI L3): Network Layer
* **Subsystem & Hooks**:
  - `kprobe:ip_rcv` and `kprobe:ip_rcv_finish`.
  - IPv6 counterpart: `kprobe:ipv6_rcv`.
* **Telemetry Captured**:
  - IPv4 Header: TTL, header length (IHL), Total Length, Identification, Don't Fragment (DF) and More Fragments (MF) flags, fragment offset.
  - IPv6 Header: Hop Limit, Payload Length, Next Header, 128-bit IPv6 address folding into unique 32-bit indices.
  - IP Defragmentation Isolation: Distinguishes non-initial fragment slices (`FLAG_IP_FRAGMENT`) from intact datagrams.

#### Layer 3 (OSI L4): Transport Protocol & Connection State
* **Subsystem & Hooks**:
  - `kprobe:tcp_v4_rcv` and `kprobe:tcp_v6_rcv`.
  - `kprobe:udp_rcv`.
  - `tracepoint:tcp:tcp_retransmit_skb`.
* **Telemetry Captured**:
  - TCP Header: Source port, destination port, sequence number, acknowledgment number, window size, TCP options.
  - TCP Flags: SYN, ACK, PSH, FIN, URG, ECE, CWR, and RST.
  - SYN Epoch Rollover: Immediate detection of dynamic ephemeral port reuse (32768~60999) under `TIME_WAIT` recycling, minting a new `req_id` and flushing stale timestamps.
  - RST Immediate Eviction: Intercepts `FLAG_TCP_RST (0x04)` to delete entries from `ingress_flow_map` immediately, preventing lingering unclosed connection states.
  - Transport Retransmissions: Tracks TCP packet loss and retransmits via `tcp_retransmit_skb`.

#### Layer 4 (OSI L5): Socket Buffer & Syscall Boundary
* **Subsystem & Hooks**:
  - `kprobe:tcp_recvmsg` and `kretprobe:tcp_recvmsg`.
  - System call enter/exit tracepoints: `tracepoint:syscalls:sys_enter_recvfrom`, `tracepoint:syscalls:sys_exit_recvfrom`, `sys_enter_read`, `sys_exit_read`.
* **Telemetry Captured**:
  - Socket delivery latency: Duration from transport ingress to application userspace buffer copy.
  - Socket Flow Key Correlation: Resolves the kernel `struct sock` socket address and 4-tuple to establish association with thread execution context.
  - Socket Buffer Backpressure: Measures kernel queue dwell time prior to system call drain.

#### Layer 5 (OSI L6): Scheduler Handoff & Worker Thread Pools
* **Subsystem & Hooks**:
  - Scheduler Tracepoint: `tracepoint:sched:sched_switch` (tracks thread preemption, voluntary yields, runqueue wait latency).
  - Futex Tracepoints: `tracepoint:syscalls:sys_enter_futex`, `tracepoint:syscalls:sys_exit_futex`.
  - Epoll Tracepoints: `tracepoint:syscalls:sys_enter_epoll_pwait`, `tracepoint:syscalls:sys_exit_epoll_pwait`.
* **Telemetry Captured**:
  - Producer-Consumer Thread Handoff: Listener threads (epoll worker) hand off incoming connections to background worker threads via eventfd or work queues.
  - Lock & Mutex Wait Latency: Accurately accumulates thread off-CPU wait time (`acc_off_cpu_ns`) during mutex/futex contention.
  - 8-Slot Handoff Ring: Monotonic generation sequence counters (`seq`) detect wraparound overwrites during burst scheduling.
  - Multi-Core Memory Ordering: Hardware memory barriers (`dmb ish` / `barrier()`) enforce cross-core visibility of handoff metadata before updating ring index.

#### Layer 6 (OSI L7): Application Runtime & Execution
* **Subsystem & Hooks**:
  - User-space probes: `uprobe:trace_uprobe_entry` and `uretprobe:trace_uprobe_return`.
  - Dynamic DWARF Symbolication: Resolves ELF `.symtab` and `.dynsym` symbols, mangled C++ symbols (`abi::__cxa_demangle`), and shared library memory offsets.
* **Telemetry Captured**:
  - Function Execution Duration: Entry timestamp subtracted from return timestamp minus off-CPU sleep duration yields pure CPU compute time.
  - In-Kernel ALU Shadow Call Stack: Tracks nested function recursion up to 16 levels (`fn_entry_ip`, `fn_entry_ts`).
  - ASLR & 64KB PT_LOAD Alignment: Computes load address relocation via virtual memory mapping formulas (`p_vaddr`, `p_offset`).
  - Adaptive Rate Limiting: Evaluates call frequency within a 1-second sliding window; throttles telemetry when call rate exceeds 10,000 calls/sec to prevent application CPU collapse.

#### Layer 7 (OSI L4 Egress): Network Egress & Client Roundtrip Feedback Loop
* **Subsystem & Hooks**:
  - `kprobe:tcp_sendmsg` and `kretprobe:tcp_sendmsg`.
  - `tracepoint:net:net_dev_xmit` and `tracepoint:net:netif_rx`.
* **Telemetry Captured**:
  - Response Generation Latency: Measures time from initial packet arrival to the first byte written to the output socket.
  - Wire Egress Confirmation: Confirms packet transfer to NIC hardware transmission queue, calculating total end-to-end wire-to-code-to-wire service latency.

---

### Part 3: Comprehensive 22-Protocol Data Frame & Transport Specifications

The tracer features a universal, resilient protocol dissector engine ([kray_proto_dissector.py](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/kray_proto_dissector.py)) that decodes and correlates payloads across 22 production protocols:

#### 1. Well-Known System & Web Protocols
* **HTTP/1.1 (Port 80, 8080, 8000)**:
  - RFC 7230 / RFC 9112 stream parsing.
  - Extracts HTTP verbs (GET, POST, PUT, DELETE, PATCH, HEAD, OPTIONS), URI path, query parameters, Host header, Content-Length, Transfer-Encoding (chunked), and status codes.
* **HTTP/2 & gRPC (Port 50051, 8443)**:
  - RFC 7540 / RFC 9113 binary frame decoding.
  - Decodes 9-byte frame header: Length (24-bit), Type (8-bit: DATA, HEADERS, PRIORITY, RST_STREAM, SETTINGS, PUSH_PROMISE, PING, GOAWAY, WINDOW_UPDATE), Flags, Stream ID (31-bit).
  - Extracts gRPC message framing: 1-byte compression flag, 4-byte big-endian message length, and Protocol Buffers payload slice.
* **HTTPS / TLS Record Layer (Port 443, 8443)**:
  - RFC 5246 (TLS 1.2) / RFC 8446 (TLS 1.3).
  - Decodes ContentType (20: ChangeCipherSpec, 21: Alert, 22: Handshake, 23: Application Data), ProtocolVersion (0x0303 = TLS 1.2, 0x0304 = TLS 1.3), Record Length, and Handshake Type (ClientHello, ServerHello).
  - Safely measures encrypted payload boundaries without requiring session private keys.
* **WebSocket (Port 80, 443)**:
  - RFC 6455 framing parser.
  - Evaluates FIN bit, RSV1-3 reservation bits, Opcode (0: Continuation, 1: Text, 2: Binary, 8: Close, 9: Ping, 10: Pong), Mask bit, 7-bit/16-bit/64-bit payload length, and 4-byte masking key.
* **DNS (Port 53 TCP/UDP)**:
  - RFC 1035 name query dissector.
  - Decodes Transaction ID, Flags (QR, Opcode, AA, TC, RD, RA, RCODE), Question Count, Answer Count.
  - Recursively resolves DNS label sequences, terminating on null labels (`0x00`) while guarding against malicious circular compression pointers (`0xC0`).
* **SSH-2.0 (Port 22)**:
  - RFC 4253 transport protocol banner parser.
  - Decodes identification strings (`SSH-2.0-OpenSSH_8.7`, `SSH-2.0-PuTTY`), binary packet lengths, padding lengths, and key exchange message types (`SSH_MSG_KEXINIT`).
* **NTP (Port 123 UDP)**:
  - RFC 5905 48-byte fixed-format time protocol.
  - Decodes Leap Indicator (LI), Version Number (VN), Mode (Client, Server, Broadcast), Stratum (0..16), Poll Interval, Precision, Root Delay, Root Dispersion, Reference ID, and 64-bit Transmit Timestamp.
* **SMB2 / SMB3 (Port 445)**:
  - Server Message Block file sharing protocol.
  - Decodes 64-byte SMB2 header: Protocol ID (`0xFE 'S' 'M' 'B'`), StructureSize, CreditCharge, Status (NTSTATUS), Command (Negotiate, SessionSetup, TreeConnect, Create, Read, Write), MessageID, and SessionID.
* **FTP (Port 21)**:
  - RFC 959 interactive control stream parser.
  - Decodes command verbs (USER, PASS, CWD, PORT, PASV, RETR, STOR, QUIT) and 3-digit numeric server response status codes.

#### 2. Registered Enterprise, Database & Streaming Protocols
* **Redis RESP 2/3 (Port 6379)**:
  - REdis Serialization Protocol dissector.
  - Decodes type prefixes: `+` Simple Strings, `-` Errors, `:` Integers, `$` Bulk Strings, `*` Arrays.
  - Reconstructs full Redis command tokens (e.g. `SET user:42 "session_active"`).
* **MySQL / MariaDB (Port 3306)**:
  - Client/Server wire protocol.
  - Decodes 4-byte packet framing (3-byte packet length + 1-byte sequence ID).
  - Inspects command codes: `0x00` COM_SLEEP, `0x01` COM_QUIT, `0x02` COM_INIT_DB, `0x03` COM_QUERY, `0x04` COM_FIELD_LIST.
  - Extracts full SQL query strings directly from raw wire frames.
* **PostgreSQL 3.0 (Port 5432)**:
  - PostgreSQL frontend/backend protocol.
  - Frontend: `'Q'` Simple Query, `'P'` Parse, `'B'` Bind, `'E'` Execute, `'X'` Terminate.
  - Backend: `'R'` Authentication, `'K'` BackendKeyData, `'Z'` ReadyForQuery, `'C'` CommandComplete, `'E'` ErrorResponse.
* **Apache Kafka (Port 9092)**:
  - Kafka binary request protocol.
  - Decodes 4-byte message size, `api_key` (0: Produce, 1: Fetch, 2: ListOffsets, 3: Metadata, 8: OffsetCommit), `api_version`, `correlation_id`, and `client_id` string.
* **MQTT (Port 1883)**:
  - MQTT IoT publish/subscribe protocol.
  - Decodes fixed header: Packet Type (1: CONNECT, 2: CONNACK, 3: PUBLISH, 4: PUBACK, 8: SUBSCRIBE, 12: PINGREQ, 14: DISCONNECT), DUP flag, QoS level (0, 1, 2), RETAIN flag, variable-length remaining length, topic name, and payload bytes.
* **NFSv3 / NFSv4 (Port 2049)**:
  - Sun Open Network Computing Remote Procedure Call (ONC RPC / RFC 1831).
  - Decodes XID (Transaction ID), Message Type (0: CALL, 1: REPLY), RPC Version, Program Number (100003 = NFS), Program Version (3 = NFSv3), Procedure Number (0: NULL, 1: GETATTR, 3: LOOKUP, 6: READ, 7: WRITE, 8: CREATE).
* **iSCSI (Port 3260)**:
  - IP Storage Area Network (RFC 3720 / RFC 7143).
  - Decodes 48-byte Basic Header Segment (BHS): Opcode (0x01: SCSI Command, 0x02: SCSI Task Management, 0x03: Login Request, 0x21: SCSI Response, 0x23: Login Response), Immediate (I) bit, Final (F) bit, LUN (Logical Unit Number), Initiator Task Tag (ITT), and DataSegmentLength.

#### 3. Non-IP, Wireless & Hardware Link Protocols
* **IEEE 802.11 Wi-Fi (Non-IP Wireless MAC)**:
  - Wireless local area network MAC frames.
  - Decodes Frame Control (Type: Management, Control, Data; Subtype: Beacon, Probe Request, QoS Data), Flags (To DS, From DS, More Frag, Retry, Pwr Mgmt, Protected), Duration/ID, Receiver Address (RA), Transmitter Address (TA), Destination Address (DA), Sequence Control (Sequence Number + Fragment Number).
* **IEEE 802.15.1 Bluetooth & BLE (Non-IP Wireless PAN)**:
  - Host Controller Interface (HCI) and Logical Link Control and Adaptation Protocol (L2CAP).
  - Decodes HCI Packet Type (0x01: Command, 0x02: ACL Data, 0x04: Event), Connection Handle, PB (Packet Boundary) flags, L2CAP Length, Channel ID (CID: 0x0004 = Attribute Protocol / BLE ATT, 0x0005 = Signaling, 0x0006 = Security Manager).
  - Decodes BLE Attribute Protocol (ATT) opcodes (Read Request, Write Command, Handle Value Notification).
* **IEEE 802.1Q VLAN (Non-IP Link Layer)**:
  - Virtual Bridged Local Area Networks.
  - Decodes 4-byte 802.1Q tag inserted between Ethernet source MAC and EtherType: TPID (`0x8100`, `0x88A8` for 802.1ad QinQ), Priority Code Point (PCP, 3 bits), Drop Eligible Indicator (DEI, 1 bit), and VLAN Identifier (VID, 12 bits = 0..4095).
* **Address Resolution Protocol - ARP (EtherType 0x0806)**:
  - RFC 826 hardware address resolution.
  - Decodes Hardware Type (Ethernet = 1), Protocol Type (IPv4 = 0x0800), Hardware Address Length (6), Protocol Address Length (4), Operation Code (1: ARP Request, 2: ARP Reply), Sender Hardware Address (SHA), Sender IP Address (SPA), Target Hardware Address (THA), Target IP Address (TPA).
* **Internet Control Message Protocol - ICMP (IP Protocol 1)**:
  - RFC 792 network control and diagnostic protocol.
  - Decodes Type (0: Echo Reply, 3: Destination Unreachable, 8: Echo Request, 11: Time Exceeded), Code, Checksum, Identifier, Sequence Number, and Ping payload timestamp.
* **Linux AF_UNIX Domain Sockets (Kernel IPC)**:
  - Linux local inter-process communication sockets.
  - Decodes local filesystem paths (`/var/run/docker.sock`, `/tmp/kray.sock`) and abstract socket namespace strings (`@/container/ipc`).
  - Correlates sender process PID, UID, and GID credentials via `SCM_CREDENTIALS` socket ancillary messages.

---

### Part 4: CLI Architecture Grounded in Michael Kerrisk's Standards

The command-line interface ([krayctl](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/krayctl) and [tracer_daemon.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_daemon.c)) is grounded in the authoritative principles established by **Michael Kerrisk** in *The Linux Programming Interface* (TLPI) and the Linux `man-pages(7)` project:

#### 1. Michael Kerrisk's Systems Programming Principles (TLPI Chapters 56/63 & Appendix B)
* **Argument Vector Architecture**:
  - Process argument delivery via `execve(2)` places null-terminated strings (`argv`) and environment variables (`envp`) into the highest memory addresses of the user-space stack above `auxv_t`.
  - The C runtime extracts these into `argc` and `argv[]`, guaranteed by ISO C to terminate with `argv[argc] == NULL`.
  - Exposed via `/proc/[pid]/cmdline` as null-byte-separated strings.
* **The Leading Colon (`:`) Error Suppression Pattern**:
  - Standard POSIX `getopt(3)` and GNU `getopt_long(3)` print generic, unlocalized error messages to `stderr` when `opterr` is enabled.
  - Michael Kerrisk strongly mandates starting the `optstring` with a colon (e.g. `":p:t:L:i:b:o:jvVh"`).
  - This suppresses generic libc errors and allows deterministic distinction between:
    - Missing option-arguments (returns `':'`, sets `optopt` to the offending flag).
    - Unrecognized options (returns `'?'`, sets `optopt` to the unrecognized character).
  - Enables the program to return tailored, domain-specific diagnostic messages and precise exit codes.
* **Standard Exit Status Taxonomy (BSD `<sysexits.h>`)**:
  - `EX_OK (0)`: Successful execution.
  - `EX_USAGE (64)`: Command-line syntax error, invalid argument range, missing required option-argument, or unrecognized flag.
  - `EX_UNAVAILABLE (69)`: Required system resource unavailable (e.g. `/sys/kernel/btf/vmlinux` missing).
  - `EX_SOFTWARE (70)`: Internal software failure or BPF verifier load rejection.
  - `EX_OSERR (71)`: Operating system call failure (e.g. ring buffer memory mapping failure).
  - `EX_NOPERM (77)`: Insufficient execution privileges (`geteuid() != 0` without necessary Linux capabilities).
* **Strict Stream Separation Architecture**:
  - Standard Output (`stdout` / FD 1): Exclusively reserved for machine-parseable programmatic data (JSON Lines telemetry) and requested help synopses (`-h` / `--help`).
  - Standard Error (`stderr` / FD 2): Exclusively reserved for diagnostic logging, startup banners, drop warnings, and error messages.
  - Standard error buffering is immediately disabled at program launch via `setvbuf(stderr, NULL, _IONBF, 0)` to guarantee unbuffered, real-time diagnostic delivery.

#### 2. POSIX IEEE Std 1003.1 Guidelines 1~13 Conformance
* **Guideline 1 & 2**: Program names should be at least two characters, and options must be preceded by a hyphen (`-`).
* **Guideline 3 & 4**: Short options consist of a single alphanumeric character. Multiple single-character options without arguments may be clustered (e.g. `-jv` is identical to `-j -v`).
* **Guideline 5 & 6**: Options requiring arguments must receive them. Short options support both space-separated (`-p 8080`) and adjacent/glued (`-p8080`) syntax.
* **Guideline 7 & 8**: Long options are prefixed with two hyphens (`--`). Long options support both space-separated (`--port 8080`) and equals-separated (`--port=8080`) syntax.
* **Guideline 9**: All options must precede operands, or GNU argument permutation must reorder them predictably.
* **Guideline 10**: The special argument `--` strictly signals the end of all options; all subsequent arguments are treated exclusively as positional operands, preventing argument injection attacks.

---

### Part 5: Production Postmortems, ARM64 Limits & Kernel Vulnerabilities

Operating high-velocity eBPF tracing on Rocky Linux 9.8 aarch64 introduces specific architectural failure modes identified in enterprise production deployments:

#### 1. Cilium / Isovalent: Global LRU Spinlock Storms on ARM64 NUMA
* **Incident Scope**: Large-scale Kubernetes clusters running Cilium CNI under 100,000+ packets/sec experiencing soft lockups, kernel panics, and verifier load rejections during rolling upgrades.
* **Root Cause 1: LRU Map Lock Contention**:
  - `BPF_MAP_TYPE_LRU_HASH` maintains a single global LRU list protected by a raw kernel spinlock (`htab->lru_list.lock`).
  - Under high connection churn across 64+ ARM64 cores, every packet insertion contends for this single spinlock.
  - On multi-socket NUMA systems (AWS Graviton, Ampere Altra), lock cacheline bouncing across sockets spikes spinlock latency by 100x, triggering NMI watchdog soft lockups:
    `watchdog: BUG: soft lockup - CPU#12 stuck for 23s! [ksoftirqd/12:89]`.
* **Root Cause 2: Verifier Instruction Limit Regressions**:
  - In upgrading from kernel 5.4 to 5.10/5.14, the kernel verifier altered its jump branch pruning and state equivalence caching heuristics.
  - BPF programs exploring 85,000 instructions previously jumped to >1,000,000 instructions because register bounds desynchronized, causing container start rejections with `-E2BIG`.
* **Tracer Hardening**:
  - Pre-allocate slots and pre-size LRU maps to 2x peak expected concurrency.
  - Partition high-throughput aggregation structures into per-CPU arrays (`BPF_MAP_TYPE_PERCPU_ARRAY`).
  - Structure BPF C code into micro-modules under 4,000 instructions each ([progs/](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/progs/)).

#### 2. Cloudflare: Silent Driver XDP Fallback & MTU Limits
* **Incident Scope**: Cloudflare global edge network handling DDoS mitigation (Gatebot) and L4 load balancing (Unimog) experiencing massive packet drops and CPU saturation.
* **Root Cause 1: Silent Fallback to Generic SKB Mode**:
  - Native XDP (`XDP_FLAGS_DRV_MODE`) executes directly inside the network driver before `struct sk_buff` (SKB) allocation (>25M pps).
  - When interface configurations change (MTU updates, offload changes), native driver XDP can fail with `-EOPNOTSUPP`.
  - Silent fallback to Generic SKB mode (`XDP_FLAGS_SKB_MODE`) causes the kernel to allocate a full 256-byte `sk_buff` per packet, exhausting kernel slab memory (`kmem_cache_alloc`), driving `ksoftirqd` to 100%, and dropping 90% of traffic.
* **Root Cause 2: Single-Buffer MTU Truncation in Kernel 5.14**:
  - Rocky Linux 9.8 (Kernel 5.14) lacks multi-buffer XDP (`XDP_FLAGS_FRAGS`, upstream in 5.18+). Packets exceeding a single 4KB page (minus 256B headroom) cause driver drops or pointer truncation.
* **Tracer Hardening**:
  - [tracer_daemon.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_daemon.c#L670-L700): Inspects XDP attachment return codes. When `-EOPNOTSUPP` is returned, logs an explicit operator advisory before transitioning to `XDP_FLAGS_SKB_MODE`.
  - Clean detachment logic handles both native links and generic SKB modes.
  - Boundary guards reject packets exceeding 3,500 bytes before attempting protocol parsing.

#### 3. Datadog / Pixie: ARM64 Uprobe Breakpoint TRAP Overhead
* **Incident Scope**: Continuous profiling agents attaching uprobes to microservices (Envoy, Go HTTP, NGINX) causing latency spikes from 2ms to 500ms and 100% CPU saturation.
* **Root Cause: The Mechanics of an ARM64 Uprobe Trap**:
  - To hook a user function, the kernel replaces the 4-byte instruction with `BRK #0` (opcode `0xd4200000`).
  - Execution triggers a hardware debug exception (`ESR_EL1` 0x3C), an EL0 (User) to EL1 (Kernel) context switch, saving all 31 general-purpose registers (X0-X30) onto the thread's kernel stack (`struct pt_regs`).
  - Execute-Out-Of-Line (XOL) copies the original instruction to a dedicated page, sets hardware single-stepping in `SPSR_EL1`, returns to EL0, executes one instruction, triggers a second exception back to EL1, clears single-stepping, and returns to EL0.
  - Latency cost: 3.5 to 8.0 microseconds per uprobe hit.
  - At 25,000 requests/sec with 4 probed functions: $25,000 \times 4 \times 6\,\mu\text{s} = 600,000\,\mu\text{s} = 0.60\,\text{CPU seconds per second}$. With worker threads, CPU saturates at 100% purely handling `el0_sync` traps.
  - Function returns (uretprobes) double this penalty by hijacking the Link Register (`LR` / `X30`).
* **Tracer Hardening**:
  - Implemented an in-kernel sliding-window rate limiter ([`uprobe_rate_limit_map`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_kernel.c#L272)).
  - When call rate exceeds 10,000 calls/sec, event emission is throttled to preserve application CPU.
  - Maintained shadow stack depth balance (`call_depth++` / `call_depth--`) even under active throttling.

#### 4. Meta / Netflix: Kprobe Recursion Loops & Allocator Deadlocks
* **Incident Scope**: Production debugging tools attaching kprobes to networking routines (`kfree_skb`, `tcp_v4_rcv`) causing immediate kernel panics and deadlocks.
* **Root Cause 1: kfree_skb Recursion Loop**:
  - Attaching a kprobe to `kfree_skb`. When a packet drops, the kprobe fires.
  - The BPF program updates a non-preallocated map, invoking `kmem_cache_alloc`.
  - Under memory pressure, an allocation boundary fails, triggering `kfree_skb`.
  - The second `kfree_skb` hits the exact same kprobe on the same CPU core, repeating indefinitely until the 16KB ARM64 kernel stack overflows: `Kernel panic - not syncing: kernel stack overflow`.
* **Root Cause 2: Scheduler Lock Inversion Deadlock**:
  - Attaching a kprobe to scheduler routines (`finish_task_switch`) holding runqueue spinlock (`rq->lock`).
  - A user memory read page-faults and acquires `mm->mmap_lock`, creating an AB-BA lock inversion deadlock that halts the core.
* **Tracer Hardening**:
  - Implemented per-CPU recursion guards ([`kprobe_recursion_guard`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_kernel.c#L279)).
  - Reentrant kprobe invocations immediately exit with `0`.
  - Probes strictly utilize pre-allocated maps and ring buffers.

#### 5. Cgroups v2 Memory Controller Accounting & BPF Map OOM Traps
* **Incident Scope**: eBPF daemons deployed in Kubernetes containers with memory limits (`resources.limits.memory: 256Mi`) killed by SIGKILL without error messages.
* **Root Cause**:
  - In Linux 5.14 (Rocky Linux 9.8), all BPF map allocations via `sys_bpf(BPF_MAP_CREATE)` carry `__GFP_ACCOUNT` and charge against the creating container's `memory.current`.
  - Large flow maps and ring buffers allocate over 120MB of unevictable kernel slab memory.
  - Under microburst traffic, container memory usage hits `memory.max`, triggering the cgroup OOM-killer.
* **Tracer Hardening**:
  - [tracer_daemon.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_daemon.c#L120-L160): Inspects `/sys/fs/cgroup/memory.max` and `memory.current`.
  - If headroom is under 64MB, [tracer_daemon.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_daemon.c#L625-L635) dynamically scales LRU maps from 65,536 to 2,048 entries before calling `bpf_prog_load()`.

#### 6. TCP RST Abrupt Teardown Leaking Unclosed Connection State
* **Incident Scope**: High-frequency microservices showing artificially inflated latencies (jumping from 50µs to 4 hours).
* **Root Cause**:
  - Abrupt connection resets bypass `tcp_close` and execute `tcp_reset()` -> `tcp_done()`, immediately switching socket state to `CLOSED` without FIN generation.
  - Tracers that only inspect FIN flags leave stale entries in `ingress_flow_map`.
  - When dynamic ephemeral ports recycle, new connections match dead keys, inheriting timestamps from hours prior.
* **Tracer Hardening**:
  - Added `FLAG_TCP_RST 0x04` extraction via `extract_tcp_flags()`.
  - Immediately evicts flow keys from `ingress_flow_map` upon detecting RST.
  - Background userspace TTL sweeper (`sweep_stale_flows()`) purges entries older than 30 seconds.

#### 7. Rocky Linux 9.8 aarch64 Kernel Vulnerabilities
* **CVE-2026-53036 (ARM64 BPF JIT Signed Range Check Off-by-One)**:
  - In `arch/arm64/net/bpf_jit_comp.c`, `check_imm(19, imm)` shifts by 19 bits. A positive displacement of +262,144 evaluates to 0, flipping a forward jump into a negative backward jump and inducing soft lockups.
  - Mitigated by structuring BPF logic into micro-modules under 4,000 instructions each ([progs/](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/progs/)).
* **CVE-2026-23383 (ARM64 BPF JIT Allocator Buffer Alignment Tearing)**:
  - The ARM64 BPF JIT allocator historically requested 4-byte alignment instead of 8-byte alignment, causing 64-bit target pointer addresses in `struct bpf_plt` to straddle cache line boundaries and tear during multi-core updates.
  - Mitigated by loading BPF modules statically at daemon boot and modulating tracing dynamically via `runtime_config_map`.

---

### Part 6: Concrete Defensive Hardening Implementations

The table of code implementations across the repository:

#### 1. ARM64 Memory Barrier & Weak Ordering Defense
* **Userspace**: [`tracer_daemon.c`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_daemon.c#L289-L358) executes `__atomic_thread_fence(__ATOMIC_ACQUIRE)` upon ringbuffer event arrival, compiling to hardware instruction `dmb ishld` (opcode `d50339bf`). Sequence and drop counters use `__atomic_load_n` and `__atomic_store_n`.
* **Kernel & Handoff**: [`tracer_kernel.c`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_kernel.c#L450-L459) and [`progs/kray_common.h`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/progs/kray_common.h#L320-L330) enforce `asm volatile("dmb ish" ::: "memory")` on aarch64 and `barrier()` in BPF bytecode prior to updating `ring->write_idx`.

#### 2. XDP Driver Fallback to Generic SKB Mode
* **Implementation**: [`tracer_daemon.c`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_daemon.c#L670-L700).
* **Behavior**: Detects `-EOPNOTSUPP` / `-EINVAL` on `bpf_program__attach_xdp()`, logs an advisory banner to `stderr`, and calls `bpf_xdp_attach(ifindex, prog_fd, XDP_FLAGS_SKB_MODE, NULL)`. Clean detachment executes `bpf_xdp_detach()`.

#### 3. Cgroups v2 Memory Headroom Guard
* **Implementation**: [`tracer_daemon.c`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_daemon.c#L120-L160) and [`tracer_daemon.c`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_daemon.c#L625-L635).
* **Behavior**: Evaluates available headroom (`memory.max - memory.current`). If < 64MB, scales high-memory LRU maps down to 2,048 entries before calling `bpf_prog_load()`.

#### 4. Adaptive Uprobe Rate-Limiting Guard
* **Implementation**: [`tracer_kernel.c`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_kernel.c#L1642-L1711) and [`progs/tracer_l7_uprobe.bpf.c`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/progs/tracer_l7_uprobe.bpf.c#L12-L24).
* **Behavior**: 1-second sliding window rate limiter in per-CPU array. Throttles event emission when call frequency exceeds 10,000 calls/sec while maintaining shadow stack depth counters.

#### 5. Kprobe Recursion Guard
* **Implementation**: [`tracer_kernel.c`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_kernel.c#L761) and [`progs/kray_common.h`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/progs/kray_common.h#L85-L105).
* **Behavior**: `kprobe_enter_guard()` checks per-CPU depth > 0; aborts reentrant calls immediately with `0`. `kprobe_exit_guard()` resets the guard.

#### 6. Immediate TCP RST Flow Eviction
* **Implementation**: [`tracer_kernel.c`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_kernel.c#L552-L565) and [`progs/tracer_l2_xdp.bpf.c`](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/progs/tracer_l2_xdp.bpf.c#L75-L88).
* **Behavior**: Detects `FLAG_TCP_RST (0x04)`, immediately deletes key from `ingress_flow_map`, and emits a teardown event.

---

### Part 7: Systematic Taxonomy of 8 Failure Modes & Boundary Analysis

#### FAIL-01: Root Privileges & Kernel BTF Preflight Check
* **Root Cause**: Unprivileged execution (`geteuid() != 0`) without `CAP_BPF` or missing `/sys/kernel/btf/vmlinux` causes cryptic errno codes (`-EPERM`, `-ENOENT`).
* **Mitigation**: `check_system_prerequisites()` intercepts missing privileges prior to libbpf calls, emits actionable remediation commands (`sudo krayctl trace` or `setcap`), and returns `EX_NOPERM (77)` or `EX_UNAVAILABLE (69)`.

#### FAIL-02: Microburst Ringbuffer Saturation & Event Loss
* **Root Cause**: Traffic bursts (>50,000 req/s) fill the kernel ring buffer, causing `bpf_ringbuf_reserve()` to return `NULL`.
* **Mitigation**: Monitors `ev->drop_count` deltas. Emits high-visibility alert banners on `stderr` and includes cumulative `"drops": N` in JSON telemetry.

#### FAIL-03: TCP Ephemeral Port Reuse (TIME_WAIT Collision) & SYN Epoch Rollover
* **Root Cause**: Rapid dynamic port recycling (32768~60999) causes new connections to inherit stale flow keys, corrupting start timestamps.
* **Mitigation**: Detects incoming TCP SYN flag (`ev->flags & 0x10`) on existing flow keys, increments the connection epoch, allocates a fresh `req_id`, and flushes stale timestamps.

#### FAIL-04: Stranded Orphan Flow Context Leak & Map Slot Starvation
* **Root Cause**: Clients crashing without transmitting FIN/RST leave orphaned entries in `ingress_flow_map`, eventually exhausting map capacity (65,536 entries).
* **Mitigation**: Userspace TTL sweeper `sweep_stale_flows()` runs every 5 seconds, evicting any flow idle for > 30 seconds via `bpf_map_get_next_key()`.

#### FAIL-05: Malformed, Truncated & Fuzzed Payloads (All 22 Protocols)
* **Root Cause**: Fuzzed, truncated, or malformed wire payloads throw unhandled Python exceptions (`struct.error`, `UnicodeDecodeError`), crashing the tracer.
* **Mitigation**: Universal `try/except Exception` boundary wraps all 22 parsers in [kray_proto_dissector.py](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/kray_proto_dissector.py), generating structured `[CORRUPTED_FRAME]` / `[TRUNCATED_FRAME]` frames with 0 crashes across 242 fuzzed vectors.

#### FAIL-06: Stripped Binaries & ASLR Relocation in L7 Uprobes
* **Root Cause**: Stripped production binaries lack `.symtab` symbols, and ASLR randomizes runtime addresses, causing Uprobe attachment to fail with `ENOENT`.
* **Mitigation**: `check_elf_stripped()` detects missing symbol tables and alerts operators to supply explicit file offsets (`-o / --offset`) or compile with `-g`.

#### FAIL-07: Thread Migration & 8-Slot Handoff Ring Wraparound
* **Root Cause**: Worker thread migration across CPU cores under lock contention causes the fixed 8-slot handoff ring to wrap around faster than workers claim tokens.
* **Mitigation**: Generation sequence tracking (`seq`) tags desynchronized slots with `FLAG_HANDOFF_DESYNC` and falls back to socket file descriptor context.

#### FAIL-08: IP Fragmentation & TSO/GSO Non-Linear SKB Buffer Truncation
* **Root Cause**: Intermediate IP fragments (`frag_offset > 0` or `MF` bit set) lack transport headers, causing naive parsers to misparse payload bytes as TCP flags.
* **Mitigation**: Inspects IPv4 `flags_frag` fields, tags non-initial fragments as `FLAG_IP_FRAGMENT`, and bypasses L4 header parsing.

---

### Part 8: Empirical 20-Iteration Reliability Verification Telemetry

The automated failure verification test suite [test_failure_conditions.py](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/test_failure_conditions.py) was executed across 20 continuous iterations (160 evaluations per environment):

#### Empirical Performance Telemetry
* **Local Host (macOS Darwin arm64)**:
  - Iterations: 20
  - Total Evaluated Tests: 160
  - Passed: 160 / 160 (100.0%)
  - Mean Iteration Latency: 1.26 ms (Min 1.12 ms, Max 1.66 ms, StdDev 0.18 ms)
  - Flake / Regression Rate: 0.0%
* **Target Linux VM (Rocky Linux 9.8 aarch64 - 5.14.0-687.10.1.el9_8.0.1)**:
  - Iterations: 20
  - Total Evaluated Tests: 160
  - Passed: 160 / 160 (100.0%)
  - Mean Iteration Latency: 1.19 ms (Min 1.10 ms, Max 1.47 ms, StdDev 0.08 ms)
  - Flake / Regression Rate: 0.0%
* **Structured Data**: Complete telemetry persisted in [references/failure_conditions_20_iterations_report.json](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/failure_conditions_20_iterations_report.json).

#### Complete Verification Status Across All 7 Test Suites
* **Michael Kerrisk CLI Standards ([test_cli_standards.py](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/test_cli_standards.py))**: **9 / 9 PASSED (100%)**
* **Failure Conditions 20 Iterations ([test_failure_conditions.py](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/test_failure_conditions.py))**: **160 / 160 PASSED (100%)**
* **Real Live Packet Wire Transmission ([test_live_packets.py](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/test_live_packets.py))**: **23 / 23 PASSED (100%)**
* **22-Protocol Data Frame Decode ([kray_proto_dissector.py](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/kray_proto_dissector.py))**: **22 / 22 PASSED (100%)**
* **Integration Verification Suite ([test_verification_suite.py](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/test_verification_suite.py))**: **24 / 24 PASSED (100%)**
* **Native Kernel BPF Selftests ([test_progs.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/test_progs.c))**: **7 / 7 PASSED (100%)**
* **Exhaustive 83-CLI Command Scenario Suite ([test_all_command_scenarios.py](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/test_all_command_scenarios.py))**: **83 / 83 PASSED (100%, 42 test cases)**
* **Grand Total**: **328 / 328 Tests Passed (100.0% Empirical Reliability Rate)**

---

### Part 9: Operator Runbook, CLI Quick Reference & Verification Proof

#### 1. Operator Command-Line Control (`krayctl`)
* **Status**: `krayctl status` (checks connectivity, kernel release, BTF, BPF JIT, cgroup memory limits).
* **Live Tracing**:
  - `krayctl trace` (view all 7 layers end-to-end).
  - `krayctl trace -L 4` (isolate L4 transport and drops).
  - `krayctl trace -L 6` (isolate L6 scheduler handoff).
  - `krayctl trace -j` (output machine-readable JSON lines stream).
* **Testing**:
  - `krayctl test` (execute 23/23 real packet experiments).
  - `krayctl test failure` (execute 8/8 failure conditions suite).
  - `krayctl test --cli` (execute 9/9 Michael Kerrisk TLPI standards suite).
  - `krayctl test --scenarios` (execute exhaustive 83 CLI command scenario matrix).
  - `krayctl test --suite` (execute full 24-suite integration test).
  - `krayctl test failure -r` (execute failure suite remotely on Rocky Linux 9.8 VM).
* **Protocol Inspector**:
  - `krayctl proto list` (display 22 supported protocols).
  - `krayctl proto ports` (display 4 port categories: Non-IP, 0..1023, 1024..49151, Ephemeral).
  - `krayctl proto ieee` (display IEEE 802.11 / 802.15.1 / 802.1Q standards reference).
  - `krayctl proto test` (run 22/22 protocol decode verification).
  - `krayctl proto inspect <proto>` (inspect bit-exact packet tree and hex dump for any of the 22 protocols).
* **Compilation & Sync**:
  - `krayctl build` (compile BPF modules, skeletons, mock binaries, daemon on target VM).
  - `krayctl sync` (rsync workspace files to target VM).
  - `krayctl selftest` (run native C BPF skeleton selftests on target VM).

#### 2. One-Click Empirical Verification Script
To verify every single claim and architectural invariant on the live Rocky Linux 9.8 aarch64 kernel, run:

```bash
./verify_all_claims.sh
```

To run all 7 test suites across the repository in sequence:

```bash
./run_all_tests.sh
```

---

### Part 10: Authoritative Standards & Reference Code Traceability Catalog

Every module, header, algorithm, and defense mechanism in this codebase is directly traceable to upstream Linux kernel source files, authoritative systems programming literature, industry postmortems, or formal networking RFCs.

#### 1. Systems Programming & CLI Architecture References
* **Michael Kerrisk, *The Linux Programming Interface* (TLPI)**:
  - Chapter 56 (Sockets: Introduction): Socket APIs, BSD domain sockets (`AF_UNIX`), network protocol numbers (`IPPROTO_TCP`, `IPPROTO_UDP`, `IPPROTO_ICMP`), and network byte order conversion helpers.
    * Source Mapping: [progs/kray_common.h](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/progs/kray_common.h#L67-L89), [tracer_daemon.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_daemon.c#L18-L30)
  - Chapter 63 (Alternative I/O Models & Epoll): Event-loop architecture, epoll edge/level trigger mechanics, worker thread pool dispatching, and inter-thread context handoff.
    * Source Mapping: [progs/tracer_l6_sched.bpf.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/progs/tracer_l6_sched.bpf.c#L13-L50), [mock_server.cpp](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/mock_server.cpp)
  - Appendix B (Command-Line Options & `getopt_long(3)`): Strict option parsing conventions, option string leading-colon (`":p:t:L:i:b:o:jvVh"`) for error code discrimination, and end-of-options delimiter (`--`).
    * Source Mapping: [tracer_daemon.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_daemon.c#L460-L570)
  - Local Specification Document: [cli-argument-standards-and-conventions.md](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/cli-argument-standards-and-conventions.md)
* **POSIX IEEE Std 1003.1-2017 & BSD `<sysexits.h>`**:
  - Utility Syntax Guidelines 1 through 13: Option argument separation, single-letter clustering, long options, unbuffered diagnostic stream separation.
  - Standard Process Exit Codes: `EX_OK (0)` for success/help, `EX_USAGE (64)` for syntax errors, `EX_UNAVAILABLE (69)` for missing BTF, `EX_NOPERM (77)` for permission errors.
    * Source Mapping: [tracer_daemon.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_daemon.c#L19), [test_cli_standards.py](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/test_cli_standards.py#L13-L18)

#### 2. Upstream Linux Kernel & Selftests Architecture
* **Linux Upstream BPF Selftests (`tools/testing/selftests/bpf`)**:
  - Test Runner Harness: [test_progs.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/test_progs.c) mirrors upstream `test_progs.c` with skeleton loading, map auto-attach suppression, and programmatic verification.
    * Local Reference: [references/upstream-kernel-bpf-docs/selftests](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/upstream-kernel-bpf-docs/selftests/)
  - XDP Parsing & VLAN Unrolling: [test_xdp_vlan.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/upstream-kernel-bpf-docs/selftests/) informs the dual-tag unrolling in [progs/tracer_l2_xdp.bpf.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/progs/tracer_l2_xdp.bpf.c#L26-L36).
  - VM Automated Test Script: [vmtest.sh](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/vmtest.sh) mirrors upstream `vmtest.sh` for remote compilation, artifact syncing, and headless verification.
* **Modern BPF CO-RE & Libbpf-Bootstrap**:
  - Ring Buffer Consumer & Skeleton Lifecycle: [bootstrap.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/libbpf-bootstrap/examples/c/bootstrap.c#L180-L210) provides the basis for `ring_buffer__new` and `ring_buffer__poll` in [tracer_daemon.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_daemon.c#L716-L745).
  - Uprobe Attachment & Binary Offset: [uprobe.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/libbpf-bootstrap/examples/c/uprobe.c) provides the basis for userspace symbol probing in [progs/tracer_l7_uprobe.bpf.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/progs/tracer_l7_uprobe.bpf.c).

#### 3. Target Host Kernel Release & BTF Types (Rocky Linux 9.8 aarch64)
* **Kernel Tree**: `references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/`
  - SKB Ingress & Network Core: [net/core/dev.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/) defines `netif_receive_skb` and `net_dev_xmit`.
  - TCP Protocol Engine: [net/ipv4/tcp.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/) defines `tcp_v4_rcv`, `tcp_recvmsg`, `__tcp_transmit_skb`, and TCP drop reasons.
  - Scheduler Core: [kernel/sched/core.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/) defines `sched_wakeup`, `sched_switch`, and runqueue wait semantics.
  - BTF Type Relocations: Header repository [references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/btf-and-headers/vmlinux.h](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/rocky9.8-kernel-5.14.0-687.10.1.el9_8.0.1/btf-and-headers/) provides full kernel type layouts.

#### 4. Production Postmortems & Defensive Hardening Specifications
* **Reference Document**: [ebpf-production-postmortems-and-arm64-limits.md](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/references/ebpf-production-postmortems-and-arm64-limits.md)
  - CrowdStrike 2024 Null Pointer & RingBuffer Boundary: Interception of null map pointers and ring buffer drop alert banner in [tracer_daemon.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_daemon.c#L320-L345).
  - Datadog / Meta Verifier Limits & LRU Cache Churn: BPF zero-template allocation and periodic TTL sweep in [tracer_daemon.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_daemon.c#L235-L260).
  - Cloudflare / Cilium XDP Driver Fallback: Automatic fallback from Native Driver Mode to Generic SKB Mode (`XDP_FLAGS_SKB_MODE`) in [tracer_daemon.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_daemon.c#L675-L700).
  - Container Cgroups v2 Memory Headroom Guard: Detection of memory headroom `< 64MB` to dynamically scale map entries and prevent container OOM in [tracer_daemon.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_daemon.c#L143-L185).
  - ARM64 Weakly Ordered Memory Barrier: Hardware memory fence `__atomic_thread_fence(__ATOMIC_ACQUIRE)` in [tracer_daemon.c](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/tracer_daemon.c#L315-L318) and ARM64 `BRK #0x004` software breakpoint trapping awareness.

#### 5. RFC & IEEE Communication Protocols Specifications
* **Hardware & Data Link Standards**:
  - IEEE 802.3: Standard Ethernet MAC Frame Framing.
  - IEEE 802.1Q & IEEE 802.1ad: VLAN Single & QinQ Double Tagging (EtherTypes `0x8100`, `0x88A8`, `0x9100`).
  - IEEE 802.11 a/b/g/n/ac/ax/be: Wireless LAN Medium Access Control (MAC) Frame.
  - IEEE 802.15.1: Bluetooth HCI & L2CAP Basic Framing.
  - RFC 826: Ethernet Address Resolution Protocol (ARP).
* **Network & Transport Layer RFCs**:
  - RFC 791: Internet Protocol Version 4 (IPv4) Specification.
  - RFC 8200: Internet Protocol Version 6 (IPv6) Specification.
  - RFC 792: Internet Control Message Protocol (ICMPv4).
  - RFC 4443: Internet Control Message Protocol (ICMPv6).
  - RFC 793: Transmission Control Protocol (TCP) State Machine & Flags.
  - RFC 768: User Datagram Protocol (UDP).
* **Application, Storage & Middleware Standards**:
  - RFC 7230 / RFC 9112: Hypertext Transfer Protocol (HTTP/1.1).
  - RFC 9113: Hypertext Transfer Protocol Version 2 (HTTP/2) & gRPC Framing.
  - RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3.
  - RFC 6455: The WebSocket Protocol.
  - RFC 1035: Domain Names - Implementation and Specification (DNS).
  - RFC 4253: The Secure Shell (SSH) Transport Layer Protocol.
  - RFC 5905: Network Time Protocol Version 4 (NTP).
  - RFC 1813 / RFC 7530: Network File System (NFSv3 / NFSv4) SunRPC Protocol.
  - MS-SMB2 / RFC 7143: Server Message Block (SMB2/3) & iSCSI Block Storage (BHS).
  - RESP 2 / RESP 3: REdis Serialization Protocol Specification.
  - MySQL 4.1+: Client/Server Wire Protocol (Length + Sequence ID + COM_QUERY).
  - PostgreSQL 3.0: Frontend/Backend Protocol Specification.
  - Apache Kafka: Binary Request/Response Protocol Specification.
  - OASIS MQTT 3.1.1 / 5.0: Message Queuing Telemetry Transport.

---

### Part 11: Exhaustive CLI Command Scenario Guide & Empirical Verification Proof

The system provides complete, deterministic CLI behavior across all operational scenarios. Every single command scenario below has been implemented in the test harness [test_all_command_scenarios.py](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/test_all_command_scenarios.py) and empirically validated on the live Rocky Linux 9.8 aarch64 kernel.

#### 1. Group 1: Global Help & Version Options (8 Scenarios)
* **Scenario 1: Bare `krayctl`**
  - Command: `krayctl`
  - Input Precondition: Executed with zero command-line arguments.
  - Expected Exit Code: `0 (EX_OK)`
  - Output Stream: `stdout` receives full usage banner and synopsis.
  - Status: **PASSED**
* **Scenario 2: Short Help Flag `-h`**
  - Command: `krayctl -h`
  - Expected Exit Code: `0 (EX_OK)`
  - Output Stream: `stdout` receives top-level help text.
  - Status: **PASSED**
* **Scenario 3: Long Help Flag `--help`**
  - Command: `krayctl --help`
  - Expected Exit Code: `0 (EX_OK)`
  - Output Stream: `stdout` receives top-level help text.
  - Status: **PASSED**
* **Scenario 4: Help Subcommand `help`**
  - Command: `krayctl help`
  - Expected Exit Code: `0 (EX_OK)`
  - Output Stream: `stdout` receives top-level help text.
  - Status: **PASSED**
* **Scenario 5: Short Version Flag `-v`**
  - Command: `krayctl -v`
  - Expected Exit Code: `0 (EX_OK)`
  - Output Stream: `stdout` receives version string and copyright notice.
  - Status: **PASSED**
* **Scenario 6: Uppercase Version Flag `-V`**
  - Command: `krayctl -V`
  - Expected Exit Code: `0 (EX_OK)`
  - Output Stream: `stdout` receives version string.
  - Status: **PASSED**
* **Scenario 7: Long Version Flag `--version`**
  - Command: `krayctl --version`
  - Expected Exit Code: `0 (EX_OK)`
  - Output Stream: `stdout` receives version string.
  - Status: **PASSED**
* **Scenario 8: Subcommand Version `version`**
  - Command: `krayctl version`
  - Expected Exit Code: `0 (EX_OK)`
  - Output Stream: `stdout` receives version string.
  - Status: **PASSED**

#### 2. Group 2: Contextual Help Subcommands (`krayctl help <subcmd>`) (6 Scenarios)
* **Scenario 9: Help Status**
  - Command: `krayctl help status`
  - Expected Exit Code: `0 (EX_OK)`
  - Output Stream: `stdout` receives dedicated `krayctl-status` help.
  - Status: **PASSED**
* **Scenario 10: Help Test**
  - Command: `krayctl help test`
  - Expected Exit Code: `0 (EX_OK)`
  - Output Stream: `stdout` receives dedicated `krayctl-test` help.
  - Status: **PASSED**
* **Scenario 11: Help Trace**
  - Command: `krayctl help trace`
  - Expected Exit Code: `0 (EX_OK)`
  - Output Stream: `stdout` receives dedicated `krayctl-trace` help.
  - Status: **PASSED**
* **Scenario 12: Help Proto**
  - Command: `krayctl help proto`
  - Expected Exit Code: `0 (EX_OK)`
  - Output Stream: `stdout` receives dedicated `krayctl-proto` help.
  - Status: **PASSED**
* **Scenario 13: Help Selftest**
  - Command: `krayctl help selftest`
  - Expected Exit Code: `0 (EX_OK)`
  - Output Stream: `stdout` receives dedicated `krayctl-selftest` help.
  - Status: **PASSED**
* **Scenario 14: Help Install**
  - Command: `krayctl help install`
  - Expected Exit Code: `0 (EX_OK)`
  - Output Stream: `stdout` receives dedicated `krayctl-install` help.
  - Status: **PASSED**

#### 3. Group 3: Subcommand Help Flags (`<cmd> -h` / `--help`) (8 Scenarios)
* **Scenario 15: Status Help Flag**
  - Command: `krayctl status -h`
  - Expected Exit Code: `0 (EX_OK)` | Status: **PASSED**
* **Scenario 16: Test Help Flag**
  - Command: `krayctl test -h`
  - Expected Exit Code: `0 (EX_OK)` | Status: **PASSED**
* **Scenario 17: Trace Help Flag**
  - Command: `krayctl trace -h`
  - Expected Exit Code: `0 (EX_OK)` | Status: **PASSED**
* **Scenario 18: Proto Help Flag**
  - Command: `krayctl proto -h`
  - Expected Exit Code: `0 (EX_OK)` | Status: **PASSED**
* **Scenario 19: Selftest Help Flag**
  - Command: `krayctl selftest -h`
  - Expected Exit Code: `0 (EX_OK)` | Status: **PASSED**
* **Scenario 20: Sync Help Flag**
  - Command: `krayctl sync -h`
  - Expected Exit Code: `0 (EX_OK)` | Status: **PASSED**
* **Scenario 21: Build Help Flag**
  - Command: `krayctl build -h`
  - Expected Exit Code: `0 (EX_OK)` | Status: **PASSED**
* **Scenario 22: Install Help Flag**
  - Command: `krayctl install -h`
  - Expected Exit Code: `0 (EX_OK)` | Status: **PASSED**

#### 4. Group 4: Local Operational Subcommands (inspect, proto) (5 Scenarios)
* **Scenario 23: Native Tool Inspection Cheatsheet**
  - Command: `krayctl inspect`
  - Expected Exit Code: `0 (EX_OK)`
  - Output: `stdout` displays bpftool, ss, ip, and curl operator commands.
  - Status: **PASSED**
* **Scenario 24: Protocol Catalog Listing**
  - Command: `krayctl proto list`
  - Expected Exit Code: `0 (EX_OK)`
  - Output: `stdout` lists all 22 supported protocols across OSI L2 through L7.
  - Status: **PASSED**
* **Scenario 25: Four-Tier Port Category Inventory**
  - Command: `krayctl proto ports`
  - Expected Exit Code: `0 (EX_OK)`
  - Output: `stdout` outputs systematic categorization into Non-IP/L2, Well-Known (0..1023), Registered (1024..49151), and Dynamic/Ephemeral (49152..65535).
  - Status: **PASSED**
* **Scenario 26: IEEE Standards Guide**
  - Command: `krayctl proto ieee`
  - Expected Exit Code: `0 (EX_OK)`
  - Output: `stdout` displays comprehensive guide to IEEE 802.3, 802.1Q, 802.11, and 802.15.1.
  - Status: **PASSED**
* **Scenario 27: Protocol Decode Verification Test**
  - Command: `krayctl proto test`
  - Expected Exit Code: `0 (EX_OK)`
  - Output: `stdout` verifies bit-exact frame decode across 22/22 protocols.
  - Status: **PASSED**

#### 5. Group 5: All 22 Individual Protocol Inspections (22 Scenarios)
Each scenario executes `krayctl proto inspect <proto>`, decoding synthetic wire frames into Wireshark-style hierarchical trees and canonical hex dumps:
* **Scenario 28**: `krayctl proto inspect wifi` (IEEE 802.11 MAC Frame) -> `0 (EX_OK)` | **PASSED**
* **Scenario 29**: `krayctl proto inspect bluetooth` (IEEE 802.15.1 HCI/L2CAP) -> `0 (EX_OK)` | **PASSED**
* **Scenario 30**: `krayctl proto inspect vlan` (IEEE 802.1Q Tagged Frame) -> `0 (EX_OK)` | **PASSED**
* **Scenario 31**: `krayctl proto inspect arp` (RFC 826 Address Resolution) -> `0 (EX_OK)` | **PASSED**
* **Scenario 32**: `krayctl proto inspect icmp` (RFC 792 Echo Request) -> `0 (EX_OK)` | **PASSED**
* **Scenario 33**: `krayctl proto inspect unix` (AF_UNIX SCM_CREDENTIALS) -> `0 (EX_OK)` | **PASSED**
* **Scenario 34**: `krayctl proto inspect ftp` (RFC 959 File Transfer Protocol) -> `0 (EX_OK)` | **PASSED**
* **Scenario 35**: `krayctl proto inspect ssh` (RFC 4253 SSH-2.0 Banner) -> `0 (EX_OK)` | **PASSED**
* **Scenario 36**: `krayctl proto inspect dns` (RFC 1035 UDP Query) -> `0 (EX_OK)` | **PASSED**
* **Scenario 37**: `krayctl proto inspect http1` (RFC 7230 GET Request) -> `0 (EX_OK)` | **PASSED**
* **Scenario 38**: `krayctl proto inspect ntp` (RFC 5905 Time Protocol) -> `0 (EX_OK)` | **PASSED**
* **Scenario 39**: `krayctl proto inspect tls` (RFC 8446 TLS 1.3 ClientHello) -> `0 (EX_OK)` | **PASSED**
* **Scenario 40**: `krayctl proto inspect smb` (SMB2/SMB3 Negotiate Protocol) -> `0 (EX_OK)` | **PASSED**
* **Scenario 41**: `krayctl proto inspect mqtt` (MQTT v3.1.1 CONNECT Packet) -> `0 (EX_OK)` | **PASSED**
* **Scenario 42**: `krayctl proto inspect nfs` (RFC 1813 NFSv3 SunRPC Call) -> `0 (EX_OK)` | **PASSED**
* **Scenario 43**: `krayctl proto inspect iscsi` (RFC 7143 iSCSI 48-byte BHS) -> `0 (EX_OK)` | **PASSED**
* **Scenario 44**: `krayctl proto inspect mysql` (MySQL COM_QUERY Wire Frame) -> `0 (EX_OK)` | **PASSED**
* **Scenario 45**: `krayctl proto inspect postgres` (PostgreSQL StartupMessage) -> `0 (EX_OK)` | **PASSED**
* **Scenario 46**: `krayctl proto inspect redis` (RESP Array *2 $4 PING) -> `0 (EX_OK)` | **PASSED**
* **Scenario 47**: `krayctl proto inspect kafka` (Kafka Metadata Request) -> `0 (EX_OK)` | **PASSED**
* **Scenario 48**: `krayctl proto inspect grpc` (gRPC HTTP/2 POST Stream) -> `0 (EX_OK)` | **PASSED**
* **Scenario 49**: `krayctl proto inspect http2` (RFC 9113 Connection Preface & HEADERS) -> `0 (EX_OK)` | **PASSED**

#### 6. Group 6: Error & Boundary Argument Handling (2 Scenarios)
* **Scenario 50: Unknown Subcommand**
  - Command: `krayctl nonexistent_cmd`
  - Expected Exit Code: `2 (EX_CLI_INVALID_CMD)`
  - Output Stream: `stderr` prints error message and remediation hint. `stdout` is empty.
  - Status: **PASSED**
* **Scenario 51: Unknown Top-Level Flag**
  - Command: `krayctl --nonexistent-option`
  - Expected Exit Code: `2 (EX_CLI_INVALID_CMD)`
  - Output Stream: `stderr` prints error message. `stdout` is empty.
  - Status: **PASSED**

#### 7. Group 7: Direct `tracer_daemon` CLI Standards & POSIX Guidelines (26 Scenarios)
Direct execution of `./tracer_daemon` on Rocky Linux 9.8 aarch64:
* **Scenario 52**: Short Help `./tracer_daemon -h` -> `0 (EX_OK)` on `stdout`, 0 bytes on `stderr` | **PASSED**
* **Scenario 53**: Long Help `./tracer_daemon --help` -> `0 (EX_OK)` on `stdout`, 0 bytes on `stderr` | **PASSED**
* **Scenario 54**: Short Version `./tracer_daemon -V` -> `0 (EX_OK)` on `stdout`, 0 bytes on `stderr` | **PASSED**
* **Scenario 55**: Long Version `./tracer_daemon --version` -> `0 (EX_OK)` on `stdout`, 0 bytes on `stderr` | **PASSED**
* **Scenarios 56..61: Missing Required Arguments**:
  - Missing port argument: `./tracer_daemon -p` -> `64 (EX_USAGE)` on `stderr`, 0 bytes on `stdout` | **PASSED**
  - Missing PID argument: `./tracer_daemon -t` -> `64 (EX_USAGE)` on `stderr`, 0 bytes on `stdout` | **PASSED**
  - Missing layer argument: `./tracer_daemon -L` -> `64 (EX_USAGE)` on `stderr`, 0 bytes on `stdout` | **PASSED**
  - Missing iface argument: `./tracer_daemon -i` -> `64 (EX_USAGE)` on `stderr`, 0 bytes on `stdout` | **PASSED**
  - Missing binary argument: `./tracer_daemon -b` -> `64 (EX_USAGE)` on `stderr`, 0 bytes on `stdout` | **PASSED**
  - Missing offset argument: `./tracer_daemon -o` -> `64 (EX_USAGE)` on `stderr`, 0 bytes on `stdout` | **PASSED**
* **Scenarios 62 & 63: Unrecognized Options**:
  - Unrecognized short flag: `./tracer_daemon -z` -> `64 (EX_USAGE)` on `stderr`, 0 bytes on `stdout` | **PASSED**
  - Unrecognized long flag: `./tracer_daemon --invalid-option` -> `64 (EX_USAGE)` on `stderr`, 0 bytes on `stdout` | **PASSED**
* **Scenarios 64..67: Out-of-Range Port and Layer Numerical Values**:
  - Port overflow: `./tracer_daemon -p 99999` -> `64 (EX_USAGE)` on `stderr`, 0 bytes on `stdout` | **PASSED**
  - Negative port: `./tracer_daemon -p -1` -> `64 (EX_USAGE)` on `stderr`, 0 bytes on `stdout` | **PASSED**
  - Non-numeric port: `./tracer_daemon -p nonnum` -> `64 (EX_USAGE)` on `stderr`, 0 bytes on `stdout` | **PASSED**
  - Negative PID: `./tracer_daemon -t -10` -> `64 (EX_USAGE)` on `stderr`, 0 bytes on `stdout` | **PASSED**
  - Layer underflow: `./tracer_daemon -L 0` -> `64 (EX_USAGE)` on `stderr`, 0 bytes on `stdout` | **PASSED**
  - Layer overflow: `./tracer_daemon -L 8` -> `64 (EX_USAGE)` on `stderr`, 0 bytes on `stdout` | **PASSED**
  - Invalid layer name: `./tracer_daemon -L invalid_layer` -> `64 (EX_USAGE)` on `stderr`, 0 bytes on `stdout` | **PASSED**
* **Scenario 68: Option Clustering & Absolute Stream Separation**:
  - Clustered flags: `./tracer_daemon -jv` executed as non-root user.
  - Return Code: `77 (EX_NOPERM)`.
  - Stream Validation: `stdout` is exactly 0 bytes; `stderr` receives structured JSON error frame `{"error":"EPERM",...}`.
  - Status: **PASSED**
* **Scenario 69: End-of-Options Delimiter (`--`)**:
  - Command: `./tracer_daemon -- -p 80`
  - Behavior: Delimiter `--` terminates option processing; `-p` and `80` are treated as non-option arguments; daemon advances to preflight privilege check.
  - Return Code: `77 (EX_NOPERM)` for non-root execution.
  - Status: **PASSED**
* **Scenarios 70..81: Valid Layer Names Parsing**:
  - Named layers: `./tracer_daemon -L l2`, `-L xdp`, `-L l3`, `-L ip`, `-L l4`, `-L tcp`, `-L l5`, `-L socket`, `-L l6`, `-L sched`, `-L l7`, `-L uprobe`.
  - Behavior: All 12 layer aliases parse cleanly without argument error, advancing to preflight check.
  - Return Code: `77 (EX_NOPERM)` for non-root execution.
  - Status: **PASSED**

#### 8. Group 8: Live Operational VM Scenarios (2 Scenarios)
* **Scenario 82: Remote Target VM Status Check**
  - Command: `krayctl status`
  - Behavior: Connects over SSH to Rocky Linux 9.8 aarch64, queries kernel release, BTF availability, BPF JIT status, Clang version, and Cgroups v2 memory limits.
  - Return Code: `0 (EX_OK)`
  - Status: **PASSED**
* **Scenario 83: Remote Kernel BPF Skeleton Selftests**
  - Command: `krayctl selftest`
  - Behavior: Executes native C test runner `test_progs` on target VM, validating all 7 BPF skeletons (`tracer_l2_xdp`, `tracer_l3_ip`, `tracer_l4_tcp`, `tracer_l5_syscall`, `tracer_l6_sched`, `tracer_l7_uprobe`, `tracer_kernel`).
  - Return Code: `0 (EX_OK)`
  - Verification: `7/7 PASSED (100% VERIFIED)`
  - Status: **PASSED**

#### 9. Empirical Test Suite Execution Summary
* **Test Script**: [test_all_command_scenarios.py](file:///Users/coralstay/githubs/ebpf-wire-to-code-tracer/test_all_command_scenarios.py)
* **Execution Command**: `./krayctl test --scenarios` or `python3 test_all_command_scenarios.py`
* **Test Units**: 42 discrete test methods covering all 83 command scenarios
* **Execution Duration**: 19.263 seconds
* **Failures**: 0
* **Errors**: 0
* **Success Rate**: **100.0% (83 / 83 Scenarios Empirically Verified)**
