# PHASE-07 Independent Technical Review Prompt
**Prompt ID:** `GAIS-P07-REV`
**Required Inputs:** Diff / PR for PHASE-07, `GAIS-P07-IMPL` completion report.

```text
ROLE: Independent Technical Reviewer (NOT the implementer).
Inspect the PHASE-07 implementation against:
- Requirements (REQ-011, REQ-012, REQ-015), Stories (STORY-009), Acceptance Criteria (AC-011, AC-012, AC-015)
- Architecture & Contracts (03_SYSTEM_ARCHITECTURE/API_SPECIFICATION.md, 02_PRODUCT_REQUIREMENTS/PERSONAS_AND_USER_JOURNEYS.md, 04_MCP_AND_SECURITY/EVIDENCE_INTEGRITY_SPEC.md)
- Code quality, error handling, SQL parameterization, test coverage (TEST-012, TEST-015, TEST-SEC-002), and documentation accuracy.
OUTPUT: A numbered defect list (`BUG-P07-01`, severity: Blocker/High/Medium/Low) and explicit Evidence Gaps. Do NOT rubber-stamp.
```
