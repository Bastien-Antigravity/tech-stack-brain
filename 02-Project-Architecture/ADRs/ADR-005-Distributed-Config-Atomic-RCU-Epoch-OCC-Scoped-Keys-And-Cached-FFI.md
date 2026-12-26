---
microservice: ecosystem-wide
type: adr
status: accepted
date: 2026-12-26
tags:
- '#zone/3-fleet'
- '#service/ecosystem-wide'
- '#service/distributed-config'
- '#service/obsidian-brain'
- '#state/accepted'
- '#type/adr'
- '#domain/configuration'
- '#domain/architecture'
---
# 📜 ADR-005: Distributed-Config Atomic RCU Hot-Paths, Epoch-Aware OCC, Drop-In Logger, Root-Confined Keys & Cached C ABI v1

## 1. Context and Problem Statement
During the Release-Candidate (RC) hardening review of `distributed-config` (Tier-1 configuration, secrets, live-sync, and polyglot FFI engine), six architectural, hot-path, and operational gaps were identified across the Go core, C ABI bridge, and polyglot bindings:

1. **Hot-Path Allocations, Redundant Locks & Standalone OCC TOCTOU**:
   - `Config.getAddr` allocated a new lowercased/normalized string on every capability lookup via `normalizeCapIdentifier` and performed multiple independent atomic snapshot loads; `MergeCapabilities` double-cloned the map on the uncontended first CAS attempt.
   - `ConfigProtoHandler.GetLastSeenVersion()` acquired `sync.RWMutex` on every version read instead of reading lock-free atomics, and `requestRouter.nextID()` used `fmt.Sprintf`.
   - `StandaloneStrategy` performed OCC version checks and `Set`/`Delete` mutations across separate lock acquisitions, leaving a concurrent TOCTOU race.
2. **Dead Code & Strategy Duplication**:
   - `src/strategies/test.go` existed solely as a thin pass-through wrapper around `CloudStrategy`; `LoadConfigFromFileSafe`, `SetOnSyncReceived`/`SetOnResponse`, and `HandleOutgoing` were unused dead APIs; legacy subdirectory `standalone.yaml` symlinks and `distconf/libdistconf/helpers.h` polluted the repository structure.
3. **Out-of-Scope Environment Coupling & Silent Fallbacks**:
   - `src/utils/logger.go` inspected `STRICT_LOGGER`; `src/network/client.go` silently substituted `"127.0.0.1"` when `Common.PublicIP` was empty; and `src/loader/loader.go` allowed CWD `./public.pem` lookup even when `APP_ENV=production`.
4. **Tier-1 Logger Propagation & Reconnect Log Storms**:
   - `core.Config.Logger` was a plain struct field (unsafe for concurrent runtime swaps), could not be injected before `Load()` without mutating fields post-hoc, did not propagate live logger swaps down into `safe-socket` `SocketConfig.Logger`, and emitted unthrottled reconnect messages on every retry tick during `config-server` outages.
5. **CGO Bridge Edge Cases & Polyglot SDK Drift**:
   - `cmd/libdistconf/main.go` lacked a version constant (`DISTCONF_ABI_VERSION`), `runtime.LockOSThread()`, `NULL` `*C.char` guards, handle-vs-missing-key disambiguation on `DistConf_Get`, and session refcounting around asynchronous live/registry C callbacks; `cgo_bridge.GetCapability` marshaled JSON twice; `syncConfigEnvFromC` only mirrored `CONFIG_PATH`/`SHARED_CONFIG_PATH`.
   - The Rust SDK executed `libloading::Symbol` `dlsym` lookups on every FFI call and pinned `libloading 0.8` without a committed `Cargo.lock`; the Python SDK was monolithic and lacked `try/finally` `DistConf_FreeString` protection and `~/.bastien/lib` memoized loading; C++ `examples/ffi_validation.cpp` violated `ADR-002` by calling `dlclose`.
6. **Documentation Drift**:
   - `README.md`, `quick-overview/`, `FEAT-001`, `FEAT-002`, `FEAT-003`, and `07-Configuration-Standard.md` drifted from source-of-truth code (e.g., staging `RequireFile: false` Environment-First parity, retired `config/[exe_name].yaml` 6-step search, retired `RESET` env var, and missing root `ARCHITECTURE.md` / `TESTING.md`).

## 2. Decision Drivers
- Keep `distributed-config` a **pure Tier-1 library** depending strictly on Tier-0 `safe-socket` with zero upper-tier imports and zero hidden environment/IP fallbacks (enforced mechanically via `./fleet.sh audit`).
- Guarantee **`0 B/op, 0 allocs/op`** on hot-path `Get(section, key)` and `GetVersion()`, `1 allocs/op` on `GetAddress()`, and race-free single-lock standalone OCC under `-race`.
- Preserve 100% backward compatibility across Go (`universal-logger`, `microservice-toolbox`, `config-server`) and C ABI v1 (`DISTCONF_ABI_VERSION = 1`) polyglot consumers (Python, Rust, C++, VBA) while honoring `ADR-002` (never `dlclose`).

## 3. Decision Outcome

