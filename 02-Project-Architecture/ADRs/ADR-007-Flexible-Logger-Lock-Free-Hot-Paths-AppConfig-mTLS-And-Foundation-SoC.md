---
microservice: ecosystem-wide
type: adr
status: accepted
date: 2026-12-28
tags:
- '#zone/3-fleet'
- '#service/ecosystem-wide'
- '#service/flexible-logger'
- '#service/obsidian-brain'
- '#state/accepted'
- '#type/adr'
- '#domain/observability'
- '#domain/architecture'
---
# 📜 ADR-007: Flexible-Logger Lock-Free Async Hot Paths, Single-Alloc Serializers, AppConfig mTLS & Foundation SoC

## 1. Context and Problem Statement
Following Release-Candidate (RC) hardening of Tier-0 `safe-socket` ([[ADR-004-Safe-Socket-Dual-Mode-AutoTLS-Pure-Config-And-Zero-Copy-FFI|ADR-004]]), Tier-1 `distributed-config` ([[ADR-005-Distributed-Config-Atomic-RCU-Epoch-OCC-Scoped-Keys-And-Cached-FFI|ADR-005]]), and Tier-2 `microservice-toolbox` ([[ADR-006-Microservice-Toolbox-Drop-In-Logger-C-ABI-v1-Alignment-And-WireTap-Fast-Path|ADR-006]]), a full RC audit of Tier-2 `flexible-logger` identified six architectural, hot-path, dynamism, diagnostic, and hygiene gaps:

1. **Broken Foundation Wiring (`AppConfig = nil` in `conn_manager`)**:
   - `src/profiles/common.go` manually unmarshaled `serverCap{IP, Port}` and initialized `conn_manager.NewPerformanceStrategy(nil)` / `NewCriticalStrategy(nil)` with `AppConfig = nil`.
   - Consequently, `conn_manager.EstablishConnection` never received `local.<svc>.tls` certificates or `common.tls_mode` (breaking `strict` / cross-node mTLS to `log-server:9020` and `notif-server:1026`), and network sinks never refreshed target endpoints when `LiveConfig` migrated a peer's IP/port.
