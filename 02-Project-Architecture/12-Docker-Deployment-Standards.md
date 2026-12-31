---
title: Docker & Container Deployment Standards
type: architecture
status: active
microservice: ecosystem-wide
tags:
- '#zone/3-fleet'
- '#service/ecosystem-wide'
- '#state/active'
- '#type/architecture'
---

# 🐳 Docker & Container Deployment Standards

This document defines the authoritative architecture, build guidelines, and operational principles for containerized microservices across the Bastien-Antigravity ecosystem.

---

## 1. Single Source of Truth for Fleet Orchestration

All multi-service compositions, production releases, and container networking topology are centrally managed within:
`docker-deployment/docker-compose.yaml`

- **Authoritative Orchestrator**: The Python-driven fleet manager (`docker-deployment/scripts/fleet.py` via `./fleet.sh` / `fleet.cmd`) is the single canonical entry point for container operations (`./fleet.sh docker`, `./fleet.sh production`, `./fleet.sh compile --docker`).
- **No Divergent Fleet Manifests**: Microservices must not create competing top-level multi-container compositions. Fragment compose files in individual repositories (if kept for isolated module development) must strictly conform to canonical ports and syntax.

---

## 2. Dockerfile Design & Standalone Buildability

Every microservice that runs containerized must provide a production-ready `Dockerfile` in its repository root satisfying these non-negotiable rules:

### A. Standalone Build Rule
Running `docker build -t <image> .` from the repository root **MUST** succeed without requiring external filesystem mounts or assuming parent directory access.

### B. Lockfile-Exact Multi-Stage Build Standards (`GOWORK=off`, `--locked`, `fleet-ffi.lock`)
Because committed `go.mod`, `Cargo.toml`, and `requirements*.txt` files are strictly prohibited from containing local filesystem overrides (`GO_LOCAL_REPLACE_POLLUTION`, `RUST_LOCAL_PATH_POLLUTION`, `PYTHON_LOCAL_PATH_POLLUTION`), Dockerfiles MUST build strictly from committed lockfiles and pinned commit SHAs — **never** cloning floating branches (`git clone -b develop/main/master`) or overriding lockfiles with `go work init` (enforced by `DOCKERFILE_UNPINNED_GIT_CLONE`, `DOCKERFILE_GOWORK_OVERRIDE`, and `master-docker-publish.yml`):

#### 1. Go Microservices (`golang:1.26-alpine` → `alpine:3.20`)
```dockerfile
# === BUILD STAGE ===
FROM golang:1.26-alpine AS builder

LABEL org.opencontainers.image.source="https://github.com/Bastien-Antigravity/<service-name>"

RUN apk add --no-cache git ca-certificates tzdata

ENV GOPRIVATE="github.com/Bastien-Antigravity/*" \
    GOWORK=off

WORKDIR /src
COPY go.mod go.sum ./
RUN --mount=type=secret,id=fleet_token \
    set -eu; \
    if [ -s /run/secrets/fleet_token ]; then \
      export GIT_CONFIG_GLOBAL=/tmp/fleet.gitconfig; \
      TOKEN=$(tr -d '[:space:]' < /run/secrets/fleet_token); \
      git config --file "$GIT_CONFIG_GLOBAL" url."https://x-access-token:${TOKEN}@github.com/Bastien-Antigravity/".insteadOf "https://github.com/Bastien-Antigravity/"; \
    fi; \
    trap 'rm -f /tmp/fleet.gitconfig' EXIT; \
    retry() { n=0; until "$@"; do n=$((n + 1)); [ "$n" -ge 4 ] && return 1; echo "Download failed (attempt $n/4), retrying in $((n * 5))s..." >&2; sleep $((n * 5)); done; }; \
    retry go mod download && \
    go mod verify

COPY . .

RUN VERSION=$(tr -d '[:space:]' < VERSION.txt) && test -n "${VERSION}" && \
    CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w -X 'github.com/Bastien-Antigravity/microservice-toolbox/go/pkg/version.BuildVersion=${VERSION}'" -o /<service-name>-bin ./cmd/<service-name>

# === RUNTIME STAGE ===
FROM alpine:3.20
LABEL org.opencontainers.image.source="https://github.com/Bastien-Antigravity/<service-name>"
RUN apk add --no-cache ca-certificates tzdata
WORKDIR /<service-name>
COPY --from=builder /<service-name>-bin /<service-name>/<service-name>
COPY --from=builder /src/VERSION.txt /<service-name>/VERSION.txt
ENTRYPOINT ["/<service-name>/<service-name>"]
```

#### 2. Rust Microservices (`rust:1.91-alpine` → `alpine:3.20`)
- Fetch and compile strictly against the committed lockfile: `cargo fetch --locked && cargo build --release --locked`.
- Copy the compiled release binary (`--chmod=755`) and `VERSION.txt` into `alpine:3.20` with `LABEL org.opencontainers.image.source`.

#### 3. Python + CGO Microservices (`golang:1.26-bookworm` → `python:3.12-slim-bookworm`)
- Copy `fleet-ffi.lock` and fetch each shared CGO repository (`universal-logger`, `distributed-config`, `safe-socket`, `microservice-toolbox`) by its exact pinned 40-char commit SHA using BuildKit `--mount=type=secret,id=fleet_token` with `GOWORK=off` and `go mod download && go mod verify`.
- Compile `libunilog.so`, `libdistconf.so`, and `libsafesocket.so` (`-buildmode=c-shared`), install pinned ecosystem Python packages into `/app/.venv` (`python -m pip`), copy `VERSION.txt`, and export `LD_PRELOAD=/usr/local/lib/libunilog.so` along with `LIBUNILOG_PATH`, `LIBDISTCONF_PATH`, and `LIBSAFESOCKET_PATH`.

