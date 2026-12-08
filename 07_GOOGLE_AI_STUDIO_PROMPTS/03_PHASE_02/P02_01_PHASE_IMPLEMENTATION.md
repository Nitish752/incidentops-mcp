# PHASE-02 Implementation Prompt — Event Collection & Normalization (with Pre-Persistence Redaction)
**Prompt ID:** `GAIS-P02-IMPL`
**Required Inputs:** `PROMPT_00_MASTER_DEVELOPMENT`, `PROMPT_01_PROJECT_CONTEXT_AND_RULES`, previous handoff (`v0.0.2-dev (PHASE-01)`), current repo state.

```text
1. PHASE IDENTITY & OBJECTIVE: PHASE-02 — Event Collection & Normalization (with Pre-Persistence Redaction). Target Release Tag: v0.0.3-dev.
2. REQUIRED PROJECT CONTEXT: Apply GAIS-MASTER-00 and GAIS-CTX-01 strictly.
3. DOCUMENTATION TO READ FIRST: 04_MCP_AND_SECURITY/MCP_INTEGRATION_SPEC.md, 04_MCP_AND_SECURITY/DATA_PRIVACY_AND_RETENTION.md, 03_SYSTEM_ARCHITECTURE/DATA_FLOW.md, 03_SYSTEM_ARCHITECTURE/API_SPECIFICATION.md
4. REQUIRED PREVIOUS-PHASE RELEASE: v0.0.2-dev (PHASE-01) (verify Handoff Report PASS before starting).
5. RELEVANT EPICS: EPIC-003
6. MILESTONES: MS-005, MS-006
7. TASKS IN SCOPE: TASK-041 (early security dep), TASK-020, TASK-021, TASK-022, TASK-023, TASK-024
8. USER STORIES: STORY-001, STORY-002
9. REQUIREMENT IDS: REQ-001, REQ-002, REQ-003, REQ-004, REQ-016
10. ARCHITECTURE CONSTRAINTS: Stay within approved modular FastAPI + PostgreSQL 16 + Next.js + MCP Python SDK (`mcp>=1.2,<2.0`) architecture. Keep total Docker Compose RAM <= 3,584 MB.
11. SECURITY REQUIREMENTS: Enforce pre-persistence redaction, parameterized SQL, RBAC outside LLM, and untrusted-data framing.
12. DATA & API CONTRACTS: Follow `EVENT_SCHEMA.md` v1.0 and `API_SPECIFICATION.md`.
13. IMPLEMENTATION INSTRUCTIONS:
    Step 1: Inspect repo (`git status`, directory tree, existing tests). Output implementation plan.
    Step 2: Implement ONLY TASK-041 (early security dep), TASK-020, TASK-021, TASK-022, TASK-023, TASK-024. Keep changes scoped; add/update Alembic migrations and unit/integration tests.
14. EXPECTED FILES / MODULES: backend/app/security/redactor.py, backend/app/adapters/{native_v1,otel_genai_mcp,gateway_jsonl,pipelock_receipt}.py, backend/app/api/v1/ingest.py, backend/app/normalization/dedup.py
15. TEST REQUIREMENTS: Write & execute tests covering TEST-004, TEST-005, TEST-016, TEST-SEC-001.
16. ACCEPTANCE CRITERIA: Satisfy AC-001, AC-002, AC-003, AC-004, AC-016.
17. EXPECTED DELIVERABLES: Working scoped code, passing tests, updated docs/migrations.
18. EVIDENCE TO PRODUCE: Actual `pytest` / CI output, git diff summary, RAM/health check output.
19. PROHIBITED ACTIONS: Do NOT implement PHASE-03 features, add Kafka/ES/K8s, or fabricate test outputs.
20. COMPLETION REPORT FORMAT: Use `08_TEMPLATES_AND_CHECKLISTS/IMPLEMENTATION_STATUS_TEMPLATE.md`.
```
