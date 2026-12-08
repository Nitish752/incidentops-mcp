# Phased Implementation Roadmap

| Field | Value |
|---|---|
| **Doc ID** | `REL-001` |
| **Owner** | Engineering Program Manager |
| **Status** | Approved Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | PHASE-00..PHASE-10 |

## Architectural Dependency Note
Although Security & Integrity is grouped in `PHASE-04`, **Pre-Persistence Redaction (`TASK-041`)** is a hard dependency for `PHASE-02` (`DEP-002`) so that no unredacted secret is ever persisted during ingestion development.

## Phase-by-Phase Specification
### PHASE-00: Repository Foundation & Engineering Environment
1. **Phase ID:** `PHASE-00` | **Target Tag:** `v0.0.1-dev`
2. **Epic:** `EPIC-001` | **Milestones:** `MS-001, MS-002`
3. **Tasks:** `TASK-001, TASK-002, TASK-003, TASK-004` | **User Stories:** `N/A (Infra)`
4. **Requirements:** `REQ-019, REQ-024` | **Acceptance Criteria:** `AC-018`
5. **Dependencies:** None
6. **Testing Plan:** `TEST-PERF-001, TEST-REL-002`
7. **Rollback Strategy:** Revert phase PR/tag, run `alembic downgrade -1` if schema changed, verify `/healthz`.
8. **Exit Gate:** 10-step cycle complete (`Implement -> Review -> Fix -> Harden -> Test -> Release -> Verify -> Handoff`) with `PASS` or owner-approved `PASS WITH APPROVED LIMITATIONS`.

### PHASE-01: Core Domain, Event Contracts & Database Foundation
1. **Phase ID:** `PHASE-01` | **Target Tag:** `v0.0.2-dev`
2. **Epic:** `EPIC-002` | **Milestones:** `MS-003, MS-004`
3. **Tasks:** `TASK-010, TASK-011, TASK-012, TASK-013` | **User Stories:** `STORY-001`
4. **Requirements:** `REQ-002, REQ-004, REQ-022` | **Acceptance Criteria:** `AC-002, AC-004`
5. **Dependencies:** PHASE-00
6. **Testing Plan:** `TEST-001, TEST-002, TEST-003`
7. **Rollback Strategy:** Revert phase PR/tag, run `alembic downgrade -1` if schema changed, verify `/healthz`.
8. **Exit Gate:** 10-step cycle complete (`Implement -> Review -> Fix -> Harden -> Test -> Release -> Verify -> Handoff`) with `PASS` or owner-approved `PASS WITH APPROVED LIMITATIONS`.

### PHASE-02: Event Collection & Normalization (with Pre-Persistence Redaction Hook)
1. **Phase ID:** `PHASE-02` | **Target Tag:** `v0.0.3-dev`
2. **Epic:** `EPIC-003` | **Milestones:** `MS-005, MS-006`
3. **Tasks:** `TASK-020, TASK-021, TASK-022, TASK-023, TASK-024` | **User Stories:** `STORY-001, STORY-002`
4. **Requirements:** `REQ-001, REQ-002, REQ-003, REQ-004, REQ-016` | **Acceptance Criteria:** `AC-001, AC-002, AC-003, AC-004, AC-016`
5. **Dependencies:** PHASE-01, TASK-041 (early redaction)
6. **Testing Plan:** `TEST-004, TEST-005, TEST-016, TEST-SEC-001`
7. **Rollback Strategy:** Revert phase PR/tag, run `alembic downgrade -1` if schema changed, verify `/healthz`.
8. **Exit Gate:** 10-step cycle complete (`Implement -> Review -> Fix -> Harden -> Test -> Release -> Verify -> Handoff`) with `PASS` or owner-approved `PASS WITH APPROVED LIMITATIONS`.

