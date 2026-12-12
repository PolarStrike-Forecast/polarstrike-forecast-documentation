---
description: "Turn Forecast indicators into Atlas Detection Rules, let Atlas match every live indicator in its Telemetry, deliver hunt and detection packages, and read the verdicts, sightings and questions Atlas sends back."
tags: [Forecast, Atlas, Detection Rules, Cross-product]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Use Forecast intelligence in Atlas

When Forecast and Atlas run in the same deployment, they exchange intelligence in both directions. Forecast writes Detection Rules from published indicators, answers which values in Atlas Telemetry are live indicators, and delivers hunt and detection packages; Atlas sends back verdicts, sightings and questions.

| You want to | Read |
| --- | --- |
| Turn indicators into a Detection Rule | [Create a Detection Rule from indicators](#create-a-detection-rule-from-indicators) |
| Follow what Atlas did with it | [Follow the rule in Atlas](#follow-the-rule-in-atlas) |
| Know how Atlas matches your indicators | [Match indicators in Atlas Telemetry](#match-indicators-in-atlas-telemetry) |
| Send a package to Atlas | [Deliver packages to Atlas](#deliver-packages-to-atlas) |
| Know what Atlas analysts can do with Forecast | [Forecast on an Atlas alert](#forecast-on-an-atlas-alert) |
| Answer a question from Atlas | [Answer questions from Atlas](#answer-questions-from-atlas) |

## Create a Detection Rule from indicators

<figure><picture><source srcset="../.gitbook/assets/forecast-indicator-watch-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-indicator-watch.webp" alt="The Watch in SIEM sheet with the rule name, the severity and how often the rule runs"></picture><figcaption><p>Watch in SIEM</p></figcaption></figure>

On **Indicators**, tick published indicators and select **Watch in SIEM**.

1. **Rule name.** Optional. Without one, Atlas names the rule after Forecast and the number of indicators.
2. **Severity.** **Auto (highest of the indicators)** takes the highest severity among them, or choose one.
3. **Run every.** How often Atlas runs the rule: **1 minute**, **5 minutes**, **15 minutes** or **1 hour**.
4. **Create detection rule** sends the rule to Atlas.

Atlas receives the rule **disabled**, with the ATT&CK techniques the indicators point to, so that a person reviews it before it runs. The sheet then shows the **Handoff receipt** and the **Generated StrikeQL**, and **Open detection rule** takes you to the rule in Atlas. Each kind of indicator is looked for in the fields Atlas packs fill: an address in the source, destination and device addresses, a domain in DNS questions, destinations and web requests (its subdomains too), a link in web requests, an email address in senders and recipients, a hash in file hashes.

{% code title="All data | the StrikeQL generated for one indicator address" %}
```strikeql
(src_endpoint.ip: "203.0.113.45" OR dst_endpoint.ip: "203.0.113.45" OR device.ip: "203.0.113.45")
```
{% endcode %}

A published **Windows account SID** is watched by one shared rule instead: **Watch in SIEM** offers **Configure live account SID rule**, which opens the Atlas rule editor. That rule looks for the account's exact SID in Windows Security events. See [Hunt for threat intelligence indicators in Atlas](/docs/strikeql/guides/hunt-forecast-indicators.md).

## Follow the rule in Atlas

<figure><picture><source srcset="../.gitbook/assets/forecast-handoffs-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-handoffs.webp" alt="Product handoffs in Sharing with each Detection Rule handed to Atlas, its outcome in Atlas and when it was requested and last synchronized"></picture><figcaption><p>Product handoffs</p></figcaption></figure>

Open **Sharing**, then **Product handoffs**.

1. **Handoff status**, **Product** and **Handoff type** narrow the list.
2. **Handoff** names the rule and how many indicators it was written from. Select it to open the rule in Atlas.
3. **Outcome** says what Atlas did: accepted or not, and whether the rule is enabled.
4. **Timing** says when Forecast asked and when it last checked the rule in Atlas.

Open a handoff to see its **Receipt chain**, every state Atlas reported for the rule, and its **Intelligence lanes**, the rule revisions and the verdicts Atlas analysts recorded. There you can record how useful the rule was and what should follow.

Forecast keeps an accepted rule in line with its indicators: when they are revoked, expire or are reinstated, it revises the rule, and it retires the rule when none remain. If someone edits the rule in Atlas, Forecast stops revising it and the handoff says so.

## Match indicators in Atlas Telemetry

Atlas matches its logs against the sources listed in Atlas under **Intelligence & Response**, **Threat Intelligence**. Add Forecast there once: Atlas finds Forecast in the same deployment by itself, and connects to Forecast in another deployment with its address and an API key. From then on, Atlas **Indicator match** Detection Rules check the logs against every live Forecast indicator. In the same deployment the indicator list never leaves Forecast, so it is never cut short however many indicators you publish. See [Match logs against threat intelligence](/docs/atlas/response/threat-intelligence.md).

An indicator is live while it is published, not revoked and not expired. TLP:RED indicators are never matched. A domain indicator also matches its subdomains, a URL's host matches domain and address indicators, and a network range matches every address inside it. Each match raises an Atlas alert and adds a sighting to the indicator, which raises its confidence and extends its validity.

When an indicator becomes live, Atlas searches past logs for it once, so a newly published indicator also finds what already happened. Nothing needs to be delivered to Atlas for this. See [Create a Detection Rule](/docs/atlas/security/detection-rules.md#match-threat-intelligence-indicators) and [Hunt for threat intelligence indicators in Atlas](/docs/strikeql/guides/hunt-forecast-indicators.md).

## Deliver packages to Atlas

Add a destination of the type **PolarStrike product** and choose Atlas as the receiving product. Atlas takes two kinds of package:

| Atlas receives | It becomes |
| --- | --- |
| A hunt | A planned hunt with its hypothesis, scope and queries. |
| A detection proposal | A disabled draft rule that waits for review. |

Intelligence packages and subscriptions do not go to a **PolarStrike product** destination. Atlas reads live indicators directly, as described in [Match indicators in Atlas Telemetry](#match-indicators-in-atlas-telemetry). To share intelligence with another system, use a TAXII, MISP or file destination.

See [Set up a delivery destination](../produce/destinations.md) and [Build and seal a package](../produce/packages.md). Withdrawing a package recalls it from Atlas; a planned hunt nobody started is archived.

## Forecast on an Atlas alert

Every Atlas alert page shows Forecast:

- **Threat intelligence** lists the published indicators that match addresses, domains, links, hashes and email addresses in the alert.
- **Promote to indicators** turns values of the alert into Forecast indicators, staged for review or published at once. An indicator that already exists is merged, never duplicated.
- When the alert came from a rule Forecast wrote, closing it sends the verdict back to Forecast, and a false positive is recorded against the intelligence. A match also adds a sighting to the indicator.

{% hint style="info" %}
Known issue: **Promote to indicators** can also propose long internal digests that are not values of the alert. Untick them before you promote.
{% endhint %}

See [Work with Forecast](/docs/atlas/security/alerts.md#work-with-forecast) in the Atlas documentation.

## Answer questions from Atlas

<figure><picture><source srcset="../.gitbook/assets/forecast-product-requests-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-product-requests.webp" alt="Product requests in Sharing with the values Atlas analysts asked about, the product that asked, the state and the answer"></picture><figcaption><p>Product requests</p></figcaption></figure>

Atlas analysts ask Forecast about a value from an alert, a case or a search result. Forecast answers at once from its published indicators and evidence, within the asking analyst's own clearance. Open **Sharing**, then **Product requests**.

1. **Request state** keeps the requests **Answered**, **Awaiting answer** or **Refused**.
2. **Subject** is the value or the name asked about, and what kind of thing it is.
3. **Asked by** names the product the question came from.
4. **Answer** says whether Forecast found something, holds nothing, or an analyst answered.

**State** shows **Answered**, **Accepted** while the request awaits an answer, or **Refused**. Select a request to read its **Question**, the **Answer from the ledger** with the indicators and records Forecast found, and any **Analyst answer**. **Answer** adds yours, with the intelligence to point to; Atlas shows it on the same record.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Use **Watch in SIEM** | `forecast:manage` |
| Read product handoffs | `forecast:jobs.read` |
| Send packages and answer product requests | `forecast:share` |
| See Forecast matches on an Atlas alert | `forecast:read` |
| Promote values from an Atlas alert | `forecast:manage`, and `forecast:publish` to publish them at once |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Watch in SIEM** is not offered | None of the ticked indicators is published, or they are revoked. | Publish the indicators first. See [Work with indicators](../intelligence/catalog.md#change-an-indicators-state). |
| The sheet says the indicators cannot be matched | No telemetry field holds that kind of value. | Choose indicators of another kind. |
| The sheet refuses the selection | One rule takes up to 500 indicators. | Watch fewer indicators per rule. |
| The handoff says the rule was changed in Atlas | Someone edited the rule in Atlas, so Forecast stopped revising it. | Keep the rule up to date in Atlas, or watch the indicators again. |
| An Atlas destination is not offered | Atlas is not part of this deployment or not licensed. | Ask an administrator. |

## Next steps

- [Work with indicators](../intelligence/catalog.md)
- [Set up a delivery destination](../produce/destinations.md)
- [Working with other products](README.md)
