# User Research Plan

| Field | Value |
|---|---|
| **Doc ID** | `RES-003` |
| **Owner** | Product Researcher |
| **Status** | Approved for Execution (Pending) |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | EPIC-001, VAL-001 |

## Purpose
Define the primary user research plan, participant cohorts, interview script, and evidence capture template required to validate the MCP IncidentOps differentiation hypothesis before committing to full engineering build.

## 1. Target Participant Cohorts (N = 15)
| Cohort | Target Count | Profile | Recruitment Channels |
|---|---|---|---|
| **MCP Server Developers** | 5 | Building/maintaining production or internal MCP servers (Python/TS) | MCP Discord, GitHub contributors, PyPI/npm maintainers |
| **Platform / DevOps Engineers** | 5 | Operating AI gateways, Docker/K8s, OTel pipelines | CNCF/Linux Foundation Slack, DevOps communities |
| **AI Security / Infra Engineers** | 5 | Securing agentic workflows, IAM, DLP, incident response | AI Security working groups, OWASP GenAI / Agentic communities |

## 2. Structured Interview Script (30 Minutes)
1. **Context (5 min):** How many MCP servers and clients (Claude Code, Cursor, custom agents) are in your environment? How are they deployed (stdio vs. HTTP, gateway vs. direct)?
2. **Current Incident Workflow (8 min):** Walk me through the last time an AI agent or MCP tool behaved unexpectedly or triggered a security/ops concern. Where did you look for evidence?
3. **Evidence Availability (7 min):** Which signals do you actually have today: client logs, server logs, gateway logs, OAuth/identity claims, human approval records? What is missing?
4. **Competing Tools & Workarounds (5 min):** Do you use Datadog, Grafana, Pipelock, ContextForge, or agentgateway? Where do they fall short during post-incident investigation?
5. **Concept & Prototype Test (5 min):** If a local Docker tool ingested those fragmented logs, built an evidence-tagged timeline (`OBSERVED` vs `MISSING`), and exposed read-only MCP investigation tools, would you test it with sanitized logs?

## 3. Evidence Collection Template (Per Interview)
```markdown
- Participant ID: [P-01 .. P-15] (No PII stored)
- Cohort: [MCP Dev | Platform | AI Security]
- Date: YYYY-MM-DD
- Current Stack: [Clients, Gateways, Observability]
- Top 3 Investigation Pain Points (verbatim quotes):
- Evidence Gaps Observed: [e.g., missing approval logs, no correlation_id]
- Willingness to Test Prototype: [Yes / No / Conditional]
- Willingness to Share Sanitized Dataset: [Yes / No]
```
