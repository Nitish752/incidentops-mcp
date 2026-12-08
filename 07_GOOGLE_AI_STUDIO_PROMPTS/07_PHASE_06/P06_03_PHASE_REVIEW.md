# PHASE-06 Independent Technical Review Prompt
**Prompt ID:** `GAIS-P06-REV`
**Required Inputs:** Diff / PR for PHASE-06, `GAIS-P06-IMPL` completion report.

```text
ROLE: Independent Technical Reviewer (NOT the implementer).
Inspect the PHASE-06 implementation against:
- Requirements (REQ-013, REQ-014), Stories (STORY-008), Acceptance Criteria (AC-013, AC-014)
- Architecture & Contracts (04_MCP_AND_SECURITY/MCP_INTEGRATION_SPEC.md, 04_MCP_AND_SECURITY/MCP_TOOL_RESOURCE_PROMPT_SPEC.md, 03_SYSTEM_ARCHITECTURE/ARCHITECTURE_DECISION_RECORDS.md (ADR-004))
- Code quality, error handling, SQL parameterization, test coverage (TEST-013, TEST-014, TEST-SEC-002), and documentation accuracy.
OUTPUT: A numbered defect list (`BUG-P06-01`, severity: Blocker/High/Medium/Low) and explicit Evidence Gaps. Do NOT rubber-stamp.
```
