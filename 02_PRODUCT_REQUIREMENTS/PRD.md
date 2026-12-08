# Product Requirements Document (PRD)

| Field | Value |
|---|---|
| **Doc ID** | `PRD-001` |
| **Owner** | Senior Product Manager |
| **Status** | Provisional Baseline (Gate 2) |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | EPIC-001..EPIC-008, REQ-001..REQ-024 |

## Purpose
Authoritative Product Requirements Document for **MCP IncidentOps** (MVP v1.0), translating the approved concept and Gate 1 hypotheses into measurable functional and non-functional requirements.

## 1. Product Summary & Positioning
MCP IncidentOps is an open-source, self-hosted, gateway-independent incident investigation and forensics platform for Model Context Protocol (MCP) ecosystems. It executes the core workflow: **Collect -> Normalize -> Correlate -> Investigate -> Report**.

## 2. Target Users & Core Jobs-to-be-Done
1. **MCP Server Developers:** Debug multi-step tool call failures and unexpected client interactions.
2. **AI Infrastructure & Platform Engineers:** Reconstruct cross-server sessions across `stdio`, Streamable HTTP, and gateways.
3. **Security Engineers:** Investigate suspected approval bypasses, unauthorized sensitive data access, and export tamper-evident forensic bundles.

## 3. MVP Quality Targets (Proposed Targets — Not Measured Results)
| Target ID | Metric | Proposed Target | Tolerance | Evaluation Dataset |
|---|---|---|---|---|
| TGT-001 | Supported event schema validation | 100% | 0% invalid accepted | Synthetic + sanitized adapter corpus (N=500 events) |
| TGT-002 | Event ingestion success rate | >= 99.0% | -0.5% | Defined batch & streaming workload (N=5,000 events) |
| TGT-003 | Timeline reconstruction accuracy | >= 95.0% | -2.0% | 10 seeded multi-source incident scenarios |
| TGT-004 | Source provenance for factual findings | 100% | 0% | Automated provenance assertion suite |
| TGT-005 | Secret redaction rate | 100% | 0% | Security redaction corpus (N=200 secret patterns) |
| TGT-006 | Unauthorized evidence access | 0 successful attempts | 0 | RBAC/IDOR/path-traversal security test suite |
| TGT-007 | Evidence tampering detection | 100% | 0% | Hash-chain tampering test suite (N=20 mutations) |
| TGT-008 | Read-only MCP tool compatibility | 100% of documented ops | 0% | MCP Inspector CLI + Python SDK client tests |

## 4. Epics Overview
- `EPIC-001`: Project Governance, Repo Foundation & Dev Environment (`PHASE-00`)
- `EPIC-002`: Core Domain, Normalized Event Contract & PostgreSQL Foundation (`PHASE-01`)
- `EPIC-003`: Gateway-Independent Event Collection & Normalization (`PHASE-02`)
- `EPIC-004`: Deterministic Session Correlation & Timeline Reconstruction (`PHASE-03`)
- `EPIC-005`: Pre-Persistence Privacy, RBAC & Tamper-Evident Integrity (`PHASE-04`)
- `EPIC-006`: Investigation Engine & Deterministic Pattern Detection (`PHASE-05`)
- `EPIC-007`: Read-Only MCP Investigation Server (`PHASE-06`)
- `EPIC-008`: Investigation Dashboard, Forensic Reports & Evidence Export (`PHASE-07`)
- `EPIC-009`: E2E Verification, Performance, Hardening & OSS Launch (`PHASE-08..10`)
