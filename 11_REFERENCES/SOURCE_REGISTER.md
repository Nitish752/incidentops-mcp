# Source Register

| Field | Value |
|---|---|
| **Doc ID** | `REF-001` |
| **Owner** | Product Researcher |
| **Status** | Verified |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | EPIC-001 |

## Purpose
Central register of all external sources consulted during Stage 1 market, protocol, and competitor research. Distinguishes official specifications/documentation from independent reporting and community discussions.

## Source Table

| Source ID | Source Title | Publisher | URL | Pub/Update Date | Access Date | Claim Supported | Source Type | Reliability |
|---|---|---|---|---|---|---|---|---|
| SRC-001 | Specification - What is the Model Context Protocol (MCP)? (2026-07-28) | Model Context Protocol (Anthropic / AAIF) | https://modelcontextprotocol.io/specification/2026-07-28 | 2026-07-28 | 2026-12-08 | MCP JSON-RPC 2.0 base protocol, Hosts/Clients/Servers, Tools/Resources/Prompts primitives, security principles | Official Spec | High |
| SRC-002 | Specification (2025-11-25) | Model Context Protocol | https://modelcontextprotocol.io/specification/2025-11-25 | 2025-11-25 | 2026-12-08 | Prior MCP spec baseline for backward compatibility | Official Spec | High |
| SRC-003 | OpenTelemetry MCP Attributes Registry | OpenTelemetry | https://opentelemetry.io/docs/specs/semconv/registry/attributes/mcp/ | 2026 | 2026-12-08 | `mcp.method.name`, `mcp.protocol.version`, `mcp.resource.uri`, `mcp.session.id` attributes | Official Spec | High |
| SRC-004 | Semantic Conventions for Model Context Protocol (MCP) | OpenTelemetry GenAI SIG | https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/mcp.md | 2026-11-26 | 2026-12-08 | Status: Development; `params._meta` traceparent propagation (SEP-414); span/metric names | Official Repo | High |
| SRC-005 | Official MCP Python SDK (`modelcontextprotocol/python-sdk`) | Model Context Protocol | https://github.com/modelcontextprotocol/python-sdk | 2026 | 2026-12-08 | Python SDK capabilities, MIT license, v2 alpha (`mcp 2.0.0a2`) targeting 2026-07-28 spec | Official Repo | High |
| SRC-006 | MCP Python SDK PyPI (`mcp 2.0.0a2`) | PyPI / MCP | https://pypi.org/project/mcp/2.0.0a2/ | 2026 | 2026-12-08 | v2 alpha breaking changes notice; stability consideration for pinning v1 vs v2 | Official Registry | High |
| SRC-007 | MCP Inspector (`modelcontextprotocol/inspector`) | Model Context Protocol | https://github.com/modelcontextprotocol/inspector | 2026 | 2026-12-08 | Deterministic testing (Web/CLI/TUI/mcpdo) and local secret storage caveats | Official Repo | High |
| SRC-008 | Available Now: ContextForge MCP Gateway 1.0.0 Beta | IBM Developer (Mihai Criveti) | https://developer.ibm.com/blogs/context-forge-mcp-gateway-now-available/ | 2025-12-16 | 2026-12-08 | IBM ContextForge capabilities: RBAC, SSO, OTel tracing, REST-to-MCP wrapping | Official Vendor Blog | High |
| SRC-009 | MCP Gateway Comparison 2026: Open Source, AWS, Azure | VDF.AI | https://vdf.ai/blog/mcp-gateway-comparison/ | 2026-10-02 | 2026-12-08 | Comparison of Docker MCP Gateway (MIT), IBM ContextForge (Apache 2.0), agentgateway (Apache 2.0), Microsoft MCP Gateway, Obot | Independent Analysis | Medium-High |
| SRC-010 | agentgateway (`agentgateway/agentgateway`) | Linux Foundation / AAIF (Solo.io) | https://github.com/agentgateway/agentgateway | 2025–2026 | 2026-12-08 | Vendor-neutral Apache-2.0 agentic proxy for MCP/A2A, JWT/API-key/OAuth, security & analytics | Official Repo | High |
| SRC-011 | Linux Foundation Welcomes Agentgateway Project | Linux Foundation | https://www.linuxfoundation.org/press/linux-foundation-welcomes-agentgateway-project-to-accelerate-ai-agent-adoption-while-maintaining-security-observability-and-governance | 2025-08-25 | 2026-12-08 | Governance transition of agentgateway to Linux Foundation | Official Press Release | High |
| SRC-012 | Pipelock (`pipelab-org/pipelock`) | Pipelab-org | https://github.com/pipelab-org/pipelock | 2026 | 2026-12-08 | Open-source AI agent firewall for MCP/A2A/HTTP/WebSocket; DLP/SSRF/injection scanning; mediator-signed action receipts | Official Repo | High |
| SRC-013 | PagerDuty MCP Server (`PagerDuty/pagerduty-mcp-server`) | PagerDuty | https://github.com/pagerduty/pagerduty-mcp-server | 2026-09-04 | 2026-12-08 | Official local MCP server for managing PagerDuty incidents, services, schedules | Official Repo | High |
| SRC-014 | Sentry MCP Server (`getsentry/sentry-mcp-stdio` & `mcp.sentry.dev`) | Sentry | https://github.com/getsentry/sentry-mcp-stdio | 2026 | 2026-12-08 | Human-in-the-loop coding agent MCP server for Sentry error/issue retrieval | Official Repo | High |
| SRC-015 | Datadog MCP Server & Agent Observability MCP | Datadog | https://docs.datadoghq.com/llm_observability/build_with_ai/mcp_server/ | 2026 | 2026-12-08 | Datadog `llmobs` MCP toolset for trace RCA, session classification, and RBAC-governed agent access | Official Docs | High |
| SRC-016 | MCP Server Observability Dashboard (#25252) | Grafana Labs (Community) | https://grafana.com/grafana/dashboards/25252-mcp-server-observability/ | 2026-05-04 | 2026-12-08 | Prometheus-based Grafana dashboard for MCP transport, tool execution, and session health | Official Marketplace / Community | Medium |
| SRC-017 | `mcp-incident-copilot` Listing | MCP List | https://mcplist.eu/servers/72561/ | 2026-10-16 | 2026-12-08 | Unofficial/independent incident copilot MCP server listing (distinct from forensic platform) | Directory Listing | Low-Medium |
| SRC-018 | MCP Observability Explained | Obot.ai | https://obot.ai/blog/mcp-observability-how-to-monitor-ai-agent-activity-in-the-enterprise/ | 2026-06-26 | 2026-12-08 | Enterprise blind spots: identity attribution, missing audit trails, reconstructing who accessed what | Vendor Technical Article | Medium |
