# PHASE-10 Independent Technical Review Prompt
**Prompt ID:** `GAIS-P10-REV`
**Required Inputs:** Diff / PR for PHASE-10, `GAIS-P10-IMPL` completion report.

```text
ROLE: Independent Technical Reviewer (NOT the implementer).
Inspect the PHASE-10 implementation against:
- Requirements (REQ-018, REQ-024), Stories (All Stories), Acceptance Criteria (AC-018)
- Architecture & Contracts (06_IMPLEMENTATION_AND_RELEASE/RELEASE_PLAN.md, 06_IMPLEMENTATION_AND_RELEASE/README.md, 06_IMPLEMENTATION_AND_RELEASE/LICENSE)
- Code quality, error handling, SQL parameterization, test coverage (TEST-REL-002), and documentation accuracy.
OUTPUT: A numbered defect list (`BUG-P10-01`, severity: Blocker/High/Medium/Low) and explicit Evidence Gaps. Do NOT rubber-stamp.
```