### PHASE-03: Session Correlation & Execution Reconstruction
1. **Phase ID:** `PHASE-03` | **Target Tag:** `v0.0.4-dev`
2. **Epic:** `EPIC-004` | **Milestones:** `MS-007, MS-008`
3. **Tasks:** `TASK-030, TASK-031, TASK-032, TASK-033` | **User Stories:** `STORY-003, STORY-004`
4. **Requirements:** `REQ-005, REQ-006, REQ-007, REQ-016` | **Acceptance Criteria:** `AC-005, AC-006, AC-007, AC-016`
5. **Dependencies:** PHASE-02
6. **Testing Plan:** `TEST-006, TEST-007, TEST-008, TEST-009, TEST-016`
7. **Rollback Strategy:** Revert phase PR/tag, run `alembic downgrade -1` if schema changed, verify `/healthz`.
8. **Exit Gate:** 10-step cycle complete (`Implement -> Review -> Fix -> Harden -> Test -> Release -> Verify -> Handoff`) with `PASS` or owner-approved `PASS WITH APPROVED LIMITATIONS`.

### PHASE-04: Evidence Integrity, Privacy & Security Foundations
1. **Phase ID:** `PHASE-04` | **Target Tag:** `v0.0.5-dev`
2. **Epic:** `EPIC-005` | **Milestones:** `MS-009, MS-010`
3. **Tasks:** `TASK-040, TASK-041, TASK-042, TASK-043, TASK-044` | **User Stories:** `STORY-002, STORY-006, STORY-010`
4. **Requirements:** `REQ-003, REQ-009, REQ-012, REQ-014, REQ-017, REQ-021` | **Acceptance Criteria:** `AC-003, AC-009, AC-012, AC-014, AC-017`
5. **Dependencies:** PHASE-01 (TASK-041 pulled into PHASE-02)
6. **Testing Plan:** `TEST-SEC-001, TEST-SEC-002, TEST-SEC-003, TEST-SEC-004, TEST-017`
7. **Rollback Strategy:** Revert phase PR/tag, run `alembic downgrade -1` if schema changed, verify `/healthz`.
8. **Exit Gate:** 10-step cycle complete (`Implement -> Review -> Fix -> Harden -> Test -> Release -> Verify -> Handoff`) with `PASS` or owner-approved `PASS WITH APPROVED LIMITATIONS`.

### PHASE-05: Investigation Engine & Rule-Based Detection
1. **Phase ID:** `PHASE-05` | **Target Tag:** `v0.0.6-dev`
2. **Epic:** `EPIC-006` | **Milestones:** `MS-011, MS-012`
3. **Tasks:** `TASK-050, TASK-051, TASK-052, TASK-053` | **User Stories:** `STORY-005, STORY-007`
4. **Requirements:** `REQ-006, REQ-008, REQ-010` | **Acceptance Criteria:** `AC-006, AC-008, AC-010`
5. **Dependencies:** PHASE-03, PHASE-04
6. **Testing Plan:** `TEST-008, TEST-010, TEST-011`
7. **Rollback Strategy:** Revert phase PR/tag, run `alembic downgrade -1` if schema changed, verify `/healthz`.
8. **Exit Gate:** 10-step cycle complete (`Implement -> Review -> Fix -> Harden -> Test -> Release -> Verify -> Handoff`) with `PASS` or owner-approved `PASS WITH APPROVED LIMITATIONS`.

### PHASE-06: MCP Investigation Server: Tools, Resources & Prompts
1. **Phase ID:** `PHASE-06` | **Target Tag:** `v0.0.7-dev`
2. **Epic:** `EPIC-007` | **Milestones:** `MS-013, MS-014`
3. **Tasks:** `TASK-060, TASK-061, TASK-062, TASK-063` | **User Stories:** `STORY-008`
4. **Requirements:** `REQ-013, REQ-014` | **Acceptance Criteria:** `AC-013, AC-014`
5. **Dependencies:** PHASE-04, PHASE-05
6. **Testing Plan:** `TEST-013, TEST-014, TEST-SEC-002`
7. **Rollback Strategy:** Revert phase PR/tag, run `alembic downgrade -1` if schema changed, verify `/healthz`.
8. **Exit Gate:** 10-step cycle complete (`Implement -> Review -> Fix -> Harden -> Test -> Release -> Verify -> Handoff`) with `PASS` or owner-approved `PASS WITH APPROVED LIMITATIONS`.