### A. Lock-Free Atomic RCU Hot-Paths & Single-Lock Standalone OCC (`FEAT-013`)
- Replaced allocating `normalizeCapIdentifier` with zero-alloc `equalCapSlug(a, b)` and refactored `getAddr` to load `(caps, live)` once per lookup (`BenchmarkConfig_GetAddress_OwnAndPeer`: `1 allocs/op`).
- Eliminated first-attempt double-cloning in `MergeCapabilities` and `MergeCapabilitiesDefaults`.
- Converted `ConfigProtoHandler.lastSeenVersion` and `lastAckedVersion` to `atomic.Uint64` (lock-free `0 B/op` `GetVersion()` via `BenchmarkConfig_GetVersion`) and switched `requestRouter.nextID()` to `strconv.AppendUint`.
- Added single-lock `ApplyLocalSetWithOCC` and `ApplyLocalDeleteWithOCC` on `core.Config` (serialized under `writeMu`), closing standalone OCC races (`TestConfig_ApplyLocalSetAndDeleteWithOCC_ConcurrentRace`).
- Consolidated `TestStrategy` into `NewTestStrategy()` in `src/strategies/cloud.go` (`src/strategies/test.go` removed) and pruned dead `LoadConfigFromFileSafe`, `SetOnSyncReceived`/`SetOnResponse`, and `HandleOutgoing`.

### B. Canonical 11-Level Non-Owning Drop-In Logger & Safe-Socket Propagation (`FEAT-014`)
- Standardized `utils.Logger` (aliased at root `distributed_config.Logger`) to the canonical 11 active Printf-style methods (`Debug`, `Stream`, `Info`, `Logon`, `Logout`, `Trade`, `Schedule`, `Report`, `Warning`, `Error`, `Critical`) with **no `Close()` method** and a shared zero-alloc `defaultNoOpLogger` singleton.
- Stored the live logger behind `atomicLogger atomic.Pointer[utils.Logger]` (`SetLogger` / `GetLogger`), exposed `NewEWithLogger` (wired through `microservice-toolbox` `LoadConfigWithLogger` and `AppConfig.SetLogger`), and preserved mutex-guarded `ParentOnLiveConfUpdate` / `ParentOnRegistryUpdate` across `Reload()`.
- Injected `configLoggerProxy{cfg}` into `safe-socket` `SocketConfig.Logger` inside `src/network/client.go`, emitted canonical `LOGON` on connect and `LOGOUT` on unexpected drops, and throttled repeated offline `Watch()` warnings to `30s` (`DEBUG` on intermediate retries).

### C. Pure Dynamism, Production Key Confinement & Mechanical Audit Gate
- Removed `STRICT_LOGGER` from `src/utils/logger.go`, removed the hardcoded `"127.0.0.1"` `publicIP` fallback in `src/network/client.go`, and guarded `./public.pem` CWD lookup in `src/loader/loader.go` behind `APP_ENV != "production"` (matching `src/secret/crypto.go` `os.OpenRoot` scoped key confinement).
- Added mechanical compliance rule `DISTCONF_ENV_OR_FALLBACK_LEAK` (`audit_tier1_distconf_dynamism_impl`) in `obsidian-brain/08-Squad-Agent` to block any future regression across `src/{core,facade,factory,network,strategies,utils}`.

### D. Hardened C ABI v1 (`DISTCONF_ABI_VERSION = 1`) & Cached Polyglot SDKs
- Exported `DISTCONF_ABI_VERSION = 1` and `DistConf_GetABIVersion()` in `cmd/libdistconf/main.go`, enforced `runtime.LockOSThread()`, `NULL` `*C.char` -> `DISTCONF_ERR_INVALID_INPUT`, `GetChecked` (`DISTCONF_ERR_INVALID_HANDLE` vs `DISTCONF_ERR_KEY_NOT_FOUND`), single-marshal `GetCapability` via `ResolveCapability`, wrap-safe `FacadeId`, extended `syncConfigEnvFromC` (`CONFIG_PATH`, `SHARED_CONFIG_PATH`, `BASTIEN_PRIVATE_KEY_PATH`, `BASTIEN_KEYS_DIR`, `BASTIEN_PUBLIC_KEYS_DIR`, `NAME`), and `AcquireSession`/`ReleaseSession` refcounting around live/registry C callbacks.
- Refactored Python (`distconf/python/distconf/{errors.py,client.py,__init__.py}`, memoized `_LIB_CACHE`, `try/finally` `DistConf_FreeString`, context manager), upgraded Rust (`libloading = "0.9"`, committed `Cargo.lock`, one-time cached `LoadedLibrary` function pointers), hardened C++ (`DistConf.hpp` move-only RAII + `detail::TakeCString`, removed forbidden `dlclose`), and achieved full cross-language parity (`abi_version`, `is_valid`, `apply_file_override`).

## 4. Consequences
- **Positive**: Lock-free `0 B/op` core `Get`/`GetVersion`, `1 allocs/op` capability address resolution, zero-`dlsym` Rust FFI, race-free standalone OCC and CGO callback teardown, clean drop-in logger propagation without circular dependencies or recursive log amplification, and mechanically enforced Tier-1 dynamism.
- **Trade-off**: Callers that want an explicit `PublicIP` advertised during `auto-hello` must configure `common.public_ip` (or `PUBLIC_IP`/`HOST_IP`); empty `PublicIP` is now preserved verbatim instead of guessing `"127.0.0.1"`.

---
*Linked Nodes:* [[07-Configuration-Standard]], [[ADR-002-Static-Loading-Law]], [[ADR-004-Safe-Socket-Dual-Mode-AutoTLS-Pure-Config-And-Zero-Copy-FFI]], [[FEAT-001-Configuration-Discovery]], [[FEAT-003-Multi-Profile-Strategies]], [[FEAT-013-Epoch-Aware-OCC-And-Three-State-Write-Outcomes]], [[FEAT-014-Drop-In-Logger-Propagation-And-Reconnect-Observability]]
