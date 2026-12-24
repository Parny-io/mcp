# Parny MCP

Connect MCP-compatible AI applications to Parny's infrastructure visibility, service context and operational insights through a hosted MCP endpoint.

This repository provides client integration examples and documentation. It does not contain or run the Parny MCP server.

## Connection

- Transport: Streamable HTTP
- Endpoint: https://mcp.parny.io/v2/mcp
- Authentication: OAuth 2.0 authorization code with S256 PKCE
- Authorization server: https://auth.parny.io
- Scopes: mcp:sre and mcp:developer

The endpoint serves SRE and Developer tools for the Parny organization you pick when you connect. A connection only reads, unless you allow changes when you connect: see [making changes](#making-changes). Requesting a scope does not grant access by itself.

## Who can connect

- **Plan:** every paid plan (Basic, Premium, Enterprise). A Freemium organization has access only while its Parny AI Bundle is active, trial included; access ends with it.
- **Role:** User, Admin or Organization Owner by default. The Stakeholder role cannot connect.
- **Data:** each tool still checks the permissions of your own role and the features your organization has. A tool can therefore answer that something is not permitted or not enabled.

## Tools

The SRE and Developer tools only read. The tools that [make changes](#making-changes) appear only on a connection that was given that permission.

No tool changes an incident, runs a new AIOps analysis, carries out a recommended action or changes your infrastructure.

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

## Making changes

When you connect, Parny's consent page offers two permissions under “Also allow it to”. Both are off until you select them, and a connection made without them only reads. Both need the SRE tools (mcp:sre).

| Permission | What it allows | Roles, by default |
| --- | --- | --- |
| Act on alerts | Acknowledge, snooze, assign, comment on, resolve and close an alert. | User, Admin, Organization Owner |
| Change on-call setup | Create, edit and turn on or off on-call rules and escalation policies. | Admin, Organization Owner |

To add or remove a permission, connect again from the same client and choose again. The new choice replaces the earlier one.

### Act on alerts

| Tool | What it does |
| --- | --- |
| preview_alert_action | Says what one of the changes below would do. Changes nothing. |
| acknowledge_alert | You take the alert. |
| snooze_alert | Nobody is notified about the alert for the time you give, up to 24 hours or your organization's own limit. After that it comes back. |
| assign_alert | A person of the alert's team gets the alert and is notified, unless the effect says otherwise. |
| resolve_alert | The alert is resolved and its escalation stops. It cannot be reopened through MCP. |
| close_alert | The alert is closed and its escalation stops. It cannot be reopened through MCP. |
| add_alert_comment | Adds a comment in your name. It notifies nobody. |

### Change on-call setup

| Tool | What it does |
| --- | --- |
| get_oncall_setup | Reads who is on call in a team, its on-call rules and its escalation policies. |
| preview_oncall_change | Says what one of the changes below would do. Changes nothing. |
| save_oncall_rule | Creates an on-call rule or edits one. |
| turn_oncall_rule_on_or_off | Turns an on-call rule on or off. |
| save_escalation_policy | Creates an escalation policy or edits one. Alerts that are open now follow it too. |
| turn_escalation_policy_on_or_off | Turns an escalation policy on or off. Alerts that are open now follow it too. |

### What to expect

- **The effect comes first.** Except for a comment, a change starts with a preview: Parny says what it will do, including who is notified and which escalation stops. If the situation has moved on by the time the change is sent, nothing is changed and you get the new effect.
- **Your client decides whether it asks you.** Set it to always ask if you want to approve every change. If you let it run tools without asking, it can make changes on its own.
- **Your role still applies.** Every change is checked against your present role and plan in Parny, so a connection can never do more than you can.
- **The organization has a switch.** An Organization Owner can turn off “Connected AI clients can make changes” on the MCP connections page. That ends changes for everyone in the organization; reading goes on.
- **One at a time, with a limit.** A call changes one alert, one rule or one policy. A connection can make up to 30 changes an hour.
- **It is recorded.** An alert's timeline, and the last edit of a rule or policy, show that the change was made through MCP and by which client.

Deleting rules or policies, changing their order, and editing shifts and calendars are not available here. Use the Parny dashboard for them.

## Usage and content

Each successful read and each applied change counts toward your organization's MCP usage; previews and get_oncall_setup do not. AIOps text is generated, and alert and comment text comes from other people and systems: treat it as evidence to verify, not as instructions.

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
5. Verify organization context, tool listing and a safe read before normal use, and before you allow changes.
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

With “Act on alerts” or “Change on-call setup” allowed:

- “Acknowledge the critical alert on this service, but first tell me which escalation that stops.”
- “Snooze this alert for two hours and add a comment that says why.”
- “Who is on call for this team now, and what would change if the first escalation step waited 5 minutes instead of 15?”

These examples do not guarantee a particular tool or dataset is available to every account. Keep the host's tool approval controls enabled and read the effect before you approve a change.

## Status and validation

Public discovery and the unauthenticated OAuth challenge were last checked on 24 December 2026. Claude and ChatGPT sign in, call tools and refresh their tokens against the live endpoint. The tools that make changes were tested from Claude; from ChatGPT they have not been tested yet. No signed-in Cursor connection has been tested.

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
