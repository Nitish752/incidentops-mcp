# User Stories

| Field | Value |
|---|---|
| **Doc ID** | `PRD-006` |
| **Owner** | Senior Product Manager |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | REQ-001..REQ-018, AC-001..AC-018 |

## User Stories Catalog (Standard Format)

### STORY-001: Ingest Multi-Source MCP Events
- **User:** Platform Engineer
- **Story:** "As a Platform Engineer, I want to ingest JSONL, OTel, and gateway logs via REST and CLI, so that fragmented MCP telemetry is centralized without a proxy."
- **Priority:** Must | **Preconditions:** DB running, valid ingestor token
- **Main Flow:** Upload batch -> validate -> redact -> persist
- **Alternative / Failure Flows:** Malformed JSON returns 422 with line/field errors
- **Dependencies:** TASK-020..022 | **Acceptance Criteria:** AC-001, AC-002 | **Test Cases:** TEST-004, TEST-005
- **Completion Definition:** Code merged, unit/integration tests passing, AC verified with evidence.

### STORY-002: Redact Secrets Before Persistence
- **User:** Security Engineer
- **Story:** "As a Security Engineer, I want all tokens and API keys stripped before DB storage, so that investigating incidents never creates a secondary secret leak."
- **Priority:** Must | **Preconditions:** Redaction rules loaded
- **Main Flow:** Ingest event with Bearer/API key -> mask -> store digest
- **Alternative / Failure Flows:** If redaction engine fails, fail-closed (reject event)
- **Dependencies:** TASK-041 | **Acceptance Criteria:** AC-003 | **Test Cases:** TEST-SEC-001
- **Completion Definition:** Code merged, unit/integration tests passing, AC verified with evidence.

### STORY-003: Reconstruct Session Timeline
- **User:** Platform Engineer
- **Story:** "As a Platform Engineer, I want events grouped into chronological sessions with pairing, so that I can trace exact tool call sequences."
- **Priority:** Must | **Preconditions:** Normalized events ingested
- **Main Flow:** Correlate by session_id/correlation_id -> pair request/response
- **Alternative / Failure Flows:** Missing correlation_id falls back to INFERRED time-window or UNVERIFIED
- **Dependencies:** TASK-030..032 | **Acceptance Criteria:** AC-005, AC-006 | **Test Cases:** TEST-006..008
- **Completion Definition:** Code merged, unit/integration tests passing, AC verified with evidence.

### STORY-004: Track Approval & Identity Evidence
- **User:** Security Engineer
- **Story:** "As a Security Engineer, I want approval and auth records linked to tool calls with MISSING tags when absent, so that I never mistake missing logs for proven bypasses."
- **Priority:** Must | **Preconditions:** Auth/approval adapters configured
- **Main Flow:** Join tool call with auth/approval -> emit OBSERVED or MISSING
- **Alternative / Failure Flows:** Conflicting timestamps flagged as CLOCK_SKEW
- **Dependencies:** TASK-033 | **Acceptance Criteria:** AC-007 | **Test Cases:** TEST-009
- **Completion Definition:** Code merged, unit/integration tests passing, AC verified with evidence.

### STORY-005: Run Deterministic Suspicious-Pattern Rules
- **User:** Security Engineer
- **Story:** "As a Security Engineer, I want YAML-configured rules evaluated on sessions, so that suspicious patterns surface without needing an LLM."
- **Priority:** Must | **Preconditions:** Ruleset loaded
- **Main Flow:** Evaluate session -> emit rule_hit with cited event_ids
- **Alternative / Failure Flows:** Invalid rule YAML rejected at startup
- **Dependencies:** TASK-050..052 | **Acceptance Criteria:** AC-008 | **Test Cases:** TEST-010
- **Completion Definition:** Code merged, unit/integration tests passing, AC verified with evidence.

### STORY-006: Verify Hash-Chained Evidence Integrity
- **User:** Security Engineer
- **Story:** "As a Security Engineer, I want to verify the SHA-256 hash chain of an investigation, so that any post-ingestion tampering is deterministically detected."
- **Priority:** Must | **Preconditions:** Investigation has >=1 event
- **Main Flow:** Recompute canonical hashes -> return PASS or TAMPERED + event_id
- **Alternative / Failure Flows:** Missing/altered row fails verification immediately
- **Dependencies:** TASK-042 | **Acceptance Criteria:** AC-009 | **Test Cases:** TEST-SEC-004
- **Completion Definition:** Code merged, unit/integration tests passing, AC verified with evidence.

### STORY-007: Manage Investigation Cases & Notes
- **User:** Security Engineer
- **Story:** "As a Security Engineer, I want to open cases, attach sessions, and save analyst notes, so that investigations are organized and auditable."
- **Priority:** Must | **Preconditions:** Authenticated investigator
- **Main Flow:** Create case -> link session -> add note -> close case
- **Alternative / Failure Flows:** Viewer role receives 403 Forbidden on write
- **Dependencies:** TASK-053 | **Acceptance Criteria:** AC-010 | **Test Cases:** TEST-011
- **Completion Definition:** Code merged, unit/integration tests passing, AC verified with evidence.

### STORY-008: Query Incidents via Read-Only MCP Server
- **User:** MCP Developer
- **Story:** "As a MCP Developer, I want to inspect timelines and evidence from my MCP client, so that I can investigate incidents inside Cursor/Claude/Inspector."
- **Priority:** Must | **Preconditions:** MCP Server running, valid auth
- **Main Flow:** Call incidentops_get_timeline -> return structured JSON + provenance
- **Alternative / Failure Flows:** Write/remediation calls do not exist; invalid IDs return structured MCP error
- **Dependencies:** TASK-060..063 | **Acceptance Criteria:** AC-013 | **Test Cases:** TEST-013, TEST-014
- **Completion Definition:** Code merged, unit/integration tests passing, AC verified with evidence.

### STORY-009: Investigate via Next.js Dashboard & Export Report
- **User:** Security Engineer
- **Story:** "As a Security Engineer, I want to view timelines in a browser and export Markdown/JSON bundles, so that I can share evidence-backed forensic reports."
- **Priority:** Must | **Preconditions:** UI + API running
- **Main Flow:** Open case -> inspect timeline -> click Export -> download ZIP + audit log
- **Alternative / Failure Flows:** Viewer without export permission gets 403
- **Dependencies:** TASK-070..073 | **Acceptance Criteria:** AC-011, AC-012, AC-015 | **Test Cases:** TEST-012, TEST-015, TEST-SEC-002
- **Completion Definition:** Code merged, unit/integration tests passing, AC verified with evidence.

### STORY-010: Enforce Data Retention & Clean-Room Seeding
- **User:** Platform Engineer
- **Story:** "As a Platform Engineer, I want to seed demo incidents and purge expired records safely, so that the platform is easy to evaluate and compliant with retention limits."
- **Priority:** Should | **Preconditions:** Admin role
- **Main Flow:** Run CLI seed -> verify; run retention purge -> audit log written
- **Alternative / Failure Flows:** Non-admin cannot trigger purge
- **Dependencies:** TASK-044, TASK-081 | **Acceptance Criteria:** AC-017, AC-018 | **Test Cases:** TEST-017, TEST-018
- **Completion Definition:** Code merged, unit/integration tests passing, AC verified with evidence.
