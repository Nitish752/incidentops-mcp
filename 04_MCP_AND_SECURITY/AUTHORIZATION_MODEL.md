# Authorization Model (RBAC)

| Field | Value |
|---|---|
| **Doc ID** | `SEC-003` |
| **Owner** | Application Security Architect |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Restricted / Security Review |
| **Related IDs** | REQ-014, SEC-002 |

## Roles & Permissions Matrix (Enforced Server-Side Outside Any LLM)

| Action / Resource | `ingestor` | `viewer` | `investigator` | `admin` |
|---|---|---|---|---|
| `POST /ingest/batch` | Allow | Deny (403) | Deny (403) | Allow |
| `GET /sessions`, `/timeline`, `/report` | Deny | Allow (scoped `tenant_id`) | Allow (scoped `tenant_id`) | Allow |
| `POST /investigations`, `/notes` | Deny | Deny (403) | Allow (scoped `tenant_id`) | Allow |
| `POST /investigations/{id}/export` | Deny | Deny (403) | Allow (audited) | Allow (audited) |
| `POST /admin/retention/purge` | Deny | Deny (403) | Deny (403) | Allow (audited) |
| Read-Only MCP Tools (`incidentops_*`) | Deny | Allow (read-only) | Allow (read-only) | Allow (read-only) |

## Tenant & Session Isolation
Every query filters by `tenant_id = current_user.tenant_id` at the repository layer. Cross-tenant IDs return `404 Not Found` (preventing ID enumeration).
