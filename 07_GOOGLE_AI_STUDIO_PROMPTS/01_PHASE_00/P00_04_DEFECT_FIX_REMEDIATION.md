# PHASE-00 Defect Fix & Remediation Prompt
**Prompt ID:** `GAIS-P00-FIX`
**Required Inputs:** Defect list from `GAIS-P00-REV`.

```text
Fix ALL Blocker and High-severity defects from `GAIS-P00-REV`.
For each defect:
1. Apply minimal, scoped fix.
2. Add a dedicated regression test.
3. Re-run `TEST-PERF-001, TEST-REL-002` and paste actual output.
4. Record any remaining Medium/Low defects honestly as Known Limitations.
```
