---
microservice: ecosystem-wide
type: adr
status: accepted
date: 2026-12-30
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
# 📜 ADR-008: Microservice-Toolbox RC2 Lock-Free Hot-Path Stabilization, 2-Stage Python `.venv` SoC & Runtime FFI Decoupling

## 1. Context and Problem Statement
Following [[ADR-006-Microservice-Toolbox-Drop-In-Logger-C-ABI-v1-Alignment-And-WireTap-Fast-Path|ADR-006]], a Release-Candidate 2 (RC2) stabilization audit of Tier-2 `microservice-toolbox` (Go, Python, Rust, C++17/C11, VBA) and the workspace build orchestrator identified five concrete reliability, hot-path, and boundary issues:

1. **Workspace `go.work` Toolchain Drift**: Root `go.work` remained pinned at `go 1.25.8` while all 14 workspace modules upgraded to `go 1.26.12`, and both `docker-deployment/scripts/operations.py` (`CANONICAL_GO_VERSION`) and `setup_ide.py` (`ensure_go_work`) overwrote `go.work` back to `1.25.8` (omitting `sandbox-testing/02-Scenarios/private-go`), breaking `./fleet.sh rebuild local`.
2. **Unnecessary Locks & Boilerplate on Hot and Cold Paths**:
   - C++ `AppConfig::resolveCLIOverrideAddr` acquired `std::shared_lock(data_mutex_)` before checking immutable constructor-initialized `cli_override_target_`, and `ManagedConnection::LoadSocket()` locked `socket_state_mutex_` on every `Send()`/`Receive()`/`IsConnected()` frame.
   - Go `AppConfig.Status()` held `statusMu sync.RWMutex` instead of a lock-free `atomic.Pointer[ConfigStatus]`, and `ManagedConnection` introduced `bgMu sync.Mutex` + `bgClosed` + `bgWg` on top of existing `closing` and `reconnectingBg` atomics.
   - Rust `LifecycleManager` wrapped cleanup hooks in a 35-line manual `CatchUnwindFuture` `Future::poll` implementation instead of delegating panic isolation natively to `tokio::spawn` (`JoinError::is_panic()`).
   - Python, Rust, and C++17 `ManagedConnection` formatted `"SafeSocket/TCP (<profile>)"` strings on every enabled WireTap packet instead of precomputing immutable `wiretap_framing` on `Endpoint`.
3. **Python `.venv` Bootstrap vs. Runtime Initialization Coupling**: Microservices calling `bootstrap_microservice` before `init_microservice` repeated directory scans, `_bastien_workspace.pth` writes, and `PATH` prepends, while `init_microservice` checked `libunilog` before enforcing `.venv` re-exec and alignment.
4. **C++ Compile/Link Coupling to `libdistconf`**: C++ targets previously required bundled `libdistconf.h` and link-time `libdistconf` linkage even for header-only consumers, instead of matching `SafeSocketBridge.hpp` and `NotificationClient.hpp` via pure runtime `dlopen`/`LoadLibraryA`.
5. **WireTap Startup Discovery Ergonomics, `TeleClient` Log Storms & Residual Dead Surface**:
   - Operators wanted a short bounded boot discovery window (`6s` default) on non-hub microservices so `web-interface` learns live topology immediately at startup before honoring `wiretap_enabled: false`, without adding hot-path clock checks or bloated public getter/setter APIs.
   - Go and Rust `TeleClient` emitted unthrottled `INFO`/`WARNING` storms on offline reconnects and missed `LOGOUT` on unexpected mid-stream disconnect; C++ `AppConfig::SyncFromBridge()` logged `INFO` on every live sync.
   - Zero-consumer wrappers (`new_network_manager_with_config`, `new_network_manager_with_logger`, `new_client_with_target`), orphan `integration/go.mod`, and legacy out-of-`AppConfig` env vars (`APP_LOGGER_PROFILE`, `BASTIEN_ALLOW_NATIVE_CONFIG_FALLBACK`, `BASTIEN_REQUIRE_FFI_CONFIG`) remained after explicit `ConfigMode` adoption.

## 2. Decision Drivers
- **Zero Hot-Path Locks or Allocations**: Strictly enforce `15-Safe-By-Design-Invariants.md` — never lock mutexes around immutable or atomic state, and keep WireTap boot-window expiry entirely inside the 2s background reporter.
- **Minimal Public API Surface**: Govern operational behavior through `AppConfig` keys (`local.wiretap_startup_window_ms`, `ConfigMode`) rather than adding public runtime mutators or retaining zero-consumer wrappers.
- **Strict Separation of Concerns (Python `.venv` & C++ Runtime FFI)**: Keep OS/virtualenv bootstrapping separate from runtime SDK initialization and eliminate link-time coupling to CGO shared libraries.
- **Cross-OS Proof**: Validate across both native macOS (`darwin/amd64`) and Linux (`linux/amd64` Docker containers) in addition to centralized CI/release runners.

## 3. Decision Outcome

