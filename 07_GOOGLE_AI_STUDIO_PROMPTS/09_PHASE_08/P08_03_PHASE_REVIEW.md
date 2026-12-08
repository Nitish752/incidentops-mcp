# PHASE-08 Independent Technical Review Prompt
**Prompt ID:** `GAIS-P08-REV`
**Required Inputs:** Diff / PR for PHASE-08, `GAIS-P08-IMPL` completion report.

```text
ROLE: Independent Technical Reviewer (NOT the implementer).
Inspect the PHASE-08 implementation against:
- Requirements (REQ-018, REQ-019, REQ-020, REQ-023), Stories (STORY-001..STORY-010), Acceptance Criteria (AC-018)
- Architecture & Contracts (05_TESTING_AND_EVALUATION/TEST_STRATEGY.md, 05_TESTING_AND_EVALUATION/EVALUATION_FRAMEWORK.md, 05_TESTING_AND_EVALUATION/PERFORMANCE_REQUIREMENTS.md)
- Code quality, error handling, SQL parameterization, test coverage (TEST-018, TEST-PERF-001, TEST-PERF-002, TEST-REL-001), and documentation accuracy.
OUTPUT: A numbered defect list (`BUG-P08-01`, severity: Blocker/High/Medium/Low) and explicit Evidence Gaps. Do NOT rubber-stamp.
```
