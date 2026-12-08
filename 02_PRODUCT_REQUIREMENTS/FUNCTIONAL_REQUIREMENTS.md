# Functional Requirements (21-Field Specification)

| Field | Value |
|---|---|
| **Doc ID** | `PRD-003` |
| **Owner** | Senior Product Manager |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | REQ-001..REQ-018 |

## Engineering Principle #01 Compliance
Every functional requirement below includes all 21 mandatory attributes.

### REQ-001: Ingest heterogeneous MCP logs without inline gateway dependency
| Attribute | Specification |
|---|---|
| 1. Requirement ID | `REQ-001` |
| 2. Business Need | Ingest heterogeneous MCP logs without inline gateway dependency |
| 3. User / Stakeholder | Platform Engineer |
| 4. Description | System MUST ingest JSONL/JSON events from at least 4 adapter formats (Native Normalized, OTel GenAI MCP, Gateway/Pipelock receipt, Generic MCP Server JSONL) via REST API and CLI. |
| 5. Category | Functional |
| 6. Priority | Must |
| 7. Metric Definition | Ingestion acceptance rate |
| 8. Formula | `(accepted_valid_events / total_valid_events) * 100` |
| 9. Measurement Source | FastAPI ingest metrics + DB event count |
| 10. Test Dataset / Workload | N=5,000 mixed valid/invalid events |
| 11. Measurement Period | Per CI run & release |
| 12. Baseline | 0% |
| 13. Target | **>= 99.0%** (Proposed Target) |
| 14. Tolerance | -0.5% |
| 15. Evaluation Method | Automated pytest integration suite |
| 16. Owner | Backend Lead |
| 17. Failure Threshold | < 98.5% |
| 18. Corrective Action | Fix parser/adapter & add regression fixture |
| 19. Verification Evidence | CI pytest report |
| 20. Related Task(s) | TASK-021, TASK-022 |
| 21. Related Test Case(s) | TEST-004, TEST-005 |

### REQ-002: Reject malformed events deterministically with clear diagnostics
| Attribute | Specification |
|---|---|
| 1. Requirement ID | `REQ-002` |
| 2. Business Need | Reject malformed events deterministically with clear diagnostics |
| 3. User / Stakeholder | MCP Developer |
| 4. Description | System MUST validate all incoming events against Normalized Event Contract v1.0 (Pydantic/JSON Schema) and reject invalid payloads with HTTP 422 + field-level errors. |
| 5. Category | Functional |
| 6. Priority | Must |
| 7. Metric Definition | Schema validation accuracy |
| 8. Formula | `(correctly_classified_valid_and_invalid / total_test_payloads) * 100` |
| 9. Measurement Source | Pytest schema test runner |
| 10. Test Dataset / Workload | N=500 (250 valid, 250 malformed) |
| 11. Measurement Period | Per PR |
| 12. Baseline | 0% |
| 13. Target | **100%** (Proposed Target) |
| 14. Tolerance | 0% |
| 15. Evaluation Method | Unit & contract tests |
| 16. Owner | MCP Engineer |
| 17. Failure Threshold | < 100% |
| 18. Corrective Action | Update Pydantic validator & schema |
| 19. Verification Evidence | Pytest contract report |
| 20. Related Task(s) | TASK-012, TASK-020 |
| 21. Related Test Case(s) | TEST-001, TEST-002 |

### REQ-003: Prevent secret/credential persistence in event store
| Attribute | Specification |
|---|---|
| 1. Requirement ID | `REQ-003` |
| 2. Business Need | Prevent secret/credential persistence in event store |
| 3. User / Stakeholder | Security Engineer |
| 4. Description | Redaction pipeline MUST mask/strip Bearer tokens, API keys, private keys, and sensitive auth headers BEFORE PostgreSQL persistence; default mode stores SHA-256 payload digests only. |
| 5. Category | Security |
| 6. Priority | Must |
| 7. Metric Definition | Secret redaction rate |
| 8. Formula | `(redacted_secrets / injected_secrets) * 100` |
| 9. Measurement Source | Security corpus scanner on DB rows |
| 10. Test Dataset / Workload | N=200 secret patterns corpus |
| 11. Measurement Period | Per PR & release |
| 12. Baseline | 0% |
| 13. Target | **100%** (Proposed Target) |
| 14. Tolerance | 0% |
| 15. Evaluation Method | Automated secret-leakage regression test |
| 16. Owner | AppSec Architect |
| 17. Failure Threshold | < 100% |
| 18. Corrective Action | Block release; expand regex/entropy rules |
| 19. Verification Evidence | Security test report |
| 20. Related Task(s) | TASK-041 |
| 21. Related Test Case(s) | TEST-SEC-001 |

