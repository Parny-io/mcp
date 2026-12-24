# Claude

Parny is listed in Claude's connector directory as [Parny MCP](https://claude.ai/directory/parny-mcp). Check [who can connect](../README.md#who-can-connect) first.

## From the directory

1. Open [Connectors](https://claude.ai/customize/connectors) and search for “Parny MCP”, or open the listing above.
2. Select the connect button and sign in with your Parny account.
3. Choose the organization, select what else Claude may do ([making changes](../README.md#making-changes), off by default) and select Connect.
4. Start a chat, check that the connector is on, and ask for something Parny holds, for example “List my open alerts”.

On a Claude Team or Enterprise plan, an Owner adds the connector for the organization first. Each member then connects with their own Parny account.

## By URL

If you do not use the directory, select Add, then Add custom connector, and enter https://mcp.parny.io/v2/mcp. Keep the sign-in settings Claude detects: Parny accepts Claude's published identity, so there is no client ID or secret to enter.

## Permissions and disconnecting

Claude can ask for your approval before it uses a tool; you set this in the connector's tool permissions. Keep approval on for the tools that make changes if you want to confirm each one.

If Claude does not offer those tools, disconnect Parny, connect again and select the permission on Parny's page.

To disconnect, open [your connectors](https://claude.ai/customize/connectors/yours), select Parny and choose Disconnect, or [disconnect it in Parny](authentication.md#disconnecting).

Sources: https://claude.com/docs/connectors/getting-started and https://claude.com/docs/connectors/custom/add-unlisted
