<!-- Generated from the Airdun MCP guide (apps/api/src/modules/mcp/tools/guide.content.ts) by `pnpm --filter @app/api plugin:export`. Do not edit by hand. -->

# The workflow format (formatVersion 1)

A workflow is ONE trigger, a main path of nodes, and reactions that start their own path while a run is in progress. FIVE triggers:

| trigger | what starts it | "this event" fields (conditions: topic "conditions"; messages {{event.<field>}}) | not available |
|---|---|---|---|
| {"event": "<custom event>"} | each event the merchant's backend sends, received after activation | the event's own typed fields | offers, wall, payment, reactions (a goal is optional) |
| {"event": "property_updated", "property": "<key>"} | the contact property <key> changes (a contact created already carrying it also starts it; re-sending the same value starts nothing) | oldValue and newValue (typed as the property), source | offers, wall, payment, reactions (a goal is optional) |
| {"event": "contact_created"} | a contact is added to Airdun (first seen) | source | offers, wall, payment, reactions (a goal is optional) |
| {"event": "segment_entered", "segment": "<segment id>"} or {"event": "segment_left", "segment": "<segment id>"} | a contact ENTERS (or LEAVES) the PUBLISHED segment <segment id> | none (the contact's own variables and conditions) | offers, wall, payment, reactions (a goal is optional) |
| {"event": "payment_failed"} | a failed Stripe subscription payment (one run per failed payment; needs Stripe connected) | none (the payment fields) | |

"property" is REQUIRED on property_updated (TRIGGER_PROPERTY_REQUIRED), must be a key of properties_read (TRIGGER_PROPERTY_UNKNOWN, details.suggestions) and is refused on any other trigger (TRIGGER_PROPERTY_NOT_ALLOWED). Trigger AND property are locked after the first publication (WORKFLOW.TRIGGER_EVENT_LOCKED): create another workflow to watch another property. A property or contact_created workflow follows the rules of an event workflow below (one run at a time per contact, 10 runs a day per contact, only changes after the activation, ends COMPLETED; emails transactional or marketing).

Property trigger "when" presets (one row in "when.event" on the fields oldValue / newValue; no row = ANY change):
- oldValue is_not_set: the property is set (it had no value before); newValue is_not_set: the property is cleared.
- newValue is X: it changes to X. oldValue is X plus newValue is Y: from X to Y.
Example: "when": {"event": [{"field": "newValue", "operator": "is", "value": "pro"}]} (topic "example").

Segment trigger ("segment_entered" / "segment_left"): "segment" is REQUIRED (TRIGGER_SEGMENT_REQUIRED, details.event), must be the id of a segment of segments_read (TRIGGER_SEGMENT_UNKNOWN, details.segmentId: not found or deleted) that is PUBLISHED (TRIGGER_SEGMENT_NOT_PUBLISHED: publish it first with segment_operate) and is refused on any other trigger (TRIGGER_SEGMENT_NOT_ALLOWED). It has NO "this event" fields: an "event" row or an {{event.x}} variable on it is refused; "when" may only hold a "contact" part (conditions on the contact). Trigger AND segment are locked after the first publication (WORKFLOW.TRIGGER_EVENT_LOCKED). The rules: contacts already in the segment when the workflow is activated do not start it; republishing the segment starts nobody (it only changes who is in it from then on); after a pause, contacts who entered meanwhile do not start it. Same rules as the other event workflows (one run at a time per contact, 10 runs a day per contact, optional goal, no reactions, offers, wall or payment conditions). Technical aside, for you only (never promise the user a delay or a mechanism): a segment on contact properties or event history with no time condition is detected at the moment the contact changes; a segment with a time condition (within the last N days, more than N days ago, within the next N days), a reachability, a subscription or an emailTracking condition is compared periodically, so a contact who enters and leaves in between is never seen. segments_read shows, per segment, the workflows that start on it (startsWorkflows). Example: topic "example".

BULK WARNING: there is NO volume guard. A change made to many contacts at once (a bulk edit, an import, a sync, contact_update_properties in a loop) starts a run, and so a message, for EACH of them. A segment workflow too: many contacts entering the segment at once (a bulk edit, an import, a sync, a change to the segment's own filter once published, a new property value on a segment's worth of contacts) start a run for EACH of them. Before activating a property, contact_created or segment workflow, and before changing that property on many contacts, tell the user how many contacts it will enter.

The kinds in detail:
- **a custom event** (an EVENT workflow): "trigger": {"event": "order_shipped"} where the name is a custom event the workspace has received or declared (events_read, topic "events"). One run per event received AFTER the activation. It has NO failed payment, NO pauseWhile and NO reactions, and NO goal unless you give it an optional one (part "Goal" below): it walks its path (waits, filters, branches on the contact's data, email, SMS, WhatsApp, team notification) and ENDS on its own with the outcome COMPLETED (or CONVERTED when its goal was reached, at an exit node, or when stopped). A contact with a run of the workflow in progress starts no other (the event is skipped, never queued), and a contact starts at most 10 runs a day per workflow. What is refused, each with its own issue code: offer and in_app (wall) steps, payment conditions, reactions, payment.* variables in messages and team texts, the payment goal (invoice_paid), a pause. A WhatsApp message there is body only (no pay button): write it without {{payment.invoice_url}}. THE EVENT'S OWN DATA is usable: in conditions through the "event" part (trigger "when", filter nodes, branch paths: topic "conditions") and in messages and team texts as {{event.<field>}} (topic "messages"). Trigger "when" takes an "event" part (the started-by event's fields) and a "contact" part, no payment part. A custom event the workspace neither received nor declared is TRIGGER_EVENT_UNKNOWN: declare it (event_write, only a name and fields the user gives you) or ask the user to send one first. The trigger of a workflow can change only until its first activation (a published workflow answers WORKFLOW.TRIGGER_EVENT_LOCKED): the app picks the event from the ones already received or declared, and refuses to change a draft's trigger while it holds a step or condition the new trigger refuses (offers, the wall, reactions, payment rows or event rows); do the same, never delete it for the user.
- **payment_failed** (the failed payment workflow): one run per (workflow, failed payment). A run ends when its goal is reached (the invoice is paid), when its failed payment is lost (invoice voided, subscription canceled), at an exit node, or when stopped.

```
{
  "formatVersion": 1,
  "trigger": { "event": "signup_completed", "when": { "event": [ ... ], "contact": { ...contact filter... } } },
  "goal": null,
  "pauseWhile": [],
  "start": "<first node id of the main path, or null>",
  "nodes": [ ... ],
  "reactions": []
}
```

A payment workflow has, instead: "trigger": { "event": "payment_failed", "when": { "payment": [ ... ], "contact": { ... } } }, "goal": { "kind": "invoice_paid" }, "pauseWhile": ["payment_processing"], and may have "reactions": [ ... ].

- Ids (nodes, branch paths, reactions): a letter or digit, then letters, digits, "_" or "-", 64 at most. Every edge is a "next" (a node id, or null: that path ends there).
- At most 100 nodes, 20 reactions, 10 paths per branch. Node types: send, in_app, wait, filter, branch, exit, notify_team, webhook, offer.

## Nodes
- send: {id, type:"send", channel:"email"|"sms"|"whatsapp", templateId, messageFormat?: "text"|"html", next}. Sends the step's own message. messageFormat "html" (email only, read once when the step's NEW message is created) makes it an HTML email (topic "messages").
- in_app (the wall shown in the merchant's app): action "show" {templateId, maxDuration:{amount, unit}} (maxDuration required: the longest it stays), "change_text" {templateId}, "make_blocking", "hide"; all have next. A second show replaces the text and restarts maxDuration.
- wait: {duration:{amount, unit:"minutes"|"hours"|"days"}} (1 minute to 90 days) OR {until:{time:"HH:MM", weekday?}}; optional workingDaysOnly (an end on Saturday or Sunday moves to Monday), onlyBetween {from:"HH:MM", to:"HH:MM"}; next. Times are in the contact's timezone.
- filter: {condition, next}. Holds: go on. Does not: the path ends.
- branch: {paths:[{id, condition, next}], else?:{next}}. The first path that holds wins, else "else", else the path ends.
- exit: {reason}. Ends the WHOLE run.
- notify_team: {slackChannelId, message, next}. A Slack message to the merchant's team (variables allowed in message).
- webhook: {endpointId, next}. "Call your server": sends a signed JSON message to one of the merchant's OWN webhook endpoints (Settings > Webhooks; workspace_get lists them: id, name, host, disabled, last answer). Allowed in every workflow, payment or event, on the main path, in a branch or in a reaction. The address and the signing secret live in the endpoint, never in the workflow: you cannot create, change or rotate an endpoint, ask the user to add one in Settings > Webhooks. The message (POST, JSON, type "workflow.step") carries id (the idempotency key, also the Airdun-Webhook-Id header, the same on every retry), createdAt, workspace, workflow {id, name, version}, run, step, contact {id, userId, email, properties: ALL the contact's properties} and, for an event workflow, event {name, occurredAt, properties}, for a payment workflow failedPayment {id, amountDue, currency, status}. It is signed: header Airdun-Signature: t=<unix seconds>,v1=<hex HMAC-SHA256 of "<t>.<raw body>" keyed with the endpoint's secret>. The merchant's server must answer 2xx quickly, verify the signature on the RAW body and deduplicate on the id. A 2xx is delivered; a 5xx, 408, 429, a timeout or a connection failure is repeated (same id, same body) for up to 24 hours; any other answer (a 4xx, a redirect) is given up for good and the path goes on to the next step. The answer's body is ignored: nothing branches on it. Like an email it only really leaves from a LIVE run of a confirmed workflow (otherwise it is recorded, run page: webhookDeliveries). ENDPOINT_UNKNOWN (an error): the endpointId is not an endpoint of the workspace; ENDPOINT_DISABLED (a warning): the endpoint is switched off, the step will be skipped.
- offer: {templateId, discount:{monthlyPercent, annualPercent} (5 to 90), next (sent), notEligibleNext}. A discount on the unpaid invoice announced by email (an OFFER message).

## Reactions
{id, on:{event, when?:{event?:[field conditions], contact?:filter}}, repeat:"once"|"every_time", maxPerRun (every_time only, 1 to 50, required), mode:"take_over"|"alongside", start: node id or null (null exits the run)}.
- take_over: the contact leaves where it was and goes on the reaction's path (which may rejoin a main-path node). alongside: the main path goes on, the reaction's path runs in addition and shares no node with any other path.
- The list order is a priority: the first matching reaction wins; the goal beats every reaction.

## Messages of a workflow
Each send, offer and in_app (show, change_text) step owns ONE message, never shared. On create or on a draft write, a templateId that is not one of this workflow's messages gets a NEW empty message (or a copy, if it is another workflow's message): the answer gives the real ids. A message must be PUBLISHED before the workflow can be activated (TEMPLATE_NOT_PUBLISHED).

## Lifecycle
DRAFT -activate-> ACTIVE <-pause/resume-> PAUSED; publish (a new version from the draft) and republish (an older version again) on ACTIVE or PAUSED; archive from any status (final); delete a DRAFT never activated. A run keeps the version it entered with. A run's delivery is fixed when it enters: real only if a member confirmed the workflow may send (activation confirms; confirm_sends otherwise) and Airdun's sending is live; otherwise the run only RECORDS what it would send.

## Editing a draft
workflow_update_draft takes either the whole "definition" or "operations" (in order): set_node {node} (replace by id or append), remove_node {nodeId}, set_reaction {reaction, position?}, remove_reaction {reactionId}, set {field: "trigger"|"goal"|"pauseWhile"|"start", value}. Always with baseRevision. A wrong SHAPE stores nothing (WORKFLOW.DEFINITION_INVALID with the issues); errors of SENSE are stored with the draft and listed.

## Goal (event, property, contact_created and segment workflows; optional)

A workflow NOT started by a payment has NO goal by default and runs its path to the end (COMPLETED). You may give it ONE goal, in the same "goal" field (workflow_update_draft: set {field: "goal", value}; null removes it):
- {"kind": "event", "event": "order_paid", "when": [{"field": "amount", "operator": "gte", "value": 10}]}: the contact sends that custom event (optionally with rows on the event's fields, all required).
- {"kind": "property", "property": "plan", "operator": "is", "value": "pro"}: ONE condition on a contact property (same operators and value rules as a property row of a filter).
Rules:
- A contact who reaches the goal WHILE its run is in progress stops there: the run ends CONVERTED (outcome GOAL_REACHED) and nothing more is sent. There is NO time window: to leave the contact more time, add a wait at the end of the path.
- A property goal already true when the contact arrives: the contact does NOT enter the workflow.
- A goal on the trigger's own event is refused (GOAL_SAME_AS_TRIGGER). A property goal on the watched property of a property_updated trigger is allowed.
- The goal follows the VERSION: runs in progress keep the goal of the version they entered with; a publication that changes it applies to later runs only.
- Conversion rate = converted / runs that finished (runs in progress are not counted). Be honest with the user: "converted" means the contact reached the goal while in the workflow, NOT that the workflow caused it.
- A payment workflow keeps its fixed goal (the invoice is paid) and takes no other (GOAL_NOT_ALLOWED); an event workflow refuses invoice_paid.
- Issues: GOAL_NOT_ALLOWED (details.kind, allowed), GOAL_EVENT_UNKNOWN (details.event: a custom event neither received nor declared; declare it with event_write or ask the user to send one), GOAL_SAME_AS_TRIGGER (details.event), GOAL_PROPERTY_UNKNOWN (details.property, suggestions), and row issues at goal.when[i].field|operator|value, goal.operator, goal.value. Example: topic "example".

## The trigger catalogue (what conditions and reactions may use)
[
  {
    "event": "payment_failed",
    "subject": "failed_payment",
    "goals": [
      "invoice_paid"
    ],
    "goalRequired": true,
    "pauseConditions": [
      "payment_processing"
    ],
    "defaultPauseWhile": [
      "payment_processing"
    ],
    "paymentFields": {
      "amount": {
        "type": "NUMBER",
        "unit": {
          "kind": "MONEY",
          "currencyField": "currency"
        }
      },
      "currency": {
        "type": "STRING"
      },
      "type": {
        "type": "STRING",
        "values": [
          "FIRST_PAYMENT",
          "RENEWAL",
          "TRIAL_END"
        ]
      },
      "failureFamily": {
        "type": "STRING",
        "values": [
          "a-funds",
          "b-undisclosed",
          "c-expired",
          "d-authentication",
          "e-dead",
          "f-unsuitable",
          "g-technical",
          "h-fraud",
          "i-unmapped"
        ]
      },
      "declineCode": {
        "type": "STRING"
      },
      "attempt": {
        "type": "NUMBER"
      }
    },
    "reactionEvents": [
      {
        "event": "payment_retry_failed",
        "fields": {
          "amount": {
            "type": "NUMBER",
            "unit": {
              "kind": "MONEY",
              "currencyField": "currency"
            }
          },
          "currency": {
            "type": "STRING"
          },
          "type": {
            "type": "STRING",
            "values": [
              "FIRST_PAYMENT",
              "RENEWAL",
              "TRIAL_END"
            ]
          },
          "failureFamily": {
            "type": "STRING",
            "values": [
              "a-funds",
              "b-undisclosed",
              "c-expired",
              "d-authentication",
              "e-dead",
              "f-unsuitable",
              "g-technical",
              "h-fraud",
              "i-unmapped"
            ]
          },
          "declineCode": {
            "type": "STRING"
          },
          "attempt": {
            "type": "NUMBER"
          }
        }
      },
      {
        "event": "invoice_paid",
        "fields": {
          "amount": {
            "type": "NUMBER",
            "unit": {
              "kind": "MONEY",
              "currencyField": "currency"
            }
          },
          "currency": {
            "type": "STRING"
          },
          "type": {
            "type": "STRING",
            "values": [
              "FIRST_PAYMENT",
              "RENEWAL",
              "TRIAL_END"
            ]
          }
        }
      },
      {
        "event": "invoice_voided",
        "fields": {
          "amount": {
            "type": "NUMBER",
            "unit": {
              "kind": "MONEY",
              "currencyField": "currency"
            }
          },
          "currency": {
            "type": "STRING"
          },
          "type": {
            "type": "STRING",
            "values": [
              "FIRST_PAYMENT",
              "RENEWAL",
              "TRIAL_END"
            ]
          }
        }
      },
      {
        "event": "subscription_canceled",
        "fields": {
          "plan": {
            "type": "STRING"
          },
          "cancellationReason": {
            "type": "STRING",
            "values": [
              "cancellation_requested",
              "payment_disputed",
              "payment_failed"
            ]
          }
        }
      },
      {
        "event": "payment_processing",
        "fields": {
          "amount": {
            "type": "NUMBER",
            "unit": {
              "kind": "MONEY",
              "currencyField": "currency"
            }
          },
          "currency": {
            "type": "STRING"
          },
          "paymentMethodType": {
            "type": "STRING"
          }
        }
      },
      {
        "event": "payment_method_updated",
        "fields": {
          "paymentMethodType": {
            "type": "STRING"
          },
          "brand": {
            "type": "STRING"
          },
          "automatic": {
            "type": "BOOLEAN"
          },
          "hasOpenFailedPayment": {
            "type": "BOOLEAN"
          }
        }
      }
    ],
    "runRelativeFields": {
      "sameInvoiceAsTrigger": {
        "type": "BOOLEAN",
        "events": [
          "payment_retry_failed",
          "invoice_paid",
          "invoice_voided",
          "payment_processing"
        ],
        "scope": "invoice"
      },
      "sameSubscriptionAsTrigger": {
        "type": "BOOLEAN",
        "events": [
          "subscription_canceled"
        ],
        "scope": "subscription"
      }
    },
    "runEndingEvents": [
      {
        "event": "invoice_paid",
        "subjectField": "sameInvoiceAsTrigger"
      },
      {
        "event": "invoice_voided",
        "subjectField": "sameInvoiceAsTrigger"
      },
      {
        "event": "subscription_canceled",
        "subjectField": "sameSubscriptionAsTrigger"
      }
    ]
  },
  {
    "event": "<custom event name>",
    "subject": "contact_event",
    "goals": [],
    "goalRequired": false,
    "pauseConditions": [],
    "defaultPauseWhile": [],
    "paymentFields": {},
    "reactionEvents": [],
    "runRelativeFields": {},
    "runEndingEvents": []
  }
]
