# Parny MCP release checklist

## Before each release

- [ ] Review every file for confidential information and customer data.
- [ ] Compare the tool list in the README with the live endpoint.
- [ ] Recheck public discovery and update its date.
- [ ] Verify current Claude, ChatGPT and Cursor documentation and Cursor's manifest requirements.
- [ ] Obtain approval for any new OAuth client registration or persistent access.

## Open

- [ ] Add the public repository URL to the manifest if desired.
- [ ] Optionally add a brand-approved logo and reference its relative path.
- [ ] Configure a tested public client ID for Cursor or confirm the per-install configuration experience.

## Runtime acceptance for each advertised client

State on 24 December 2026, against the live endpoint:

| Check | Claude | ChatGPT | Cursor |
| --- | --- | --- | --- |
| Sign-in and consent | done | done | open |
| Safe read with an SRE tool | done | done | open |
| Safe read with a Developer tool | done | done | open |
| Token refresh | done | done | open |
| Changes to alerts and on-call setup, in a test organization | done | open | open |
| Disconnect and connect again | open | open | open |

Also for each client:

- [ ] Record the tested version and date in a sanitized test record.
- [ ] Confirm unauthorized organizations and modules are inaccessible.
- [ ] Confirm a connection without the two permissions lists no tool that makes changes.
- [ ] For the optional Cursor adapter, confirm variable substitution in auth.CLIENT_ID.
- [ ] Test Cursor desktop; test Web/Agents separately if advertised.

## Optional Cursor Marketplace submission

A repository link alone is not an approval or a working OAuth integration. Once the configuration works and the owner approves, submit the repository's URL at https://cursor.com/marketplace/publish. Complete any additional current form fields and wait for Cursor's review.

This package does not register a client, grant consent or submit a Marketplace application.
