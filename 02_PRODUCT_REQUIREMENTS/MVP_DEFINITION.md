# MVP Definition

| Field | Value |
|---|---|
| **Doc ID** | `PRD-008` |
| **Owner** | Senior Product Manager |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L2 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | PROD-003, PRD-001 |

## MVP Release Definition (`v0.1.0`)
**Included:** All `Must` requirements (`REQ-001`–`REQ-016`, `REQ-019`–`REQ-024`) and `Should` requirements (`REQ-017`–`REQ-018`).
**Deployment:** Local self-hosted `docker compose up` on Windows 11 + WSL2 Ubuntu (8 GB RAM, CPU-only).
**Excluded:** Kafka, Elasticsearch, Kubernetes, autonomous remediation, inline gateway proxying, mandatory LLM/GPU.
**Release Gate:** All Phase 00–10 exit gates `PASS` (or `PASS WITH APPROVED LIMITATIONS` signed by Project Owner).
