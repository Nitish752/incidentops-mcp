# PHASE-09 Security Hardening Prompt
**Prompt ID:** `GAIS-P09-SEC`
**Required Inputs:** PHASE-09 code, `04_MCP_AND_SECURITY/THREAT_MODEL.md`, `SECURITY_REQUIREMENTS.md`.

```text
ROLE: Application Security Architect.
Audit PHASE-09 changes for:
- Secret/PII leakage, pre-persistence redaction, RBAC & tenant isolation, SQLi/path traversal, untrusted input framing, container non-root/limits, error disclosure.
Run `bandit`, `pip-audit` / `npm audit`, and relevant `TEST-SEC-*` tests.
Report actual tool outputs; never claim full security certification.
```