### REQ-004: Preserve full event provenance and normalization version
| Attribute | Specification |
|---|---|
| 1. Requirement ID | `REQ-004` |
| 2. Business Need | Preserve full event provenance and normalization version |
| 3. User / Stakeholder | Security Engineer |
| 4. Description | Every normalized event MUST store `source_id`, `source_type`, `source_event_id`, `raw_event_hash`, `normalization_version`, `original_timestamp`, and `ingested_at`. |
| 5. Category | Functional |
| 6. Priority | Must |
| 7. Metric Definition | Provenance completeness |
| 8. Formula | `(events_with_all_7_provenance_fields / total_stored_events) * 100` |
| 9. Measurement Source | SQL integrity audit query |
| 10. Test Dataset / Workload | All seeded scenarios |
| 11. Measurement Period | Per release |
| 12. Baseline | 0% |
| 13. Target | **100%** (Proposed Target) |
| 14. Tolerance | 0% |
| 15. Evaluation Method | DB constraint + integration test |
| 16. Owner | Database Architect |
| 17. Failure Threshold | < 100% |
| 18. Corrective Action | Enforce NOT NULL DB constraints |
| 19. Verification Evidence | DB schema & test log |
| 20. Related Task(s) | TASK-013, TASK-023 |
| 21. Related Test Case(s) | TEST-003 |

### REQ-005: Reconstruct MCP sessions and tool execution chains
| Attribute | Specification |
|---|---|
| 1. Requirement ID | `REQ-005` |
| 2. Business Need | Reconstruct MCP sessions and tool execution chains |
| 3. User / Stakeholder | Platform Engineer |
| 4. Description | Correlation engine MUST group events by `session_id` / `correlation_id` (and documented time-window heuristics tagged `INFERRED`) and pair `tools/call` requests with responses/errors. |
| 5. Category | Functional |
| 6. Priority | Must |
| 7. Metric Definition | Timeline reconstruction accuracy |
| 8. Formula | `(correctly_ordered_and_paired_events / total_expected_events) * 100` |
| 9. Measurement Source | Seeded scenario evaluator |
| 10. Test Dataset / Workload | 10 seeded multi-source scenarios |
| 11. Measurement Period | Per release |
| 12. Baseline | 0% |
| 13. Target | **>= 95.0%** (Proposed Target) |
| 14. Tolerance | -2.0% |
| 15. Evaluation Method | Deterministic scenario replay suite |
| 16. Owner | Backend Lead |
| 17. Failure Threshold | < 93.0% |
| 18. Corrective Action | Tune correlation linker & document limitation |
| 19. Verification Evidence | Evaluation report |
| 20. Related Task(s) | TASK-030, TASK-031 |
| 21. Related Test Case(s) | TEST-006, TEST-007 |

### REQ-006: Enforce epistemic status classification on every finding
| Attribute | Specification |
|---|---|
| 1. Requirement ID | `REQ-006` |
| 2. Business Need | Enforce epistemic status classification on every finding |
| 3. User / Stakeholder | Security Engineer |
| 4. Description | Every timeline node, relationship, and finding MUST carry one of `OBSERVED`, `INFERRED`, `MISSING`, or `UNVERIFIED`. Missing approval/identity records MUST be tagged `MISSING`, never `BYPASSED`. |
| 5. Category | Functional |
| 6. Priority | Must |
| 7. Metric Definition | Epistemic classification correctness |
| 8. Formula | `(correctly_tagged_findings / total_findings) * 100` |
| 9. Measurement Source | Scenario assertion suite |
| 10. Test Dataset / Workload | Use Case A/B/C seeded fixtures |
| 11. Measurement Period | Per PR |
| 12. Baseline | 0% |
| 13. Target | **100%** (Proposed Target) |
| 14. Tolerance | 0% |
| 15. Evaluation Method | Unit + scenario tests |
| 16. Owner | Principal Architect |
| 17. Failure Threshold | < 100% |
| 18. Corrective Action | Fix rule/correlator logic |
| 19. Verification Evidence | Pytest output |
| 20. Related Task(s) | TASK-032, TASK-051 |
| 21. Related Test Case(s) | TEST-008 |

