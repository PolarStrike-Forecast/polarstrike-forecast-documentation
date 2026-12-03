---
description: "Turn Forecast intelligence into Atlas detection, enrichment, hunts and received packages, and read the verdicts and sightings Atlas sends back."
tags: [Forecast, Atlas, Detection Rules, Cross-product]
publishedAt: "2026-11-20"
updatedAt: "2026-12-01"
---

# Use Forecast intelligence in Atlas

Forecast and Atlas exchange intelligence in both directions when both run on the same Control Plane. Forecast authors Detection Rules, enriches Atlas telemetry through a lookup table, and delivers packages. Atlas sends back verdicts, sightings and questions.

## Before you begin

* Atlas and Forecast composed in the same Control Plane, each with an active license. See the [platform documentation](/docs/platform/getting-started.md).
* Published Forecast indicators. See [Curate indicators and objects](../intelligence/catalog.md).
* In Forecast: `forecast:manage` for **Watch in SIEM**, `forecast:share` for packages and product requests, `forecast:jobs.read` for **Product handoffs**. See [Permissions](../reference/permissions.md).
* In Atlas: permission to review Detection Rules, `alerts:read` for **Received Intelligence**, and `discover:read` to ask Forecast. See [Atlas permissions](/docs/atlas/reference/permissions.md).

## Create a Detection Rule from indicators

1. In Forecast, open **Indicators** and select published indicators, for example Feodo Tracker C2 addresses.
2. Select **Watch in SIEM**.
3. Enter an optional **Rule name** (default "Forecast intel watch (N indicators)"), a severity (**Auto (highest of the indicators)** or fixed), and **Run every** (**1 minute**, **5 minutes**, **15 minutes** or **1 hour**).
4. Select **Create detection rule**.

Atlas receives a **disabled** Detection Rule tagged `forecast-intel` and `ioc-watch`, with the ATT&CK techniques the indicators reference. The sheet shows the **Handoff receipt** (destination, target state, request integrity) and the **Generated StrikeQL**. Select **Open detection rule** to review and enable it in Atlas.

Each indicator type maps to the normalized fields the shipped Atlas packs write, so the rule matches the telemetry your packs already collect. A domain also matches its subdomains:

| Indicator type | Fields in the generated query |
| --- | --- |
| `ip`, `cidr` | `src_endpoint.ip`, `dst_endpoint.ip`, `device.ip` |
| `domain` | `dns.question.name`, `dst_endpoint.domain`, `dst_endpoint.hostname`, `http_request.url.hostname` |
| `url` | `http_request.url.url_string`, `http.url` |
| `email` | `actor.user.email_addr`, `email.from`, `email.to` |
| `md5` | `file.hashes.md5`, `file.hash.md5` |
| `sha1` | `file.hashes.sha1` |
| `sha256` | `file.hashes.sha256`, `file.hash.sha256`, `process.file.hash_sha256` |

{% code title="Generated StrikeQL for one IP indicator" %}
```strikeql
(src_endpoint.ip: "203.0.113.45" OR dst_endpoint.ip: "203.0.113.45" OR device.ip: "203.0.113.45")
```
{% endcode %}

For StrikeQL syntax see [Search](/docs/strikeql/reference/syntax/search.md) and [Detections and hunting](/docs/strikeql/guides/detections-and-hunting.md).

## Keep the rule in line with the indicators

Forecast revises an accepted rule when its source indicators are revoked, expire or are reinstated, and retires it in Atlas when none remain. If an Atlas analyst edits the rule, Forecast marks the handoff `diverged` and stops revising it. Follow this in **Sharing** > **Product handoffs**:

1. Filter by product **Atlas** and open a handoff.
2. **Receipt chain** shows target acceptance and every distinct Atlas lifecycle snapshot. **Intelligence lanes** shows rule revisions and the verdicts Atlas analysts recorded.
3. Record an assessment of the outcome (**Useful**, **Limited**, **No value** or **Harmful**) and a follow-up such as **Narrow detection logic**, **Expand detection logic**, **Suppress benign pattern**, **Collect missing telemetry** or **Reassess source intelligence** (needs `forecast:manage`).

## Enrich Atlas telemetry with the indicator lookup

Forecast offers its live indicators to the Atlas Indexers as the lookup table `forecast_indicators`, keyed by `indicator`. It contains published, unrevoked, unexpired indicators, never TLP:RED, up to 20,000 rows (the strongest are kept). Atlas applies it automatically to `dst_endpoint.ip` on every Index, adding these fields to matching events:

| Field | Value |
| --- | --- |
| `indicator` | The indicator value |
| `intel_type` | `ip`, `domain`, `url`, ... |
| `intel_severity` | `low`, `medium`, `high`, `critical` |
| `intel_confidence` | 0 to 100 |
| `intel_verdict` | `malicious`, `suspicious`, `unknown`, `benign`, `false_positive` |
| `intel_tlp` | The marking |

The lookup is withheld when Forecast data reads are not licensed. To use the table explicitly in a search, see the StrikeQL [lookup](/docs/strikeql/reference/commands/lookup.md) command.

