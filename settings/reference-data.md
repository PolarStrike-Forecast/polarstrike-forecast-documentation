---
description: "Load the generated Forecast reference scenario into a realm to explore every workspace with consistent sample records."
tags: [Forecast, Reference data, Settings]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Load the reference scenario

Forecast ships one generated reference scenario, `forecast-reference-scenario-v1`, titled "Northstar supplier-access campaign". Loading it creates sources, source runs, ledger evidence, a requirement, an investigation and a report through the same commands analysts use, with receipts. Every record is generated; nothing in it is live intelligence. Open **Administration** > **Settings** and select **Reference data**.

## Before you begin

* `forecast:reference.load` and `forecast:manage` (both granted to `realm_owner` and `security_admin`). See [Permissions](../reference/permissions.md).
* A Forecast clearance. See [Assign clearances](clearances.md).

## Load the scenario

1. Select **Load the reference scenario**.
2. If the realm already holds Forecast records, the dialog shows **This realm already holds Forecast records**. Select **Load the generated scenario into this realm anyway** to continue.
3. Confirm.

The load is idempotent. A completed load does nothing the second time; a failed load resumes from the steps its receipt already records.

## What the scenario creates

* Three sources that stay drafts and never poll: reference sources have no reachable endpoint.
* Source runs and STIX 2.1 source records ingested through the evidence ledger, which resolves canonical entities, records assertions and opens a conflict.
* A record held in quarantine, which never contributes.
* A PIR, an investigation with scope, hypotheses, assumptions and collection gaps, and a report. The requirement and investigation are activated.

{% hint style="info" %}
Load the scenario into a realm used for evaluation or training. In a production realm, connect real sources instead. See [Add a source](../collect/add-a-source.md).
{% endhint %}

## Related

* [Quickstart](../get-started/quickstart.md)
* [Define an intelligence requirement](../collect/requirements.md)
