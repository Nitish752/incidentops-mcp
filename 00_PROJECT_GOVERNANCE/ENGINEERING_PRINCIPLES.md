# Engineering Principles

| Field | Value |
|---|---|
| **Doc ID** | `GOV-002` |
| **Owner** | Principal Software Architect |
| **Status** | Approved |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | REQ-001..REQ-024 |

## Engineering Principle #01: No Unmeasured Expectations. No Unsupported Guarantees.
Every user expectation must follow the mandatory chain:
`Business Need -> Requirement -> Metric -> Target -> Design -> Implementation -> Evaluation -> Evidence`.

### Mandatory 21 Attributes for Significant Requirements
1. Requirement ID | 2. Business need | 3. User/stakeholder | 4. Description | 5. Category | 6. Priority | 7. Metric definition | 8. Formula | 9. Measurement source | 10. Test dataset/workload | 11. Measurement period | 12. Baseline | 13. Target | 14. Tolerance | 15. Evaluation method | 16. Owner | 17. Failure threshold | 18. Corrective action | 19. Verification evidence | 20. Related task | 21. Related test case.

### Epistemic & Evidence Classification Rules
- **Proposed target** != **Measured result** != **Verified result**.
- **Unverified assumption** and **Known limitation** must be explicitly tagged.
- **Investigation Findings:** Strictly `OBSERVED` | `INFERRED` | `MISSING` | `UNVERIFIED`.
- **Lean Local Constraint:** Must run on Windows 11 + WSL2 Ubuntu (8 GB RAM, CPU-only, no mandatory GPU/LLM/Kafka/Elasticsearch/K8s).
