---
microservice: ecosystem-wide
type: adr
status: accepted
date: 2026-12-26
tags:
- '#zone/3-fleet'
- '#service/ecosystem-wide'
- '#service/safe-socket'
- '#service/obsidian-brain'
- '#state/accepted'
- '#type/adr'
- '#domain/networking'
- '#domain/architecture'
---
# 📜 ADR-004: Safe-Socket Dual-Mode AutoTLS Hot-Path, Pure `SocketConfig` Dynamism, Drop-In Logger & Zero-Copy FFI

## 1. Context and Problem Statement
During the Release-Candidate (RC) hardening review of `safe-socket` (Tier 0 polyglot transport engine), five structural and hot-path friction points were identified across the Go core and C ABI v1 bindings:

1. **Dual-Mode `AutoTLSListener` Double-Buffering & `writev(2)` Loss**: Wrapping accepted connections in a `peekedNetConn` plus a second `bufio.Reader` inside `FramedTCPSocket` broke type assertion to `*net.TCPConn` on the local plaintext path, silently degrading large-frame scatter-gather `writev(2)` writes into extra copies and preventing `underlyingTCPConn()` from unwrapping `*peekedNetConn` under `*tls.Conn`.
2. **Hot-Path Allocation, Locking & Syscall Overhead**: Inert `HeartbeatConnection` decorators were allocated even when heartbeats were disabled (`interval <= 0`, e.g., servers/SHM/UDP) and acquired a redundant outer `writeMu` around already-serialized transports; `ShmTransport` called `time.Now()` even when infinite wait (`idleTimeout == 0`) was configured; `UdpSocket.ReadMessage()` allocated a fresh 64 KB buffer per datagram; `HelloProtocol.Initiate` called `os.Hostname()` on every dial; and `MachineDetector.IsLocalAddress` triggered unnecessary DNS lookups on raw IP literals.
3. **Hidden Env-Var Leaks Violating Pure Tier-0 Configuration**: `src/utils/tls_resolver.go` read `BASTIEN_TLS_CA`, `BASTIEN_TLS_CERT`, `BASTIEN_TLS_KEY`, `BASTIEN_TLS_DIR`, `BASTIEN_TLS_MODE`, and hardcoded `/etc/bastien/tls`; `src/interfaces/logger.go` inspected `STRICT_LOGGER`; and `src/models/hybrid_timeout.go` checked non-standard `CONTAINER` — bypassing caller-owned `AppConfig` / `SocketConfig` injection.
4. **Tier-0 Logger Coupling Risk**: Without a canonical 11-level non-owning `Logger` interface wired into `SocketConfig.Logger`, callers could not drop in `flexible-logger`, `universal-logger`, or `microservice-toolbox/logger` safely without risking lifecycle teardown collisions (`Close()`) or recursive network log storms.
5. **FFI Overhead & Receive Truncation**: `cmd/libsafesocket` copied every outbound payload into a Go heap slice via `C.GoBytes` on synchronous sends; the Rust SDK ran `libloading` `dlsym` lookups on every single FFI call; and Python/Rust/C++ defaulted `receive()` to fixed buffers instead of dynamic allocation via `SafeSocket_ReceiveAlloc`.

## 2. Decision Drivers
- Keep `safe-socket` a **pure Tier-0 library** with zero upper-tier imports, zero hidden environment overrides, and deterministic mechanical enforcement via `./fleet.sh audit`.
- Preserve `writev(2)` zero-copy scatter-gather on `AutoTLSListener` local plaintext and `0 B/op, 0 allocs/op` on small framed TCP writes (`<= 508B`).
- Keep steady-state `Read`/`Write` completely silent (zero hot-path logging) while providing canonical 11-level cold-path visibility.
- Maintain strict C ABI v1 backward compatibility (`SAFE_SOCKET_ABI_VERSION = 1`) across Python, Rust, C++, and VBA.

## 3. Decision Outcome

### A. Single-Reader `AutoTLSListener` & Direct `*net.TCPConn` Preservation
- Added `NewFramedTCPSocketWithReader(conn, reader, timeout)` in `src/transports/framed_tcp_connection.go`.
- On the local plaintext path (`peekByte != 0x16`), `AutoTLSListener.Accept()` passes `(rawConn, br, l.Timeout)` directly into `NewFramedTCPSocketWithReader` without wrapping `rawConn` in `peekedNetConn`. This eliminates double `bufio.Reader` buffering and preserves the concrete `*net.TCPConn` for zero-copy `net.Buffers` `writev(2)` writes (verified by `TestAutoTLSListener_LocalPlaintextPreservesDirectTCPConnForWritev` and `BenchmarkAutoTLS_LocalPlaintextLargeFrame`).
- On the TLS path (`peekByte == 0x16`), `FramedTCPSocket.underlyingTCPConn()` unwraps both `*tls.Conn` and `*peekedNetConn` so `TCP_NODELAY`, dynamic `SO_KEEPALIVE`, and 4 MB socket buffers apply uniformly.