### REQ-007: Correlate identity and approval evidence when present
| Attribute | Specification |
|---|---|
| 1. Requirement ID | `REQ-007` |
| 2. Business Need | Correlate identity and approval evidence when present |
| 3. User / Stakeholder | Security Engineer |
| 4. Description | System MUST link `auth_context` (actor_id, auth_method, token_fingerprint) and `approval_record` (request, granted/denied/timeout) to tool invocations, or emit `MISSING` gap node. |
| 5. Category | Functional |
| 6. Priority | Must |
| 7. Metric Definition | Approval/identity link precision |
| 8. Formula | `(true_positive_links / total_expected_links) * 100` |
| 9. Measurement Source | Use Case B & C fixtures |
| 10. Test Dataset / Workload | Seeded auth+approval scenarios |
| 11. Measurement Period | Per release |
| 12. Baseline | 0% |
| 13. Target | **100%** (Proposed Target) |
| 14. Tolerance | 0% |
| 15. Evaluation Method | Integration test suite |
| 16. Owner | AppSec Architect |
| 17. Failure Threshold | < 100% |
| 18. Corrective Action | Fix correlation join keys |
| 19. Verification Evidence | Integration test log |
| 20. Related Task(s) | TASK-033 |
| 21. Related Test Case(s) | TEST-009 |

### REQ-008: Detect configured suspicious patterns deterministically
| Attribute | Specification |
|---|---|
| 1. Requirement ID | `REQ-008` |
| 2. Business Need | Detect configured suspicious patterns deterministically |
| 3. User / Stakeholder | Security Engineer |
| 4. Description | Rule engine MUST evaluate configurable YAML rules (e.g., high-risk tool without approval, burst tool calls, sensitive resource URI access, repeated auth failures) without requiring an LLM. |
| 5. Category | Functional |
| 6. Priority | Must |
| 7. Metric Definition | Rule detection recall & precision |
| 8. Formula | `Detected expected alerts / total seeded alerts` |
| 9. Measurement Source | Rule engine evaluator log |
| 10. Test Dataset / Workload | Seeded suspicious-pattern suite (N=15 cases) |
| 11. Measurement Period | Per release |
| 12. Baseline | 0% |
| 13. Target | **100% on seeded rules** (Proposed Target) |
| 14. Tolerance | 0% |
| 15. Evaluation Method | Deterministic rule engine test |
| 16. Owner | Backend Lead |
| 17. Failure Threshold | < 100% |
| 18. Corrective Action | Fix rule evaluator |
| 19. Verification Evidence | Pytest rule report |
| 20. Related Task(s) | TASK-050, TASK-052 |
| 21. Related Test Case(s) | TEST-010 |

### REQ-009: Provide tamper-evident hash-chained evidence records
| Attribute | Specification |
|---|---|
| 1. Requirement ID | `REQ-009` |
| 2. Business Need | Provide tamper-evident hash-chained evidence records |
| 3. User / Stakeholder | Security Engineer |
| 4. Description | Investigation evidence records MUST be append-only with per-investigation SHA-256 `prev_hash -> record_hash` chaining and a verification endpoint/CLI. |
| 5. Category | Security |
| 6. Priority | Must |
| 7. Metric Definition | Tampering detection rate |
| 8. Formula | `(detected_tamper_mutations / total_tamper_mutations) * 100` |
| 9. Measurement Source | Tamper test harness |
| 10. Test Dataset / Workload | N=20 DB/export mutation tests |
| 11. Measurement Period | Per release |
| 12. Baseline | 0% |
| 13. Target | **100%** (Proposed Target) |
| 14. Tolerance | 0% |
| 15. Evaluation Method | Automated tamper-detection test |
| 16. Owner | AppSec Architect |
| 17. Failure Threshold | < 100% |
| 18. Corrective Action | Fix canonical serialization/chain check |
| 19. Verification Evidence | Security test report |
| 20. Related Task(s) | TASK-042 |
| 21. Related Test Case(s) | TEST-SEC-004 |

