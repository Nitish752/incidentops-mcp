# Non-Functional Requirements

| Field | Value |
|---|---|
| **Doc ID** | `PRD-004` |
| **Owner** | Principal Software Architect |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | REQ-019..REQ-024 |

## Non-Functional Requirements (21-Field Summary)

| Req ID | Business Need & Description | Category | Priority | Metric & Formula | Target | Workload / Source | Failure Threshold | Owner | Related Task & Test |
|---|---|---|---|---|---|---|---|---|---|
| `REQ-019` | **8 GB RAM WSL2 Footprint:** Full Docker Compose stack (Postgres, FastAPI, Next.js, MCP Server) MUST run within <= 3.5 GB total RAM, CPU-only. | Performance / Resource | Must | `sum(container_rss_mb)` via `docker stats` | <= 3,584 MB | Idle + 1,000-event ingest | > 4,096 MB | DevSecOps | TASK-003, TASK-082 / TEST-PERF-001 |
| `REQ-020` | **Ingest & Query Latency:** Batch ingest (100 events) <= 500 ms p95; timeline query (500 events) <= 300 ms p95 on local Docker. | Performance | Must | `p95(request_duration_ms)` | <= 500 ms ingest; <= 300 ms timeline | Local k6/pytest-benchmark | > 1,000 ms | Backend Lead | TASK-082 / TEST-PERF-002 |
| `REQ-021` | **SQLi & Path Traversal Protection:** Parameterized SQLAlchemy queries only; canonicalized export paths; strict Pydantic limits. | Security | Must | `(blocked_injection_vectors / total_vectors) * 100` | 100% blocked | OWASP SQLi/traversal corpus | < 100% | AppSec Architect | TASK-040, TASK-043 / TEST-SEC-003 |
| `REQ-022` | **Schema & Adapter Versioning:** Normalized event schema and adapters MUST be explicitly versioned (`schema_version="1.0"`). | Maintainability | Must | Version field present & backward-compat tests pass | 100% | Contract test suite | Any breaking unversioned change | MCP Engineer | TASK-011 / TEST-001 |
| `REQ-023` | **Graceful Degradation:** Malformed adapter records or unavailable optional services MUST NOT crash ingestion or API; return structured error + health status. | Reliability | Must | Service uptime during fault injection | 100% no-crash | Fault-injection suite | Unhandled 500 / crash | SRE / Backend | TASK-083 / TEST-REL-001 |
| `REQ-024` | **Reproducible Clean-Room Build:** `docker compose up --build` and `pytest` MUST succeed from clean clone on WSL2 Ubuntu. | Operability | Must | Clean build & smoke pass | 100% | Clean-room VM/WSL test | Build/migration failure | Release Manager | TASK-090 / TEST-REL-002 |
