# Airdun plugins for Claude

Airdun is a platform for multi-channel customer communication: workflows and campaigns by email, SMS, WhatsApp and in-app, started by events from your backend, changes to your contacts and segments, or failed Stripe payments.

This plugin connects Claude to your Airdun workspace, so you can manage all of it from a conversation. Claude reads your contacts, segments, workflows and results, writes workflows, messages, segments and campaigns, and prepares contact imports. Anything with consequences, such as activating a workflow or sending a campaign, waits for your confirmation in the conversation.

The plugin contains:

- **The Airdun MCP server** (`https://mcp.airdun.com/mcp`): the tools. You sign in with your Airdun account the first time Claude uses them, and you choose the workspace.
- **The `airdun` skill**: how Airdun works (workflows, conditions, messages, campaigns, imports, events) so Claude uses the tools correctly without asking first.

It works in Claude Code, Cowork and claude.ai.

## Install

### Claude Code

```
/plugin marketplace add airdun-org/airdun-plugins
/plugin install airdun@airdun
```

To receive new versions automatically, open `/plugin`, go to the Marketplaces tab and turn on auto-update for `airdun`.

### claude.ai and Cowork

Open the plugins settings, choose **Add marketplace**, enter `airdun-org/airdun-plugins`, then install **airdun**. New versions reach your account automatically.

## Permissions

Claude acts with your role in the workspace. A member can read. An owner or an admin can also write drafts and, after confirming in the conversation, publish, activate, send or stop. You can see the calls Claude made, and revoke its access, in Airdun under Settings › Agents.

## Already using the Airdun MCP server?

If you added `https://mcp.airdun.com/mcp` by hand before, remove that connection after installing the plugin, so Claude does not see the Airdun tools twice.

## License

MIT