### REQ-010: Support incident case management and investigator notes
| Attribute | Specification |
|---|---|
| 1. Requirement ID | `REQ-010` |
| 2. Business Need | Support incident case management and investigator notes |
| 3. User / Stakeholder | Security Engineer |
| 4. Description | Investigators MUST be able to create/update investigation cases, attach sessions/events, record analyst notes, and transition status (`OPEN -> IN_REVIEW -> CLOSED`). |
| 5. Category | Functional |
| 6. Priority | Must |
| 7. Metric Definition | Case CRUD workflow pass rate |
| 8. Formula | `Passed API/UI case tests / total case tests` |
| 9. Measurement Source | Pytest + Playwright/API suite |
| 10. Test Dataset / Workload | All 3 case states |
| 11. Measurement Period | Per release |
| 12. Baseline | 0% |
| 13. Target | **100%** (Proposed Target) |
| 14. Tolerance | 0% |
| 15. Evaluation Method | Integration test |
| 16. Owner | Backend Lead |
| 17. Failure Threshold | < 100% |
| 18. Corrective Action | Fix case service |
| 19. Verification Evidence | CI test log |
| 20. Related Task(s) | TASK-053 |
| 21. Related Test Case(s) | TEST-011 |

### REQ-011: Generate deterministic forensic reports (Markdown & JSON)
| Attribute | Specification |
|---|---|
| 1. Requirement ID | `REQ-011` |
| 2. Business Need | Generate deterministic forensic reports (Markdown & JSON) |
| 3. User / Stakeholder | Security Engineer |
| 4. Description | System MUST generate reproducible Markdown and JSON forensic reports citing exact event IDs, `source_id`, timestamps, and epistemic tags. |
| 5. Category | Functional |
| 6. Priority | Must |
| 7. Metric Definition | Report determinism & provenance |
| 8. Formula | `(reports_with_100pct_cited_ids / total_generated_reports) * 100` |
| 9. Measurement Source | Report schema & link validator |
| 10. Test Dataset / Workload | All 3 MVP use cases |
| 11. Measurement Period | Per release |
| 12. Baseline | 0% |
| 13. Target | **100%** (Proposed Target) |
| 14. Tolerance | 0% |
| 15. Evaluation Method | Automated report validator |
| 16. Owner | Backend Lead |
| 17. Failure Threshold | < 100% |
| 18. Corrective Action | Fix report renderer |
| 19. Verification Evidence | Report validation log |
| 20. Related Task(s) | TASK-072 |
| 21. Related Test Case(s) | TEST-012 |

### REQ-012: Export access-controlled, audited evidence bundles
| Attribute | Specification |
|---|---|
| 1. Requirement ID | `REQ-012` |
| 2. Business Need | Export access-controlled, audited evidence bundles |
| 3. User / Stakeholder | Security Engineer |
| 4. Description | Authorized roles MUST be able to export a ZIP/JSON bundle with SHA-256 manifest; every export MUST write an immutable audit log entry. |
| 5. Category | Security |
| 6. Priority | Must |
| 7. Metric Definition | Export authorization & audit rate |
| 8. Formula | `Audited authorized exports / total export attempts` |
| 9. Measurement Source | Security & API test suite |
| 10. Test Dataset / Workload | All roles (Admin/Investigator/Viewer) |
| 11. Measurement Period | Per release |
| 12. Baseline | 0% |
| 13. Target | **100% (0 unauthorized)** (Proposed Target) |
| 14. Tolerance | 0% |
| 15. Evaluation Method | RBAC + audit log test |
| 16. Owner | AppSec Architect |
| 17. Failure Threshold | Any unauthorized export |
| 18. Corrective Action | Block release; fix RBAC guard |
| 19. Verification Evidence | Security test report |
| 20. Related Task(s) | TASK-043, TASK-073 |
| 21. Related Test Case(s) | TEST-SEC-002 |

