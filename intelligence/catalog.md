---
description: "Create, import, publish, revoke and reinstate indicators and intelligence objects from the Explore catalog."
tags: [Forecast, Indicators, Catalog]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Curate indicators and objects

The catalog lists indicators and intelligence objects by type. Open it from **Explore** > **Catalog** and pick **Indicators**, **Threat actors**, **Campaigns**, **Malware & tools** or **Vulnerabilities**. Attack patterns are under **ATT&CK** > **Techniques**.

## Before you begin

* A role with `forecast:read` to browse. See [Permissions](../reference/permissions.md).
* `forecast:manage` to create, edit, import and delete, `forecast:publish` to publish and reinstate, `forecast:intelligence.revoke` to revoke.
* A Forecast clearance at or above the marking you assign. See [Assign clearances](../settings/clearances.md).
* For **Watch in SIEM**, Atlas on the same Control Plane. See [Use Forecast intelligence in Atlas](../other-products/atlas.md).

## Read the indicator catalog

Filter by **Review status** (**Staged**, **Published**) and **Validity** (**Active**, **Expiring in 7 days**, **Expired**, **Revoked**), or search by value or type. A priority score from 0 to 100 combines confidence, severity, source reliability, freshness and sightings; hover it to see the parts. Indicators that are revoked or expired show **Not active**.

<figure><picture><source srcset="../.gitbook/assets/forecast-indicator-catalog-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-indicator-catalog.png" alt="An IP indicator in the Explore catalog with its type, value and review status"></picture><figcaption><p>The indicator catalog in Explore.</p></figcaption></figure>

Select a row to open **Indicator provenance**, with its **Sightings**: where it was observed or asserted, newest first. Sightings arrive from feed pulls, alert promotions, inline Node matches and Atlas Detection Rules created from Forecast.

**Alert me on** sends you a notification when new indicators arrive at or above a severity: **off**, **any new intel**, **medium+**, **high+** or **critical only**.

## Add an indicator

1. Select **New indicator**.
2. Choose the **Type**: **IP**, **CIDR**, **Domain**, **URL**, **Email**, **MD5**, **SHA-1** or **SHA-256**.
3. Enter the **Value**. Forecast checks that the value matches the type and refangs it, so `hxxps://` and `[.]` are accepted.
4. Set **Severity** (**Low**, **Medium**, **High**, **Critical**), **Verdict** and **TLP**.
5. Select **Add indicator**.

A new indicator is **Staged**. Confidence defaults to the `forecast.general` `default_confidence` (50) and the marking to `forecast.intelligence` `default_tlp` (TLP:AMBER). A value that matches an enabled warninglist is tagged `warninglist`, and automation rules run on it.

## Import indicators from CSV

1. Select **Import CSV**.
2. Paste the CSV. A header row is required. Recognized columns: `indicator_type`, `value`, `severity`, `confidence`, `description`, `tags` (semicolon-separated), `tlp`. A blank type is classified by the server.
3. Select **Import**. **Skipped rows** lists rows that failed validation and why.

{% code title="indicators.csv" %}
```csv
indicator_type,value,severity,tlp
ip,203.0.113.10,high,amber
ip,198.51.100.23,medium,green
```
{% endcode %}

An import holds at most 5,000 rows and 5,000,000 bytes.

## Publish, revoke, reinstate and delete

Open an indicator and use the action for its state:

| Action | From | Effect |
| --- | --- | --- |
| **Publish** | Staged | Matchable inline and shareable over TAXII and MISP |
| **Revoke** | Published | Stops matching at once; TAXII and MISP consumers retract it; the row is kept for provenance |
| **Reinstate** | Revoked | Matchable and shareable again; an expired time to live is cleared |
| **Delete** | Staged | Removes the draft. Published and revoked records are preserved |
| **Edit** | Any | Changes curation fields (confidence, tags, description). The value is immutable |

To act on many indicators, select them and choose **Bulk action**. To delete several drafts, select them and choose **Delete drafts**. See [Run bulk actions and exports](../overview/jobs.md).

Revoking or reinstating an indicator that an Atlas Detection Rule was built from revises or retires that rule. See [Use Forecast intelligence in Atlas](../other-products/atlas.md).

## Create a detection rule from indicators

Select published indicators and select **Watch in SIEM** (needs `forecast:manage`). Enter an optional **Rule name**, a severity (**Auto (highest of the indicators)** or a fixed one) and **Run every** (**1 minute**, **5 minutes**, **15 minutes**, **1 hour**). Select **Create detection rule**. Atlas receives a disabled Detection Rule and the sheet shows the **Handoff receipt** and the **Generated StrikeQL**. One rule takes at most 500 indicators. The full flow is in [Use Forecast intelligence in Atlas](../other-products/atlas.md).

## Work with intelligence objects

Each object catalog has its own create button: **New actor** (intrusion sets and threat actors), **New campaign**, **New entry** (malware and tools), **New vulnerability**, **New technique**. Enter the **Name**, **Aliases**, **Description** and **ATT&CK references** (technique, group or software IDs such as `T1566`), then select **Create**.

Objects from the MITRE ATT&CK Enterprise source arrive automatically, for example the intrusion set `FIN7` with its aliases and techniques. The **Vulnerabilities** catalog shows CVSS, EPSS and a **Known exploited** flag (CISA KEV or exploitation in the wild).

Select an object to open its dossier with **Profile**, **TTPs (ATT&CK)**, **Related intelligence**, **Indicators** and **Sharing**. From the dossier:

* **Edit** the narrative and references, **Relate** it to another object, or remove an edge.
* **Publish**, **Revoke**, **Reinstate** or **Delete** it, with the same meaning as for indicators.
* Turn on notifications when new intelligence links to the object.
* Grant a user, group or organization access in **Sharing** (needs `forecast:share`).

## Troubleshooting

| Code | Cause and fix |
| --- | --- |
| `INDICATOR_TYPE_VALUE_MISMATCH` | The value is not of the chosen type. Pick the detected type or leave the type blank in CSV. |
| `INDICATOR_VALUE_INVALID` | The value is not a recognizable IP, CIDR, domain, URL, email or hash. |
| `INDICATOR_CONFIDENCE_INVALID` | Confidence must be 0 to 100. |
| `INDICATOR_NOT_STAGED` | Only staged indicators can be published or deleted. |
| `CSV_ROW_LIMIT_EXCEEDED`, `CSV_TOO_LARGE` | Split the file into imports of at most 5,000 rows. |
| `CSV_VALUE_COLUMN_REQUIRED` | Add a `value` column to the header. |
| `WATCH_NO_PUBLISHABLE_INDICATORS` | Publish the indicators first. Staged and revoked indicators cannot drive a detection rule. |

## Related

* [Run bulk actions and exports](../overview/jobs.md)
* [Review an intelligence profile](intelligence-profile.md)
* [Use Forecast intelligence in Atlas](../other-products/atlas.md)
* [Filter noise with warninglists](../collect/warninglists.md)