### A. Dynamic Workspace `go.work` Resolution (`1.26.12`)
- Updated root `go.work` to `go 1.26.12` and updated `docker-deployment/scripts/operations.py` (`_detect_go_version`, `_sync_go_work`) and `modes/local/ide/setup_ide.py` (`ensure_go_work`) to select the highest `go X.Y[.Z]` directive across active workspace `go.mod` files (canonical fallback `1.26.12`) and include `sandbox-testing/02-Scenarios/private-go`.

### B. Lock-Free Hot-Path & Concurrency Simplification
- **Go**: Replaced `AppConfig.statusMu` with `atomic.Pointer[ConfigStatus]` (`7.47 ns/op, 0 B/op, 0 allocs/op`) and replaced `ManagedConnection`'s `bgMu`/`bgClosed`/`bgWg` with sequentially consistent `closed atomic.Bool` + `bgDone atomic.Pointer[chan struct{}]`.
- **C++17**: Checked immutable `cli_override_target_.empty()` lock-free before acquiring `data_mutex_` in `AppConfig::resolveCLIOverrideAddr`, switched `ManagedConnection::LoadSocket()` to lock-free `std::atomic_load(&socket_)` (paired with `std::atomic_store` inside cold-path `socket_state_mutex_` swaps), and precomputed `Endpoint::wiretap_framing`.
- **Rust & Python**: Replaced Rust's custom `CatchUnwindFuture` with native `tokio::spawn` `JoinError::is_panic()` panic isolation and precomputed immutable `Endpoint.wiretap_framing` across Python and Rust.

### C. Strict 2-Stage Python `.venv` SoC & C++ Pure Runtime `dlopen` (`FEAT-010`)
- **Python**: Made `bootstrap_microservice` idempotent per `(pid, repo_root)` with deduplicated `PATH` prepends, and ordered `init_microservice` to delegate Stage-1 `.venv`/FFI alignment before probing `libunilog`.
- **C++17**: `DistConf.hpp` loads `libdistconf` purely at runtime via `dlopen`/`LoadLibraryA` with ABI v1 verification (`DISTCONF_ABI_VERSION == 1`) and zero compile/link library dependency (`libdistconf.h` removed).

### D. Config-Only WireTap Boot Discovery Window, Canonical Logging & Surface Pruning
- **WireTap**: Removed zero-consumer `SetStartupWindow`/`GetStartupWindow` public APIs across all 4 languages; kept config-only `local.wiretap_startup_window_ms` (`6000ms` default, `0` disables; `web_interface` strictly disabled; explicit `WARNING` on malformed values) plus monotonic `seq` ordering and JSON quoted-key redaction, expiring solely inside the background reporter loop (`0` hot-path overhead). Resolved `_WIN32` `COMPUTERNAME` and `_getpid()` in C++ `BuildInstanceID`.
- **Logging & Dynamism**: Harmonized Go and Rust `TeleClient` with Python (`INFO` on `attempt == 0`, `DEBUG` on retries, 30s-throttled `WARNING`s with suppressed counts, `LOGOUT` on unexpected mid-stream disconnect); downgraded C++ `SyncFromBridge()` to `DEBUG`; retired `APP_LOGGER_PROFILE`, `BASTIEN_ALLOW_NATIVE_CONFIG_FALLBACK`, and `BASTIEN_REQUIRE_FFI_CONFIG`; deleted orphan `integration/go.mod`, `python/build/`, and zero-consumer wrappers (`new_network_manager_with_config`, `new_network_manager_with_logger`, `new_client_with_target`), preserving `new_manager_with_logger` (`# compat:reexport`) for `09-RAG-Engine` and `08-Squad-Agent`.
- **Drop-In Logger Verification**: Extended Zone-2 `TestMicroserviceToolboxLoggerDropIn_*` (`wiretap`, `network.GRPCServer`, `teleremote`) and added companion Zone-1 drop-in non-ownership + caller-location tests in Python, Rust, and C++17.

## 4. Consequences
- **Positive**: Zero hot-path lock regressions, smaller API surface, idempotent Python `.venv` startup, zero link-time C++ `libdistconf` coupling, unblocked multi-module Go `1.26.12` workspace builds, zero `validate-compliance --strict-imports --strict-lean` violations, and verified native macOS + Linux `x86_64` execution.
- **Trade-off**: Callers that previously relied on legacy `BASTIEN_ALLOW_NATIVE_CONFIG_FALLBACK=true` or `APP_LOGGER_PROFILE` must use canonical `CONFIG_MODE=REMOTE_OPTIONAL` / `LOCAL_ONLY` and `LOGGER_PROFILE`.

---
*Back-link:* [[06-Microservices/Microservice-Toolbox-Hub]]
*Linked Nodes:* [[ADR-006-Microservice-Toolbox-Drop-In-Logger-C-ABI-v1-Alignment-And-WireTap-Fast-Path]], [[FEAT-006-Service-Bootstrap-ConfigMode-And-CLI-Shadow-Flags]], [[FEAT-008-WireTap-Real-Time-Transport-Telemetry-And-Redaction]], [[FEAT-009-Drop-In-Logger-Decoupling-And-Polyglot-Conformance-Vectors]], [[FEAT-010-Python-Local-Venv-SoC-And-Runtime-FFI-Decoupling]]
