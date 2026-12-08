---
description: "Receive indicators that Frontier analysts promote from AI security events, and let Polaris read the Forecast indicator store."
tags: [Forecast, Frontier, Polaris, Cross-product]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Receive indicators from Frontier and Polaris

Frontier and Polaris use Forecast as their indicator store when they run on the same Control Plane. Frontier adds to it when an analyst promotes an AI security event. Polaris reads it when its indicator store is managed by Forecast.

## Before you begin

- Frontier or Polaris on the same Control Plane as Forecast, each with an active License. See [Import a License](/docs/platform/administration/import-a-license.md).
- To promote from Frontier: `forecast:manage` and a Forecast clearance. See [Permissions](../reference/permissions.md) and [Assign clearances](../settings/clearances.md).

## Promote a Frontier event into Forecast

In Frontier, open **Inspection**, then **AI IoCs**. On an event, open the row actions, select **Promote to Forecast indicator**, and confirm **Promote** in **Promote to a Forecast indicator**.

Forecast receives the file hash of the event as an indicator. Its confidence is the event's risk score, its severity and description come from the event, and it is tagged `ai-firewall`, `ai_ioc` and the kind of event.

- Only an event that carries a file hash can be promoted. For any other event the action cannot be selected, and its tooltip says why: a prompt is not a value Forecast can match.
- The indicator arrives **Staged**, like any indicator added by hand, unless an automation rule publishes it. Known good values and automation rules apply to it.

Find it in **Indicators** by its tag or its hash, and publish it when it is worth acting on. See [Work with indicators](../intelligence/catalog.md).

{% hint style="info" %}
The Frontier confirmation speaks of publishing the hash. Until it is published in Forecast, the indicator is kept but not matched or shared.
{% endhint %}

## Let Polaris read the Forecast indicator store

Polaris checks the values of every investigation against threat intelligence before it reasons about them. In Polaris settings, **Indicator store**, **Managed by** says who writes the store:

| Managed by | What happens |
| --- | --- |
| **Automatic: Forecast when it is there** | Forecast manages the store when it runs on the same Control Plane; otherwise Polaris analysts do. |
| **Forecast: feeds, scoring and decay** | Forecast manages the store. The Polaris indicator view is read-only and shows **Managed by Forecast** with **Open Forecast**. |
| **Analysts, in Polaris** | Polaris analysts add, import and revoke indicators themselves. |

When Forecast manages the store, Polaris refuses changes to it: add, score and expire indicators in Forecast instead. Investigations read the store the same way in every mode. See [Read indicators managed by Forecast](/docs/polaris/threat-intel/README.md#read-indicators-managed-by-forecast).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Promote to Forecast indicator** cannot be selected in Frontier | The event carries no file hash, or you lack the permission. | Read the tooltip. Ask for `forecast:manage`, or keep the event in Frontier. |
| The promoted indicator is not matched in Atlas | It is still **Staged**. | Publish it in **Indicators**. |
| Polaris shows **Managed by Forecast** and refuses a change | Forecast manages the store. | Make the change in Forecast, or set **Managed by** to **Analysts, in Polaris**. |

## Next steps

- [Working with other products](README.md)
- [Work with indicators](../intelligence/catalog.md)
- [Automate indicator curation](../settings/automation-rules.md)
