# PHASE-04 Implementation Prompt — Evidence Integrity, Privacy & Security Foundations
**Prompt ID:** `GAIS-P04-IMPL`
**Required Inputs:** `PROMPT_00_MASTER_DEVELOPMENT`, `PROMPT_01_PROJECT_CONTEXT_AND_RULES`, previous handoff (`v0.0.4-dev (PHASE-03)`), current repo state.

```text
1. PHASE IDENTITY & OBJECTIVE: PHASE-04 — Evidence Integrity, Privacy & Security Foundations. Target Release Tag: v0.0.5-dev.
2. REQUIRED PROJECT CONTEXT: Apply GAIS-MASTER-00 and GAIS-CTX-01 strictly.
3. DOCUMENTATION TO READ FIRST: 04_MCP_AND_SECURITY/THREAT_MODEL.md, 04_MCP_AND_SECURITY/SECURITY_REQUIREMENTS.md, 04_MCP_AND_SECURITY/AUTHORIZATION_MODEL.md, 04_MCP_AND_SECURITY/EVIDENCE_INTEGRITY_SPEC.md
4. REQUIRED PREVIOUS-PHASE RELEASE: v0.0.4-dev (PHASE-03) (verify Handoff Report PASS before starting).
5. RELEVANT EPICS: EPIC-005
6. MILESTONES: MS-009, MS-010
7. TASKS IN SCOPE: TASK-040, TASK-042, TASK-043, TASK-044 (verify TASK-041)
8. USER STORIES: STORY-002, STORY-006, STORY-010
9. REQUIREMENT IDS: REQ-003, REQ-009, REQ-012, REQ-014, REQ-017, REQ-021
10. ARCHITECTURE CONSTRAINTS: Stay within approved modular FastAPI + PostgreSQL 16 + Next.js + MCP Python SDK (`mcp>=1.2,<2.0`) architecture. Keep total Docker Compose RAM <= 3,584 MB.
11. SECURITY REQUIREMENTS: Enforce pre-persistence redaction, parameterized SQL, RBAC outside LLM, and untrusted-data framing.
12. DATA & API CONTRACTS: Follow `EVENT_SCHEMA.md` v1.0 and `API_SPECIFICATION.md`.
13. IMPLEMENTATION INSTRUCTIONS:
    Step 1: Inspect repo (`git status`, directory tree, existing tests). Output implementation plan.
    Step 2: Implement ONLY TASK-040, TASK-042, TASK-043, TASK-044 (verify TASK-041). Keep changes scoped; add/update Alembic migrations and unit/integration tests.
14. EXPECTED FILES / MODULES: backend/app/security/{rbac,audit_log,retention}.py, backend/app/integrity/hash_chain.py, backend/tests/security/
15. TEST REQUIREMENTS: Write & execute tests covering TEST-SEC-001, TEST-SEC-002, TEST-SEC-003, TEST-SEC-004, TEST-017.
16. ACCEPTANCE CRITERIA: Satisfy AC-003, AC-009, AC-012, AC-014, AC-017.
17. EXPECTED DELIVERABLES: Working scoped code, passing tests, updated docs/migrations.
18. EVIDENCE TO PRODUCE: Actual `pytest` / CI output, git diff summary, RAM/health check output.
19. PROHIBITED ACTIONS: Do NOT implement PHASE-05 features, add Kafka/ES/K8s, or fabricate test outputs.
20. COMPLETION REPORT FORMAT: Use `08_TEMPLATES_AND_CHECKLISTS/IMPLEMENTATION_STATUS_TEMPLATE.md`.
```
