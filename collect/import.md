---
description: "Import a STIX or MISP file, a table of indicators, a report or any text, and see what it holds before anything is kept."
tags: [Forecast, Import]
publishedAt: "2026-11-20"
updatedAt: "2026-12-27"
---

# Import intelligence

**Import** brings in intelligence you already have: a STIX or MISP file, a table of indicators, a report, or the text of an advisory. It shows what it found before anything is kept.

## Import a file or a text

<figure><picture><source srcset="../.gitbook/assets/forecast-import-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-import.webp" alt="The Import sheet with an advisory pasted in, how it is read and the values found in it"></picture><figcaption><p>Import</p></figcaption></figure>

Open **Collection**, then **Sources**, and select **Import**. The same button stands on **Indicators**.

1. **File.** Select **Choose a file**, or drop the file there. JSON, CSV, TXT, MD or HTML, up to 4 MB. A table of indicators may have up to 1 GB. The field then shows the name and the size of the file, and the button beside them takes it away again.
2. **Or paste a text**, such as an advisory, a message or a list of addresses and hashes. This field is there while no file is chosen.
3. **Read as.** What Forecast recognized: **STIX 2.1 bundle**, **MISP export**, **Table of indicators (CSV)** or **Report or plain text**. Change it when it is wrong.
4. **What it holds.** A file shows how many indicators, other records and connections it holds. A table shows its rows, or the first of them when it is larger than 4 MB. A text shows each address, domain, link, email address and hash found in it; untick what you do not want.
5. **Import** keeps it.

Below the values, **How it is kept** asks for a **Name** and **Who may see it (TLP)** for a file, or offers **Keep the text as a source document** for a text.

| What you import | What becomes of it |
| --- | --- |
| A STIX 2.1 bundle or a MISP export | A source of its own, read once. Its records, connections and markings are kept. |
| A table of indicators | Indicators. A job in the background adds them. See [Import a table](#import-a-table). |
| A report or a text | The indicators you keep ticked. **Keep the text as a source document** also keeps the text, so each indicator can be traced back to it. |

Values written so nobody opens them by accident are read as meant: `hxxps://` is `https://` and `[.]` is a dot. New indicators arrive **Staged**. See [Work with indicators](../intelligence/catalog.md).

## Import a table

Save the table as CSV in UTF-8, with commas between the columns. The first line names the columns:

| Column | Holds |
| --- | --- |
| `value` | The address, domain, link or hash. This column is required. |
| `indicator_type` | What kind of value it is. When it is empty, Forecast recognizes it. |
| `severity` | `low`, `medium`, `high` or `critical`. |
| `verdict` | One of the verdicts of the [intelligence policy](../settings/policy.md). |
| `confidence` | A number from 0 to 100. |
| `description` | Up to 20,000 characters. |
| `tags` | Tags with a semicolon between them, up to 100 for one indicator. |
| `tlp` | The marking: `clear`, `green`, `amber`, `amber_strict` or `red`. You cannot set one above your clearance. |

An empty cell takes the default of your tenant. Forecast ignores any other column.

After **Import**, Forecast opens the job that adds the rows. You can leave the page. The job shows:

- **Progress**, by how much of the file it has read, with the number of imported and refused rows.
- **Refused rows**, each with its line in the file and the reason. Correct these lines, and import them again in a table of their own.
- **Cancel job**, which stops the import. Indicators that were added stay. **Continue import** goes on from the row where it stopped, for up to 7 days.

The job stops after 10,000 refused rows, because the table is then probably not what Forecast expects. It also stops before the row for which the License has no more room.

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
| **Only a table of indicators can be larger than 4 MB.** | The file is a report, a STIX bundle or a MISP export, or its first line does not name the columns. | Divide the file, or choose **Table of indicators (CSV)** in **Read as** when it is one. |
| The import breaks off while the file is on its way | The connection was gone for longer than two minutes. | Import the same file again within a day. It goes on from the last part that arrived. |
| **Some rows were not imported** on the job | A value is not what its type says, the indicator exists already, or the marking is above your clearance. | Read the reason of each row under **Refused rows**. |

## Next steps

- [Work with indicators](../intelligence/catalog.md)
- [Follow your jobs](../overview/jobs.md#follow-your-jobs)
- [Add a source](add-a-source.md)
- [Search intelligence in Discover](../intelligence/search.md)
