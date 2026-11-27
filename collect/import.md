---
description: "Extract IPs, domains, URLs, emails and hashes from pasted advisory text, then add the ones you need as indicators."
tags: [Forecast, Import, Extraction]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Extract observables from text

The **Import** tab extracts observables from free text: an advisory, a report, an email or a case note. Extraction is read-only. It shows what the text contains without storing anything. Open **Direct & Collect** > **Sources** and select **Import**.

## Before you begin

* A role with `forecast:read` to extract. See [Permissions](../reference/permissions.md).
* `forecast:manage` to add the results as indicators. See [Curate indicators and objects](../intelligence/catalog.md).

## Extract observables

1. Paste the text into **Source text**, or select **Load sample**.
2. Select **Extract observables**.
3. Read **Observables**, **Distinct types**, **Network** and **Hashes**, and the **Extracted observables** table. Filter by **Observable type**.

Defanged values are refanged: `hxxps://` becomes `https://` and `[.]` becomes `.`. Each value is typed as `ip`, `cidr`, `domain`, `url`, `email`, `md5`, `sha1` or `sha256`, the same classification a new indicator uses.

## Add the results as indicators

Extraction does not create indicators. Copy the values you need into a CSV and use **Import CSV** in the indicator catalog, or add them one at a time with **New indicator**. You can also open **Import indicators** from the create menu in the Forecast header. Imported indicators arrive **Staged**. See [Curate indicators and objects](../intelligence/catalog.md#import-indicators-from-csv).

## Related

* [Curate indicators and objects](../intelligence/catalog.md)
* [Search intelligence in Explore](../intelligence/explore.md)
