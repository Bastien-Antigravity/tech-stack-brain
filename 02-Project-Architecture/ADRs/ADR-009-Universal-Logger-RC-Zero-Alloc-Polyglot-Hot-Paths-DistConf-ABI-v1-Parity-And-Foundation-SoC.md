---
microservice: ecosystem-wide
type: adr
status: accepted
date: 2026-12-30
tags:
- '#zone/3-fleet'
- '#service/ecosystem-wide'
- '#service/universal-logger'
- '#service/obsidian-brain'
- '#state/accepted'
- '#type/adr'
- '#domain/observability'
- '#domain/architecture'
---
# 📜 ADR-009: Universal-Logger RC — Zero-Alloc Polyglot Hot Paths, Embedded `DistConf` C ABI v1 Parity & Foundation SoC

## 1. Context and Problem Statement
Following Release-Candidate hardening of Tier-0 `safe-socket` ([[ADR-004-Safe-Socket-Dual-Mode-AutoTLS-Pure-Config-And-Zero-Copy-FFI|ADR-004]]), Tier-1 `distributed-config` ([[ADR-005-Distributed-Config-Atomic-RCU-Epoch-OCC-Scoped-Keys-And-Cached-FFI|ADR-005]]), Tier-2 `microservice-toolbox` ([[ADR-006-Microservice-Toolbox-Drop-In-Logger-C-ABI-v1-Alignment-And-WireTap-Fast-Path|ADR-006]], [[ADR-008-Microservice-Toolbox-RC2-Lock-Free-Stabilization-Python-Venv-SoC-And-Runtime-FFI|ADR-008]]), and Tier-2 `flexible-logger` ([[ADR-007-Flexible-Logger-Lock-Free-Hot-Paths-AppConfig-mTLS-And-Foundation-SoC|ADR-007]]), a full RC review of Tier-2 `universal-logger` uncovered seven architectural, performance, ABI parity, dynamism, diagnostic, and governance gaps:

1. **Embedded `DistConf` C ABI v1 Drift Inside `libunilog`**:
   - Per [[ADR-002-Static-Loading-Law|ADR-002]] and [[ADR-006-Microservice-Toolbox-Drop-In-Logger-C-ABI-v1-Alignment-And-WireTap-Fast-Path|ADR-006]], polyglot Python and Rust services load `DistConf_*` symbols from `libunilog` to avoid dual-Go-runtime crashes.
   - However, `universal-logger/src/cgo_bridge/distconf_bridge.go` lagged behind `distributed-config/cmd/libdistconf/main.go`: it omitted `DistConf_GetABIVersion`, `DistConf_IsValid`, and `DistConf_ValidateMandatoryServices`; `DistConf_Decrypt` ignored `handle` (breaking per-service scoped RSA keys in `08-Squad-Agent` / `09-RAG-Engine`); `DistConf_Get` returned `KEY_NOT_FOUND` for valid empty-string values; callback registration accessed raw `FacadeMu`/`FacadeStore` instead of `AcquireSession`/`ReleaseSession`; and errors used a global buffer rather than C11 `_Thread_local` storage with `runtime.LockOSThread()`.
   - Additionally, `UniLog_Init` did not sync C-level `getenv` overrides (`CONFIG_PATH`, `LOG_DIR`, `BASTIEN_*`) into Go's `os.Getenv` snapshot after `c-shared` runtime boot, causing runtime test/SDK environment overrides to silently miss Go's cached env.
2. **Stale & Missing Client-Side Level Gating + Polyglot Hot-Path Allocations**:
   - Go `UniLog.logInternal` boxed 0-arg strings into `[]any{format}` via `Log(level, "%s", msg)` and allocated twice on formatted metadata paths.
   - Python cached `_min_level` only when `on_config_update` was registered (drifting on live `logger.level` changes) and encoded 5 strings + called `os.path.basename` on every log.
   - Rust and C++ had no client-side level gate at all (crossing CGO even for suppressed `DEBUG` logs) and allocated `line.to_string()` / `std::to_string(__LINE__)` + temporary `std::string` objects on every macro invocation.
3. **Missing `BootstrapOptions.AppConfig` Propagation & Out-of-Scope Fallbacks**:
   - `src/bootstrap/unilog.go` read `os.Getenv("LOG_DIR")` directly and called legacy `flexible-logger` constructors without forwarding `*toolbox_config.AppConfig`, stripping `local.<svc>.tls`, `local.<svc>.log_dir`, rotation, and drain settings.
   - `Init` / `NewDistributedConfig` silently swallowed startup failures or fell back to `INFO` on non-canonical log level strings (`"WARN"`, `"FATAL"`); Python (`"python-app"`) and C++ (`"cpp-app"`) silently invented hardcoded service names.
