---
title: Core Libraries and Toolbox
type: architecture
status: active
microservice: ecosystem-wide
tags:
- '#zone/3-fleet'
- '#service/ecosystem-wide'
- '#state/active'
- '#type/architecture'
---
# 📦 Core Libraries and Toolbox

## Library Hierarchy
The Bastien-Antigravity platform uses a layered library architecture. Versions are managed per-repository; always refer to the `VERSION.txt` file at each repository root for the current production baseline.

```mermaid
graph TD
    subgraph Toolbox_Layer [Microservice Toolbox]
        MT[Toolbox Core]
        BM[Business Models: MarketEvent, Signal]
    end

    subgraph Config_Layer [Distributed Config]
        DC[Config Engine]
        RSA[RSA Decryption: ENC Pattern]
    end

    subgraph Transport_Layer [Safe-Socket]
        SS[Universal Transport]
        ID[Idle Zombie Detection]
    end

    subgraph Telemetry_Layer [Universal Logger]
        UL[Logger Facade]
        FL[Flexible Logger Engine]
        VBA[VBA Message Pump]
    end

    MT --> DC
    DC --> SS
    UL --> FL
    UL --> DC
```

---
## 1. microservice-toolbox
**Module**: `github.com/Bastien-Antigravity/microservice-toolbox/go`
**Languages**: Go, Rust, Python, C++17, pure C11 (`contracts.h`), VBA
**Role**: The standardized entry point for all microservice bootstrapping, configuration, contracts, telemetry, resilience, and networking. Never reimplement these tools inside microservices.

### Key Features
- **Smart Loader, Explicit `ConfigMode` & 2-Stage Python `.venv` SoC (`config`, `bootstrap`)**: Implements the "Hierarchy of Truth" (CLI > ENV > YAML > Config-Server), `BootstrapService` (Go) and strict 2-stage Python `.venv` separation (`bootstrap_microservice` idempotent pre-import OS/venv/`_bastien_workspace.pth`/FFI-env vs `init_microservice` runtime `AppConfig`/`UniLog`/`trace`/`WireTap`), explicit `ConfigMode` (`LOCAL_ONLY`, `REMOTE_OPTIONAL`, `REMOTE_REQUIRED`) + lock-free `ConfigStatus` (`Status()` / `get_status()`), C++17 pure runtime `dlopen` `DistConf.hpp` (zero link-time `libdistconf`), `DecryptSecret`, `OnLiveConfUpdate`, unique-port validation, Go typed stdlib `flag.CommandLine` read-only shadow support, and **CLI Docker Guard** (`--host`/`--port`/`--grpc_host`/`--grpc_port` ignored inside containers).
- **Business Data Standards**: Unified models defined in `schemas/business`:
    - `MarketEvent`: Low-latency L1/L2 data envelope.
    - `OHLCV`: Standardized time-series bars.
    - `Signal`: Unified strategy signals (Buy/Sell/Exit).
