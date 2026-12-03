---
description: "Import a STIX or MISP file, a table of indicators, a report or any text in one place."
tags: [Forecast, Import]
publishedAt: "2026-11-20"
updatedAt: "2026-12-01"
---

# Import intelligence

**Import** brings in intelligence you already have: a STIX or MISP file, a table of indicators, a report, or the text of an advisory. It shows what it found before anything is kept.

## Before you begin

* A role with `forecast:read`, and `forecast:manage` to add indicators. See [Permissions](../reference/permissions.md).
* `forecast:source.manage` to import files as a source.

## Import a file or a text

1. Open **Sources** and choose **Import**. The same button stands on **Indicators**.
2. Choose a file, drop one, or paste the text. Forecast recognizes what it is. If it is wrong, change **Read as**.
3. Read **What it holds**. A file shows its indicators, records and relationships. A table shows its rows. A text shows each address, domain, URL, email and hash found in it: untick what you do not want.
4. Choose a name and **Who may see it (TLP)**.
5. Choose **Import**.

| What you import | What becomes of it |
| --- | --- |
| STIX 2.1 or MISP JSON | A source of its own, read once. Its records, relationships and markings are kept. |
| A table (CSV) | Indicators. A header row names the columns: `indicator_type`, `value`, `severity`, `confidence`, `description`, `tags` (separated by `;`) and `tlp`. An empty type is recognized from the value. |
| Text, or a report | The indicators you keep. **Keep the text as a source document** also keeps the text, so each indicator can be traced to it. |

Values written so nobody opens them by accident are read as they are: `hxxps://` is `https://` and `[.]` is `.`. New indicators arrive **Staged**. See [Curate indicators and objects](../intelligence/catalog.md).

A table holds at most 5,000 rows and 5,000,000 bytes. Rows that cannot be read are listed with the reason, and the rest are imported.

## Related

* [Curate indicators and objects](../intelligence/catalog.md)
* [Add a source](add-a-source.md)
* [Search intelligence in Discover](../intelligence/search.md)
