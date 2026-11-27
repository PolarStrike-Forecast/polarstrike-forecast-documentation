---
description: "Read retention runs and protect a workspace or exact evidence from retention processing with legal holds."
tags: [Forecast, Retention, Legal hold]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Manage retention and legal holds

Forecast runs a daily retention pass that archives terminal operational records according to the published `forecast.retention` policy. It never deletes source payloads, immutable versions or the Core audit chain. A legal hold protects records from that pass. Open **Administration** > **Settings** and select **Retention**.

## Before you begin

* `forecast:retention.manage` to create and release legal holds and inspect runs. Without it the tab shows **Retention governance is restricted**. See [Permissions](../reference/permissions.md).
* A published `forecast.retention` policy. The first pass runs after one is published. See [Change Forecast policy](policy.md).

## Read retention

The tab shows **Active holds**, the **Retention version** in force and the **Latest run**. **Retention evidence** lists each daily pass with when it started and the counts **Archived** and **Held**.

The default policy keeps source records 365 days, assertions 1,095 days, reports and audit 2,555 days, archives before deleting, and lets a legal hold block deletion.

## Create a legal hold

1. Select **Create legal hold**.
2. Enter the **Hold name**.
3. Choose the **Scope**: **Entire Forecast workspace**, or an exact **Report**, **Source evidence** or **Assertion**. Search and select the records.
4. Enter the **Preservation reason** (at least 8 characters). It becomes audit evidence.
5. Confirm.

All otherwise eligible records in the scope are held until you release the hold.

## Release a legal hold

Select **Release** on the hold, then **Release hold**. The decision is permanent evidence, and retention may archive newly eligible records on the next pass. Released holds stay visible as governance evidence.

## Related

* [Change Forecast policy](policy.md)
* [Use the runtime controls](runtime-controls.md)
