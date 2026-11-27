---
description: "Watch an intelligence identity and read every change other analysts and sources make to it."
tags: [Forecast, Watches, Notifications]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Watch intelligence for changes

A watch tells you when an identity you care about changes: a new version, new evidence, a decision, a sighting or a publication. Watches are personal; each one belongs to the analyst who started it. Open **Intelligence** > **Watches** to see yours.

## Before you begin

* A role with `forecast:intelligence.read`. See [Permissions](../reference/permissions.md).
* A Forecast clearance that covers the identity. See [Assign clearances](../settings/clearances.md).
* Notifications for watch changes are on by default (`forecast.notifications` `watch_changes`). See [Change Forecast policy](../settings/policy.md).

## Start a watch

1. Open the intelligence profile, for example the intrusion set `FIN7` imported from MITRE ATT&CK Enterprise.
2. Select **Watch** and choose what to watch for.
3. Confirm. The button changes to **Watching**.

To stop, select **Watching** and then **Stop watching**, or **Keep watching** to close the sheet.

## Read your watches

**Intelligence watches** lists the identities you watch with what each watches for. Select a row, or **Matches**, to see every change the watch matched. Only changes made by others after the watch started appear. With no watches, the page shows **No watches** and **Open Explore**.

## Other notifications

| Notification | Where you set it |
| --- | --- |
| New indicators at or above a severity | **Alert me on** in the indicator catalog. See [Curate indicators and objects](catalog.md) |
| New intelligence linked to an object | The notification control on the object dossier |

## Related

* [Review an intelligence profile](intelligence-profile.md)
* [Search intelligence in Explore](explore.md)
