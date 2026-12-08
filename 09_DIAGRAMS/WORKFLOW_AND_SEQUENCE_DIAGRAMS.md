# Workflow and Sequence Diagrams

| Field | Value |
|---|---|
| **Doc ID** | `DIAG-002` |
| **Owner** | Principal Software Architect |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L2 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | PRD-005, ARCH-004 |

## Approval Bypass Investigation Sequence (Use Case C)
```mermaid
sequenceDiagram
    participant Inv as Investigator
    participant UI as Dashboard / MCP Server
    participant Corr as Correlator
    participant Rules as Rule Engine
    Inv->>UI: Inspect session sess-003
    UI->>Corr: Load timeline nodes
    Corr-->>UI: tools/call (OBSERVED) + approval_record (MISSING)
    UI->>Rules: Evaluate RULE-002
    Rules-->>UI: Flagged: Potential Missing Approval (Status: UNVERIFIED)
    Inv->>UI: Export forensic bundle
    UI-->>Inv: ZIP + SHA-256 manifest (Audit logged)
```
