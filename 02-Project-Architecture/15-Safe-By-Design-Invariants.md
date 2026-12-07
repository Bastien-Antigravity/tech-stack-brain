---
microservice: ecosystem-wide
type: architecture
status: active
tags:
- '#zone/3-fleet'
- '#domain/architecture'
- '#layer/standard'
- '#type/architecture'
- '#state/active'
- '#service/ecosystem-wide'
---
# 15. Safe-by-Design Invariants & Concurrency Invariant Ledger
*Generated: 2026-12-07 10:46:18 UTC | Target: `/Users/imac/Desktop/Bastien-Antigravity`*

> [!IMPORTANT]
> This ledger establishes what is **formally safe by design** without locks, mutexes, or defensive double-checking.
> AI agents and developers must consult this matrix before adding concurrency primitives or redundant validation.

## 📊 Summary of Invariants
- **Level 1 (Memory & Primitives)**: 451 verified atomic / immutable structures.
- **Level 2 (Runtime Concurrency)**: 484 verified channel-transferred / asyncio-cooperative workflows.
- **Level 3 (Component Boundaries)**: Automated interface audit found 1 low-usage/dead interface advisory item(s).
- **Level 4 (Fleet & Transports)**: Wire-format & database constraint guarantees.

## 🔬 Level 1: Hardware & Memory Primitives (Zero Mutex Required)
| File | Line | Identifier | Architecture Reason |
| :--- | :--- | :--- | :--- |
| `log_writer.rs` | L25 | `AtomicBool` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `log_writer.rs` | L29 | `AtomicU64` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `log_writer.rs` | L46 | `AtomicBool` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `log_writer.rs` | L75 | `AtomicBool` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `log_writer.rs` | L175 | `AtomicBool` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `reorder_test.rs` | L24 | `AtomicU64` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `reorder_test.rs` | L28 | `AtomicU64` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `ring_buffer.rs` | L15 | `AtomicU64` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `ring_buffer.rs` | L25 | `AtomicU64` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `ring_buffer.rs` | L38 | `AtomicU64` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `transactional_writer.rs` | L20 | `AtomicBool` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `transactional_writer.rs` | L34 | `AtomicBool` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `transactional_writer.rs` | L50 | `AtomicBool` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `transactional_writer.rs` | L62 | `AtomicBool` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `transactional_writer.rs` | L280 | `AtomicBool` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `transactional_writer.rs` | L304 | `AtomicBool` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `settings.rs` | L17 | `AtomicBool` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `settings.rs` | L34 | `AtomicBool` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `settings.rs` | L52 | `AtomicBool` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `terminal_ui.rs` | L14 | `AtomicU64` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `terminal_ui.rs` | L23 | `AtomicU64` | Hardware-level atomic instruction. Requires zero mutex or RwLock wrapping. |
| `initialize.go` | L30 | `atomic.Int32` | Hardware-level atomic operations (cache-coherency barrier). Requires zero mutex locking. |
| `framed_tcp_connection.go` | L46 | `atomic.Int64` | Hardware-level atomic operations (cache-coherency barrier). Requires zero mutex locking. |
| `framed_tcp_connection.go` | L47 | `atomic.Int64` | Hardware-level atomic operations (cache-coherency barrier). Requires zero mutex locking. |
| `framed_tcp_connection.go` | L48 | `atomic.Int64` | Hardware-level atomic operations (cache-coherency barrier). Requires zero mutex locking. |

