---
description: "Every way Forecast exchanges intelligence with Atlas, Frontier, Polaris and other Forecast deployments, and what each needs."
tags: [Forecast, Technologies, Atlas, Federation]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Working with other technologies

Forecast is the threat intelligence store of the platform. The technologies of the same deployment use it directly: Atlas turns its indicators into detection and sends back what it saw, Frontier adds indicators to it, and Polaris reads it. Another Forecast deployment collects from it over TAXII 2.1.

| You want to | Read |
| --- | --- |
| Turn indicators into detection, and read what Atlas sends back | [Use Forecast intelligence in Atlas](atlas.md) |
| Share with, or collect from, another Forecast deployment | [Federate with another Forecast deployment](federation.md) |
| Receive indicators from Frontier, or feed Polaris | [Receive indicators from Frontier and Polaris](frontier-and-polaris.md) |
| See the features that span every technology | [Features across technologies](/docs/platform/cross-product-features.md) |

## What goes where

| What | Between | Where you work | Read |
| --- | --- | --- | --- |
| Detection Rules from published indicators, with **Watch in SIEM** | Forecast to Atlas | **Indicators** in Forecast, **Detection Rules** in Atlas | [Create a Detection Rule from indicators](atlas.md#create-a-detection-rule-from-indicators) |
| Rule updates when the indicators change | Forecast to Atlas | **Sharing**, **Handoffs** | [Follow the rule in Atlas](atlas.md#follow-the-rule-in-atlas) |
| Alerts when Atlas Telemetry holds a live Forecast indicator | Forecast to Atlas | **Indicator match** Detection Rules in Atlas | [Match indicators in Atlas Telemetry](atlas.md#match-indicators-in-atlas-telemetry) |
| Hunt and detection packages | Forecast to Atlas | **Sharing** in Forecast, hunts and detection rule review in Atlas | [Deliver packages to Atlas](atlas.md#deliver-packages-to-atlas) |
| Matches on an alert, and values promoted from it | Both ways | The Atlas alert page | [Forecast on an Atlas alert](atlas.md#forecast-on-an-atlas-alert) |
| Questions about a value | Atlas to Forecast | **Sharing**, **Intelligence requests** | [Answer questions from Atlas](atlas.md#answer-questions-from-atlas) |
| Published indicators over TAXII 2.1 | Forecast to Forecast | **Sharing**, **Trusted circles**, and the **Federated PolarStrike Forecast** template | [Federate with another Forecast deployment](federation.md) |
| File hashes from AI security events | Frontier to Forecast | **Inspection** in Frontier, **Indicators** in Forecast | [Promote a Frontier event into Forecast](frontier-and-polaris.md#promote-a-frontier-event-into-forecast) |
| Indicators, reports and assessments for investigations, and sightings back | Forecast to Polaris and back | Polaris **Intelligence**, and the evidence of an investigation | [What Forecast gives Polaris investigations](frontier-and-polaris.md#what-forecast-gives-polaris-investigations) |

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Send a Detection Rule to Atlas, or promote from Frontier | `forecast:manage` |
| Manage trusted circles, deliver packages and answer questions from Atlas | `forecast:share` |

Every exchange also respects markings: nobody receives intelligence above their clearance or their audience's limit. See [Intelligence, markings and clearances](../concepts/intelligence-model.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Watch in SIEM** is not offered on **Indicators** | None of the ticked indicators is published, or Atlas is not part of this deployment. | Publish the indicators first, or ask an administrator about Atlas. |
| A technology shows nothing from Forecast | Its indicators are still **Staged**, or above the reader's clearance. | Publish them, and check the clearance. |
| A peer receives nothing | Its key is not in a trusted circle, or nothing published fits the circle's ceiling. | See [Federate with another Forecast deployment](federation.md). |

## Next steps

- [Use Forecast intelligence in Atlas](atlas.md)
- [Federate with another Forecast deployment](federation.md)
- [Receive indicators from Frontier and Polaris](frontier-and-polaris.md)
