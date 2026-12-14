<!-- Generated from the Airdun MCP guide (apps/api/src/modules/mcp/tools/guide.content.ts) by `pnpm --filter @app/api plugin:export`. Do not edit by hand. -->

# Campaigns: a one-off email or text to an audience

A campaign is ONE message (an email or a text) sent once to an audience, now or at a chosen local date and time. It is not a workflow: there is no trigger, no condition and no goal. Use a workflow for what Airdun does when a payment fails or an event happens; use a campaign to tell a group of contacts something once (an announcement, an offer, a reminder).

Tools: campaigns_read (list, get, preview), campaign_write (create, update, duplicate), campaign_operate (send, unschedule, stop, delete: confirmed by the user).

## Building one from an empty state
1. Look first: workspace_get (is email set up with a verified sending domain? for a text: the sender name and the consent attested, see topic "setup"), segments_read (an audience can be one PUBLISHED segment, or every contact).
2. campaign_write {action: "create", name, channel: "EMAIL" | "SMS"}. The channel is fixed. The answer gives the campaign (a DRAFT, with its readiness: what still stops Send) and its message with its draftRevision.
3. campaign_write {action: "update", campaignId, ...}. One call may carry any of:
   - the audience: audienceKind "ALL" (every contact) or "SEGMENT" with segmentId. A segment must be PUBLISHED (segment_operate publish); a draft segment is refused. The audience is read ONCE, at the moment of sending.
   - the timing: timing "NOW", or "SCHEDULED" with localDate (YYYY-MM-DD) and localTime (HH:MM). It is a LOCAL moment: each contact receives it at that time in THEIR OWN time zone (the contact's, else their phone's country, else the workspace's), so a campaign for 09:00 reaches Auckland first and Honolulu last. A contact whose moment has already passed gets it at once. A scheduled campaign launches when the first time zone reaches its moment.
   - the message: content (EMAIL {subject, body, sender: null | {fromName, fromEmail}}, SMS {body}), plain text with {{variables}} (only contact properties, as listed by properties_read, such as {{first_name | "there"}}; there are no payment, offer or event variables), category, and baseRevision (the message's draftRevision). Write in any one language: Airdun detects it and translates automatically into each contact's language. Keep the sender null unless the user gives an address on a verified domain.
   - expectedUpdatedAt (the campaign's updatedAt as you last read it): the write is refused when someone changed the campaign since.
   Each answer lists the message's issues and the campaign's readiness. A DRAFT may hold errors; Send may not.
4. category: MARKETING or TRANSACTIONAL, per campaign. MARKETING (an announcement, an offer): an unsubscribe footer is added, an email address that unsubscribed is skipped, and a text goes only to numbers that opted in (so many contacts are usually left out of a marketing text). TRANSACTIONAL (about the customer's own account or payments): consent is NOT checked. Choose it only when the user says the message is that kind, never to reach people who unsubscribed.
5. campaigns_read {action: "preview", campaignId}: the numbers of the send, nothing is written: the audience, how many would receive it, who is left out and why (no address or number, bounced, complained, unsubscribed, never opted in to texts, landline, country not covered...), whether the messages REALLY leave or are only recorded and why (the sends are not switched on, the emergency stop, no verified sender, a test workspace...), the timing, whether publishing will translate (paid). Tell the user these numbers as they are: do not promise a delivery the preview says is only recorded.
6. campaign_operate {action: "send", campaignId}: returns the PREVIEW and a confirmationId; show it to the user, then call again with the same arguments plus the confirmationId once the user says yes. Sending publishes the message (paid automatic translation) and cannot be undone. If anything changed in between (the campaign or its message), the confirmation is stale (MCP.CONFIRMATION_STALE) and you get a fresh preview.

## After Send
- A text is delivered only between 09:00 and 20:00, Monday to Saturday, in each contact's time zone: a text due outside those hours waits for the next opening. An email has no such window.
- A contact is never sent the same campaign twice, and a contact who is also in a workflow still gets the campaign.
- campaigns_read get: status DRAFT, SCHEDULED, SENDING, SENT or STOPPED; once out, progress (how many contacts were entered) and results (what became of the sends, unsubscribes). An EMAIL campaign once out also carries engagement: figures (delivered, measured, opened, clicked, machineOpens, machineClicks), rates (openRate, clickRate, measuredShare), the curve of first opens and clicks in 2-hour slices over the 48 hours after its start (later: after that), providers (opens and clicks per mailbox provider), links (most clicked first: people, clicks, machineClicks; link is host and path, null for a personalised link with host when shared) and trackingHosts. How to read them: topic "messages", OPENS AND CLICKS.
- campaign_operate unschedule: a SCHEDULED campaign goes back to a draft, until the first time zone reaches its moment. stop: a SCHEDULED or SENDING campaign ends for good, what is not yet sent is never sent, it cannot be resumed. delete: a draft only.
- campaign_write duplicate: a new draft copy of any campaign (its message is an unpublished copy, its timing is back to NOW).
- Once a campaign has left DRAFT, its message and fields can no longer be edited (CAMPAIGN.NOT_DRAFT, CAMPAIGN.MESSAGE_LOCKED).

## Refusals
Errors carry a code: CAMPAIGN.NOT_FOUND, NOT_DRAFT, NOT_SCHEDULED, NOT_STOPPABLE, NOT_READY (details.readiness lists what is missing: AUDIENCE_MISSING, SEGMENT_NOT_PUBLISHED, SEGMENT_UNAVAILABLE, SCHEDULE_INCOMPLETE, MESSAGE_EMPTY, MESSAGE_INVALID...), MESSAGE_INVALID (details.issues), SEGMENT_UNAVAILABLE, and PRECONDITION.CHANGED when expectedUpdatedAt is stale. Only an OWNER or ADMIN member writes; any member reads.