### PHASE-07: Dashboard & Evidence Export
1. **Phase ID:** `PHASE-07` | **Target Tag:** `v0.0.8-dev`
2. **Epic:** `EPIC-008` | **Milestones:** `MS-015, MS-016`
3. **Tasks:** `TASK-070, TASK-071, TASK-072, TASK-073` | **User Stories:** `STORY-009`
4. **Requirements:** `REQ-011, REQ-012, REQ-015` | **Acceptance Criteria:** `AC-011, AC-012, AC-015`
5. **Dependencies:** PHASE-05
6. **Testing Plan:** `TEST-012, TEST-015, TEST-SEC-002`
7. **Rollback Strategy:** Revert phase PR/tag, run `alembic downgrade -1` if schema changed, verify `/healthz`.
8. **Exit Gate:** 10-step cycle complete (`Implement -> Review -> Fix -> Harden -> Test -> Release -> Verify -> Handoff`) with `PASS` or owner-approved `PASS WITH APPROVED LIMITATIONS`.

### PHASE-08: Integration, End-to-End Testing & Performance
1. **Phase ID:** `PHASE-08` | **Target Tag:** `v0.0.9-dev`
2. **Epic:** `EPIC-009` | **Milestones:** `MS-017, MS-018`
3. **Tasks:** `TASK-080, TASK-081, TASK-082, TASK-083` | **User Stories:** `STORY-001..STORY-010`
4. **Requirements:** `REQ-018, REQ-019, REQ-020, REQ-023` | **Acceptance Criteria:** `AC-018`
5. **Dependencies:** PHASE-06, PHASE-07
6. **Testing Plan:** `TEST-018, TEST-PERF-001, TEST-PERF-002, TEST-REL-001`
7. **Rollback Strategy:** Revert phase PR/tag, run `alembic downgrade -1` if schema changed, verify `/healthz`.
8. **Exit Gate:** 10-step cycle complete (`Implement -> Review -> Fix -> Harden -> Test -> Release -> Verify -> Handoff`) with `PASS` or owner-approved `PASS WITH APPROVED LIMITATIONS`.

### PHASE-09: Production Hardening & Release Candidate
1. **Phase ID:** `PHASE-09` | **Target Tag:** `v0.1.0-rc1`
2. **Epic:** `EPIC-009` | **Milestones:** `MS-019, MS-020`
3. **Tasks:** `TASK-090, TASK-091, TASK-092` | **User Stories:** `All Stories`
4. **Requirements:** `REQ-014, REQ-021, REQ-024` | **Acceptance Criteria:** `AC-003, AC-009, AC-014, AC-018`
5. **Dependencies:** PHASE-08
6. **Testing Plan:** `TEST-SEC-001..004, TEST-REL-002`
7. **Rollback Strategy:** Revert phase PR/tag, run `alembic downgrade -1` if schema changed, verify `/healthz`.
8. **Exit Gate:** 10-step cycle complete (`Implement -> Review -> Fix -> Harden -> Test -> Release -> Verify -> Handoff`) with `PASS` or owner-approved `PASS WITH APPROVED LIMITATIONS`.

### PHASE-10: Open-Source Release & Developer Experience
1. **Phase ID:** `PHASE-10` | **Target Tag:** `v0.1.0`
2. **Epic:** `EPIC-009` | **Milestones:** `MS-021, MS-022`
3. **Tasks:** `TASK-093, TASK-094, TASK-095` | **User Stories:** `All Stories`
4. **Requirements:** `REQ-018, REQ-024` | **Acceptance Criteria:** `AC-018`
5. **Dependencies:** PHASE-09, DEP-005 (License audit)
6. **Testing Plan:** `TEST-REL-002`
7. **Rollback Strategy:** Revert phase PR/tag, run `alembic downgrade -1` if schema changed, verify `/healthz`.
8. **Exit Gate:** 10-step cycle complete (`Implement -> Review -> Fix -> Harden -> Test -> Release -> Verify -> Handoff`) with `PASS` or owner-approved `PASS WITH APPROVED LIMITATIONS`.
