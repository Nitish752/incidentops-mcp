# System Architecture

| Field | Value |
|---|---|
| **Doc ID** | `ARCH-001` |
| **Owner** | Principal Software Architect |
| **Status** | Provisional Baseline (Gate 3) |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | ADR-001..ADR-008 |

## Purpose
Define the modular, lean, single-node-friendly architecture of **MCP IncidentOps**, optimized for local Docker Compose on an 8 GB RAM WSL2 Ubuntu machine.

## High-Level Architecture Diagram
```mermaid
flowchart TB
    subgraph Sources["External Evidence Sources (Untrusted)"]
        S1["MCP Client / Host Logs (JSONL)"]
        S2["MCP Server Logs (JSONL)"]
        S3["Gateway / Pipelock Receipts"]
        S4["OTel GenAI MCP Spans (JSON)"]
        S5["IdP & Approval Records"]
    end

    subgraph Core["MCP IncidentOps (Docker Compose <= 3.5 GB RAM)"]
        API["FastAPI Backend (:8000)<br/>Ingest | Redact | Correlate | Rules | Report"]
        MCP["Read-Only MCP Server (:8001 / stdio)<br/>Official MCP Python SDK"]
        DB[("PostgreSQL 16 (:5432)<br/>JSONB + Hash Chain + Audit")]
        UI["Next.js + TS Dashboard (:3000)"]
    end

    S1 & S2 & S3 & S4 & S5 -->|"HTTPS/CLI + Ingest Token"| API
    API -->|"Pre-Persistence Redaction + Hash Chain"| DB
    MCP -->|"Read-Only Service Layer"| DB
    UI -->|"REST + RBAC JWT"| API
    Investigator["Investigator / MCP Client"] --> UI
    Investigator --> MCP
```

## Architectural Constraints & Simplicity Choices
- **No Kafka / No Elasticsearch / No K8s in MVP:** PostgreSQL 16 with `JSONB` + `GIN` indexes handles ingestion, search, correlation, and append-only hash chains in a single ~256–512 MB container.
- **Modular Monolith Backend:** FastAPI houses `ingest`, `redaction`, `normalization`, `correlation`, `rules`, `integrity`, `cases`, `reports`, and `auth` as clean Python packages—eliminating inter-service network overhead.
- **Separate Read-Only MCP Server Process:** Runs via `stdio` or Streamable HTTP using `mcp` Python SDK, sharing the read-only query repository and RBAC enforcement layer.
