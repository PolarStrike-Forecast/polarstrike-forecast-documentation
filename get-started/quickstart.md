---
description: "Assign your clearance, connect four free sources, run the first collection and publish the first indicators."
tags: [Forecast, Quickstart, Sources]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Quickstart

This quickstart connects the four free sources in the Forecast source catalog, collects from them and publishes indicators that other products can use. None of them needs an account or a credential. It takes about 20 minutes, most of it waiting for the first MITRE ATT&CK Enterprise bundle (about 47 MiB) to download.

## Before you begin

* A Forecast license and a role with `forecast:manage`, `forecast:source.run` and `forecast:publish`. The `security_admin` role has all three. See [Before you begin](before-you-begin.md).
* Outbound HTTPS from the Control Plane to `raw.githubusercontent.com` and `feodotracker.abuse.ch`. See [Before you begin](before-you-begin.md#network-access-for-sources).

## Assign your clearance

1. Open **Settings** and select the **Clearances** tab.
2. Select **Set a clearance**.
3. In **User**, choose your account. In **Role tier**, choose **Admin**. In **TLP ceiling**, choose **TLP:RED**.
4. Select **Save clearance**.

The first clearance in a realm must be `admin` with `TLP:RED`. After that, nobody can change their own clearance. See [Assign clearances](../settings/clearances.md).

## Add the four free sources

Open **Sources** under **Direct & Collect** and select **Add source**. In **Connection template**, pick the template from the tab below. The template fills the source name, purpose, connector, wire format, trust class, interval and authentication header. Choose yourself as **Owner** and select **Create source draft**.

{% tabs %}
{% tab title="MITRE ATT&CK Enterprise" %}
| Field | Value the template sets |
| --- | --- |
| Endpoint | `https://raw.githubusercontent.com/mitre/cti/master/enterprise-attack/enterprise-attack.json` |
| Wire format | STIX 2.1 bundle |
| Trust class | Class A |
| Collection interval in minutes | `1440` (one day) |
| Authentication | No authentication |

The bundle is about 47 MiB, within the 128 MiB fetch limit. It populates attack patterns, intrusion sets, malware, tools and their relationships. It carries knowledge objects, not indicators. Set **Default marking** to **TLP:CLEAR**: the knowledge base is public.
{% endtab %}

{% tab title="MITRE ATT&CK ICS" %}
| Field | Value the template sets |
| --- | --- |
| Endpoint | `https://raw.githubusercontent.com/mitre-attack/attack-stix-data/master/ics-attack/ics-attack.json` |
| Wire format | STIX 2.1 bundle |
| Trust class | Class A |
| Collection interval in minutes | `1440` (one day) |
| Authentication | No authentication |

A bundle of a few MB with industrial control system techniques, groups, malware and their relationships. Knowledge objects, not indicators. Add `ics` to the `forecast.taxonomies` `attack_domains` policy to measure ICS coverage. See [Analyze coverage, targeting and the graph](../intelligence/coverage-and-graph.md).
{% endtab %}

{% tab title="MITRE ATT&CK Mobile" %}
| Field | Value the template sets |
| --- | --- |
| Endpoint | `https://raw.githubusercontent.com/mitre-attack/attack-stix-data/master/mobile-attack/mobile-attack.json` |
| Wire format | STIX 2.1 bundle |
| Trust class | Class A |
| Collection interval in minutes | `1440` (one day) |
| Authentication | No authentication |

A bundle of a few MB with Android and iOS techniques, groups, malware and their relationships. Knowledge objects, not indicators. Add `mobile` to `attack_domains` to measure Mobile coverage.
{% endtab %}

{% tab title="Feodo Tracker (abuse.ch)" %}
| Field | Value the template sets |
| --- | --- |
| Endpoint | `https://feodotracker.abuse.ch/downloads/ipblocklist.json` |
| Wire format | Mapped JSON |
| Field map | `{"value_field":"ip_address","type_default":"ip","description_field":"malware"}` |
| Trust class | Class B |
| Collection interval in minutes | `60` |
| Authentication | No authentication |

Each record becomes an `ip` indicator whose description names the malware family (for example Emotet, Dridex or QakBot). This is the only free catalog source that delivers indicators. Set **Default marking** to **TLP:CLEAR**: the list is public.
{% endtab %}
{% endtabs %}

The other catalog templates (Federated PolarStrike Forecast, MISP instance, TAXII 2.1 collection, Recorded Future, Mandiant Advantage Threat Intelligence, CISA Automated Indicator Sharing (AIS)) need a peer, an instance or a credential. See [Add a source](../collect/add-a-source.md).

## Validate and activate each source

Creating a draft opens the source workspace. For each source:

1. In **Sample preview**, select **Fetch sample**. The preview shows **Accepted**, **Flagged**, **Quarantined**, **Rejected or unmapped** and duplicate counts. Nothing is ingested.
2. Select **Validate**. The latest validation must be `passed` or `warning`.
3. Select **Mark ready**, enter a decision reason, and confirm.
4. Select **Request activation**, then **Activate**. The default `forecast.collection` policy requires connector approval, so activation takes two steps.

{% hint style="success" %}
The source header shows `active`, and **Configuration impact** shows the next run time.
{% endhint %}

<figure><picture><source srcset="../.gitbook/assets/forecast-sources-inventory-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-sources-inventory.png" alt="The Sources inventory listing the four free catalog sources as active, including MITRE ATT&CK Enterprise and Feodo Tracker botnet C2s (abuse.ch)"></picture><figcaption><p>The Sources inventory after the four free sources are active.</p></figcaption></figure>

## Run the first collection

In the workspace of an active source, select **Run now** (needs `forecast:source.run`). Open the run from **Run history** to see each stage, the counts of received, accepted, quarantined, rejected, duplicate and conflicting records, and the cursor. See [Operate sources and runs](../collect/operate-sources.md).

## Clear the Work Queue and publish

1. Open **Work Queue**. Records the collection policy held back appear under **Quarantine**. Select **Release** or **Reject**, give a rationale of 8 to 2,000 characters, and confirm.
2. Open **Explore**, select the **Catalog** tab and the **Indicators** view. Collected indicators arrive **Staged**.
3. Select the Feodo Tracker indicators, select **Bulk action**, choose **Publish (approve staged indicators)**, select **Preview changes**, then **Run on N records**.

Published indicators are matchable, appear in the TAXII 2.1 collections within their marking, and reach Atlas through the `forecast_indicators` lookup. See [Use Forecast intelligence in Atlas](../other-products/atlas.md).

## Next steps

* [Define an intelligence requirement](../collect/requirements.md)
* [Search intelligence in Explore](../intelligence/explore.md)
* [Use Forecast intelligence in Atlas](../other-products/atlas.md)
* [Automate indicator curation](../settings/automation-rules.md)
