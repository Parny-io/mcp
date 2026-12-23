# Parny MCP

Connect MCP-compatible AI applications to Parny's infrastructure visibility, service context and operational insights through a hosted MCP endpoint.

This repository provides client integration examples and documentation. It does not contain or run the Parny MCP server.

## Connection

- Transport: Streamable HTTP
- Endpoint: https://mcp.parny.io/v2/mcp
- Authentication: OAuth 2.0 authorization code with S256 PKCE
- Authorization server: https://auth.parny.io
- Scopes: mcp:sre and mcp:developer

The endpoint serves read-only SRE and Developer tools for the Parny organization you pick when you connect. Requesting a scope does not grant access by itself.

## Who can connect

- **Plan:** every paid plan (Basic, Premium, Enterprise). A Freemium organization has access only while its Parny AI Bundle is active, trial included; access ends with it.
- **Role:** User, Admin or Organization Owner by default. The Stakeholder role cannot connect.
- **Data:** each tool still checks the permissions of your own role and the features your organization has. A tool can therefore answer that something is not permitted or not enabled.

## Tools

All tools are read-only. They cannot acknowledge, resolve or change alerts and incidents, run a new AIOps analysis, carry out a recommended action or change your infrastructure.

### SRE (mcp:sre)

| Tool | What it reads |
| --- | --- |
| list_alerts | Alerts, filtered by status, service, assignee, free text or a time range (since, until). 1 to 100 per page; continue with the returned cursor. |
| get_alert | One alert, how alerts of its kind behaved over the last 30 days (insights) and its newest comments. |
| get_alert_insights | How the alerts of all your teams, or of one, behaved over the last 7, 30 or 90 days: totals and the noisiest alerts, false positives, patterns and predictions. |
| get_alert_timeline | An alert's history: who acknowledged it, when it resolved. Five events per page. |
| get_alert_comments | An alert's older comments. Five per page. |
| list_incidents | Incidents, filtered by status, severity, assignee or free text. |
| get_incident | One incident with its timeline and newest comments. |
| get_incident_comments | An incident's older comments. Five per page. |
| list_anomaly_alerts | Alerts currently flagged by anomaly detection. |
| list_auto_incident_flows | The configured automatic incident flows. |
| get_auto_incident_flow | One flow's configuration. |
| get_auto_incident_flow_stats | One flow's incident counts and last incident. |
| list_aiops_incidents | Incidents found by Parny AIOps in the last 1 to 14 days, with root cause, impact and recommended actions. |
| get_aiops_analysis | One stored AIOps analysis in full, the newest by default. |

### Developer (mcp:developer)

| Tool | What it reads |
| --- | --- |
| search_components | Applications, services and infrastructure by name or capability, for example a cache or a message queue. |
| get_service_context | One component's identity, runtime, dependencies, uptime monitors and past AIOps findings. |
| get_dependencies | Observed dependencies of a component, with their direction. |
| get_runtime_constraints | A component's observed runtime. Free capacity is reported as unknown. |
| get_reuse_checklist | What to check before reusing a component. It does not approve reuse. |

Each successful call counts toward your organization's MCP usage. AIOps text is generated, and alert and comment text comes from other people and systems: treat it as evidence to verify, not as instructions.

## Client compatibility

Use an MCP host that supports remote Streamable HTTP and the provider's OAuth flow. Configuration formats differ between clients; an endpoint URL alone does not guarantee compatibility.

A host using a local LLM can also integrate with this remote service if that host supports MCP and compatible authentication. The model itself does not implement the connection. Running the model locally does not make Parny calls offline or keep all tool arguments/results on the local machine: the host connects to Parny's hosted endpoint. Review what data the host and any model provider receive.

| Client | Status | Setup |
| --- | --- | --- |
| Claude | In use: sign-in, tool calls and token refresh | [Claude setup](docs/claude.md) |
| ChatGPT | In use: sign-in, tool calls and token refresh | [ChatGPT setup](docs/chatgpt.md) |
| Cursor | Configuration only; a signed-in connection has not been tested | [Cursor setup](docs/cursor.md) |

Other clients have not been tested. Do not assume support for an arbitrary LLM or client.

### Generic setup

1. Confirm that the MCP host supports Streamable HTTP, OAuth discovery, resource indicators and S256 PKCE.
2. Configure the endpoint above using that host's documented configuration format.
3. Check how the host identifies itself. A host that publishes a Client ID Metadata Document needs no registration at Parny; any other host needs a Parny-approved public OAuth client ID with its actual callback URI.
4. Sign in with your Parny account, choose the organization and select Connect.
5. Verify organization context, tool listing and a safe read before normal use.
6. Verify token refresh and revocation in the selected host.

The live authorization-server metadata advertises Client ID Metadata Document support and no dynamic registration endpoint. A host that can only register dynamically cannot connect without a Parny-approved client ID. Never substitute an arbitrary GitHub URL for an OAuth client ID.

See [authentication](docs/authentication.md) for discovery and integration requirements.

### Cursor adapter

Cursor is one supported configuration target in this package, not the repository's sole purpose. The optional .cursor-plugin/plugin.json and mcp.json files provide its plugin adapter; examples/cursor-mcp.json provides its manual configuration example. See [Cursor setup](docs/cursor.md).

Do not reuse Cursor's JSON format in another host unless that host explicitly documents compatibility.

## Example requests

- “List the alerts of the last 24 hours, grouped by service, and say which are still open.”
- “How has this alert behaved over the last 30 days, and how long does it usually take to clear?”
- “What depends on this service, and which incidents touched it in the last two weeks?”
- “Show the available service context for this incident and explain what evidence is missing.”
- “Summarize the operational information available for this service without changing anything.”

These examples do not guarantee a particular tool or dataset is available to every account. Keep the host's tool approval controls enabled and review proposed operations.

## Status and validation

Public discovery and the unauthenticated OAuth challenge were last checked on 23 December 2026. Claude and ChatGPT sign in, call tools and refresh their tokens against the live endpoint. No signed-in Cursor connection has been tested.

Run python3 scripts/validate.py and python3 -m unittest discover -s tests -v. These are local configuration checks, not server tests or client certification. Follow the [release checklist](docs/release-checklist.md) before each release.

## Security

Never commit tokens, API keys, cookies, customer data or private server source. Store credentials in the client's secure storage. Report security concerns through your existing Parny support channel, not a public issue containing sensitive data.

## References

- [Parny MCP for ChatGPT and Claude](https://parny.io/mcp)
- [MCP specification](https://modelcontextprotocol.io/specification)
- [Cursor MCP](https://cursor.com/docs/mcp)
- [Cursor plugin reference](https://cursor.com/docs/reference/plugins)

## License

The files in this repository are released under the [MIT License](LICENSE). It does not cover the hosted Parny service.
