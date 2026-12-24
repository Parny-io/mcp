# MCP authentication

The hosted Parny MCP endpoint uses OAuth authorization code flow with S256 PKCE. Choose a client/host that supports this flow over remote Streamable HTTP. A local LLM requires an MCP-capable host to perform discovery, authorization and tool calls on its behalf.

## Public discovery checked on 24 December 2026

Protected resource metadata:
https://mcp.parny.io/.well-known/oauth-protected-resource/v2/mcp

Authorization-server metadata:
https://auth.parny.io/.well-known/oauth-authorization-server

The protected resource advertises https://mcp.parny.io/v2/mcp, auth.parny.io and mcp:sre / mcp:developer scopes. The authorization server advertises authorization-code and refresh-token grants, S256 PKCE, public-client token authentication and a revocation endpoint.

It advertises Client ID Metadata Document support and no dynamic client registration endpoint. Claude and ChatGPT sign in with their own metadata documents. This does not establish that another host will authenticate successfully.

## Client identity and callbacks

There are two ways to identify a client:

- **Client ID Metadata Document:** the client ID is an https URL where the host publishes its name and callback URIs. No registration at Parny is needed. The callback must be one listed in that document.
- **Client ID approved by Parny:** for a host without such a document, with its actual callback URI.

Do not invent a client ID or reuse another application's callbacks. Client secrets must not be distributed in this repository.

A client metadata URL is a separate integration mechanism, not an arbitrary GitHub repository link. No hosted metadata document, client registration or persistent access is provisioned by this package.

Additional hosts require host-specific testing. The included Cursor adapter's configuration is documented separately in cursor.md.

## Sign-in and consent

1. The client opens Parny in the browser. Sign in with your Parny account if asked; you return to the same request. A request expires after 10 minutes.
2. The page names the client, the host it comes from, the host it returns to and what it will be able to read. A client that identifies itself with a metadata document is shown as not verified by Parny. Continue only if you started the connection yourself from the host the page names.
3. Choose the organization. Under “Also allow it to”, select “Act on alerts” or “Change on-call setup” only if the client should [make changes](../README.md#making-changes); leave both empty to only read. “Change on-call setup” appears only if your role can edit on-call setup. Then select Connect. Only organizations with access to the MCP can be connected; an organization with one of the two modules is connected with that module only.

Your plan, role and membership are checked again after the connection is made. When one of them no longer allows access, the tools stop answering.

The permission to make changes is not an OAuth scope: a client cannot request it, only you can give it on this page. Connecting again from the same client replaces your earlier choice.

An access token is valid for one hour. A refresh token is replaced each time it is used and is valid for 30 days, so a client that stays unused for longer has to sign in again.

## Disconnecting

In Parny, open your organization's management page and select MCP connections. It lists your own connections, and the whole organization's for an Organization Owner. Disconnect stops that client from using Parny until it is connected again. You can also disconnect Parny in the client itself.

On the same page an Organization Owner can turn off “Connected AI clients can make changes” for the whole organization. Connections then only read.

## Acceptance tests

Verify discovery, callback, explicit consent, resource audience, correct organization/module access, tool listing, a safe read, token refresh and revocation. Verify too that a connection made without the two permissions lists no tool that makes changes. Do not request offline_access unless the provider requires and supports it. Do not combine a Bearer token with an API-key header. Keep credentials out of screenshots, logs and public issues.

The MCP service is hosted remotely even when the LLM runs locally. Review data flows and the host's tool approval settings.
