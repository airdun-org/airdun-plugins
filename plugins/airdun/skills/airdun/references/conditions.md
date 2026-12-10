<!-- Generated from the Airdun MCP guide (apps/api/src/modules/mcp/tools/guide.content.ts) by `pnpm --filter @app/api plugin:export`. Do not edit by hand. -->

# Conditions and contact filters

A condition (trigger "when", filter node, branch path) is {payment?: [field conditions], event?: [field conditions], contact?: contact filter}; every part present must hold (AND). No OR across them: put an OR inside the contact filter, or use two branch paths.

- payment: [{field, operator, value}] on the failed payment as it stands now (fields: the trigger's paymentFields, topic "workflows"). Example: {"field": "type", "operator": "is", "value": "RENEWAL"}, {"field": "failureFamily", "operator": "is", "value": "h-fraud"}, {"field": "attempt", "operator": "gte", "value": 2}.
- event: [{field, operator, value}] (an EVENT workflow only; a payment workflow refuses it: EVENT_CONDITION_NOT_ALLOWED_FOR_PAYMENT): conditions on THE fields of the event that started this run, read now, against the typed fields events_read lists for the trigger (EVENT_FIELD_UNKNOWN for a field it does not have). Example: {"event": [{"field": "plan", "operator": "is", "value": "pro"}, {"field": "amount", "operator": "gte", "value": 10}]}. Operators follow the field's type; text values are free text, except a field with a closed list (events_read "values", e.g. source) which takes one of those values exactly. A value that does not fit the field's type (a text in a number field) matches nothing, except is_not_set. On the TRIGGER, a non-matching event simply starts no run (silent: it is not counted as an ignored event). DO NOT confuse it with the contact filter's "event" condition (kind "event", "the contact did X N times", the contact's HISTORY): that one lives inside "contact".
- A reaction's "when": {event?: [{field, operator, value}] on the fields of ITS event plus the run-relative fields (sameInvoiceAsTrigger, sameSubscriptionAsTrigger), contact?: filter}. Without a condition on sameInvoiceAsTrigger a reaction on an invoice event fires for ANY invoice of the contact (warning REACTION_SCOPE_UNSET).

## The contact filter (version 1)
```
{ "version": 1, "op": "and", "conditions": [
  { "kind": "property", "key": "plan", "operator": "is", "value": "Pro" },
  { "kind": "event", "event": "payment_failed", "occurrence": "has", "withinLastDays": 90, "minCount": 2 },
  { "kind": "segment", "operator": "in", "segmentId": "<a PUBLISHED segment id>" },
  { "kind": "reachability", "channel": "SMS", "state": "REACHABLE" },
  { "kind": "subscription", "channel": "EMAIL", "state": "UNSUBSCRIBED" },
  { "op": "or", "conditions": [ ... ] }
] }
```
A group is {op: "and"|"or", conditions: [...]}; the five condition kinds follow.

### kind "property": {kind: "property", key, operator, value?}
- key: properties_read lists the keys with their type and the operators each allows (operators); an unknown key is PROPERTY_UNKNOWN (with suggestions), an operator its type does not allow OPERATOR_INCOMPATIBLE (details.allowed).
- Operators by type: STRING is | is_not | is_any_of | is_none_of | contains | not_contains | starts_with | is_set | is_not_set; NUMBER eq | neq | gt | gte | lt | lte | is_set | is_not_set; BOOLEAN is_true | is_false | is_set | is_not_set; DATE before | after | within_last_days | more_than_days_ago | within_next_days | is_set | is_not_set.
- The operand ("value") by operator: is_true, is_false, is_set, is_not_set: no value; is, is_not, contains, not_contains, starts_with: a text; is_any_of, is_none_of: a LIST of texts (1 to 100); eq, neq, gt, gte, lt, lte: a number; before, after: an ISO 8601 date or date-time ("2026-03-31" or "2026-03-31T09:00:00Z"; no zone means UTC); within_last_days, more_than_days_ago, within_next_days: a whole number of days (1 to 3650).
- Text comparisons ignore case. A property not set satisfies NO comparison (even a negative one: is_not, neq, is_none_of, not_contains) except is_not_set.

