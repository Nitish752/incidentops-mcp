# Development Guide

| Field | Value |
|---|---|
| **Doc ID** | `REL-004` |
| **Owner** | Technical Documentation Lead |
| **Status** | Approved Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L2 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | PHASE-00 |

## Local Setup (Windows 11 + WSL2 Ubuntu, 8 GB RAM)
1. Clone repository inside WSL2 filesystem (`~/projects/mcp-incidentops`, NOT `/mnt/c/...` for Docker I/O speed).
2. Copy `.env.example` to `.env` and set local `JWT_SECRET` and `POSTGRES_PASSWORD`.
3. Run `docker compose up -d --build`.
4. Run migrations & seed fixtures: `docker compose exec backend alembic upgrade head && docker compose exec backend python -m app.cli seed`.
5. Run tests: `docker compose exec backend pytest`.
