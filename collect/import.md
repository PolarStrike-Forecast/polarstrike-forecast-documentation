---
description: "Import a STIX or MISP file, a table of indicators, a report or any text, and see what it holds before anything is kept."
tags: [Forecast, Import]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Import intelligence

**Import** brings in intelligence you already have: a STIX or MISP file, a table of indicators, a report, or the text of an advisory. It shows what it found before anything is kept.

## Import a file or a text

<figure><picture><source srcset="../.gitbook/assets/forecast-import-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-import.webp" alt="The Import sheet with an advisory pasted in, how it is read and the values found in it"></picture><figcaption><p>Import</p></figcaption></figure>

Open **Collection**, then **Sources**, and select **Import**. The same button stands on **Indicators**.

1. **Choose a file, or drop it here.** JSON, CSV, TXT, MD or HTML, up to 4 MB.
2. **Or paste a text**, such as an advisory, a message or a list of addresses and hashes.
3. **Read as.** What Forecast recognized: **STIX 2.1 bundle**, **MISP export**, **Table of indicators (CSV)** or **Report or plain text**. Change it when it is wrong.
4. **What it holds.** A file shows how many indicators, other records and connections it holds. A table shows its rows. A text shows each address, domain, link, email address and hash found in it; untick what you do not want.
5. **Import** keeps it.

Below the values, **How it is kept** asks for a **Name** and **Who may see it (TLP)** for a file, or offers **Keep the text as a source document** for a text.

| What you import | What becomes of it |
| --- | --- |
| A STIX 2.1 bundle or a MISP export | A source of its own, read once. Its records, connections and markings are kept. |
| A table of indicators | Indicators. The first line names the columns, and one of them must be `value`. The others may be `indicator_type`, `severity`, `confidence`, `description`, `tags` and `tlp`. An empty type is recognized from the value. |
| A report or a text | The indicators you keep ticked. **Keep the text as a source document** also keeps the text, so each indicator can be traced back to it. |

Values written so nobody opens them by accident are read as meant: `hxxps://` is `https://` and `[.]` is a dot. New indicators arrive **Staged**. See [Work with indicators](../intelligence/catalog.md).

A table holds up to 5,000 rows. Rows that cannot be read are listed with the reason, and the rest are imported.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Import a table or a text as indicators | `forecast:manage` |
| Import a STIX or MISP file, or keep a text as a source document | `forecast:source.import`, `forecast:source.read` and `forecast:source.run` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Your role cannot import files.** | Importing a file makes a source, which needs the source permissions. | Ask for the permissions in the table above, or paste the values as text. |
| **The file could not be read as that.** | The file is not what **Read as** says. | Choose what the file really is in **Read as**. |
| **The first line names the columns, and one of them is value.** | The table has no header line, or no `value` column. | Add a first line with the column names. |
| **No address, domain, URL or hash in this text** | Forecast found no value to look for. | Check the text. You can still keep it as a source document. |
| **Give the import a name.** | A file or a kept text needs a name of at least two characters. | Type a name. |

## Next steps

- [Work with indicators](../intelligence/catalog.md)
- [Add a source](add-a-source.md)
- [Search intelligence in Discover](../intelligence/search.md)
