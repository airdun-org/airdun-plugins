# Airdun

Airdun is a platform for multi-channel customer communication: workflows and campaigns by email, SMS, WhatsApp and in-app, started by events from your backend, changes to your contacts and segments, or failed Stripe payments. This plugin connects Claude to your Airdun workspace, so you can manage all of it from a conversation.

With it, Claude can read your contacts, segments, workflows and campaigns, and see what was sent and why, failed payments included if you connected Stripe. If you are an owner or an admin, Claude can also draft workflows, write their emails, texts and in-app messages, build segments and campaigns, and prepare contact imports. Anything with consequences, such as publishing a message, activating a workflow or sending a campaign, waits for your confirmation in the conversation.

## What the plugin contains

- **The Airdun MCP server**: the tools. You sign in with your Airdun account the first time Claude uses them, and you choose the workspace.
- **The `airdun` skill**: how Airdun works (workflows, conditions, messages, campaigns, imports, events), so Claude uses the tools correctly.

## Permissions

Claude acts with your role in the workspace. You can see every call Claude made, and revoke its access, in Airdun under Settings › Agents.

## Documentation

https://docs.airdun.com
