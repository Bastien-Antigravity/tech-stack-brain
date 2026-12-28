---
microservice: ecosystem-wide
type: adr
status: accepted
date: 2026-12-28
tags:
- '#zone/3-fleet'
- '#service/ecosystem-wide'
- '#service/microservice-toolbox'
- '#service/obsidian-brain'
- '#state/accepted'
- '#type/adr'
- '#domain/architecture'
- '#domain/observability'
---
# 📜 ADR-006: Microservice-Toolbox Pure 11-Level Drop-In Logger, C ABI v1 Alignment, WireTap Default-Off Fast-Path & Dynamism Gate

## 1. Context and Problem Statement
Following the Release-Candidate (RC) hardening of Tier-0 `safe-socket` ([[ADR-004-Safe-Socket-Dual-Mode-AutoTLS-Pure-Config-And-Zero-Copy-FFI|ADR-004]]) and Tier-1 `distributed-config` ([[ADR-005-Distributed-Config-Atomic-RCU-Epoch-OCC-Scoped-Keys-And-Cached-FFI|ADR-005]]), a full polyglot RC review of Tier-2 `microservice-toolbox` (Go, Python, Rust, C++17/C11, VBA) uncovered six architectural, hot-path, dynamism, and repo-hygiene gaps:

1. **Logger Coupling, Wrapper-Frame Metadata Distortion & Non-Canonical Severity Noise**:
   - Go `toolbox/logger.Logger` carried `AddMetadata(k, v)` (breaking zero-adapter drop-in parity with `flexible-logger`, `safe-socket`, and `distributed-config`), `go/pkg/spec` imported `universal-logger` directly, and `trace.HTTPMiddleware` mutated shared process-wide logger metadata from concurrent HTTP requests.
   - Python `microservice_toolbox.logger.facade.UniLog` duplicated `universal-logger`'s facade and could distort `sys._getframe(3)` caller resolution; Rust `trait Logger` lacked `#[track_caller]`, defaulted to noisy stdout `DefaultLogger`, and invoked `unilog_rs::UniLog::new` with a mismatched 5-argument signature; C++ `Logger` lacked automatic call-site file/line/function capture.
   - `conn_manager`, `messaging` (NATS), and `teleremote` emitted `INFO` / false `ERROR` (on graceful NATS close) instead of canonical `LOGON`/`LOGOUT`, and emitted unthrottled reconnect warnings; Python/Rust CLI Docker Guards used bare `print()`/`println!()`.
