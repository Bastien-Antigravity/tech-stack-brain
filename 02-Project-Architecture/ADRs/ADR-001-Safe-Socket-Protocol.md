---
microservice: ecosystem-wide
type: adr
status: accepted
date: 2026-04-15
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
# 📜 ADR-001: Safe-Socket Custom TCP Protocol

## 1. Context and Problem Statement
The Bastien-Antigravity microservice ecosystem requires high-throughput, low-latency, and strictly partitioned communication between internal processes (like the `config-server` and `log-server`). Standard HTTP/REST introduces unacceptable parsing overhead and connection-tear-down delays.

## 2. Decision Drivers
- Extreme low latency.
- Persistent internal connections.
- Native identity verification (Handshakes) without TLS overhead internally.

## 3. Considered Options
- **Option 1:** Standard HTTP/REST.
- **Option 2:** gRPC / HTTP2.
- **Option 3:** Custom framed TCP wrapper (`safe-socket`).

## 4. Decision Outcome
Chosen option: **Option 3 (Custom framed TCP wrapper)**, because it allows us to build extremely resilient, long-lived connections optimized for our custom message framing, and natively support "profile" based handshakes upon connection.

### Current Hardened Implementation (2026-12 RC Update)
- **Single-Syscall & Zero-Alloc Small Framing**: `FramedTCPSocket.Write` (serialized via `writeMu`) combines the 4-byte Big-Endian length prefix and payload into one write — reusing an inline `smallWriteBuf [512]byte` struct field (`0 B/op, 0 allocs/op`, verified by `BenchmarkFramedTCP_SmallFrameZeroAlloc`) for frames `<= 508B` (including 0-byte heartbeats), `net.Buffers` (`writev`) scatter-gather for large cleartext TCP frames, and a coalesced write buffer for TLS records — closing the socket immediately if a write fails mid-frame.
- **Serialized Lossless Header Peeking & Fail-Closed Body Reads**: `FramedTCPSocket.Read`, `ReadMessage`, and `ReadMessageBounded(maxBytes)` share `readMu` over `*bufio.Reader`, inspect headers via `Peek(4)` (preserving partial `<4`-byte headers across read timeouts, closing with `io.ErrUnexpectedEOF` on mid-header EOF, and enforcing `MaxPayloadSize = 64MB` / `maxBytes` before `Discard(4)` and payload allocation), and immediately close the socket if `io.ReadFull` fails mid-body to prevent stream desynchronization.
- **Role-Segregated Public Facade & C ABI v1**: `CreateClient` / `CreateClientWithConfig` (`ClientSocket`) and `CreateServer` / `CreateServerWithConfig` (`ServerSocket`) segregate client and server contracts cleanly while keeping `Create` / `CreateWithConfig` / `CreateHybrid` backward compatible. Cross-language bindings (`Python`, `Rust`, `C++17`, `VBA`) consume the versioned C ABI (`SAFE_SOCKET_ABI_VERSION = 1`, `SafeSocket_GetABIVersion`, `SafeSocket_ReceiveAlloc` / `SafeSocket_FreeBuffer`, bounded pre-allocation receive, validated by `make verify-abi`).
- **Unified TLS & TCP Optimizations**: `FramedTCPSocket.underlyingTCPConn()` unwraps `*tls.Conn` (including `*peekedNetConn` under `AutoTLSListener`) to apply `TCP_NODELAY`, dynamic `SO_KEEPALIVE` (`30s` local / `15s` Docker), and 4MB socket buffers uniformly across cleartext TCP and TLS connections, while `AutoTLSListener` hands `(rawConn, br)` directly to `NewFramedTCPSocketWithReader` on local plaintext to preserve zero-copy `writev(2)`.
- **Timeout Isolation, Dual-Mode AutoTLS, Pure Config & Zero-Copy FFI**: See [[ADR-003-Safe-Socket-Handshake-Isolation-And-Hybrid-Timeouts]] and [[ADR-004-Safe-Socket-Dual-Mode-AutoTLS-Pure-Config-And-Zero-Copy-FFI]].

### Positive Consequences
- Zero dependencies on massive remote web frameworks.
- Immediate failure detection on broken pipes.
- Custom payload framing strictly controls payload sizes.

### Negative Consequences
- We must manually maintain the TCP transport layer library across Go, Rust, and Python.
- Lacks native load balancing out-of-the-box compared to HTTP.

---
*Linked Nodes:* [[safe-socket/README.md]], [[config-server/README.md]], [[log-server/README.md]]
