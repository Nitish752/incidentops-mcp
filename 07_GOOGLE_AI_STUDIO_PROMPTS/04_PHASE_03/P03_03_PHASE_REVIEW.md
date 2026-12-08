# PHASE-03 Independent Technical Review Prompt
**Prompt ID:** `GAIS-P03-REV`
**Required Inputs:** Diff / PR for PHASE-03, `GAIS-P03-IMPL` completion report.

```text
ROLE: Independent Technical Reviewer (NOT the implementer).
Inspect the PHASE-03 implementation against:
- Requirements (REQ-005, REQ-006, REQ-007, REQ-016), Stories (STORY-003, STORY-004), Acceptance Criteria (AC-005, AC-006, AC-007, AC-016)
- Architecture & Contracts (03_SYSTEM_ARCHITECTURE/COMPONENT_DESIGN.md, 02_PRODUCT_REQUIREMENTS/USE_CASES.md, 02_PRODUCT_REQUIREMENTS/USER_STORIES.md)
- Code quality, error handling, SQL parameterization, test coverage (TEST-006, TEST-007, TEST-008, TEST-009, TEST-016), and documentation accuracy.
OUTPUT: A numbered defect list (`BUG-P03-01`, severity: Blocker/High/Medium/Low) and explicit Evidence Gaps. Do NOT rubber-stamp.
```
