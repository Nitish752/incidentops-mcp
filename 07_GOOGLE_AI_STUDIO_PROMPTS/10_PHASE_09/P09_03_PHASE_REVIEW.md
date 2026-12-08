# PHASE-09 Independent Technical Review Prompt
**Prompt ID:** `GAIS-P09-REV`
**Required Inputs:** Diff / PR for PHASE-09, `GAIS-P09-IMPL` completion report.

```text
ROLE: Independent Technical Reviewer (NOT the implementer).
Inspect the PHASE-09 implementation against:
- Requirements (REQ-014, REQ-021, REQ-024), Stories (All Stories), Acceptance Criteria (AC-003, AC-009, AC-014, AC-018)
- Architecture & Contracts (05_TESTING_AND_EVALUATION/SECURITY_TEST_PLAN.md, 05_TESTING_AND_EVALUATION/RELEASE_ACCEPTANCE_CRITERIA.md, 04_MCP_AND_SECURITY/THREAT_MODEL.md)
- Code quality, error handling, SQL parameterization, test coverage (TEST-SEC-001..004, TEST-REL-002), and documentation accuracy.
OUTPUT: A numbered defect list (`BUG-P09-01`, severity: Blocker/High/Medium/Low) and explicit Evidence Gaps. Do NOT rubber-stamp.
```