2. **Hot-Path Contention, Allocation Overhead & DebloatSentinel Finding**:
   - `AsyncSink.Write()` and `RemoteNotifier.Notify()` acquired `sync.RWMutex.RLock` on every log/alert solely to guard channel closure, and `RemoteNotifier.worker()` wrapped an `atomic.Bool.Store` inside `rn.mu.Lock()` (triggering `DebloatSentinel`'s `[High] Concurrency Bloat` finding at `remote_notifier.go:287`).
   - `LogEngine.logInternal` invoked `fmt.Sprintf` unconditionally even when `len(args) == 0` (allocating unnecessarily and corrupting literal `%` characters into `%!(NOVERB)`) or when `universal-logger` called `Log(level, "%s", msg)`.
   - `LogEngine` sampling used legacy global-locked `math/rand`, and `MultiSink` flattened child errors to strings requiring prefix parsing (`strings.Split`) inside `entry_dispatch.go`.
   - `TextSerializer` consumed `5,770 ns/op`, `1,152 B/op`, and `24 allocs/op` (`[]rune` conversions, 3 `strings.ReplaceAll` passes, `fmt.Sprintf` boxing, `[]string` metadata joins).
   - `CapnpSerializer` and `RemoteNotifier.serialize` never called `msg.Release()` on `capnp.SingleSegment(nil)` messages (leaking Cap'n Proto pooled arenas to GC on every encode) and populated empty text pointers (`7,454 ns/op`, `1,955 B/op`, `7 allocs/op`).
3. **Out-of-AppConfig Environment Coupling & Duplicated Helpers**:
   - `src/helpers/paths.go` duplicated 50 lines of `microservice-toolbox/go/pkg/utils.GetBaseDir()`, read `DOCKER_ENV`, hardcoded `"/var/log/fleet/<service>"`, and silently fell back to `"application.log"`.
   - `src/profiles/builder.go` hardcoded `10MB`/`5-backup` rotation and `2s`/`60s` async timeouts without exposing `ProfileSpec` or `AppConfig` `local.*` tuning hooks.
4. **Non-Canonical Internal Diagnostics & False TimescaleDB Error Noise**:
   - `AsyncSink.maybeTriggerDropAlert` called `error_handler.ReportInternalError` (level `ERROR=10`) on buffer drops, causing `watchdog-agent` to ship transient drop alerts to TimescaleDB as `ERROR` incidents instead of canonical `WARNING=9`.
   - `builder.go` (7 sites) and `rolling_file.go` (1 site) wrote raw unstructured `fmt.Fprintf(os.Stderr, ...)` without UTC timestamps, hostnames, or canonical 8-column levels.
5. **Dead Code, Scratch CLIs & Polyglot Release Bloat**:
   - Four scratch CLIs under `cmd/` (`cmd/test-log-server` hardcoding `127.0.0.2` and `LOG_SERVER_PORT`/`NOTIF_SERVER_PORT`), `src/test_utils/mock_server.go` (unused externally), `GetDefaultLogPath()`, and `.dockerignore` polluted a pure Go library.
   - `.github/workflows/release.yml` ran Python 3.12 wheel packaging and FFI `.so/.dylib/.dll` uploads; root `ARCHITECTURE.md` and `TESTING.md` were absent; GitHub retained 5 stale `dependabot/*` branches, 2 open PRs, `restore*` tags, 2 untagged Draft Releases, and a diverged `main` branch.
6. **BDD & Hub Governance Drift**:
   - `FEAT-001..006` used `type: spec` without `feature_id`, leaving `Flexible-Logger-Hub.md`'s Dataview table empty; `FEAT-003`/`FEAT-005` drifted on caller/notification thresholds and `tcp-hello` vs `auto-hello`.

## 2. Decision Drivers
- **Zero Circular Go Package Dependencies**: Keep `flexible-logger` cleanly layered in Tier 2 — importing only cycle-free `microservice-toolbox/go/pkg/{config,conn_manager,connectivity,logger,schemas,utils}` (never `bootstrap` or `universal-logger`) while keeping key-value `Metadata` maps and CGO FFI strictly in `universal-logger`.
- **Measured Hot-Path Gains**: Eliminate all hot-path mutexes in `AsyncSink`/`RemoteNotifier` and prove latency/allocation improvements via reproducible `go test -bench=. -benchmem`.
- **100% Backward Compatibility & Mechanical Enforcement**: Preserve existing `New*Logger` constructors, verify zero-adapter drop-in parity in Zone-2 `sandbox-testing`, and enforce Tier-2 dynamism via `FLEXIBLE_LOGGER_ENV_OR_FALLBACK_LEAK` in `./fleet.sh audit`.

## 3. Decision Outcome

### A. Lock-Free `AsyncSink` & `RemoteNotifier` State Machines + Engine/Serializer Hot Paths
- Replaced `sync.RWMutex`/`sync.Mutex` across `AsyncSink` and `RemoteNotifier` with a lock-free atomic 64-bit `writeState`/`sendState` gate (`closingBit = 1 << 63` + active in-flight enqueuer counter + drained channel barrier) and `atomic.Pointer` callbacks/connection handles, resolving `DebloatSentinel`'s High finding (`0` findings across `flexible-logger`) and pruning the resolved entry from `debloat_baseline.json`.
- Added 0-arg (literal-`%` safe) & `"%s"` zero-alloc formatting in `LogEngine.logInternal`, migrated sampling to lock-free `math/rand/v2`, and switched `MultiSink` to `errors.Join` with recursive `errors.Is` unwrapping in `isOnlyBufferFullErr`.
- Rewrote `TextSerializer` to stream directly into a single pre-sized `[]byte` buffer with `AppendFormat` and zero-alloc ASCII/UTF-8 rune-width padding (preserving exact `watchdog-agent/src/shipper/parser.go` column offsets and Rust `log-server` parity).
- Added `defer msg.Release()` to `CapnpSerializer.Serialize` and `RemoteNotifier.serialize` (recycling `capnp.SingleSegment(nil)` arenas back to `capnp` internal pools) and omitted empty optional text pointers.

Measured Go `-benchmem` before vs. after (`darwin/amd64`, `Intel Core i5-7360U @ 2.30GHz`, Go `1.25.8`):

| Benchmark | Before | After | Improvement |
| :--- | :--- | :--- | :--- |
| `BenchmarkTextSerializer` | `5,770 ns/op`, `1,152 B/op`, `24 allocs/op` | `536.3 ns/op`, `352 B/op`, `1 allocs/op` | **10.8x faster, -69% B/op, -96% allocs** |
| `BenchmarkCapnpSerializer` | `7,454 ns/op`, `1,955 B/op`, `7 allocs/op` | `4,674 ns/op`, `816 B/op`, `4 allocs/op` | **-37% latency, -58% B/op, -43% allocs** |
| `BenchmarkLogEngine_NoSampling` | `1,161 ns/op`, `320 B/op`, `3 allocs/op` | `870.1 ns/op`, `322 B/op`, `3 allocs/op` | **-25% latency** |
| `BenchmarkLogEngine_ZeroArgFastPath` | *(new)* | `647.2 ns/op`, `288 B/op`, `1 allocs/op` | **0 engine allocs (mock copy only)** |

### B. `AppConfig`-Bound mTLS, Zero-Overhead `LiveConfig` Endpoint Failover & Config-First Dynamism (`FEAT-007`)
- Deleted `serverCap`, `resolveServerCap`, and `publicIPPtr`; added `ProfileSpec.AppConfig`, `scopedAppConfigForTransport` (non-mutating view mapping `local.<svc>.tls` and `common.tls_mode` into `conn_manager.EstablishConnection`), and `liveCapWriter` (0-alloc happy-path `Write()`, refreshing `ManagedConnection.UpdateEndpoint` from `AppConfig.GetListenAddr` on error/reconnect while preserving `auto-hello:<service>` and never clobbering `OnLiveConfUpdate`).
- Replaced bespoke path logic in `src/helpers/paths.go` with `microservice-toolbox/go/pkg/utils.GetBaseDir()` and config-first `ResolveLogPath` (`FilePath` -> `LogDir` -> `AppConfig local.<svc>.log_dir`/`local.log_dir` -> `LOG_DIR` -> `GetBaseDir()/logs`), removing `DOCKER_ENV`, `/var/log/fleet`, `"application"`, and `GetDefaultLogPath()`.
- Added `models.ParseLevelStrict(s)` and mechanical compliance rule `FLEXIBLE_LOGGER_ENV_OR_FALLBACK_LEAK` in `08-Squad-Agent`.

### C. Canonical Internal Diagnostics & Pure Drop-In SoC Verification (`FEAT-008`)
- Enriched `src/error_handler/fallback_logger.go` with startup-cached Hostname/PID and canonical `ReportInternalWarning` (`9`), `ReportTransientReconnectWarning` (`9`), `ReportInternalError` (`10`), and `ReportInternalCritical` (`11`), downgrading `AsyncSink.BufferOverflow` from `ERROR` to `WARNING` and eliminating all raw `fmt.Fprintf(os.Stderr, ...)` calls in `builder.go` and `rolling_file.go`.
- Pruned `cmd/*` (migrating `TestLogServerConnection` and `BenchmarkLogServerThroughput` to `tests/integration_test.go`), `src/test_utils/`, and `.dockerignore`; cleaned `.github/workflows/release.yml` to pure-Go verification; added root `ARCHITECTURE.md` and `TESTING.md`.
- Added Zone-2 `sandbox-testing/02-Scenarios/go/flexible_logger_dropin_test.go` proving zero-adapter 11-level drop-in parity across `safe-socket`, `distributed-config`, `microservice-toolbox`, and `universal-logger`, strict metadata/lifecycle SoC, caller attribution, live `log_server` failover, SSoT `LoggerMsg` + `NotifierMsg` delivery, and `< 40` frame anti-recursion.

## 4. Consequences
- **Positive**: 10.8x faster `1 alloc/op` text formatting, 58% smaller Cap'n Proto allocation footprint, zero hot-path mutexes (`0` DebloatSentinel findings), working strict/remote mTLS and live `LiveConfig` endpoint failover, clean `watchdog-agent` error-shipper signal-to-noise ratio, mechanically enforced dynamism, and clean pure-Go repo/GitHub hygiene.
- **Trade-off**: Callers that previously depended on implicit `DOCKER_ENV=true -> /var/log/fleet/<svc>` without setting `LOG_DIR` or `local.<svc>.log_dir` must provide `LOG_DIR` (already standard across all `docker-compose.yaml` services) or `local.<svc>.log_dir` in `AppConfig`.

---
*Back-link:* [[06-Microservices/Flexible-Logger-Hub]]
*Linked Nodes:* [[ADR-004-Safe-Socket-Dual-Mode-AutoTLS-Pure-Config-And-Zero-Copy-FFI]], [[ADR-005-Distributed-Config-Atomic-RCU-Epoch-OCC-Scoped-Keys-And-Cached-FFI]], [[ADR-006-Microservice-Toolbox-Drop-In-Logger-C-ABI-v1-Alignment-And-WireTap-Fast-Path]], [[FEAT-001-Log-Levels-Filtering]], [[FEAT-002-Sink-Strategies]], [[FEAT-003-Metadata-Enrichment]], [[FEAT-004-Object-Pooling]], [[FEAT-005-Independent-Notification]], [[FEAT-006-Network-Serialization]], [[FEAT-007-Declarative-Profiles-AppConfig-Resilience-And-Throttled-Alerts]], [[FEAT-008-Drop-In-Engine-SoC-And-Foundation-Parity]]