## Deliver packages to Atlas

Create a destination of type **PolarStrike product** and choose the **Receiving product**. Atlas registers three receivers:

| Receiver | Accepts | Becomes in Atlas |
| --- | --- | --- |
| Atlas received intelligence | Intelligence packages | An entry in **Received Intelligence** for analysts to review |
| Atlas hunts | Hunt packages | A planned hunt with its hypothesis, scope and compiled queries |
| Atlas detection review | Detection proposals | A disabled draft rule or draft version that waits for review |

Build and run the package as described in [Build and seal a package](../produce/packages.md). The Atlas receipt id is recorded as the acknowledgement. Withdrawing the package recalls it: an untouched planned hunt is archived.

## Match and promote observables from Atlas alerts

When Forecast and Atlas run in the same Control Plane, every Atlas alert page shows Forecast on it:

* The **Threat intelligence** section lists the published, unrevoked indicators that match the IP addresses, domains, URLs, hashes and email addresses in the alert's evidence, with **Type**, **Indicator**, **Severity**, **Confidence**, **Verdict** and **TLP**. It needs `forecast:read`.
* **Promote to indicators** opens **Promote to threat-intel indicators**. The analyst selects observables and sets **TLP marking** (capped at their clearance), **Review state** (**Staged (review only)**, or **Published (matchable)** with `forecast:publish`), **Expiry (days)** (1 to 3,650, default 90) and **Confidence** (0 to 100, default 70), then selects **Promote N indicators**. Promotion needs `forecast:manage`. Existing indicators are merged, not duplicated; the result reports created, merged and skipped counts.

See [Check the alert against Forecast intelligence](/docs/atlas/security/alerts.md) in the Atlas documentation.

## Match Windows accounts by SID

In the Forecast indicator catalog, select a published **Windows account SID**, open **Watch in SIEM** and choose **Configure live account SID rule**. Atlas opens its rule editor. Review the Index, schedule and enabled state. This rule evaluates the eligible SIDs in the realm’s current Forecast lookup. Selecting an indicator opens the editor without restricting future matches to that indicator.

The rule requires the exact domain account SID in `actor.user.uid` on a Windows Security event from the Microsoft Windows Security Auditing provider. A username or email address alone cannot identify the account. Use the [StrikeQL hunting guide](/docs/strikeql/guides/hunt-forecast-indicators.md) to inspect the lookup.

## Receive verdicts and sightings from Atlas

* When an Atlas analyst closes an alert or case raised by a Forecast-authored rule, Atlas reports the verdict. A false-positive or benign verdict records a measured outcome, analyst feedback and a retasking proposal in Forecast.
* When a Forecast-authored rule matches telemetry, Forecast credits the source indicators linked to the rule. For a live indicator match, Atlas records the matched Forecast indicator ID and Forecast checks its current eligibility before crediting that specific indicator. Retried deliveries share the same receipt. Look for the sighting in **Indicator provenance** or on the intelligence profile.

## Answer questions from Atlas analysts

On an Atlas alert or case, an analyst opens **Intelligence requests** and selects a suggestion such as **Ask Forecast intelligence about 203.0.113.45**, **Ask about another value**, or **Ask Forecast intelligence** when the record holds no suggested value. In a Discover record, the analyst opens the **Ask Forecast** view of the **Document details** sheet and picks one of the **Values in this document**, or types a value. They choose **An indicator** or **An entity (actor, malware, campaign)**, enter the **Value** and an optional **Question**, and select **Ask**.

Forecast answers at once from published indicators and the evidence ledger, within the asking analyst's own Forecast clearance, with up to 10 items. An analyst without a Forecast clearance gets a refusal with `INTELLIGENCE_REQUEST_CLEARANCE_UNASSIGNED`. In Forecast, open **Sharing** > **Product requests** to read each request, see the **Answer from the ledger**, and add an **Analyst answer** with **Record answer** (needs `forecast:share`). Atlas shows the updated answer on the same record.

## Troubleshooting

| Code or message | Cause and fix |
| --- | --- |
| `WATCH_NO_PUBLISHABLE_INDICATORS` | Publish the indicators first. |
| `WATCH_NO_EXPRESSIBLE_INDICATORS` | None of the indicators maps to a telemetry field. |
| `WATCH_INDICATOR_LIMIT_EXCEEDED` | Select no more than 500 indicators for one rule. |
| `DETECTION_RULE_DIVERGED` (handoff shows `diverged`) | The rule was edited in Atlas. Forecast no longer revises it. |
| `DELIVERY_DESTINATION_PRODUCT_UNAVAILABLE` | Atlas is not composed in this Control Plane, or not licensed. |
| `WITHDRAWAL_RECALL_UNSUPPORTED` | The receiver could not recall the package; the withdrawal is recorded. |

## Related

* [Working with other products](README.md)
* [Curate indicators and objects](../intelligence/catalog.md)
* [Set up a delivery destination](../produce/destinations.md)
* [Atlas: Working with other products](/docs/atlas/working-with-other-products.md)
* [Atlas: Read received intelligence](/docs/atlas/response/received-intelligence.md)
