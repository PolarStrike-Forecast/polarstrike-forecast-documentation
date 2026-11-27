---
description: "Every way Forecast exchanges intelligence with Atlas, Frontier, Polaris and other Forecast deployments, and what each needs."
tags: [Forecast, Cross-product, Atlas, Federation]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Working with other products

Forecast is the threat intelligence store of the platform. Products composed in the same Control Plane reach it through in-process bridges and the product exchange registry; they never import each other. A peer Forecast deployment reaches it over TAXII 2.1. This page lists every cross-product feature that exists today.

<figure><picture><source srcset="../.gitbook/assets/forecast-cross-product-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-cross-product.svg" alt="Forecast in the center exchanging rules, lookups and packages with Atlas, receiving verdicts, sightings and requests from Atlas, serving TAXII collections to a peer Forecast, receiving promoted indicators from Frontier, and supplying the indicator store Polaris reads."></picture><figcaption><p>What flows between Forecast and the other products.</p></figcaption></figure>

## Feature map

| Feature | Direction | Where in the Console | Needs |
| --- | --- | --- | --- |
| Detection Rules from indicators (**Watch in SIEM**) | Forecast to Atlas | Forecast indicator catalog; Atlas Detection Rules | Atlas composed and licensed; `forecast:manage` |
| Rule revision when indicators change | Forecast to Atlas | Forecast **Sharing** > **Product handoffs** | An accepted detection handoff |
| `forecast_indicators` lookup on Atlas telemetry | Forecast to Atlas | Atlas search results (fields `intel_*`) | Forecast data reads licensed; published indicators |
| Packages to **Received Intelligence**, hunts and detection review | Forecast to Atlas | Forecast **Sharing**; Atlas **Received Intelligence**, Hunts, Detection Rules | A **PolarStrike product** destination |
| Alert matches and **Promote to indicators** | Both ways | Atlas alert page, **Threat intelligence** section and action bar | `forecast:read`; `forecast:manage` to promote |
| Verdicts and sightings | Atlas to Forecast | Atlas alerts and cases; Forecast handoff lanes and indicator sightings | A Forecast-authored Atlas rule |
| Intelligence requests | Atlas to Forecast | Atlas alerts, incidents, cases and Discover; Forecast **Sharing** > **Product requests** | `discover:read` in Atlas; a Forecast clearance |
| Federation over TAXII 2.1 | Forecast to Forecast | Source template **Federated PolarStrike Forecast** | An API key with the `taxii:read` scope on the peer |
| Promote an AI security event | Frontier to Forecast | Frontier **Inspection** > **AI Indicators of Compromise** | `forecast:manage` |
| Forecast-managed indicator store | Forecast to Polaris | Polaris **Threat intelligence** settings and intel view | Polaris mode **Auto** or **Forecast-managed** |

## Pages

* [Use Forecast intelligence in Atlas](atlas.md): detection handoffs, the lookup, packages, verdicts, sightings and intelligence requests.
* [Federate with another Forecast deployment](federation.md): publish TAXII 2.1 collections and subscribe from a peer.
* [Receive indicators from Frontier and Polaris](frontier-and-polaris.md): Frontier promotion and the Polaris intelligence mode.

For the platform-wide view of features that span products, see [cross-product features](/docs/platform/cross-product-features.md).

## Next steps

* [Use Forecast intelligence in Atlas](atlas.md)
* [Federate with another Forecast deployment](federation.md)
* [Receive indicators from Frontier and Polaris](frontier-and-polaris.md)