2. **Upstream C ABI v1 Drift & Dual-Go-Runtime Safety**:
   - `microservice-toolbox` manifests and FFI wrappers trailed `distributed-config@bd2eb0b` and `safe-socket@9f1a5e6` (`DISTCONF_ABI_VERSION`, `DistConf_GetLastErrorCode`, `Lookup`, `SafeSocket_GetABIVersion`, `SafeSocket_ReceiveAlloc` + RAII `SafeSocket_FreeBuffer`).
   - C++ `SafeSocketBridge.hpp` called `dlclose()` on Go `c-shared` libraries (violating [[ADR-002-Static-Loading-Law|ADR-002]]), `~DistConfig()` leaked callback registry entries, and `NotificationClient.hpp` spawned a new OS thread via `std::async` on every alert send (while direct main-thread calls collided with `libdistconf`'s Go runtime TLS on macOS Darwin).
3. **Dead Code & Cross-Domain Leakage**:
   - Unused `terminal_ui.{go,py,rs}`, Go `FmtLogger`, `GetPrimaryInterfaceIP` across all 4 languages, `NewManagedConnectionRaw`, `EstablishConnectionRaw`, `ParseCLIArgs`, `new_network_manager_with_config`, `wiretap.record_mcp_tool_call`, hardcoded `log_shipper -> watchdog_agent` capability aliasing, `cpp/Makefile` + `cpp/bin/`, and `helpers.h` added maintenance surface.
   - `mcp_ai_config.py` (IDE MCP JSON repair exclusively consumed by `08-Squad-Agent`) leaked domain tooling into the generic Tier-2 infrastructure SDK.
4. **Hot-Path Overhead & WireTap Default-On Footprint**:
   - WireTap defaulted to enabled (`true`) even in unconfigured unit tests/CLI tools, executed regular expressions on every payload summary (even clean payloads without secrets), built string-concatenated `edgeKey` maps in Go, formatted `SafeSocket` framing strings per packet, and allocated timers inside disabled gRPC interceptors.
   - Rust `get_hostname()` spawned a `hostname` subprocess and fell back silently to `"localhost"`; Go `TeleClient` closed `cmdChan` concurrently with writers and used deprecated `grpc.Dial`.
5. **Out-of-AppConfig Environment Leaks & Silent Fallbacks**:
   - `STRICT_LOGGER`, `CONTAINER`, `BASTIEN_TLS_MODE`, `BASTIEN_TLS_CA_FILE`, `BASTIEN_TLS_DIR`, `"unknown-service"`, CLI override fallback `target = "config_server"`, empty TLS `serverName -> "localhost"`, CWD `./public.pem` in `APP_ENV=production`, and hardcoded `TeleClient` registration identity `"127.0.0.1":targetPort` violated strict `AppConfig` dynamism.
6. **Build, Test & Governance Drift**:
   - `.gitignore` ignored `Cargo.lock`, root `ARCHITECTURE.md` and `TESTING.md` were absent, `python/tests/test_teleremote.py` risked hangs from unguarded `grpc.aio.server()` teardown and bind/close port races, `FEAT-001..005` lacked `type: behavior-spec` / `feature_id` for the Obsidian hub Dataview table, and stale Dependabot branches / `restore*` tags remained on origin.

## 2. Decision Drivers
- **Zero Modifications to Upstream Repos**: Preserve `safe-socket` and `distributed-config` untouched; align `microservice-toolbox` strictly against their published C ABI v1 contracts and commit SHAs.
- **Harmonized Automatic Caller Metadata Across Languages**: Keep `Logger` pure (11 canonical levels, non-owning, zero `AddMetadata`/`Close`) while guaranteeing automatic `file`/`line`/`func`/`module` capture in Go, Python, Rust, and C++17.
- **Measured Hot-Path Efficiency**: Achieve `0 B/op, 0 allocs/op` on disabled WireTap, enabled WireTap steady-state fast-path, clean payload summary sanitization, disabled gRPC interceptors, and atomic `ManagedConnection.Write()`, backed by reproducible `go test -bench=. -benchmem` benchmarks.
- **Mechanical Anti-Regression**: Enforce Tier-2 dynamism in `./fleet.sh audit` via `TOOLBOX_ENV_OR_FALLBACK_LEAK` alongside Tier-0 (`SAFE_SOCKET_ENV_LEAK`) and Tier-1 (`DISTCONF_ENV_OR_FALLBACK_LEAK`).

## 3. Decision Outcome

### A. Pure 11-Level Non-Owning Logger & Automatic Caller Metadata (`FEAT-009`)
- Standardized Go, Python, Rust, and C++17 `Logger` interfaces to the 11 active `flexible-logger` levels (`Debug`, `Stream`, `Info`, `Logon`, `Logout`, `Trade`, `Schedule`, `Report`, `Warning`, `Error`, `Critical`) with no `Close()` and no `AddMetadata(...)`, backed by shared zero-alloc silent `NoOpLogger` singletons.
- Decoupled `go/pkg/spec` from `universal-logger`, removed per-request logger mutation from `trace`, propagated `AppConfig.SetLogger` to `distributed-config` and `conn_manager` -> `safe-socket`, and harmonized automatic caller metadata:
  - **Go**: Zero-wrapper direct injection into `flexible-logger` (`runtime.Caller`).
  - **Python**: Direct re-export of `unilog.facade.UniLog` and `unilog.listeners.ConfigUpdateListener` (zero wrapper frame; `sys._getframe(3)` captures exact caller `file`, `line`, `func`, `module`).
  - **Rust**: `#[track_caller]` on all 11 `trait Logger` & `UniLogger` methods + `derive_rust_module_from_file`, fixing the 6-argument `unilog_rs::UniLog::new` ABI v2 call.
  - **C++17**: Default `SourceLocation::Current()` (`__builtin_FILE`, `__builtin_LINE`, `__builtin_FUNCTION`) + `DeriveCppModule` + header-only `logger::UniLogAdapter<TUniLog>`.
- Verified end-to-end by Zone-2 `sandbox-testing/02-Scenarios/go/microservice_toolbox_logger_dropin_test.go` (`TestMicroserviceToolboxLoggerDropIn_*`), proving bidirectional compile-time parity, accurate caller metadata, lifecycle isolation, and `< 40` total Cap'n Proto frames across 100 framed transfers + 100 config reads.

### B. C ABI v1 Alignment & Dual-Go-Runtime Safety (`FEAT-002`, `FEAT-005`)
- Synced lockfiles to `distributed-config@bd2eb0ba5d58`, `safe-socket@9f1a5e69a41a`, `universal-logger@de0dc50dbe0c`, and Rust `libloading = "0.9"` (removing `Cargo.lock` from `.gitignore`).
- Added `DISTCONF_ABI_VERSION = 1` verification and explicit `Lookup(section, key)` across Go, Python, Rust, C++, and VBA (`DISTCONF_ERR_KEY_NOT_FOUND = 3` vs error), while preserving Python's single-Go-runtime reuse of `libunilog` when already loaded.
- Switched Rust (`safesock_ffi.rs`) and C++ (`SafeSocketBridge.hpp`) to `SafeSocket_GetABIVersion` + `SafeSocket_ReceiveAlloc` with RAII `SafeSocket_FreeBuffer`, removed forbidden `dlclose` (`ADR-002`), fixed `~DistConfig()` registry cleanup, and introduced a single persistent worker thread in C++ `NotifBridgeLoader` (zero per-send OS thread spawns + Darwin dual-Go-runtime TLS isolation).

### C. WireTap Default-Off Fast-Path, Hot-Path Optimizations & Canonical Logging (`FEAT-008`, `FEAT-004`)
- Changed WireTap initial state to **disabled (`false`)** across all 4 SDKs until `ConfigureFromConfig` / `SetEnabled(true)` enables it, added zero-regex ASCII case-folding pre-scans to `SanitizePayloadSummary`, Go comparable struct `edgeKey`, cached framing strings, compare-before-store pointers, zero-alloc disabled gRPC interceptors, 60s-throttled push failure `WARNING`s, and deterministic `Shutdown()` / `shutdown_reporter()` / `ShutdownReporter()`.
- Measured Go `-benchmem` results (`darwin/amd64`, `i5-7360U @ 2.30GHz`):
  - `BenchmarkUnaryClientInterceptor_Disabled`: `1.342 ns/op`, `0 B/op`, `0 allocs/op`
  - `BenchmarkManagedConnectionWrite_AtomicFastPath`: `8.739 ns/op`, `0 B/op`, `0 allocs/op`
  - `BenchmarkWireTapRecordEvent_Disabled`: `17.31 ns/op`, `0 B/op`, `0 allocs/op`
  - `BenchmarkWireTapRecordEvent_EnabledFastPath`: `625.6 ns/op`, `0 B/op`, `0 allocs/op`
  - `BenchmarkSanitizePayloadSummary_FastPathClean`: `1,942 ns/op`, `0 B/op`, `0 allocs/op`
- Standardized `LOGON`/`LOGOUT` across `conn_manager`, NATS (`MarkClosing` / `CloseGracefully` / `DrainGracefully`), and `teleremote`; 30s-throttled reconnect `WARNING`s (`DEBUG` in-between, `ERROR` on finite exhaustion); fixed Rust `ConnectionMode::Indefinite` parity (`reconnect_with_limit(-1)`); fixed Go `TeleClient` `sync.WaitGroup` teardown + `grpc.NewClient` + authentic local `(host, port)` identity (`SetLocalEndpoint` / `NewTeleClientFromConfig` / `from_config`); wired Go `NotificationClient` to `AppConfig` mTLS `DialTransportCredentials`.

### D. Pure Dynamism, Dead-Code Pruning & Mechanical Gate (`FEAT-001`, `FEAT-003`, `FEAT-006`)
- Removed `STRICT_LOGGER`, `CONTAINER`, `BASTIEN_TLS_*` env reads, `"unknown-service"`, CLI `target = "config_server"`, `"localhost"` hostname/SNI fallbacks (replacing Rust `Command::new("hostname")` with Unix `gethostname` FFI), CWD `./public.pem` in production, and dead modules (`terminal_ui.*`, `FmtLogger`, `GetPrimaryInterfaceIP`, `ParseCLIArgs`, `NewManagedConnectionRaw`, `EstablishConnectionRaw`, `new_network_manager_with_config`, `record_mcp_tool_call`, `log_shipper` alias).
- Relocated `mcp_ai_config.py` to its sole consumer `obsidian-brain/08-Squad-Agent/src/utils/mcp_ai_config.py`.
- Added mechanical compliance rule `TOOLBOX_ENV_OR_FALLBACK_LEAK` (`audit_tier2_toolbox_dynamism_impl`) in `08-Squad-Agent`.

## 4. Consequences
- **Positive**: Zero-adapter drop-in logger interoperability across all 5 core repositories with automatic caller metadata, `0 B/op` disabled & steady-state WireTap/conn_manager hot paths, safe C ABI v1 memory/TLS lifecycles, zero-hang Python gRPC tests, clean repo/GitHub hygiene, and mechanical anti-regression enforcement.
- **Trade-off**: Callers that previously relied on WireTap being active without calling `BootstrapService` / `init_microservice` / `ConfigureFromConfig` / `SetEnabled(true)` must now enable WireTap explicitly; CLI `--host`/`--port` overrides without `--name` or `common.name` now fail fast instead of mutating `capabilities.config_server`.

---
*Back-link:* [[06-Microservices/Microservice-Toolbox-Hub]]
*Linked Nodes:* [[ADR-002-Static-Loading-Law]], [[ADR-004-Safe-Socket-Dual-Mode-AutoTLS-Pure-Config-And-Zero-Copy-FFI]], [[ADR-005-Distributed-Config-Atomic-RCU-Epoch-OCC-Scoped-Keys-And-Cached-FFI]], [[FEAT-001-Docker-Guard]], [[FEAT-002-Polyglot-Parity]], [[FEAT-003-CLI-Priority]], [[FEAT-004-Connection-Resilience]], [[FEAT-005-In-Memory-Mirroring]], [[FEAT-006-Service-Bootstrap-ConfigMode-And-CLI-Shadow-Flags]], [[FEAT-007-Declarative-ServiceSpec-ExchangeContracts-And-Schema-SSoT]], [[FEAT-008-WireTap-Real-Time-Transport-Telemetry-And-Redaction]], [[FEAT-009-Drop-In-Logger-Decoupling-And-Polyglot-Conformance-Vectors]]
