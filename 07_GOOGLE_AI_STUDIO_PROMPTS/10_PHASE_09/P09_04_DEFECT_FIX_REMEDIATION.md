# PHASE-09 Defect Fix & Remediation Prompt
**Prompt ID:** `GAIS-P09-FIX`
**Required Inputs:** Defect list from `GAIS-P09-REV`.

```text
Fix ALL Blocker and High-severity defects from `GAIS-P09-REV`.
For each defect:
1. Apply minimal, scoped fix.
2. Add a dedicated regression test.
3. Re-run `TEST-SEC-001..004, TEST-REL-002` and paste actual output.
4. Record any remaining Medium/Low defects honestly as Known Limitations.
```
