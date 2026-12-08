# PHASE-04 Independent Technical Review Prompt
**Prompt ID:** `GAIS-P04-REV`
**Required Inputs:** Diff / PR for PHASE-04, `GAIS-P04-IMPL` completion report.

```text
ROLE: Independent Technical Reviewer (NOT the implementer).
Inspect the PHASE-04 implementation against:
- Requirements (REQ-003, REQ-009, REQ-012, REQ-014, REQ-017, REQ-021), Stories (STORY-002, STORY-006, STORY-010), Acceptance Criteria (AC-003, AC-009, AC-012, AC-014, AC-017)
- Architecture & Contracts (04_MCP_AND_SECURITY/THREAT_MODEL.md, 04_MCP_AND_SECURITY/SECURITY_REQUIREMENTS.md, 04_MCP_AND_SECURITY/AUTHORIZATION_MODEL.md, 04_MCP_AND_SECURITY/EVIDENCE_INTEGRITY_SPEC.md)
- Code quality, error handling, SQL parameterization, test coverage (TEST-SEC-001, TEST-SEC-002, TEST-SEC-003, TEST-SEC-004, TEST-017), and documentation accuracy.
OUTPUT: A numbered defect list (`BUG-P04-01`, severity: Blocker/High/Medium/Low) and explicit Evidence Gaps. Do NOT rubber-stamp.
```
