# PHASE-06 Implementation Prompt — MCP Investigation Server: Tools, Resources & Prompts
**Prompt ID:** `GAIS-P06-IMPL`
**Required Inputs:** `PROMPT_00_MASTER_DEVELOPMENT`, `PROMPT_01_PROJECT_CONTEXT_AND_RULES`, previous handoff (`v0.0.6-dev (PHASE-05)`), current repo state.

```text
1. PHASE IDENTITY & OBJECTIVE: PHASE-06 — MCP Investigation Server: Tools, Resources & Prompts. Target Release Tag: v0.0.7-dev.
2. REQUIRED PROJECT CONTEXT: Apply GAIS-MASTER-00 and GAIS-CTX-01 strictly.
3. DOCUMENTATION TO READ FIRST: 04_MCP_AND_SECURITY/MCP_INTEGRATION_SPEC.md, 04_MCP_AND_SECURITY/MCP_TOOL_RESOURCE_PROMPT_SPEC.md, 03_SYSTEM_ARCHITECTURE/ARCHITECTURE_DECISION_RECORDS.md (ADR-004)
4. REQUIRED PREVIOUS-PHASE RELEASE: v0.0.6-dev (PHASE-05) (verify Handoff Report PASS before starting).
5. RELEVANT EPICS: EPIC-007
6. MILESTONES: MS-013, MS-014
7. TASKS IN SCOPE: TASK-060, TASK-061, TASK-062, TASK-063
8. USER STORIES: STORY-008
9. REQUIREMENT IDS: REQ-013, REQ-014
10. ARCHITECTURE CONSTRAINTS: Stay within approved modular FastAPI + PostgreSQL 16 + Next.js + MCP Python SDK (`mcp>=1.2,<2.0`) architecture. Keep total Docker Compose RAM <= 3,584 MB.
11. SECURITY REQUIREMENTS: Enforce pre-persistence redaction, parameterized SQL, RBAC outside LLM, and untrusted-data framing.
12. DATA & API CONTRACTS: Follow `EVENT_SCHEMA.md` v1.0 and `API_SPECIFICATION.md`.
13. IMPLEMENTATION INSTRUCTIONS:
    Step 1: Inspect repo (`git status`, directory tree, existing tests). Output implementation plan.
    Step 2: Implement ONLY TASK-060, TASK-061, TASK-062, TASK-063. Keep changes scoped; add/update Alembic migrations and unit/integration tests.
14. EXPECTED FILES / MODULES: backend/app/mcp_server/{adapter,tools,resources_prompts,server}.py, backend/tests/mcp/test_inspector.py
15. TEST REQUIREMENTS: Write & execute tests covering TEST-013, TEST-014, TEST-SEC-002.
16. ACCEPTANCE CRITERIA: Satisfy AC-013, AC-014.
17. EXPECTED DELIVERABLES: Working scoped code, passing tests, updated docs/migrations.
18. EVIDENCE TO PRODUCE: Actual `pytest` / CI output, git diff summary, RAM/health check output.
19. PROHIBITED ACTIONS: Do NOT implement PHASE-07 features, add Kafka/ES/K8s, or fabricate test outputs.
20. COMPLETION REPORT FORMAT: Use `08_TEMPLATES_AND_CHECKLISTS/IMPLEMENTATION_STATUS_TEMPLATE.md`.
```
