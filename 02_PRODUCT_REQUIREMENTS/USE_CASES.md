# MVP Use Cases

| Field | Value |
|---|---|
| **Doc ID** | `PRD-005` |
| **Owner** | Senior Product Manager |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L2 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | STORY-001..STORY-018 |

## Use Case A: Suspicious Tool Invocation
- **Actor:** AI Security Engineer / Platform Engineer.
- **Trigger:** Alert or report of unexpected filesystem/database tool calls during an agent session.
- **Flow:** Search session -> Inspect `tools/call` sequence -> Correlate `auth_context` and `approval_record` -> Review `RULE-001/003` hits -> Generate timeline & Markdown report.
- **Epistemic Rule:** Only directly recorded calls are `OBSERVED`; inferred cross-server links are `INFERRED`.

## Use Case B: Sensitive Data Access
- **Actor:** AI Security Engineer.
- **Trigger:** Suspected access to sensitive `resources/read` URIs or PII-bearing tool endpoints.
- **Flow:** Filter by resource URI/tool pattern -> Reconstruct identity & policy events -> Verify payload digests (raw sensitive payloads NOT stored by default) -> Export audited bundle.

## Use Case C: Approval Bypass Investigation
- **Actor:** AI Security Engineer.
- **Trigger:** High-risk tool executed without visible human-in-the-loop approval.
- **Flow:** Locate `tools/call` -> Query approval adapter events -> If no matching approval event exists, system emits `MISSING` approval evidence node and flags `RULE-002` (*Potential Missing Approval*).
- **Critical Constraint:** Missing evidence is NEVER reported as proof of bypass; it is reported as `MISSING` / `UNVERIFIED`.
