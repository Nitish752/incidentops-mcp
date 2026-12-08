# Epic, Phase, Milestone, Task & Story Register

| Field | Value |
|---|---|
| **Doc ID** | `GOV-009` |
| **Owner** | Engineering Program Manager |
| **Status** | Approved Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | EPIC-001..009 |

## Task-to-Hierarchy Mapping (40 Core Tasks across 11 Phases)

| Task ID | Phase | Milestone | Epic | Story | Req IDs | Module / File | AC IDs | Test IDs |
|---|---|---|---|---|---|---|---|---|
| `TASK-001` | `PHASE-00` | `MS-001` | `EPIC-001` | `N/A` | `REQ-024` | `pyproject.toml, .github/workflows/ci.yml` | `AC-018` | `TEST-REL-002` |
| `TASK-002` | `PHASE-00` | `MS-001` | `EPIC-001` | `N/A` | `REQ-024` | `backend/app/main.py, /healthz` | `AC-018` | `TEST-REL-002` |
| `TASK-003` | `PHASE-00` | `MS-002` | `EPIC-001` | `N/A` | `REQ-019` | `docker-compose.yml, Dockerfiles` | `AC-018` | `TEST-PERF-001` |
| `TASK-004` | `PHASE-00` | `MS-002` | `EPIC-001` | `N/A` | `REQ-024` | `LICENSE dependency audit script` | `AC-018` | `TEST-REL-002` |
| `TASK-010` | `PHASE-01` | `MS-003` | `EPIC-002` | `STORY-001` | `REQ-002, REQ-022` | `backend/app/normalization/schemas.py` | `AC-002` | `TEST-001` |
| `TASK-011` | `PHASE-01` | `MS-003` | `EPIC-002` | `STORY-001` | `REQ-022` | `backend/app/normalization/versions.py` | `AC-002` | `TEST-001` |
| `TASK-012` | `PHASE-01` | `MS-003` | `EPIC-002` | `STORY-001` | `REQ-002` | `backend/tests/unit/test_schemas.py` | `AC-002` | `TEST-001, TEST-002` |
| `TASK-013` | `PHASE-01` | `MS-004` | `EPIC-002` | `STORY-001` | `REQ-004` | `backend/app/db/models.py, alembic/` | `AC-004` | `TEST-003` |
| `TASK-020` | `PHASE-02` | `MS-005` | `EPIC-003` | `STORY-001` | `REQ-001, REQ-002` | `backend/app/adapters/native_v1.py` | `AC-001, AC-002` | `TEST-002, TEST-004` |
| `TASK-021` | `PHASE-02` | `MS-005` | `EPIC-003` | `STORY-001` | `REQ-001` | `backend/app/adapters/otel_genai_mcp.py` | `AC-001` | `TEST-004` |
| `TASK-022` | `PHASE-02` | `MS-006` | `EPIC-003` | `STORY-001` | `REQ-001` | `backend/app/adapters/gateway_jsonl.py, pipelock.py` | `AC-001` | `TEST-004` |
| `TASK-023` | `PHASE-02` | `MS-006` | `EPIC-003` | `STORY-001` | `REQ-004` | `backend/app/api/v1/ingest.py, cli.py` | `AC-001, AC-004` | `TEST-003, TEST-005` |
| `TASK-024` | `PHASE-02` | `MS-006` | `EPIC-003` | `STORY-001` | `REQ-016` | `backend/app/normalization/dedup.py` | `AC-016` | `TEST-016` |
| `TASK-030` | `PHASE-03` | `MS-007` | `EPIC-004` | `STORY-003` | `REQ-005` | `backend/app/correlation/session_grouper.py` | `AC-005` | `TEST-006` |
| `TASK-031` | `PHASE-03` | `MS-007` | `EPIC-004` | `STORY-003` | `REQ-005, REQ-016` | `backend/app/correlation/call_pairer.py` | `AC-005, AC-016` | `TEST-007, TEST-016` |
| `TASK-032` | `PHASE-03` | `MS-008` | `EPIC-004` | `STORY-003` | `REQ-006` | `backend/app/correlation/epistemic.py` | `AC-006` | `TEST-008` |
| `TASK-033` | `PHASE-03` | `MS-008` | `EPIC-004` | `STORY-004` | `REQ-007` | `backend/app/correlation/auth_approval_linker.py` | `AC-007` | `TEST-009` |
| `TASK-040` | `PHASE-04` | `MS-009` | `EPIC-005` | `STORY-007` | `REQ-014, REQ-021` | `backend/app/security/rbac.py` | `AC-014` | `TEST-SEC-002, TEST-SEC-003` |
| `TASK-041` | `PHASE-04` | `MS-005` | `EPIC-005` | `STORY-002` | `REQ-003` | `backend/app/security/redactor.py` | `AC-003` | `TEST-SEC-001` |
| `TASK-042` | `PHASE-04` | `MS-010` | `EPIC-005` | `STORY-006` | `REQ-009` | `backend/app/integrity/hash_chain.py` | `AC-009` | `TEST-SEC-004` |
| `TASK-043` | `PHASE-04` | `MS-009` | `EPIC-005` | `STORY-009` | `REQ-012, REQ-021` | `backend/app/security/audit_log.py` | `AC-012` | `TEST-SEC-002, TEST-SEC-003` |
| `TASK-044` | `PHASE-04` | `MS-010` | `EPIC-005` | `STORY-010` | `REQ-017` | `backend/app/security/retention.py` | `AC-017` | `TEST-017` |
| `TASK-050` | `PHASE-05` | `MS-011` | `EPIC-006` | `STORY-005` | `REQ-008` | `backend/app/rules/loader.py` | `AC-008` | `TEST-010` |
| `TASK-051` | `PHASE-05` | `MS-011` | `EPIC-006` | `STORY-005` | `REQ-006, REQ-008` | `backend/app/rules/engine.py` | `AC-006, AC-008` | `TEST-008, TEST-010` |
| `TASK-052` | `PHASE-05` | `MS-011` | `EPIC-006` | `STORY-005` | `REQ-008` | `rules/default_rules.yaml` | `AC-008` | `TEST-010` |
| `TASK-053` | `PHASE-05` | `MS-012` | `EPIC-006` | `STORY-007` | `REQ-010` | `backend/app/cases/service.py, api/v1/cases.py` | `AC-010` | `TEST-011` |
| `TASK-060` | `PHASE-06` | `MS-013` | `EPIC-007` | `STORY-008` | `REQ-013` | `backend/app/mcp_server/adapter.py` | `AC-013` | `TEST-013` |
| `TASK-061` | `PHASE-06` | `MS-013` | `EPIC-007` | `STORY-008` | `REQ-013, REQ-014` | `backend/app/mcp_server/tools.py` | `AC-013, AC-014` | `TEST-013, TEST-014` |
| `TASK-062` | `PHASE-06` | `MS-014` | `EPIC-007` | `STORY-008` | `REQ-013` | `backend/app/mcp_server/resources_prompts.py` | `AC-013` | `TEST-013` |
| `TASK-063` | `PHASE-06` | `MS-014` | `EPIC-007` | `STORY-008` | `REQ-013` | `backend/tests/mcp/test_inspector.py` | `AC-013` | `TEST-013, TEST-014` |
| `TASK-070` | `PHASE-07` | `MS-015` | `EPIC-008` | `STORY-009` | `REQ-015` | `frontend/src/app/sessions/` | `AC-015` | `TEST-015` |
| `TASK-071` | `PHASE-07` | `MS-015` | `EPIC-008` | `STORY-009` | `REQ-015` | `frontend/src/app/investigations/` | `AC-015` | `TEST-015` |
| `TASK-072` | `PHASE-07` | `MS-016` | `EPIC-008` | `STORY-009` | `REQ-011` | `backend/app/reports/generator.py` | `AC-011` | `TEST-012` |
| `TASK-073` | `PHASE-07` | `MS-016` | `EPIC-008` | `STORY-009` | `REQ-012` | `backend/app/reports/exporter.py` | `AC-012` | `TEST-SEC-002` |
| `TASK-080` | `PHASE-08` | `MS-017` | `EPIC-009` | `STORY-001..009` | `REQ-001..015` | `fixtures/scenarios/` | `AC-001..015` | `TEST-006, TEST-015` |
| `TASK-081` | `PHASE-08` | `MS-017` | `EPIC-009` | `STORY-010` | `REQ-018` | `backend/app/cli.py` | `AC-018` | `TEST-018` |
| `TASK-082` | `PHASE-08` | `MS-018` | `EPIC-009` | `N/A` | `REQ-019, REQ-020` | `tests/perf/benchmark.py` | `AC-018` | `TEST-PERF-001, TEST-PERF-002` |
| `TASK-083` | `PHASE-08` | `MS-018` | `EPIC-009` | `N/A` | `REQ-023` | `tests/reliability/test_faults.py` | `AC-018` | `TEST-REL-001` |
| `TASK-090` | `PHASE-09` | `MS-019` | `EPIC-009` | `N/A` | `REQ-021, REQ-024` | `Dockerfiles, .github/workflows/security.yml` | `AC-018` | `TEST-SEC-003, TEST-REL-002` |
| `TASK-091` | `PHASE-09` | `MS-019` | `EPIC-009` | `N/A` | `REQ-014` | `backend/tests/security/` | `AC-014` | `TEST-SEC-001..004` |
| `TASK-092` | `PHASE-09` | `MS-020` | `EPIC-009` | `All Stories` | `REQ-001..024` | `artifacts/rc1_verification/` | `AC-001..018` | `TEST-REL-002` |
| `TASK-093` | `PHASE-10` | `MS-021` | `EPIC-009` | `All Stories` | `REQ-024` | `README.md, DEVELOPMENT_GUIDE.md` | `AC-018` | `TEST-REL-002` |
| `TASK-094` | `PHASE-10` | `MS-021` | `EPIC-009` | `N/A` | `REQ-024` | `LICENSE, NOTICE` | `AC-018` | `TEST-REL-002` |
| `TASK-095` | `PHASE-10` | `MS-022` | `EPIC-009` | `All Stories` | `REQ-018, REQ-024` | `CHANGELOG.md, v0.1.0 release tag` | `AC-018` | `TEST-REL-002` |
