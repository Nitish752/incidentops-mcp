# Performance Requirements

| Field | Value |
|---|---|
| **Doc ID** | `QA-005` |
| **Owner** | AI Infrastructure Engineer |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L2 |
| **Handling** | Restricted / Security Review |
| **Related IDs** | REQ-019, REQ-020 |

## Resource & Latency Budgets (Windows 11 + WSL2 Ubuntu, 8 GB RAM)
- **Container Memory Ceiling:** `<= 3,584 MB` total RSS across all 4 containers (target `~2.4 GB`).
- **Batch Ingest (100 events):** `<= 500 ms` p95.
- **Timeline Reconstruction (500 events):** `<= 300 ms` p95.
- **Report Generation (Markdown/JSON):** `<= 1,000 ms` p95.
