# PHASE-08 Defect Fix & Remediation Prompt
**Prompt ID:** `GAIS-P08-FIX`
**Required Inputs:** Defect list from `GAIS-P08-REV`.

```text
Fix ALL Blocker and High-severity defects from `GAIS-P08-REV`.
For each defect:
1. Apply minimal, scoped fix.
2. Add a dedicated regression test.
3. Re-run `TEST-018, TEST-PERF-001, TEST-PERF-002, TEST-REL-001` and paste actual output.
4. Record any remaining Medium/Low defects honestly as Known Limitations.
```
