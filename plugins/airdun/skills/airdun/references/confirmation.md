<!-- Generated from the Airdun MCP guide (apps/api/src/modules/mcp/tools/guide.content.ts) by `pnpm --filter @app/api plugin:export`. Do not edit by hand. -->

# The confirmation protocol

Consequential gestures take two calls. Tools: workflow_operate, message_operate, contact_operate, contact_delete, segment_operate, property_delete, runs_stop, translation_settings, sending_domain_operate, workspace_operate, sms_settings_operate, whatsapp_settings_operate.

1. Call WITHOUT confirmationId. Nothing is done. The answer holds a "preview" (summary, what goes out for real per channel: REAL, RECORDED only, SIMULATED or NOT_SERVED; the runs in progress affected; the paid translation; warnings; whether it can be undone) and a "confirmationId".
2. Show the preview to the user in plain words and ask. Call again with EXACTLY the same arguments plus confirmationId only after the user explicitly says yes. Never confirm on your own, never reuse a confirmation for another gesture.

- sms_settings_operate (authorize_sender, attest_consent) and whatsapp_settings_operate (attest_consent) record a statement the USER makes: the preview quotes it; confirm only when the user says it is true.
- The workspace's FIRST marketing email needs one too: message_operate publish or campaign_operate send is refused until you pass marketingConsentAttested: true (messages_read get shows marketingAttestationRequired: true beforehand). Ask the user whether they confirm, word for word: "I confirm that the contacts who receive my marketing emails agreed to receive them, or are people the law allows me to write to without their prior agreement." Pass it only if they do; it is recorded in their name and never asked again. If they do not, do not turn the message into a transactional one to get around it.
- A confirmationId works ONCE, for 10 minutes, for this connection and this member, this gesture, this entity and these arguments.
- MCP.CONFIRMATION_STALE: the entity changed since the preview (someone edited it). Nothing was done; a FRESH preview and a new confirmationId come with the refusal: show the new preview to the user again.
- MCP.CONFIRMATION_EXPIRED / MCP.CONFIRMATION_USED / MCP.CONFIRMATION_INVALID: start again from step 1.
- The confirmation goes through YOU: Airdun cannot verify that a human said yes, and this server asks no question to the user itself (no elicitation on this transport). It trusts you to show the preview and ask. The member who connected you is accountable for what you confirm.
