---
description: "Read the Forecast Home view: your open work, collection and delivery health, analytics and program value."
tags: [Forecast, Home, Analytics]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Read the Home view

Home is the daily command view of Forecast. It shows decisions waiting on you, threat movement, collection and delivery health, and program outcomes. Open it from **Overview** > **Home**, or press `g` then `h`.

## Before you begin

* A role with `forecast:read`. See [Permissions](../reference/permissions.md).
* A Forecast clearance, so marked intelligence is counted for you. See [Assign clearances](../settings/clearances.md).
* For the delivery and handoff receipts panels, `forecast:jobs.read`.
* For **Generate brief**, `forecast:ai.use` and Forecast AI enabled. See [Ask Forecast a question](../intelligence/ask-forecast.md).

## Read the Overview tab

<figure><picture><source srcset="../.gitbook/assets/forecast-home-overview-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-home-overview.png" alt="Forecast Home with Priority brief, My work and Work to review"></picture><figcaption><p>Home groups urgent intelligence conditions and assigned work.</p></figcaption></figure>

Start with **Priority brief**. Select a condition to see the intelligence, source run or delivery that needs attention. For an expiring indicator, open its profile or start an investigation from the item.

| When you want to… | Open |
| --- | --- |
| Continue assigned work | **My work**. Select an assignment to open its record. **Assigned to me** opens your filtered Work Queue. |
| Resolve overdue requirements, review reports or handle a failed delivery | **Work to review**. Each row opens the affected list with its filter applied. Only categories with outstanding items appear. |
| Check a prior decision | **Recent decisions**. Select a decision to open its investigation. |
| See which threats acquired new relationships | **Threat movement**. Compare the last seven days with the preceding seven. |
| Measure how long it takes to answer a requirement | Expand **Requirement outcomes and delivery history** and open **Requirement time to answer**. Read the interval from activation to the first validated answer. |
| Check what reached a destination or another product | Expand **Requirement outcomes and delivery history**. Use **Recently delivered** for deliveries, or **Product handoffs** for transfers to another product. Open the receipt to inspect the outcome. |
| Follow observations over time | **Sightings over 14 days**. Expand the daily counts for individual UTC dates. **Explore indicators** opens the indicator catalog. |
| Generate a narrative summary | **Daily intelligence brief** → **Generate brief**. Read the generated text alongside the underlying records. |

## Read the Analytics tab

Open **Analytics** and choose a breakdown from **Compare**. **Daily ingestion** shows indicators added per UTC day over the last 30 days. Other choices cover indicator type, marking, age, severity and confidence, source contribution, technique references, threat relationships and vulnerability exploitation. Use the action beside the chart to inspect the relevant catalog, source, coverage or graph. If Forecast has no intelligence to compare, **Open sources** takes you to the source inventory.

## Read the Program value tab

Open **Program value** and select the view that answers your question.

* **Period comparison** shows program measures for the last 7, 30 or 90 days against the immediately preceding period of the same length. The default is 30 days. Read the definition under each measure, compare **Previous** and **Current**, then follow the measure to its workspace. **Not measured** means the value is unavailable. **Not comparable** means the two values do not support a trend.
* **Current inventory** shows how many indicators are published or enriched, how many sources are enabled, and how many active requirements have an enabled source. Each row shows its denominator when available. Follow its label to inspect the records. **Production and use** counts watches, published reports and other activity. A watch count measures watch records. The time shown for published indicators measures creation to last update.

## Related

* [Resolve work in the Work Queue](work-queue.md)
* [Measure source contribution](../collect/contribution.md)
* [Search freshness and the read plane](../concepts/read-plane.md)
