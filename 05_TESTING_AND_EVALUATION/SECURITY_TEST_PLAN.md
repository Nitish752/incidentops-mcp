# Security Test Plan

| Field | Value |
|---|---|
| **Doc ID** | `QA-003` |
| **Owner** | Application Security Architect |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Restricted / Security Review |
| **Related IDs** | THREAT_MODEL, TEST-SEC-001..004 |

## Automated Security Gates (CI + Release)
1. **SAST & Secrets:** `bandit`, `ruff` security rules, `gitleaks` on repo.
2. **Dependency & Container Scan:** `pip-audit`, `npm audit --audit-level=high`, `trivy` on Docker images.
3. **Functional Security Suite:** `pytest tests/security/` covering `TEST-SEC-001` through `TEST-SEC-004`.
