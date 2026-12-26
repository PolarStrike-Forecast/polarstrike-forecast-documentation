---
description: "Receive indicators that Frontier analysts promote from AI security events, and let Polaris read the Forecast indicator store."
tags: [Forecast, Frontier, Polaris, Technologies]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Receive indicators from Frontier and Polaris

Frontier and Polaris use Forecast as their indicator store when they are part of the same deployment. Frontier adds to it when an analyst promotes an AI security event. Polaris reads it when its indicator store is managed by Forecast.

## Before you begin

- Frontier or Polaris in the same deployment as Forecast, each with an active License. See [Import a License](/docs/platform/administration/import-a-license.md).
- To promote from Frontier: `forecast:manage` and a Forecast clearance. See [Permissions](../reference/permissions.md) and [Assign clearances](../settings/clearances.md).

## Promote a Frontier event into Forecast

In Frontier, open **Inspection**, then **AI indicators**. Select an indicator, then **Publish as an indicator**, and confirm.

Forecast receives the file hash of the event as an indicator. Its confidence is the event's risk score, its severity and description come from the event, and it is tagged `ai-firewall`, `ai_ioc` and the kind of event.

- Only an event that carries a file hash can be promoted. For any other event the action cannot be selected, and its tooltip says why: a prompt is not a value Forecast can match.
- The indicator arrives **Staged**, like any indicator added by hand, unless an automation rule publishes it. Known good values and automation rules apply to it.

Find it in **Indicators** by its tag or its hash, and publish it when it is worth acting on. See [Work with indicators](../intelligence/catalog.md).

{% hint style="info" %}
The Frontier confirmation speaks of publishing the hash. Until it is published in Forecast, the indicator is kept but not matched or shared.
{% endhint %}

## What Forecast gives Polaris investigations

When Forecast and Polaris are part of the same deployment, Polaris investigations use Forecast without any setup:

- Every alert is compared with the published indicators, with their scores and decay. A match moves the case up the queue and starts it with the match as evidence.
- While a case runs, Polaris finds the reports, actors and campaigns behind a value, and may ask Forecast for an assessment.
- When a case ends as a true positive, Polaris reports the indicators it confirmed, and Forecast records a sighting of each. While Forecast does not run, the report waits and reaches it later.

Polaris has its own sources and its own list of values beside Forecast. They never change what Forecast holds: add, score and expire indicators in Forecast here. See [Intelligence in Polaris](/docs/polaris/threat-intel/README.md#with-forecast).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Promote to Forecast indicator** cannot be selected in Frontier | The event carries no file hash, or you lack the permission. | Read the tooltip. Ask for `forecast:manage`, or keep the event in Frontier. |
| The promoted indicator is not matched in Atlas | It is still **Staged**. | Publish it in **Indicators**. |
| An investigation does not know an indicator | It is still **Staged**, or it has ended. | Publish it in **Indicators**. |

## Next steps

- [Working with other technologies](README.md)
- [Work with indicators](../intelligence/catalog.md)
- [Automate indicator curation](../settings/automation-rules.md)