### REQ-013: Expose read-only MCP Investigation Server
| Attribute | Specification |
|---|---|
| 1. Requirement ID | `REQ-013` |
| 2. Business Need | Expose read-only MCP Investigation Server |
| 3. User / Stakeholder | MCP Developer |
| 4. Description | Official MCP Python SDK server MUST expose strictly read-only Tools, Resources, and Prompts; zero state-mutating or remediation tools. |
| 5. Category | Functional |
| 6. Priority | Must |
| 7. Metric Definition | MCP protocol compatibility |
| 8. Formula | `(passing_mcp_operations / documented_mcp_operations) * 100` |
| 9. Measurement Source | MCP Inspector CLI + SDK client |
| 10. Test Dataset / Workload | All documented tools/resources/prompts |
| 11. Measurement Period | Per release |
| 12. Baseline | 0% |
| 13. Target | **100%** (Proposed Target) |
| 14. Tolerance | 0% |
| 15. Evaluation Method | MCP Inspector & integration test |
| 16. Owner | MCP Engineer |
| 17. Failure Threshold | < 100% |
| 18. Corrective Action | Fix MCP schema/handler |
| 19. Verification Evidence | MCP Inspector log |
| 20. Related Task(s) | TASK-060..063 |
| 21. Related Test Case(s) | TEST-013, TEST-014 |

### REQ-014: Enforce RBAC & tenant/case isolation outside any LLM
| Attribute | Specification |
|---|---|
| 1. Requirement ID | `REQ-014` |
| 2. Business Need | Enforce RBAC & tenant/case isolation outside any LLM |
| 3. User / Stakeholder | Security Engineer |
| 4. Description | All REST and MCP investigation endpoints MUST enforce server-side authentication and RBAC (`admin`, `investigator`, `viewer`, `ingestor`). |
| 5. Category | Security |
| 6. Priority | Must |
| 7. Metric Definition | Unauthorized access block rate |
| 8. Formula | `(blocked_unauthorized_requests / total_unauthorized_attempts) * 100` |
| 9. Measurement Source | RBAC penetration test suite |
| 10. Test Dataset / Workload | N=40 authz bypass test vectors |
| 11. Measurement Period | Per PR & release |
| 12. Baseline | 0% |
| 13. Target | **100% (0 bypasses)** (Proposed Target) |
| 14. Tolerance | 0% |
| 15. Evaluation Method | Automated security test suite |
| 16. Owner | AppSec Architect |
| 17. Failure Threshold | < 100% |
| 18. Corrective Action | Block release; patch middleware |
| 19. Verification Evidence | Security test report |
| 20. Related Task(s) | TASK-040 |
| 21. Related Test Case(s) | TEST-SEC-002 |

### REQ-015: Provide lean Next.js Investigation Dashboard
| Attribute | Specification |
|---|---|
| 1. Requirement ID | `REQ-015` |
| 2. Business Need | Provide lean Next.js Investigation Dashboard |
| 3. User / Stakeholder | Platform Engineer |
| 4. Description | Web UI MUST render investigation list, epistemic-tagged timeline, event provenance drawer, rule alerts, integrity status, and report export. |
| 5. Category | Functional |
| 6. Priority | Must |
| 7. Metric Definition | Core UI journey pass rate |
| 8. Formula | `Passing E2E UI flows / total flows` |
| 9. Measurement Source | Playwright / E2E test |
| 10. Test Dataset / Workload | Use Cases A, B, C |
| 11. Measurement Period | Per release |
| 12. Baseline | 0% |
| 13. Target | **100%** (Proposed Target) |
| 14. Tolerance | 0% |
| 15. Evaluation Method | E2E browser test |
| 16. Owner | Frontend Lead |
| 17. Failure Threshold | < 100% |
| 18. Corrective Action | Fix UI component/API binding |
| 19. Verification Evidence | E2E test report |
| 20. Related Task(s) | TASK-070, TASK-071 |
| 21. Related Test Case(s) | TEST-015 |