- **Dedicated Versioning (`appConfig.GetVersion()` / `app_config.get_version()`)**: Exposed directly on `AppConfig` across **Go, Python, Rust, C++17, and VBA**, resolving strictly from `VERSION.txt` (fail-fast if missing; zero runtime `APP_VERSION`/`SERVICE_VERSION` overrides, zero `"0.0.1"` fallbacks, and zero ad-hoc `VERSION.txt` scanning loops in services).
- **Declarative `ServiceSpec` & `ExchangeContract`s (`spec`, `contracts`)**: Auto-enriches `URL`, `%s` port substitution in `Framing`, `DataStructure` (`version` via `AppConfig.GetVersion()`, `capability`, `ports`, `node`), `NavRoute`, `Canvas`, and `Health` during `BuildSpecFromConfig` / `PublishWithLifecycle`, plus `EnvelopeOptions` (`reliable`/`exhaustive`), `ExtractProtoDescriptorOperations`, and built-in IDL/route extractors (`ExtractProtoTextOperations`/`extract_proto_operations`, `ExtractCapnpOperations`/`extract_capnp_operations`, `RenderProtoIDL`, `extract_fastapi_operations`) across Go, Python, Rust, C++17, and pure C11 (`contracts.h`).
- **Real-Time Transport WireTap (`wiretap`)**: Default-off atomic fast-off per-edge & segregated channel telemetry with config-driven `6000ms` boot discovery window (`local.wiretap_startup_window_ms`, `0` disables; `web_interface` strictly disabled; zero hot-path clock checks), monotonic `seq` ordering, distinct `service_id` vs `instance_id`, `MaxReporters = 256`, `ReporterHealth`, and HTTPS across **Go, Python, Rust (`rustls`), and C++17 (`libcurl`)**, auto-initialized by `BootstrapService` / `init_microservice`.
- **Resilience, Connectivity, Cooperative Lifecycle & Direct Alerts**: Authoritative `SafeSocket` `conn_manager` (`SafeSocket_SendEx` 3-state `OK` / `NOT_SENT` / `DELIVERY_UNKNOWN` zero-replay, lock-free Go `bgDone` & C++ `std::atomic_load(&socket_)`, precomputed `Endpoint` WireTap framing, post-jitter `max_delay` clamp), config-verbatim `connectivity.Resolver` (no `0.0.0.0` rewrite), cooperative LIFO `lifecycle.Manager` (`10s` per-hook timeout, cancellation tokens, Rust native `tokio::spawn` panic isolation), gRPC `network` server builders, `teleremote` client (30s-throttled reconnects + `LOGOUT` across Go/Python/Rust), NATS `messaging` connector, and `NotificationClient` (via `libnotif`).
- **Shared Specs & Lean Packaging (`specs/`)**: Single-owner `specs/ownership.yaml` + executable `specs/test-vectors/*.json` verified across Go, Python, Rust, and C++17; slim Python base deps (`pyyaml`, `cryptography` + optional extras) and Rust `default = ["core", "observability"]` + `--features full`.
- **The Mirroring Mandate**: Go is the source of truth. Features MUST be ported to Python, Rust, and C++ in the same development cycle to maintain parity.

---

## 2. universal-logger
**Module**: `github.com/Bastien-Antigravity/universal-logger`
**Languages**: Go, C++, Python, Rust, VBA (via CGO bridge)
**Role**: Standardized logging facade. Decouples services from the underlying `flexible-logger` engine.

### Advanced Capabilities
- **Shared Dynamic Library**: The Go core is compiled to a shared library (`.dll`, `.so`) used by all language facades.
- **Defensive Marshaling**: Prevents runtime panics by using `yaml:"-"` on internal state fields.
- **VBA Message Pump**: Uses a hidden `HWND_MESSAGE` window to safely bridge multi-threaded Go callbacks into Excel's single-threaded environment.
- **Handle Memory Store**: Tracks sessions via integer handles to minimize FFI overhead.

---

## 3. distributed-config
**Module**: `github.com/Bastien-Antigravity/distributed-config`
**Language**: Go (Reference)
**Role**: YAML-based configuration with environment variable expansion and native RSA decryption.

### Key Features
- **ENC(...) Pattern**: Secrets remain encrypted in memory. Decrypted on-demand via the `DecryptSecret()` API.
- **Error Transparency**: Native support for `GetLastError()` to surface engine-level failures to the language facade.
- **In-Memory Mirroring**: High-performance mirroring ensures sub-millisecond config lookups.

---

## 4. safe-socket
**Module**: `github.com/Bastien-Antigravity/safe-socket`
**Languages**: Go (core engine), C ABI v1 (`libsafesocket`), Python, Rust, C++17, VBA
**Role**: Universal high-performance transport layer supporting Framed TCP, TLS / dual-mode `auto-hello` (`0x16` peek), UDP / ordered sliding-window `udp-reliable` (RUDP), and `0600` cache-line-aligned Shared Memory (`SHM`).

