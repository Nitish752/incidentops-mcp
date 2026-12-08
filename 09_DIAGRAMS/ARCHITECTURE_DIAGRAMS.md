# Architecture Diagrams

| Field | Value |
|---|---|
| **Doc ID** | `DIAG-001` |
| **Owner** | Principal Software Architect |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L2 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | ARCH-001..006 |

## Component & Trust Boundary Diagram
```mermaid
flowchart LR
    Untrusted["Untrusted External Logs<br/>(JSONL / OTel / Gateway / IdP)"] -->|"Boundary 1: Schema + Size Limit"| Redactor["Pre-Persistence Redactor<br/>(Fail-Closed)"]
    Redactor -->|"Boundary 2: Hash-Chained Write"| PG[("PostgreSQL 16")]
    PG -->|"Boundary 3: Server-Side RBAC"| API["FastAPI REST"]
    PG -->|"Boundary 4: Read-Only RBAC"| MCP["Read-Only MCP Server"]
    API --> UI["Next.js Dashboard"]
```
