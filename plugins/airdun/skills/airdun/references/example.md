<!-- Generated from the Airdun MCP guide (apps/api/src/modules/mcp/tools/guide.content.ts) by `pnpm --filter @app/api plugin:export`. Do not edit by hand. -->

# Complete examples, one per kind of trigger

Each is valid as it is, once its names (events, properties, segment, Slack channel) exist in the workspace. Start from the one whose trigger fits what the user asks.

## An EVENT workflow that reads the event's data

A custom event `order_paid` (fields plan: text, amount: number) starts a workflow only for the pro plan (`trigger.when.event`), goes on only when the amount is 10 or more (a filter's `event` condition), emails the customer and tells the team. The email is written with event variables, each with a fallback; the Slack channel id is a placeholder (use a channel the user gives you).

```json
{
  "formatVersion": 1,
  "trigger": {
    "event": "order_paid",
    "when": {
      "event": [
        {
          "field": "plan",
          "operator": "is",
          "value": "pro"
        }
      ]
    }
  },
  "pauseWhile": [],
  "start": "big_enough",
  "nodes": [
    {
      "id": "big_enough",
      "type": "filter",
      "condition": {
        "event": [
          {
            "field": "amount",
            "operator": "gte",
            "value": 10
          }
        ]
      },
      "next": "thanks"
    },
    {
      "id": "thanks",
      "type": "send",
      "channel": "email",
      "templateId": "new",
      "next": "tell_team"
    },
    {
      "id": "tell_team",
      "type": "notify_team",
      "slackChannelId": "C0YOURCHANNEL",
      "message": "Order paid: plan {{event.plan | \"unknown\"}}, amount {{event.amount | \"0\"}}",
      "next": null
    }
  ],
  "reactions": []
}
```

The email of its "thanks" step (message_update_draft content):

```json
{
  "subject": "Thank you for your {{event.plan | \"order\"}}",
  "body": "Hello {{first_name | \"there\"}}, we received your payment of {{event.amount | \"your amount\"}}. Thank you!",
  "sender": null
}
```

## An event workflow WITH a goal

`cart_abandoned` starts it: a reminder after a day, another after two more days. If the contact sends `order_paid` with an amount of 10 or more while in the workflow, the run stops and counts as converted. Needs both events received (events_read).

```json
{
  "formatVersion": 1,
  "trigger": {
    "event": "cart_abandoned"
  },
  "pauseWhile": [],
  "start": "wait_1d",
  "nodes": [
    {
      "id": "wait_1d",
      "type": "wait",
      "duration": {
        "amount": 1,
        "unit": "days"
      },
      "next": "reminder"
    },
    {
      "id": "reminder",
      "type": "send",
      "channel": "email",
      "templateId": "new",
      "next": "wait_2d"
    },
    {
      "id": "wait_2d",
      "type": "wait",
      "duration": {
        "amount": 2,
        "unit": "days"
      },
      "next": "last_reminder"
    },
    {
      "id": "last_reminder",
      "type": "send",
      "channel": "email",
      "templateId": "new",
      "next": null
    }
  ],
  "reactions": [],
  "goal": {
    "kind": "event",
    "event": "order_paid",
    "when": [
      {
        "field": "amount",
        "operator": "gte",
        "value": 10
      }
    ]
  }
}
```

## A PROPERTY workflow

The contact property `plan` changes to `pro`: wait a day, then an email with the new value. Needs the text property `plan` (properties_read). Changing `plan` on many contacts at once enters them all.

```json
{
  "formatVersion": 1,
  "trigger": {
    "event": "property_updated",
    "property": "plan",
    "when": {
      "event": [
        {
          "field": "newValue",
          "operator": "is",
          "value": "pro"
        }
      ]
    }
  },
  "pauseWhile": [],
  "start": "wait_1d",
  "nodes": [
    {
      "id": "wait_1d",
      "type": "wait",
      "duration": {
        "amount": 1,
        "unit": "days"
      },
      "next": "welcome"
    },
    {
      "id": "welcome",
      "type": "send",
      "channel": "email",
      "templateId": "new",
      "next": null
    }
  ],
  "reactions": []
}
```

The email of its "welcome" step:

```json
{
  "subject": "Welcome to {{event.newValue | \"your plan\"}}",
  "body": "Hello {{first_name | \"there\"}}, your plan is now {{event.newValue | \"your plan\"}}. Reply to this email if you need anything.",
  "sender": null
}
```

## A SEGMENT workflow

A contact enters a published segment: wait a day, then an email. Replace `<segment id>` with the id of a PUBLISHED segment (segments_read). Contacts already in the segment when it is activated do not start it. Many contacts entering at once start a run for each.

```json
{
  "formatVersion": 1,
  "trigger": {
    "event": "segment_entered",
    "segment": "<segment id>"
  },
  "pauseWhile": [],
  "start": "wait_1d",
  "nodes": [
    {
      "id": "wait_1d",
      "type": "wait",
      "duration": {
        "amount": 1,
        "unit": "days"
      },
      "next": "welcome"
    },
    {
      "id": "welcome",
      "type": "send",
      "channel": "email",
      "templateId": "new",
      "next": null
    }
  ],
  "reactions": []
}
```

The email of its "welcome" step (no event variables: a segment trigger has none):

```json
{
  "subject": "Welcome, {{first_name | \"there\"}}",
  "body": "Hello {{first_name | \"there\"}}, you now have access to the next step. Reply to this email if you need anything.",
  "sender": null
}
```

## A FAILED PAYMENT workflow (Stripe connected)

Renewals of active contacts: an email, a 2-working-day wait, a branch on the failure family (fraud: exit, send nothing), the wall for 14 days, then a reminder; a reaction when the card is updated (its own thank-you email, then rejoins the main path), and a team notification each time a retry fails again (at most 3 per run). Template ids are placeholders: workflow_create gives each step its own message. It cites the custom property "active" and the Slack channel C0RECOVERY: adapt them to the workspace (properties_read; a Slack channel id the merchant gives you).

```json
{
  "formatVersion": 1,
  "trigger": {
    "event": "payment_failed",
    "when": {
      "payment": [
        {
          "field": "type",
          "operator": "is",
          "value": "RENEWAL"
        }
      ],
      "contact": {
        "version": 1,
        "op": "and",
        "conditions": [
          {
            "kind": "property",
            "key": "active",
            "operator": "is_true"
          }
        ]
      }
    }
  },
  "goal": {
    "kind": "invoice_paid"
  },
  "pauseWhile": [
    "payment_processing"
  ],
  "start": "first_notice",
  "nodes": [
    {
      "id": "first_notice",
      "type": "send",
      "channel": "email",
      "templateId": "new",
      "next": "wait_2d"
    },
    {
      "id": "wait_2d",
      "type": "wait",
      "duration": {
        "amount": 2,
        "unit": "days"
      },
      "workingDaysOnly": true,
      "next": "by_family"
    },
    {
      "id": "by_family",
      "type": "branch",
      "paths": [
        {
          "id": "fraud",
          "condition": {
            "payment": [
              {
                "field": "failureFamily",
                "operator": "is",
                "value": "h-fraud"
              }
            ]
          },
          "next": "exit_fraud"
        }
      ],
      "else": {
        "next": "show_wall"
      }
    },
    {
      "id": "exit_fraud",
      "type": "exit",
      "reason": "Fraud, send nothing"
    },
    {
      "id": "show_wall",
      "type": "in_app",
      "action": "show",
      "templateId": "new",
      "maxDuration": {
        "amount": 14,
        "unit": "days"
      },
      "next": "wait_3d"
    },
    {
      "id": "wait_3d",
      "type": "wait",
      "duration": {
        "amount": 3,
        "unit": "days"
      },
      "next": "reminder"
    },
    {
      "id": "reminder",
      "type": "send",
      "channel": "email",
      "templateId": "new",
      "next": null
    },
    {
      "id": "thanks_card",
      "type": "send",
      "channel": "email",
      "templateId": "new",
      "next": "wait_3d"
    },
    {
      "id": "notify_retry",
      "type": "notify_team",
      "slackChannelId": "C0RECOVERY",
      "message": "A retry failed again for a renewal",
      "next": null
    }
  ],
  "reactions": [
    {
      "id": "card_updated",
      "on": {
        "event": "payment_method_updated"
      },
      "repeat": "once",
      "mode": "take_over",
      "start": "thanks_card"
    },
    {
      "id": "retry_failed",
      "on": {
        "event": "payment_retry_failed",
        "when": {
          "event": [
            {
              "field": "sameInvoiceAsTrigger",
              "operator": "is_true"
            }
          ]
        }
      },
      "repeat": "every_time",
      "maxPerRun": 3,
      "mode": "alongside",
      "start": "notify_retry"
    }
  ]
}
```
