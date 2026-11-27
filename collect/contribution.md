---
description: "Measure what each source contributes, spot noisy or quiet sources, and decide which to keep or retire."
tags: [Forecast, Sources, Feed value]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Measure source contribution

The **Contribution** tab scores each source on what it delivers: indicators contributed, how many were published, how many warninglists flagged as likely false positives, and when it last produced something. Open **Direct & Collect** > **Sources** and select **Contribution**.

## Before you begin

* A role with `forecast:read`. See [Permissions](../reference/permissions.md).
* A Forecast clearance. Counts include only indicators at or below your TLP ceiling. See [Assign clearances](../settings/clearances.md).
* Enabled warninglists, so false positives can be measured. See [Filter noise with warninglists](warninglists.md).

## Read the scores

The headline shows **Sources**, **Indicators contributed**, **Published (actionable)** and **Retire candidates**. The **Feed value** table lists each source with **Indicators**, **Published**, **False positives**, **Last seen** and **Recommendation**. Filter by **Status** (**Enabled**) and **Recommendation** (**Review or retire**).

| Recommendation | Reason Forecast gives |
| --- | --- |
| **Keep** | None of the conditions below apply |
| **Review / retire** | At least 40% of its indicators (with at least 25 indicators) were flagged by warninglists |
| **Review / retire** | No new indicator in more than 90 days: the source has gone quiet |
| **Review / retire** | Enabled but has never produced an indicator |

{% hint style="info" %}
MITRE ATT&CK Enterprise delivers knowledge objects, not indicators, so it shows "enabled but has never produced an indicator". That is expected. Judge it by the **ATT&CK** coverage it supplies instead. See [Analyze coverage, targeting and the graph](../intelligence/coverage-and-graph.md).
{% endhint %}

## Poisoning signals

Above the table, Forecast scans recent activity for feed poisoning:

* A volume flood: the last 24 hours exceed five times the 7-day daily baseline, with at least 20 recent indicators.
* Known-good injection: at least half of the last 24 hours was flagged by warninglists.

When the scan cannot run, the tab shows **Feed poisoning signals are unavailable**. Investigate a flagged source in its run workspace and quarantine it if needed. See [Operate sources and runs](operate-sources.md).

## Related

* [Operate sources and runs](operate-sources.md)
* [Filter noise with warninglists](warninglists.md)
* [Read the Home view](../overview/home.md)
