# PHASE-02 Independent Technical Review Prompt
**Prompt ID:** `GAIS-P02-REV`
**Required Inputs:** Diff / PR for PHASE-02, `GAIS-P02-IMPL` completion report.

```text
ROLE: Independent Technical Reviewer (NOT the implementer).
Inspect the PHASE-02 implementation against:
- Requirements (REQ-001, REQ-002, REQ-003, REQ-004, REQ-016), Stories (STORY-001, STORY-002), Acceptance Criteria (AC-001, AC-002, AC-003, AC-004, AC-016)
- Architecture & Contracts (04_MCP_AND_SECURITY/MCP_INTEGRATION_SPEC.md, 04_MCP_AND_SECURITY/DATA_PRIVACY_AND_RETENTION.md, 03_SYSTEM_ARCHITECTURE/DATA_FLOW.md, 03_SYSTEM_ARCHITECTURE/API_SPECIFICATION.md)
- Code quality, error handling, SQL parameterization, test coverage (TEST-004, TEST-005, TEST-016, TEST-SEC-001), and documentation accuracy.
OUTPUT: A numbered defect list (`BUG-P02-01`, severity: Blocker/High/Medium/Low) and explicit Evidence Gaps. Do NOT rubber-stamp.
```
