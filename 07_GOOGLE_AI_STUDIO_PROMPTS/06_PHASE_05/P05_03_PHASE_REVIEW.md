# PHASE-05 Independent Technical Review Prompt
**Prompt ID:** `GAIS-P05-REV`
**Required Inputs:** Diff / PR for PHASE-05, `GAIS-P05-IMPL` completion report.

```text
ROLE: Independent Technical Reviewer (NOT the implementer).
Inspect the PHASE-05 implementation against:
- Requirements (REQ-006, REQ-008, REQ-010), Stories (STORY-005, STORY-007), Acceptance Criteria (AC-006, AC-008, AC-010)
- Architecture & Contracts (03_SYSTEM_ARCHITECTURE/COMPONENT_DESIGN.md, 03_SYSTEM_ARCHITECTURE/API_SPECIFICATION.md, 02_PRODUCT_REQUIREMENTS/USER_STORIES.md)
- Code quality, error handling, SQL parameterization, test coverage (TEST-008, TEST-010, TEST-011), and documentation accuracy.
OUTPUT: A numbered defect list (`BUG-P05-01`, severity: Blocker/High/Medium/Low) and explicit Evidence Gaps. Do NOT rubber-stamp.
```