## ⚡ Level 2: Runtime Concurrency Models (CSP & Cooperative Scheduling)
| File | Line | Identifier | Concurrency Model Reason |
| :--- | :--- | :--- | :--- |
| `udp_connection.go` | L69 | `chan struct` | CSP message passing transfers memory ownership. The receiving goroutine is the sole owner (zero mutex needed). |
| `udp_server.go` | L61 | `chan *UdpSocket` | CSP message passing transfers memory ownership. The receiving goroutine is the sole owner (zero mutex needed). |
| `udp_server.go` | L62 | `chan error` | CSP message passing transfers memory ownership. The receiving goroutine is the sole owner (zero mutex needed). |
| `udp_server.go` | L63 | `chan struct` | CSP message passing transfers memory ownership. The receiving goroutine is the sole owner (zero mutex needed). |
| `heartbeat_connection.go` | L47 | `chan struct` | CSP message passing transfers memory ownership. The receiving goroutine is the sole owner (zero mutex needed). |
| `heartbeat_connection.go` | L139 | `chan struct` | CSP message passing transfers memory ownership. The receiving goroutine is the sole owner (zero mutex needed). |
| `reliable_connection.go` | L69 | `chan struct` | CSP message passing transfers memory ownership. The receiving goroutine is the sole owner (zero mutex needed). |
| `socket_server.go` | L325 | `chan struct` | CSP message passing transfers memory ownership. The receiving goroutine is the sole owner (zero mutex needed). |
| `telemetry_wrapper.go` | L73 | `chan TelemetryEvent` | CSP message passing transfers memory ownership. The receiving goroutine is the sole owner (zero mutex needed). |
| `manager.go` | L84 | `chan error` | CSP message passing transfers memory ownership. The receiving goroutine is the sole owner (zero mutex needed). |
| `manager.go` | L111 | `chan os` | CSP message passing transfers memory ownership. The receiving goroutine is the sole owner (zero mutex needed). |
| `connection.go` | L73 | `chan struct` | CSP message passing transfers memory ownership. The receiving goroutine is the sole owner (zero mutex needed). |
| `client.go` | L84 | `chan *grpc_client` | CSP message passing transfers memory ownership. The receiving goroutine is the sole owner (zero mutex needed). |
| `client.go` | L85 | `chan struct` | CSP message passing transfers memory ownership. The receiving goroutine is the sole owner (zero mutex needed). |
| `trace.py` | L136 | `async def __call__()` | Runs on single-threaded event loop. Pure synchronous statements are atomic relative to other coroutines. |
| `trace.py` | L156 | `async def send_with_header()` | Runs on single-threaded event loop. Pure synchronous statements are atomic relative to other coroutines. |
| `facade.py` | L74 | `async def __anext__()` | Runs on single-threaded event loop. Pure synchronous statements are atomic relative to other coroutines. |
| `facade.py` | L126 | `async def async_debug()` | Runs on single-threaded event loop. Pure synchronous statements are atomic relative to other coroutines. |
| `facade.py` | L127 | `async def async_info()` | Runs on single-threaded event loop. Pure synchronous statements are atomic relative to other coroutines. |
| `facade.py` | L128 | `async def async_warning()` | Runs on single-threaded event loop. Pure synchronous statements are atomic relative to other coroutines. |
| `facade.py` | L129 | `async def async_error()` | Runs on single-threaded event loop. Pure synchronous statements are atomic relative to other coroutines. |
| `facade.py` | L130 | `async def async_critical()` | Runs on single-threaded event loop. Pure synchronous statements are atomic relative to other coroutines. |
| `facade.py` | L141 | `async def async_logon()` | Runs on single-threaded event loop. Pure synchronous statements are atomic relative to other coroutines. |
| `facade.py` | L142 | `async def async_logout()` | Runs on single-threaded event loop. Pure synchronous statements are atomic relative to other coroutines. |
| `facade.py` | L143 | `async def async_trade()` | Runs on single-threaded event loop. Pure synchronous statements are atomic relative to other coroutines. |

## 🌐 Level 4: Fleet & Network Boundary Invariants
- **Wire Serialization**: Cap'n Proto / Protobuf ensure strict byte-level type guarantees at socket ingress.
- **Database Engine**: PostgreSQL `obsidiandb` handles uniqueness via unique indexes & `ON CONFLICT`.
- **Transport Mesh**: SafeSocket & NATS maintain auto-reconnection pools; manual retry loops are prohibited.
