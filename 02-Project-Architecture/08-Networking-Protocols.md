---
microservice: ecosystem-wide
type: architecture
status: active
tags:
- '#zone/3-fleet'
- '#service/ecosystem-wide'
- '#service/obsidian-brain'
- '#state/active'
- '#type/architecture'
---
# Networking & Communications: gRPC, NATS, Cap'n Proto, WebSockets

## Networking Stack
Our microservices communicate through four primary channels: gRPC for control, NATS for async messaging, Cap'n Proto for log transport, and WebSockets for metrics.

### 1. gRPC Domain & Control Services
- **Role**: Microservices that require low-latency RPC control or streaming (`config-server`, `notif-server`, `log-server`, `rag-engine`, `squad-agent`) expose domain-specific gRPC services (`ConfigControl`, `NotifierControl`, `LogBridge`), while OS/container start/stop/restart is handled externally by each node's `watchdog-agent` + NATS + `TeleClient`.
- **Location**: `src/grpc_control/` or `src/servers/`.
- **Health**: Implement `grpc_health_v1` (or HTTP `/api/v1/health`) for liveness probes.
- **Toolbox**: Use `microservice-toolbox` `network` gRPC server builders and `cfg.GetGRPCListenAddr(name)` verbatim.

### 2. NATS Asynchronous Bus
- **Role**: Primary asynchronous ingestion bus for high-throughput data streams and fleet coordination.
- **Pattern**: Pub/Sub for market data, order books, and events.
- **Authoritative Subject Prefix**: `bastien-antigravity` (all subjects follow `${subject_prefix}.<domain>.<event>`).
- **Handling**: Use asynchronous subscribers to avoid blocking the network thread.
- **Container & Native Supervision**: Uses the `nats:2.12.6-alpine3.22` image (configured via `docker-deployment/modes/docker/config/nats-server.conf` with `verify: true`, `verify_and_map: true`, and certificate-mapped role subject ACLs) or native binary supervised by `watchdog-agent` (`-js`, `-sd <dir>`, `-p <port>`, `-a <ip>`, `-n <name>`, with `-m <http_port>` restricted to loopback-only bindings). In Docker/Production compose files, host monitoring port `:8222` is strictly loopback-bound (`127.0.0.1:8222` / `127.0.0.2:8222`).
- **Connection Standard**: All services connecting to the NATS bus MUST use the standardized builders from `microservice-toolbox` (`ResolveNatsConfig` + `Connect` in Go, `build_nats_config_from_app_config` + `connect` in Python, `connect` in Rust). This unifies event logging (ClientID prefixes), reconnect policies, and automatic `local.<svc>.tls` mTLS activation.
- **Wire Security (TLS / mTLS & Subject ACLs)**: Docker/Production NATS enforces `tls { verify: true, verify_and_map: true }` mapping `CN=<svc>,O=Bastien-Antigravity` leaf certificates to per-service publish/subscribe ACLs so ONLY `watchdog-agent`, `tele-remote`, and `web-interface` can publish `bastien-antigravity.watchdog.node.>` supervision commands (`rag-engine` and `squad-agent` are explicitly denied). For native local `127.0.0.1` dev (`native.yaml`), clients keep plaintext `nats://` when `nats.tls.enabled: false`; non-`127.0.0.1` targets auto-enable mTLS (`nats.RootCAs` / `nats.ClientCert` in Go, `ssl.SSLContext` in Python, `async_nats::ConnectOptions::require_tls` in Rust) whenever certs exist on disk.
- **TimescaleDB Wire Security (`sslmode=verify-full` & Scoped SQL Roles)**: Docker/Production `timescale-db` launches via `postgres-tls-entrypoint.sh` (`ssl=on`, staged `0600` keypair from read-only `/etc/bastien/tls/{ca.crt,timescale-db.crt,timescale-db.key}`) and enforces `hostssl ... clientcert=verify-ca` / `hostnossl ... reject` (`04-pg-hba-tls.sh`) alongside least-privilege SQL roles (`03-least-privilege-roles.sql`: `watchdog_shipper`, `rag_writer`, `squad_incident_manager`, `db_browser_reader`). Verified end-to-end by `TestPhase5HybridSecurity` in `sandbox-testing/02-Scenarios/go/phase5_hybrid_security_test.go`.
- **Polyglot Boundary**: Go, Python, and Rust provide full `messaging` client connectors. C++ and VBA intentionally omit `messaging/` to avoid dead code and heavy external C runtime dependencies (`cnats`/`libuv`), communicating instead via SafeSocket TCP (`conn_manager`) or direct gRPC alerts (`notification`).