### REQ-016: Handle out-of-order, duplicate, and clock-drifted events
| Attribute | Specification |
|---|---|
| 1. Requirement ID | `REQ-016` |
| 2. Business Need | Handle out-of-order, duplicate, and clock-drifted events |
| 3. User / Stakeholder | Platform Engineer |
| 4. Description | Ingestion/correlation MUST deduplicate identical `(source_id, source_event_id)` pairs and flag clock skew/out-of-order arrivals without crashing or fabricating order. |
| 5. Category | Functional |
| 6. Priority | Must |
| 7. Metric Definition | Deduplication & skew handling rate |
| 8. Formula | `Correctly handled edge-case events / total edge-case events` |
| 9. Measurement Source | Chaos/edge-case fixture |
| 10. Test Dataset / Workload | N=100 duplicate/skewed events |
| 11. Measurement Period | Per release |
| 12. Baseline | 0% |
| 13. Target | **100%** (Proposed Target) |
| 14. Tolerance | 0% |
| 15. Evaluation Method | Unit + integration test |
| 16. Owner | Backend Lead |
| 17. Failure Threshold | < 100% |
| 18. Corrective Action | Fix idempotency key / skew flag |
| 19. Verification Evidence | Pytest log |
| 20. Related Task(s) | TASK-024, TASK-031 |
| 21. Related Test Case(s) | TEST-016 |

### REQ-017: Enforce data retention and safe deletion policies
| Attribute | Specification |
|---|---|
| 1. Requirement ID | `REQ-017` |
| 2. Business Need | Enforce data retention and safe deletion policies |
| 3. User / Stakeholder | Security Engineer |
| 4. Description | Admin MUST be able to configure retention TTLs and purge expired cases/events cleanly while recording a purge audit event. |
| 5. Category | Security |
| 6. Priority | Should |
| 7. Metric Definition | Purge completeness & audit |
| 8. Formula | `Purged expired records / total expired records` |
| 9. Measurement Source | Retention job test |
| 10. Test Dataset / Workload | Seeded expired cases |
| 11. Measurement Period | Per release |
| 12. Baseline | 0% |
| 13. Target | **100%** (Proposed Target) |
| 14. Tolerance | 0% |
| 15. Evaluation Method | Integration test |
| 16. Owner | Database Architect |
| 17. Failure Threshold | < 100% |
| 18. Corrective Action | Fix retention worker |
| 19. Verification Evidence | Pytest log |
| 20. Related Task(s) | TASK-044 |
| 21. Related Test Case(s) | TEST-017 |

### REQ-018: Support CLI-based local fixture seeding and verification
| Attribute | Specification |
|---|---|
| 1. Requirement ID | `REQ-018` |
| 2. Business Need | Support CLI-based local fixture seeding and verification |
| 3. User / Stakeholder | MCP Developer |
| 4. Description | Developer CLI MUST seed reproducible incident scenarios (Use Cases A, B, C) and run integrity verification in local Docker Compose. |
| 5. Category | Functional |
| 6. Priority | Should |
| 7. Metric Definition | Seeded scenario reproducibility |
| 8. Formula | `Clean-room seed + verify passes / runs` |
| 9. Measurement Source | Clean Docker Compose run |
| 10. Test Dataset / Workload | 3 MVP scenarios |
| 11. Measurement Period | Per release |
| 12. Baseline | 0% |
| 13. Target | **100%** (Proposed Target) |
| 14. Tolerance | 0% |
| 15. Evaluation Method | Clean-room E2E test |
| 16. Owner | DevSecOps |
| 17. Failure Threshold | < 100% |
| 18. Corrective Action | Fix CLI/seed script |
| 19. Verification Evidence | Release verification log |
| 20. Related Task(s) | TASK-081 |
| 21. Related Test Case(s) | TEST-018 |