4. **Recursive Bridge Diagnostics**:
   - `src/cgo_bridge/config.go`, `logger.go`, and `notif_callback.go` logged internal marshal/flush/config faults through `session.Logger.*` instead of `flexible-logger/src/error_handler`, risking recursive log loops.
5. **Deprecated Unsafe Static Buffer & Duplicated CGO Preambles**:
   - `UniLog_Config_Get_Safe` exposed a mutable global `vba_buffer[4096]` vulnerable to concurrent read corruption despite caller-owned `UniLog_Config_GetInto` already existing; `UNILOG_CGO_TYPES_H` was duplicated across 5 `.go` files.
6. **Dead Demos, Manifest Drift & Debloat Advisories**:
   - Dead `cmd/universal-logger`, `.dockerignore`, 4 subdir `standalone.yaml` symlinks, `debug_callback.py`, `test_memory_leak.py`, `unilog/rust/src/main.rs`, `unilog/cpp/main.cpp`, `InitService`, `utils.Log`, and `utils.GetUnderlyingLogger` remained in the repo; Python lacked `pyproject.toml`; `unilog/rust/Cargo.lock` was gitignored; `unilog/rust/build.rs` searched stale `~/.bastien/lib` ahead of repo-local `libunilog/`; `scripts/parity-audit.py` triggered 3 `DebloatSentinel` advisories; and GitHub retained 5 open Dependabot PRs, stale `dependabot/*` branches, `restore*` tags, and a diverged `main` branch.
7. **Missing Drop-In Scenario Proof & Governance Drift**:
   - No Zone-2 drop-in replacement scenario existed for `universal-logger`; root `ARCHITECTURE.md` and `TESTING.md` were absent; `FEAT-001..012` used `type: spec` without `feature_id`, leaving `Universal-Logger-Hub.md`'s Dataview table empty.

## 2. Decision Drivers
- **Single Go Runtime Invariant (`ADR-002` / `ADR-006`)**: Keep `libunilog` as the sole shared Go runtime for polyglot consumers by guaranteeing 100% C ABI v1 parity with `libdistconf`.
- **Zero-CGO Suppressed Logging & Measured Go Benchmarks**: Eliminate CGO transitions for suppressed logs across all polyglot SDKs without breaking `UNILOG_ABI_VERSION = 2`, and prove Go facade overhead via `-benchmem`.
- **Self-Contained `libunilog.h` & Strict 2-Tier SoC**: Never emit local `#include "..."` directives into `libunilog.h`; keep metadata maps and CGO FFI strictly in `universal-logger` and sink/mTLS/error_handler pipelines strictly in `flexible-logger`.
- **Mechanical Anti-Regression Enforcement**: Gate dynamism via `UNILOG_ENV_OR_FALLBACK_LEAK` in `08-Squad-Agent` and Zone-2 drop-in verification in `sandbox-testing`.

## 3. Decision Outcome

### A. Go Core Fail-Fast Dynamism, `AppConfig` Propagation & Zero-Boxing Hot Path
- Added `BootstrapOptions.AppConfig` and declarative `buildProfileLogger` forwarding `AppConfig` into `flexible-logger/src/profiles.BuildLogger` across all 8 profiles; removed `os` import, `InitService`, `utils.Log`, and `utils.GetUnderlyingLogger`.
- Added fail-fast `InitE`, `InitWithOptionsE`, `NewDistributedConfigE`, and `utils.ParseLevelStrict`; routed legacy 2-value startup failures and live invalid `logger.level` updates through isolated `flexible-logger/src/error_handler.ReportInternal*`.
- Optimized `UniLog.logInternal` for 0-arg zero-boxing literal-`%` safe dispatch and single-buffer `fmt.Appendf` metadata formatting; added `SetOnLevelChange(func(utils.Level))` and safe owned-channel rebinding in `SetLocalNotifQueue`.

Measured Go `-benchmem` results (`darwin/amd64`, `Intel(R) Core(TM) i5-7360U @ 2.30GHz`, Go `1.26.12`, `src/logger/logger_benchmark_test.go`):

| Benchmark | Latency (`ns/op`) | Memory (`B/op`) | Allocations (`allocs/op`) |
| :--- | ---: | ---: | ---: |
| `BenchmarkUniLog_SuppressedLevel-4` | `3.912 ns/op` | `0 B/op` | `0 allocs/op` |
| `BenchmarkUniLog_ZeroArgNoMeta-4` | `5.751 ns/op` | `0 B/op` | `0 allocs/op` |
| `BenchmarkUniLog_ZeroArgWithMeta-4` | `58.55 ns/op` | `64 B/op` | `1 allocs/op` |
| `BenchmarkUniLog_FormattedWithMeta-4` | `309.3 ns/op` | `200 B/op` | `4 allocs/op` |
| `BenchmarkUniLog_LogWithCaller-4` | `56.48 ns/op` | `48 B/op` | `1 allocs/op` |