### 3. Cap'n Proto Transport (safe-socket) [HARDENED]
- **Role**: Binary serialization for log messages between services and `log-server`, and TCP alert dispatch to `notif-server`.
- **Canonical Platform Schema SSoT (`microservice-toolbox`)**:
    - `logger.capnp` and `notifier.capnp` are centralized exclusively in `microservice-toolbox`:
        - Cross-language canonical paths: `microservice-toolbox/schemas/platform/logger.capnp` and `microservice-toolbox/schemas/platform/notifier.capnp`.
        - Go embedded packages: `github.com/Bastien-Antigravity/microservice-toolbox/go/pkg/schemas/logger` (`LoggerCapnpSchema`) and `github.com/Bastien-Antigravity/microservice-toolbox/go/pkg/schemas/notifier` (`NotifierCapnpSchema`).
        - Rust constants in `microservice_toolbox::contracts`: `LOGGER_CAPNP_SCHEMA` and `NOTIFIER_CAPNP_SCHEMA`.
    - Dynamic `web-interface` contract inspection passes these SSoT constants to `ExtractCapnpOperations` / `extract_capnp_operations(...)`. Never duplicate `logger.capnp` or `notifier.capnp` in individual service repositories.
- **Hardening Rules**:
    - **Framing**: ALL stream messages use a 4-byte Big-Endian length prefix with `bufio.Reader.Peek(4)` lossless partial-header handling (`readMu` serialized), compile-time `MaxPayloadSize = 64MB` pre-allocation enforcement (`ErrFrameTooLarge`), optional caller-bounded reads (`ReadMessageBounded`), and fail-closed socket closure on mid-header EOF or incomplete body reads.
    - **Identity & Cryptographic Binding**: ALL `*-hello` connections perform a `HelloMsg` handshake immediately upon connection. On `tls-hello` / `auto-hello` mTLS connections (`VerifyClient: true`, which fails fast at listener startup if `CAFile` is empty), servers cryptographically verify `HelloMsg.FromName` against the leaf client certificate's Subject CN (strictly within X.509 `TBSCertificate.subject`, never Issuer CN) or `spiffe://.../sa/<service>/node/<node>` URI SAN, failing closed on missing/empty-SAN/mismatched client certificates. `GetPeerVerification(conn)` / `RequireVerifiedIdentity` distinguishes `PeerAuthServiceAuthenticated` from unverified `PeerAuthClaimed` (plaintext TCP/SHM/UDP).
    - **Dual-Mode `auto-hello` (Single-Port `0x16` Peek, Direct `writev` & Pure `SocketConfig`)**: Fleet clients dial `auto-hello:<service>` (same-machine `127.0.0.1`/local NICs use zero-TLS `tcp-hello`; external/WireGuard/cross-node IPs automatically upgrade to `tls-hello` mTLS). Servers (`config-server:3306`, `notif-server:1026`, Rust `log-server:9020`) peek the first wire byte (`0x16` TLS ClientHello vs. `0x00` Cap'n Proto) to serve both on one port — in Go, `AutoTLSListener` hands `(rawConn, br)` directly to `NewFramedTCPSocketWithReader` on the local plaintext path so raw `*net.TCPConn` is preserved for zero-copy `writev(2)`. `ValidateTLSMode` accepts only `""`/`auto`, `remote_only`, `local_plaintext` (normalized to `remote_only`), `strict`, `required`, and `disabled` (failing fast with `ErrInvalidTLSMode` on unknown values). All TLS paths and modes are injected strictly via `SocketConfig` (`SAFE_SOCKET_ENV_LEAK` blocks `BASTIEN_TLS_*` env reads inside `safe-socket`). In `tls_mode: "auto"`, unprovisioned pre-populated `local.<svc>.tls` paths degrade cleanly **only for local machine peers** (`MachineDetector.IsLocalAddress`), rejecting non-local client dials and non-local inbound connections fail-closed with `ErrTLSCredentialsRequired` whenever `tls_mode != "disabled"`, while `strict`/`remote_only` or partial/corrupt cert files fail fast at startup.
    - **Cold-Boot Reconnect Throttling**: `ModeNonBlocking` background reconnects (`flexible-logger` / `RemoteNotifier`) emit rate-limited canonical `WARNING` notices (`ReportTransientReconnectWarning`) rather than per-message `ERROR` floods so supervisor diagnostics (`watchdog.log`) never hide real process crashes.
- **Serialization**: Packed Cap'n Proto for data, Unpacked for handshakes.
- **Library**: `github.com/Bastien-Antigravity/safe-socket` provides the transport layer.
- **Server**: `log-server` (Rust) listens for Cap'n Proto messages on TCP (Port 9020).

### 4. Metric WebSockets (WSPublisher)
- **Role**: Outbound metrics (performance, health status, real-time data) are streamed via non-blocking concurrent WebSocket publishers.
- **Implementation**: `WSPublisher` is a standard component found in most Go microservices.
- **Performance**: Metrics must be buffered and sent asynchronously to avoid performance hits on the main processing engine.

### 5. The Shadow Port Protocol
To avoid the complexity of a global port registry, all microservices MUST follow the **Shadow Port** convention. This allows for predictable port discovery without a central registry.

| Interface | Port Mapping | Purpose |
| :--- | :--- | :--- |
| **Main Protocol** | `Base Port` | Primary logic (TCP, Cap'n Proto, WebSockets) |
| **gRPC Protocol** | `Base + 1` | Standard ingestion/synchronization protocol |
| **gRPC Management** | `Base + 2` | Control and monitoring via `grpc_control` |
| **REST Management** | `Base + 3` | Control and monitoring via HTTP/JSON |

**Auto-Discovery Rule**: AI agents and peer services must assume this sequential mapping unless explicitly overridden in the `distributed-config` capability block.

### 6. Unified Management Interface
Every core microservice (e.g., `config-server`, `notif-server`, `data-ingestor`) exposes a dual-protocol management interface:

- **gRPC Control**: Implements a standardized `ControlService` proto.
    - **Location**: `src/grpc_control/`
    - **Methods**: `GetStatus`, `ReloadConfig`, and service-specific actions (e.g., `ListNotifiers`, `SetConfig`).
- **REST Control**: A lightweight HTTP gateway mapping to the same backend logic.
    - **Endpoints**: `/api/v1/status`, `/api/v1/config/list`, etc.
    - **Port**: Always `Base + 3` (Shadow Port Protocol).

### 7. Heartbeat Safety Ratio (2.5x, Client-Driven Unilateral) & Dynamic KeepAlive
To prevent "Zombie Connections" (where a process thinks a socket is alive but the peer is dead), `safe-socket` uses **client-driven unilateral 0-byte heartbeat frames** (not bidirectional ping/pong) governed by the **2.5x Safety Ratio**:
- **Rule**: On persistent TCP/TLS clients, `HeartbeatInterval = IdleTimeout / 2.5` (suppressed below transport `MinHeartbeatThreshold`: `50ms` SHM, `150ms` local, `300ms` remote). `WrapConnectionWithHeartbeat` allocates zero wrapper when `interval <= 0` (passive servers, UDP, SHM, infinite wait) and skips redundant outer write locking when the inner transport implements `ImplementsSerializedFrameWrite() bool`.
- **Hybrid Defaults (`ResolveRuntimeConfig` / `ResolveHybridTimeouts`)**: Local TCP/TLS = `60s` client (`24s` heartbeat) / `10m` server, `30s` TCP KeepAlive; Docker TCP/TLS (`IsDocker` or `DOCKER_ENV == "true"`) = `30s` client (`12s` heartbeat) / `3m` server, `15s` TCP KeepAlive; UDP = `5s`; SHM = `0` (infinite wait, atomic zero-syscall fast path).
- **Goal**: Refresh active server read deadlines on idle client links while detecting truly silent/crashed peers via `os.ErrDeadlineExceeded` without causing server-outbound buffer stalls on write-only producers.

### 8. Health & Status
- **Standard**: Always implement `grpc_health_v1` for service health checks.
- **Status Reporting**: Report serving status as `SERVING` only when all internal sub-processes are successfully initialized.
- **Container Health**: Docker health checks use `pg_isready` (DB), HTTP monitoring (NATS), or gRPC health (application services).

### 9. The Log Bridge Pattern
- **Definition**: A gRPC gateway (Port 9021) used as a bridge for clients without raw TCP access (e.g., Web/JS).
- **Semantics**: Named `LogBridge` (`logservice.LogBridge`) exposing `LogMessage`, `GetTailLogs`, `StreamLogs`, and `GetExchangeContracts`.
- **Data Flow**: Logs received via the Bridge are mapped to the same internal ordered stream as TCP messages.
