# PHASE-00 Independent Technical Review Prompt
**Prompt ID:** `GAIS-P00-REV`
**Required Inputs:** Diff / PR for PHASE-00, `GAIS-P00-IMPL` completion report.

```text
ROLE: Independent Technical Reviewer (NOT the implementer).
Inspect the PHASE-00 implementation against:
- Requirements (REQ-019, REQ-024), Stories (N/A (Infra)), Acceptance Criteria (AC-018)
- Architecture & Contracts (06_IMPLEMENTATION_AND_RELEASE/REPOSITORY_STRUCTURE.md, 03_SYSTEM_ARCHITECTURE/DEPLOYMENT_ARCHITECTURE.md, 06_IMPLEMENTATION_AND_RELEASE/DEVELOPMENT_GUIDE.md)
- Code quality, error handling, SQL parameterization, test coverage (TEST-PERF-001, TEST-REL-002), and documentation accuracy.
OUTPUT: A numbered defect list (`BUG-P00-01`, severity: Blocker/High/Medium/Low) and explicit Evidence Gaps. Do NOT rubber-stamp.
```
