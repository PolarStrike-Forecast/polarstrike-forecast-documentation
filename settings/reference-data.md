---
description: "Load the generated reference scenario into a tenant to evaluate or learn Forecast with sources, evidence, a requirement, an investigation and a report."
tags: [Forecast, Reference data, Evaluation]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Load the reference scenario

Forecast ships one generated scenario, the **Northstar supplier-access campaign**. Loading it creates sources, source runs, evidence, a requirement, an investigation and a report, through the same steps analysts use. Every record in it is generated; nothing in it is live intelligence.

## Load the scenario

<figure><picture><source srcset="../.gitbook/assets/forecast-reference-data-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-reference-data.webp" alt="Reference data with the reference scenario, its state and Load into this tenant"></picture><figcaption><p>Reference data</p></figcaption></figure>

Open **Settings** in the Forecast navigation, then **Settings**, then **Reference data**.

1. **Not Loaded** is the state of the scenario in this tenant. It changes as a load starts, finishes or stops.
2. **Load into this tenant** opens **Load the reference scenario**. When the tenant already holds Forecast records, tick **Load the generated scenario into this tenant anyway**, then select **Load scenario**.

A load cannot be undone from here. A load that stopped shows **Resume load**, which continues after the last step it recorded; completed steps are not repeated. A finished load does nothing a second time.

## What the scenario creates

- Three sources that stay drafts and never collect.
- Source runs and the records they brought, with claims, resolved identities and one conflict to decide.
- One record held for review, which never counts.
- A priority intelligence requirement, an investigation with its hypotheses and gaps, and a report.

{% hint style="info" %}
Load the scenario into a tenant used for evaluation or training. In a production tenant, connect real sources instead. See [Add a source](../collect/add-a-source.md).
{% endhint %}

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Load the scenario | `forecast:reference.load` and `forecast:manage` |

You also need a clearance. See [Assign clearances](clearances.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Load into this tenant** cannot be selected | Your role cannot load reference data, or the tenant already holds the scenario. | Ask for the permissions above, or use the scenario already loaded. |
| A message says the load stopped | A step failed. | Select **Resume load**. It continues after the last step it recorded. |
| **No reference datasets** | This release ships no scenario. | Connect real sources instead. |

## Next steps

- [Quickstart](../get-started/quickstart.md)
- [Define an intelligence requirement](../collect/requirements.md)
- [Run an investigation](../intelligence/investigations.md)