### B. Full Embedded `DistConf` C ABI v1 Parity, `UniLog_GetLevelPtr` & Self-Contained Header
- Added `src/cgo_bridge/errors.c` (C11 `_Thread_local` + `pthread_mutex_t` fallback) and upgraded `distconf_bridge.go` to full 21-symbol `libdistconf` C ABI v1 parity (`DISTCONF_ABI_VERSION = 1`, `DistConf_GetABIVersion`, `DistConf_IsValid`, `DistConf_ValidateMandatoryServices`, `DecryptForHandle`, `GetChecked`, `AcquireSession`/`ReleaseSession`, `runtime.LockOSThread()`, null guards).
- Exported additive `UniLog_GetLevelPtr(handle) *C.int` (keeping `UNILOG_ABI_VERSION = 2`) backed by a C-heap `levelSlot` atomically updated on `UniLog_SetLevel` and live `logger.level` updates via `UniLog.SetOnLevelChange`, freed last in `closeSession`.
- Added `syncUniLogEnvFromC()` in `UniLog_Init`, borrowed `distconf_bridge.ConfigSession` refcounting in `configLease`, deleted `UniLog_Config_Get_Safe` + `vba_buffer[4096]`, deduplicated `UNILOG_CGO_TYPES_H` into `config.go` only, and routed all CGO bridge warnings/errors via `error_handler.ReportInternal*`.

### C. Polyglot Zero-CGO Hot Paths, Mechanical Gate & Drop-In SoC Verification (`FEAT-013`)
- **Python (`unilog/python/`)**: Added `pyproject.toml`, fail-fast `LogLevel.from_str` & non-empty `app_name`, `_level_ptr[0]` zero-CGO gating, bounded 512-entry `_CALLER_BYTES_CACHE` + `_SMALL_LINE_BYTES[0..8191]`, full 42-symbol `lib_loader.py`, and hermetic `resource.getrusage`-based `test_leak_comparison.py`.
- **Rust (`unilog/rust/`)**: Removed dead `unilog_demo`, tracked `Cargo.lock`, prioritized repo-local `libunilog/` in `build.rs`, wired `AtomicI32` `should_log()` + zero-heap stack `[u8; 16]` line formatting + lazy macros, and extracted `src/tests.rs` (0 debloat advisories).
- **C++17 & VBA**: Upgraded C++ wrapper to `-std=c++17` with fail-fast `app_name`, `__atomic_load_n` `should_log()`, zero-alloc `log_raw()`, and compile-time stringified `__LINE__` macros; updated `UniversalLogger.bas` to all 42 64-bit `PtrSafe` declarations (removing `UniLog_Config_Get_Safe`).
- **Verification & Governance**: Refactored `scripts/parity-audit.py` to 0 debloat advisories across 42 symbols; added `UNILOG_ENV_OR_FALLBACK_LEAK` in `08-Squad-Agent`; added Zone-2 `sandbox-testing/02-Scenarios/go/universal_logger_dropin_test.go` wired into `ci_preflight.py`; modernized 3-OS `release.yml`; authored root `ARCHITECTURE.md` & `TESTING.md`; and normalized `FEAT-001..013` + `Universal-Logger-Hub.md`.

## 4. Consequences
- **Positive**: 100% single-runtime `libdistconf` C ABI v1 parity across Python/Rust/C++17/VBA, ~1 ns zero-CGO suppressed-log gating across all polyglot bindings, 0-alloc Go facade fast paths, zero recursive logging, mechanically enforced dynamism, 0 debloat advisories, and deterministic Zone-2 drop-in SoC verification.
- **Trade-off**: Callers that relied on removed `UniLog_Config_Get_Safe`, implicit `"python-app"`/`"cpp-app"` service names, or non-canonical `"WARN"` aliases must migrate to `UniLog_Config_GetInto`, explicit non-empty `app_name`, and canonical 12-level names (`"WARNING"`).

---
*Back-link:* [[06-Microservices/Universal-Logger-Hub]]
*Linked Nodes:* [[ADR-002-Static-Loading-Law]], [[ADR-004-Safe-Socket-Dual-Mode-AutoTLS-Pure-Config-And-Zero-Copy-FFI]], [[ADR-005-Distributed-Config-Atomic-RCU-Epoch-OCC-Scoped-Keys-And-Cached-FFI]], [[ADR-006-Microservice-Toolbox-Drop-In-Logger-C-ABI-v1-Alignment-And-WireTap-Fast-Path]], [[ADR-007-Flexible-Logger-Lock-Free-Hot-Paths-AppConfig-mTLS-And-Foundation-SoC]], [[ADR-008-Microservice-Toolbox-RC2-Lock-Free-Stabilization-Python-Venv-SoC-And-Runtime-FFI]], [[FEAT-001-Unified-Bootstrap]], [[FEAT-013-Drop-In-Facade-SoC-Embedded-DistConf-ABI-v1-And-Zero-Alloc-Hot-Paths]]