### Architecture
- **Lifecycle & Concurrency Safety**: `SocketClient` enforces a 4-state lifecycle (`CLOSED -> OPENING -> OPEN -> CLOSING -> CLOSED`) with dial `context.Context` cancellation on `Close()` and lock-free `atomic.Pointer` steady-state I/O; `SocketServer` atomically synchronizes listener state, `WaitGroup`, and `activeConns` registration with bounded `ShutdownTimeout` (`5s` default) draining.
- **Framing, 3-State Write Outcomes & Fail-Closed TLS**: 4-byte Big-Endian length framing with inline `smallWriteBuf [512]byte` (`0 B/op, 0 allocs/op` for `<= 508B`), `readMu`-serialized `Peek(4)` header parsing, `MaxPayloadSize = 64MB` + `ReadMessageBounded`, explicit `ErrDeliveryUnknown` / `WriteDeliveryUnknownError` + C ABI `SafeSocket_SendEx` (`WriteStatusOK`, `WriteStatusNotSent`, `WriteStatusDeliveryUnknown`) separating `0`-byte `NOT_SENT` from `>0`-byte closed-socket `DELIVERY_UNKNOWN`, fail-closed non-local TLS policy (`ErrTLSCredentialsRequired`, `ValidateTLSMode`), and cryptographic mTLS `PeerVerification` (`GetPeerVerification(conn)` / `RequireVerifiedIdentity`).
- **Unified Hybrid Timeouts & Unilateral Heartbeats**: `models.ResolveRuntimeConfig` / `ResolveHybridTimeouts` sets `60s`/`10m` (local TCP/TLS), `30s`/`3m` (Docker TCP/TLS), `5s` (UDP), and `0` infinite wait (SHM, or explicit `DisableTimeout: true` / `Deadline < 0` / `SetIdleTimeout(0)`), with client-driven unilateral 0-byte heartbeats (`IdleTimeout / 2.5`) and synchronous worker teardown.
- **SHM, RUDP & WireTap**: Exclusive atomic `StatusConnecting` SHM claim (`ErrShmBusy`), monotonic `OffsetSessionGen`, and dead-PID zombie reclamation; bounded `udp-reliable` (`rudpMaxWindow = 256`, in-order delivery, terminal `ErrDeliveryFailed`); lazy WireTap telemetry worker with barrier-acknowledged `FlushTelemetry(timeout)`.

---

## 🔄 Polyglot Development Workflow
Developing across library (parent) and microservice (child) boundaries requires a coordinated ritual.

### 1. Local-First Workspace Resolution (Zero Manifest Path Pollution)
To work on a library and a microservice simultaneously without polluting committed manifests (`go.mod`, `Cargo.toml`, `pyproject.toml`, `requirements*.txt` MUST keep canonical GitHub module paths / commit-pinned Git URLs — never commit `replace => ../`, `path = "../"`, or `-e ../`):
- **Go**: Workspace root `go.work` lists all local Go modules automatically (ignored in standalone CI/Docker via `GOWORK=off`).
- **Rust**: Workspace root `.cargo/config.toml` declares `paths = [...]` so sibling crates override Git dependencies locally (ignored in standalone CI/Docker builds).
- **Python**: `bootstrap_microservice` and `.venv` `_bastien_workspace.pth` prepend local sibling Python packages ahead of installed `site-packages`.

### 2. The Atomic Update Ritual
When a core API change occurs:
1. **Parent Update**: Implement the change in the Go reference library.
2. **Facade Porting**: Immediately port the change to Python, Rust, and C++ facades (Mirroring Mandate).
3. **Integration Test**: Run the `integration/run_tests.sh` suite in the toolbox.
4. **Child Update**: Update the microservice to consume the new library version only after all facades are validated.

---
*Reference: [[01-General-Naming-Conventions]], [[11-Unified-Comment-Standards]]*
