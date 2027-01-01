---
description: "Search every intelligence record in Discover with StrikeQL, narrow it by field and time, open a record and keep a search."
tags: [Forecast, Discover, Search]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Search intelligence in Discover

Discover searches every record Forecast holds that you may read: indicators, threat groups, malware, vulnerabilities, techniques, targets, reports, requirements and investigations. Use it to answer "what do we know about this?" and to collect records for an investigation or a report.

| You want to | Read |
| --- | --- |
| Find records with a search | [Search](#search) |
| Read one record and act on it | [Open a record](#open-a-record) |
| Check a list of addresses, domains or hashes | [Search](#search) |
| Save, share or explain a search | [Use the search actions](#use-the-search-actions) |

Open **Overview**, then **Discover**. The search box in the top bar, **Search an IP, a domain, a hash, a threat or a report**, opens Discover with what you typed.

## Search

<figure><picture><source srcset="../.gitbook/assets/forecast-discover-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-discover.webp" alt="Discover searching for threat groups, with the record kinds, the search box, the time range, the fields, the chart and the records found"></picture><figcaption><p>Discover</p></figcaption></figure>

1. **Records** chooses what is searched: every kind of record, some kinds, or the records of some sources.
2. **Search** runs what you wrote in the box: a value, a name or a condition. Enter does the same. The two buttons before it lay out a long search neatly and open a larger editor.
3. **Time range** narrows the records by when they last changed. It starts at **Last 24 hours**, as Atlas Discover does. **All time**, last in **Common ranges**, reads every record whatever its date. A link from a count elsewhere in Forecast opens on **All time**, so Discover shows the same number.
4. **Search actions** saves, shares and explains the search, and acts on the records found. See [Use the search actions](#use-the-search-actions).
5. **Available fields.** Every field the records found hold a value in, over the whole time range, not only the page on screen, so the list stays the same as you move between pages. Select a field to see its most common values, add it as a column, or keep only records that have it.
6. **Records** lists what was found, with the count. **Field statistics** shows the values of every field instead.
7. **Sort** orders the records: **Last updated**, **Newest**, **Most connected**, **Confidence**, **Severity** or **Name**. **CSV** beside it saves the records found as a spreadsheet file. A file of more than 100,000 records lists them by the date they were added, newest first.

The chart above the records shows when the records found last changed. Drag over it to narrow the time. **No breakdown** splits it by a field such as `type` or `source`. Beside it, **peak** is the highest count in one bar, **buckets** the bars that hold records, and the time is how long the search took, network included.

An address, a domain, a hash or a name needs nothing else. To be exact, name a field:

| Write | To find |
| --- | --- |
| `203.0.113.45` | Every record that mentions this address |
| `type:intrusion-set OR type:threat-actor` | Threat groups and threat actors |
| `type:malware AND platform:Windows` | Malware that runs on Windows |
| `type:vulnerability AND exploited:true` | Vulnerabilities known to be exploited |
| `type:attack-pattern AND tactic:execution` | Techniques of the Execution tactic |
| `name:APT*` | Records whose name starts with APT |
| `source:"Malicious web addresses" AND NOT status:revoked` | What one source reports that still stands |
| `name IN (203.0.113.45, update-check.example.net, 44d88612fea8a8f36de82e1278abb02f)` | Which values of a list Forecast knows. A list can hold tens of thousands of values. |
| `type:vulnerability AND NOT _exists_:cvss` | Vulnerabilities without a CVSS score. `_exists_:` finds the records that hold a field |
| `severity != low` | Records with another severity than low. `NOT severity = low` also finds records without a severity |

Combine conditions with `AND`, `OR`, `NOT` and brackets. Put text with a space in quotes. `*` stands for any text and `?` for one character. Inside quotes, write `\*` and `\?` for the characters themselves. The search underlines what it cannot read and says why.

| Field | Holds |
| --- | --- |
| `name`, `alias`, `description` | What a record is called and what is written about it |
| `type`, `record` | Its type, such as `intrusion-set` or `malware`, and whether it is intelligence, a report, a requirement or an investigation |
| `value_type` | The kind of value an indicator holds, such as `ipv4-addr` or `sha256` |
| `verdict`, `severity`, `confidence`, `tlp`, `status` | How it is judged, how it is marked and where it stands |
| `source`, `tag` | Who reports it and how it is labeled |
| `technique`, `tactic`, `platform` | The ATT&CK technique, its tactics and where it applies |
| `cvss`, `epss`, `exploited` | How serious a vulnerability is |
| `country`, `region`, `identity_class` | What a place or a target is |
| `relationship`, `relationships` | The kinds and the number of connections |

The search, its fields and its time stand in the page's address, so a copied link opens the same results. Whoever opens it sees only what their own access allows.

## Open a record

<figure><picture><source srcset="../.gitbook/assets/forecast-discover-record-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-discover-record.webp" alt="A record opened beside the Discover results, with its type, marking and update time, its description, its fields and Open the record"></picture><figcaption><p>A record</p></figcaption></figure>

1. **Type**, **TLP** and **Updated** say what kind of record it is, its sharing label and when it last changed.
2. **Open the record** goes to its full page. See [Review an intelligence profile](intelligence-profile.md).
3. **Field** and **Value** list the record's fields. The buttons beside each value copy it, search for it or leave it out of the search.
4. **Add to** adds the record to an investigation or a report, links it to a requirement, starts an investigation from it, or watches it.

Select the arrow at the start of a row to read the record's fields in the list instead.

## Use the search actions

<figure><picture><source srcset="../.gitbook/assets/forecast-discover-actions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-discover-actions.webp" alt="The Search actions menu open with the actions on the records found, Save as new saved search, Search these values in events, Explain search, Inspect search and Copy the link"></picture><figcaption><p>Search actions</p></figcaption></figure>

1. **On the records found.** **Add to investigation**, **Start investigation**, **Add to report**, **Link to requirement** and **Watch** take up to 50 records of the current page.
2. **Save as new saved search** keeps the search, its fields and its time under a name. **Update saved search** replaces a saved search you changed.
3. **Explain search** says in plain words what a record must be to be found. **Inspect search** shows what was asked and what came back.
4. **Copy the link** copies the address of this search.

Every search is written in the search box. There is no second way to search: a list of values is `name IN (...)`.

With Atlas in the same deployment, **Search these values in events** opens Atlas Discover on the addresses, domains, links, hashes and email addresses found, to see whether they appear in your own Telemetry. It needs `discover:read`.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Search and open records | `forecast:read` |
| Add records to an investigation | `forecast:investigation.edit` |
| Start an investigation from records | `forecast:investigation.create` |
| Add records to a report | `forecast:report.edit` |
| Link records to a requirement | `forecast:requirement.match` |
| Watch a record | `forecast:intelligence.read` |
| Search the values in Atlas events | `discover:read` |

Results stop at your Forecast clearance. See [Assign clearances](../settings/clearances.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| Part of the search is underlined | Discover cannot read that part. | Point at the underline to read why, then correct it. |
| A record you expect is missing | It is marked above your clearance, or the time range leaves it out. | Set the time to **All time**. Ask an administrator about your clearance. |
| An action on the records found is unavailable | The search found nothing, or you lack the permission. | Point at the action to read why. |
| The results say some recent changes are not in them yet | Forecast is still bringing its search copy up to date. | Run the search again in a moment. See [Search freshness](../concepts/read-plane.md). |

## Next steps

- [Browse the threat landscape](landscape.md)
- [Work with indicators](catalog.md)
- [Review an intelligence profile](intelligence-profile.md)