### C. Host-Native Supervisor vs. Containerized Log Shipper
`watchdog-agent`'s process-supervision daemon (`--mode=all` / `--supervise=true`) operates on native host PIDs and host symlinks under Mode 1 (`./fleet.sh local`). Inside Docker/Production compose stacks, the same image runs strictly in stateless shipper mode (`log-shipper` via `--mode=shipper`, `--supervise=false`, `--rest=false`), tailing the shared `fleet-logs` volume into `obsidiandb` (`watchdog_agent.fleet_error_logs`).

---

## 3. Network Architecture & Port Allocations

To prevent port collision across native host execution and Docker containers:

1. **Host Execution (`local`)**:
   Binds directly to `127.0.0.1`.
2. **Container Host Port Mapping (`docker`)**:
   Containers bind to host loopback alias `127.0.0.2` via `${HOST_IP:-127.0.0.2}` (or `HOST_IP=0.0.0.0` in production VPS mode):
   ```yaml
   ports:
     - "${HOST_IP:-127.0.0.2}:${WB_PORT:-5000}:${WB_PORT:-5000}"
   ```
3. **Inter-Container Communication**:
   All services communicate over the named bridge network `teleremote-network` using service aliases (e.g. `http://config-server:3306`, `nats://nats-server:4222`, `postgresql://timescale-db:5432`).

### Canonical Port Registry:
| Service | Container Internal Ports | Protocol | Docker Host Port (`docker-compose`) |
| :--- | :--- | :--- | :--- |
| `web-interface` | `5000` | HTTP | `5000` |
| `tele-remote` | `1863` | gRPC | `1863` |
| `config-server` | `3306` (TCP), `3307` (gRPC), `3308` (REST) | SafeSocket / gRPC / REST | `3306` (TCP sync) |
| `notif-server` | `1026` (TCP), `1027` (gRPC), `1029` (REST) | SafeSocket / gRPC / REST | `1026`, `1027`, `1029` |
| `log-server` | `9020` (TCP), `9021` (gRPC) | SafeSocket / Tonic | `9020` (TCP log sink) |
| `nats-server` | `4222` (TCP), `8222` (HTTP) | NATS | `4222`, `8222` |
| `timescale-db` | `5432` | PostgreSQL | `5432` |
| `rag-engine` | `8090` (MCP), `8082` (Dash), `8091` (gRPC) | SSE / HTTP / gRPC | `8090`, `8082`, `8091` |
| `squad-agent` | `8085` (REST/MFE), `8087` (gRPC) | HTTP / gRPC | `8085`, `8087` |

---

## 4. Configuration Separation & Zero Plaintext Secrets

1. **Capability vs. Local Slice Separation**:
   - **Central Authority (`config-server`)**: Advertises *network capabilities* (service aliases, ports, shared broker/database endpoints) across `teleremote-network`. It does NOT duplicate service-private internal logic.
   - **Service-Private Slices (`modes/docker/config/services/<service>.yaml`)**: Each microservice mounts its own minimal configuration slice holding its internal parameters (e.g. LLM models, private tokens, local workers) and connects to `config-server:3306` to receive shared capabilities dynamically.
2. **Production Slices**:
   Service configuration is mounted read-only from `docker-deployment/modes/docker/config/services/<service>.yaml`.
2. **Ciphertext Standard**:
   All passwords, API keys, and bot tokens must use `ENC(...)` ciphertext.
3. **Private Key Mounting**:
   Services decrypt secrets on-demand using the master RSA key mounted at runtime:
   ```yaml
   volumes:
     - ${BASTIEN_PRIVATE_KEY_PATH:-/etc/bastien/private.pem}:/etc/bastien/private.pem:ro
   ```
4. **Zero-Knowledge Web Interface**:
   Public-facing dashboards (`web-interface`) **MUST NOT** mount the master private key `/etc/bastien/private.pem`.

---

## 5. Canonical Log Directory Standard (`LOG_DIR` & `DOCKER_ENV`)

All Go/Python (`flexible-logger` / `universal-logger`) and Rust (`log-server`) services resolve their file log destination using one deterministic precedence chain:

1. **Explicit `LOG_DIR` Environment Variable (Highest Priority)**: Always honored verbatim across native, Docker, and test environments.
2. **Docker Auto-Detection (`DOCKER_ENV=true`)**: When `LOG_DIR` is unset and `DOCKER_ENV=true`:
   - Microservices (`flexible-logger`) default to `/var/log/fleet/<service_name>` (`<service_name>.log`).
   - Aggregator (`log-server`) defaults to `/var/log/log-server` (`_main.log`).
3. **Native Host Default**: `<executable_parent>/logs` (`*/logs/*.log`).

Compose stacks explicitly mount `fleet-logs:/var/log/fleet/<service>` with `LOG_DIR=/var/log/fleet/<service>` on microservice containers, keep `log-server` on its own persistent `log-server-logs:/var/log/log-server` volume so aggregated `_main.log` files do not duplicate per-container logs in `/var/log/fleet`, and mount `fleet-logs:/var/log/fleet:ro` on `log-shipper` (whose own logs write to `shipper-state` via `LOG_DIR=/watchdog-agent/state/logs`).