### B. Hot-Path Deduplication, Zero-Wrap Heartbeats & Zero-Syscall SHM
- **Zero-Wrap Heartbeats & Single-Lock Writes**: `WrapConnectionWithHeartbeat` returns the raw `TransportConnection` directly when `interval <= 0` (zero wrapper allocation on servers, UDP, SHM, and infinite-wait clients), while `SocketClient.SetIdleTimeout` attaches a `HeartbeatConnection` dynamically if a timeout above `MinHeartbeatThreshold` is later enabled. Transports implementing `ImplementsSerializedFrameWrite() bool` (`FramedTCPSocket`, `ShmTransport`) bypass `HeartbeatConnection`'s outer `writeMu`.
- **Atomic SHM Infinite Wait**: Replaced non-atomic `ShmTransport.idleTimeout` with `idleTimeoutNs atomic.Int64`; when `<= 0`, `refreshReadDeadline()` / `refreshWriteDeadline()` return immediately with zero `time.Now()` syscalls (`BenchmarkSHM_InfiniteWaitThroughput`).
- **UDP Reusable Read Scratch & Cold-Path Caching**: `UdpSocket.ReadMessage()` reuses a `readMu`-guarded 64 KB `readScratch` buffer; `MachineDetector` caches `Hostname()` with a 30s TTL and skips `net.LookupIP(host)` whenever `net.ParseIP(host) != nil`.
- **Consolidated `BaseProfile` & Pure Tier-0 Telemetry**: Consolidated 6 profile files into `src/profiles/base_profile.go` (zero-cost type aliases; deleted dead `AutoServerProfile`), simplified `CreateHybrid` to alias `Create`, peeled `*ReliableConnection` in `GetIdentity`/`GetPeerVerification`, and restricted `TelemetryEvent` to UTC timestamps and pure Tier-0 channels (`safesocket:lifecycle`, `safesocket:heartbeat`, `safesocket:frame`).

### C. Pure `SocketConfig` Dynamism & Dynamic TCP KeepAlive
- Removed all `BASTIEN_TLS_*`, `STRICT_LOGGER`, `CONTAINER` env reads and hardcoded `/etc/bastien/tls` defaults from `safe-socket`. Callers (`microservice-toolbox/conn_manager` or `SafeSocket_CreateWithTLS`) inject all TLS paths and `TLSMode` (`auto`, `remote_only`, `local_plaintext` -> `remote_only`, `strict`, `required`, `disabled`) explicitly via `SocketConfig`.
- Added `SocketConfig.IsDocker *bool` (falling back strictly to `DOCKER_ENV == "true"`, never `/.dockerenv`) and dynamic TCP KeepAlive (`LocalTCPKeepAlivePeriod = 30s`, `DockerTCPKeepAlivePeriod = 15s`) propagated through `*WithKeepAlive` dialers/listeners.
- Rejected `RequireVerifiedIdentity` on `ProtocolNone` (raw `tls`) as well as non-TLS transports and `TLSMode == "disabled"`.
- Added mechanical compliance rule `SAFE_SOCKET_ENV_LEAK` (`audit_tier0_pure_config_impl`) in `obsidian-brain/08-Squad-Agent` to permanently block regression.

### D. 11-Level Non-Owning Drop-In Logger (`FEAT-011`)
- Defined `models.Logger` (`src/models/logger.go`, aliased in `src/interfaces/logger.go` and root `safe_socket.go`) with the 11 active canonical Printf-style methods (`Debug`, `Stream`, `Info`, `Logon`, `Logout`, `Trade`, `Schedule`, `Report`, `Warning`, `Error`, `Critical`), zero-alloc `defaultNoOpLogger` singleton, and **no `Close()` method**.
- Wired `SocketConfig.Logger` into `SocketClient` and `SocketServer` for cold-path lifecycle checkpoints (`INFO`, `LOGON`, `LOGOUT`, `WARNING`, `DEBUG`) with zero hot-path `Read`/`Write` logging, verified against `flexible-logger`, `universal-logger`, `microservice-toolbox/logger`, and `distributed-config/utils.Logger` in Zone-2 `sandbox-testing/02-Scenarios/go/safe_socket_logger_dropin_test.go`.

### E. Zero-Copy CGO Send, Positive 31-Bit Handles & Deduplicated Polyglot SDKs (`FEAT-010`)
- Switched synchronous `SafeSocket_Send` and `SafeSocket_SendEx` in `cmd/libsafesocket/main.go` from `C.GoBytes` copies to zero-copy `unsafe.Slice`, and guarded `cgo_bridge.NextHandle` (`atomic.Uint32` masked `& 0x7fffffff`) so handles stay strictly positive.
- Upgraded the Rust SDK to `libloading = "0.9"` with one-time cached `LoadedLibrary` symbol pointers (zero per-call `dlsym`), exposed top-level `import safesocket` + cold-path `HAS_*` flags in Python, deduplicated client/server handle wrappers across Python/Rust/C++, and defaulted `receive(max_length=0)` to `SafeSocket_ReceiveAlloc` + `SafeSocket_FreeBuffer`.

## 4. Consequences
- **Positive**: Zero-copy `writev(2)` works end-to-end on `AutoTLSListener` local plaintext; small frames stay `0 B/op, 0 allocs/op`; zero hidden env var side effects in Tier-0 transport code; compile-time drop-in logger compatibility without circular dependencies or recursive log loops; faster FFI across Python, Rust, and C++ with zero breaking C ABI v1 changes.
- **Trade-off**: Callers that previously relied on `safe-socket` implicitly reading `BASTIEN_TLS_*` or `/etc/bastien/tls` must pass explicit paths through `SocketConfig` or `SafeSocket_CreateWithTLS` (already standard in `microservice-toolbox/conn_manager`).

---
*Linked Nodes:* [[ADR-001-Safe-Socket-Protocol]], [[ADR-003-Safe-Socket-Handshake-Isolation-And-Hybrid-Timeouts]], [[FEAT-009-Auto-Hello-And-WireTap-Telemetry]], [[FEAT-010-Polyglot-C-ABI-And-Three-State-Write-Semantics]], [[FEAT-011-Drop-In-Logger-Decoupling-And-Observability]]
