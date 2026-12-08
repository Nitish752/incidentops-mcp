# Deployment Architecture

| Field | Value |
|---|---|
| **Doc ID** | `ARCH-005` |
| **Owner** | DevSecOps Engineer |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | REQ-019, REQ-024 |

## Local / Self-Hosted Docker Compose Topology (8 GB RAM WSL2 Target)

| Service | Image Base | Memory Limit | CPU Limit | Ports (Localhost-bound) | Healthcheck |
|---|---|---|---|---|---|
| `postgres` | `postgres:16-alpine` | `512m` | `1.0` | `127.0.0.1:5432` | `pg_isready` |
| `backend` | `python:3.12-slim` (non-root) | `768m` | `1.5` | `127.0.0.1:8000` | `GET /healthz` |
| `mcp-server` | `python:3.12-slim` (non-root) | `384m` | `0.5` | `127.0.0.1:8001` (or stdio) | `GET /healthz` |
| `frontend` | `node:20-alpine` (non-root) | `768m` | `1.0` | `127.0.0.1:3000` | `GET /api/health` |
| **Total Ceiling** | — | **2,432 MB (~2.4 GB)** | **4.0** | Localhost only by default | — |

All containers run as non-root UIDs, mount read-only rootfs where feasible, drop `ALL` Linux capabilities, and bind to `127.0.0.1` by default.