### kind "event": the contact's event HISTORY
{kind: "event", event, occurrence: "has"|"has_not", minCount?, withinLastDays?, where?: [{field, operator, value?}], property?}
- event: a name events_read lists as filterable (Airdun's own, or a custom event the workspace received or declared); an unknown name is EVENT_UNKNOWN. segment_entered / segment_left are NOT filterable (they are recorded only for a segment a workflow starts on): test segment membership with kind "segment" instead.
- occurrence "has": at least minCount (default 1, at most 10 000) events of that name in the window that satisfy EVERY "where" row; "has_not": none. minCount only with "has".
- withinLastDays: the last N days up to now (1 to 730); absent: the whole history. An event dated in the future never counts.
- where: rows on the event's fields (events_read "fields": type, values, unit), same operators and operands as a property of that type; EVENT_FIELD_UNKNOWN (details.allowed) otherwise. Each row counts as a condition in the limit below. A field with a closed list (values: source, type, failureFamily, cancellationReason…) takes one of those values exactly (case ignored), never free text: VALUE_INVALID (details.allowed) otherwise. An amount (unit MONEY: amount of payment_failed, invoice_paid…) is in MAJOR units of the event's own currency (12.5 = 12.50; pair it with a "currency" row), NOT in cents as failed_payments_read answers. A stored value of the wrong type matches no row but is_not_set.
- source of contact_created ("who created the contact": API, STRIPE, MANUAL, IMPORT, MCP…) and of property_updated (who wrote the change) is the event's own source: {kind: "event", event: "contact_created", occurrence: "has", where: [{field: "source", operator: "is", value: "API"}]}.
- A property CHANGE: {kind: "event", event: "property_updated", property: "<key>", occurrence, withinLastDays?, where?}. "property" (a key of properties_read) keeps only the changes of that property, and lets "where" test "oldValue" / "newValue", typed as the property (the same fields as a property_updated trigger's "when"): {where: [{field: "oldValue", operator: "is", value: "Free"}, {field: "newValue", operator: "is", value: "Pro"}]} is "plan went from Free to Pro"; oldValue is_not_set: the property was set from nothing; newValue is_not_set: it was cleared. Without "property", any property change counts and "where" has only "key" and "source". "property" on another event is EVENT_PROPERTY_NOT_ALLOWED. A contact CREATED with the value records no property_updated (only contact_created): "plan changed to Pro" does not include contacts created on Pro.

### kind "segment": {kind: "segment", operator: "in"|"not_in", segmentId}
The members of a PUBLISHED segment (segments_read), computed now; not_in is the exact complement. SEGMENT_UNKNOWN, SEGMENT_NOT_PUBLISHED (in a workflow, also a published segment whose filter no longer evaluates: details.stale, fix and republish it), SEGMENT_CYCLE (a segment citing itself), SEGMENT_TOO_DEEP (segments cite segments 3 levels deep at most).

### kind "reachability": {kind: "reachability", channel: "EMAIL"|"SMS"|"WHATSAPP", state: "REACHABLE"|"UNREACHABLE"|"UNKNOWN"}
Whether Airdun can reach the contact on that channel, computed now (never stored). EMAIL: UNREACHABLE when there is no address or the address bounced, marked a message as spam or is inactive; otherwise REACHABLE ("no known problem"); EMAIL UNKNOWN matches NOBODY. SMS: UNREACHABLE for no number, a number that cannot be read (a local format with no country), a country Airdun does not text, a landline, a contact who replied STOP or a number the carrier refused; UNKNOWN when the line type is ambiguous (texts are still sent); otherwise REACHABLE (a mobile). WHATSAPP: UNREACHABLE with no usable number, a landline, or a number Twilio said is not on WhatsApp (reason NOT_ON_WHATSAPP, learnt only after a send failed); otherwise UNKNOWN ("we don't know yet"); WHATSAPP REACHABLE matches NOBODY (a delivered message is not read as proof). contact_get gives each channel's state and reason. The workspace's own SMS setup (sender, consent) is not part of it.
- "SMS if reachable by SMS, otherwise email": a branch node {type: "branch", paths: [{id: "by_sms", condition: {contact: {version: 1, op: "and", conditions: [{kind: "reachability", channel: "SMS", state: "REACHABLE"}]}}, next: "<the send sms node>"}], else: {next: "<the send email node>"}}. A contact with an UNKNOWN line type goes to the else path: add a second path with state "UNKNOWN" before it to text them too.

### kind "subscription": {kind: "subscription", channel: "EMAIL"|"SMS"|"WHATSAPP", state: "SUBSCRIBED"|"UNSUBSCRIBED"|"NOT_STATED"}
The contact's MARKETING subscription as last stated for its CURRENT email (EMAIL) or phone number (SMS, WHATSAPP); NOT_STATED: never stated, or no address on that channel. contact_get shows it per channel. It decides nothing by itself: a marketing email is still sent to NOT_STATED (opt-out), a marketing text needs SUBSCRIBED (opt-in), a transactional or recovery message ignores it.

### Limits
- Groups nest 3 deep at most (the root is level 1); 50 conditions at most, "where" rows included; 200 once every cited segment is replaced by its own filter (TOO_MANY_CONDITIONS). A list (is_any_of, is_none_of) holds 1 to 100 values; a text 1000 characters at most. An empty root "and" means everyone; any other empty group is refused.
- A workflow's field lists (a condition's "payment" or "event" part, a reaction's when.event, an event goal's "when") hold 20 rows at most each.
- Check a filter with validate {kind: "segment", filter} (count and first members included) before writing a segment.
