---
description: "Promote Frontier AI security events into Forecast indicators, and let Polaris read the Forecast-managed indicator store."
tags: [Forecast, Frontier, Polaris, Cross-product]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Receive indicators from Frontier and Polaris

Frontier and Polaris use Forecast as their indicator store. Frontier writes to it when an analyst promotes an AI security event. Polaris reads it when its threat intelligence mode is Forecast-managed.

## Before you begin

* Frontier or Polaris composed in the same Control Plane as Forecast, with active licenses. See the [platform documentation](/docs/platform/getting-started.md).
* For Frontier promotion: `forecast:manage` and a Forecast clearance. See [Permissions](../reference/permissions.md) and [Assign clearances](../settings/clearances.md).
* For Polaris: access to the Polaris settings. See the [Polaris documentation](/docs/polaris/README.md).

## Promote a Frontier event into Forecast

1. In Frontier, open **Inspection** and find the **AI Indicators of Compromise** panel.
2. On an event, select **Promote**.
3. Confirm **Promote to threat-intel indicator**.

Frontier creates a Forecast indicator through the ordinary add-indicator path, tagged `ai-firewall`, `ai_ioc` and the event type, with the event's risk score as confidence, its severity and its summary as description. Frontier shows "Indicator published." on success.

* An event that carries a SHA-256 observable becomes a `sha256` indicator.
* An event without one is sent as type `ai_prompt_attack`, which Forecast does not accept as an indicator type. Forecast refuses it with `INDICATOR_TYPE_VALUE_MISMATCH` or `INDICATOR_VALUE_INVALID`, and Frontier shows the error.

The new indicator follows the normal Forecast lifecycle: warninglists and automation rules run on it, and you review it in **Explore** > **Catalog** > **Indicators**. See [Curate indicators and objects](../intelligence/catalog.md).

## Let Polaris read the Forecast indicator store

Polaris checks every observable of an investigation against threat intelligence before its model runs. In Polaris settings, the **Threat intelligence** section sets the **Mode**:

| Mode | Effect |
| --- | --- |
| **Auto (Forecast when present, local otherwise)** | Forecast-managed when Forecast is composed in the Control Plane |
| **Forecast-managed (feeds, scoring, decay)** | Forecast owns the store. The Polaris intel view is read-only and shows **Managed by Forecast** with **Open Forecast** |
| **Local (analyst-managed indicators)** | Polaris analysts add, import and revoke indicators themselves |

In Forecast-managed mode, Polaris refuses its own indicator writes with `INTEL_MANAGED_BY_FORECAST`. Manage feeds, scoring and decay in Forecast instead. Consumption is identical in both modes; the mode governs who writes the store.

## Related

* [Working with other products](README.md)
* [Curate indicators and objects](../intelligence/catalog.md)
* [Automate indicator curation](../settings/automation-rules.md)
