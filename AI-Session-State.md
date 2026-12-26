---
microservice: tech-stack
type: session-state
status: active
last-updated: 2026-09-16
Mission-ID: TECH-STACK-AUDIT-2026-09-16
tags:
- '#zone/3-fleet'
- '#service/tech-stack'
- '#type/session-state'
- '#state/active'
---

# 📚 Tech Stack - AI Session & State

## 🎯 Active Status
- **Current Mission**: Authoritative ecosystem technical architecture documentation, repository standards, and coding rules.
- **Repository Standards**: `02-Project-Architecture/03-Repository-Structure.md` documents the 10 mandatory root files, directory anatomy, quick-overview rules, and the 6 ecosystem integration touchpoints.
- **Docker Standards**: `02-Project-Architecture/12-Docker-Deployment-Standards.md` governs multi-stage containerization, network definitions, and watchtower labels.

- **2026-12-07 (Safe-by-Design Ledger Refresh)**: Regenerated `02-Project-Architecture/15-Safe-By-Design-Invariants.md` using the upgraded precision `debloat-audit` engine across the workspace.


---

## 2026-12-14 (UTC) — Architecture Standards Code-Truth Alignment (Mission: `CODE-DOC-PARITY-2026-12-14`)
- **Role**: `DocMaintainer` / `Sentinel`
- **Summary**: Corrected code-vs-doc drift in `02-Project-Architecture/Global-Architecture-Rules.md` and `07-Configuration-Standard.md`:
  - Removed retired `nilaway`/mutation-testing reference and illegal `go work init` Dockerfile rule in `Global-Architecture-Rules.md`, replacing them with the active 5-engine `./fleet.sh audit` gate and lockfile-exact `GOWORK=off` builds; resolved contradictory gRPC lifecycle sentence.
  - Removed retired `Auto-Skeleton` claim in `07-Configuration-Standard.md`, corrected Go `OnLiveConfUpdate` callback type (`map[string]map[string]string`), replaced `appConfig.Config.Capabilities` with `appConfig.CapabilitiesSnapshot()`, documented `${VAR:default}` + `${VAR:-default}`, updated the 5-tier private key hierarchy (`os.OpenRoot`), corrected VBA `UnmarshalLocal` (`GetLocal`), and removed cross-library Go-heap overclaim.


---

## 2026-12-26 (UTC) — Ecosystem `testdb` Database Isolation Standard
- Codified the 3-database PostgreSQL/TimescaleDB topology (`maindb`, `obsidiandb`, `testdb`) and mandatory `testdb` isolation rule across `02-Project-Architecture/Global-Architecture-Rules.md` and `02-Project-Architecture/10-Testing-Sandbox-Standards.md` (covering `"test_domain_brain"`, `"test_rag_engine"`, `"test_rag_kms_ext"`, `"clean-dest-brain"`, `"mock-vault"`, and all `test_*`/`mock-*`/`*-sandbox-*` schemas).
