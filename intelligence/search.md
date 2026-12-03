---
description: "Search every intelligence record in Discover, filter it by field, look values up and save a search."
tags: [Forecast, Discover, Search]
publishedAt: "2026-11-20"
updatedAt: "2026-12-02"
---

# Search intelligence in Discover

Discover searches every record Forecast holds: indicators, threats, malware, vulnerabilities, techniques, targets, reports, requirements and investigations. It works the way Discover works in Atlas. Open it from **Discover** in the sidebar, or from the top bar.

## Before you begin

* A role with `forecast:read`. See [Permissions](../reference/permissions.md).
* A Forecast clearance. Results stop at your TLP ceiling. See [Assign clearances](../settings/clearances.md).
* Collected intelligence, for example from the four free sources in the [Quickstart](../get-started/quickstart.md).

## Search

Write what you look for and press Enter. An address, a domain, a hash or a name needs nothing else. To be exact, name a field.

| Write | To find |
| --- | --- |
| `203.0.113.45` | Every record that mentions this address |
| `type:malware AND platform:Windows` | Malware that runs on Windows |
| `type:vulnerability AND exploited:true AND cvss >= 9` | Exploited vulnerabilities with a high score |
| `name:APT*` | Records whose name starts with APT |
| `source:"Feodo Tracker" AND NOT status:revoked` | What a source reports and still stands |
| `tactic:execution OR technique:T1566` | Techniques of a tactic, or one technique |
| `tlp IN (amber, red)` | Records of either marking |

Combine conditions with `AND`, `OR`, `NOT` and brackets. Text that holds a space stands in quotes. The search underlines what it cannot read and says why. A search of records has no pipeline.

| Field | Holds |
| --- | --- |
| `name`, `alias`, `description` | What a record is called and what is written about it |
| `type`, `record` | Its type, such as `intrusion-set`, and whether it is an entity, a report, a requirement or an investigation |
| `value_type` | The kind of value an indicator holds |
| `verdict`, `severity`, `confidence`, `tlp`, `status` | How it is judged, marked and where it stands |
| `source`, `tag` | Who reports it and how it is labeled |
| `technique`, `tactic`, `platform` | The ATT&CK technique, its tactics and where it applies |
| `cvss`, `epss`, `exploited` | How serious a vulnerability is |
| `country`, `region`, `identity_class` | What a location or an identity is |
| `relationship`, `relationships` | The kinds and the number of connections |

## Read the results

* The **fields** on the left count the values of the records found. Select a value to add it to the search, or to leave it out.
* The **records** menu beside the search says which kinds of record are searched.
* The **chart** shows when the records were last changed. Drag over it to narrow the time, or split it by a field.
* **Documents** shows a summary of each record. Select fields to read them as columns. Open a record to read all of it, go to its page, or add it to an investigation.
* The time picker starts at **All time**: intelligence does not age the way events do.

Select records to act on many at once. See [Run bulk actions and exports](../overview/jobs.md).

## Look values up

Open **Search actions** and choose **Look up values**. Paste addresses, domains, URLs, emails or hashes, up to 1,000 at once. The result says which values are known, how severe they are and which source reports them.

## Search by meaning

Open **Search actions** and choose **Search by meaning** to rank records by how close they are to a sentence. An administrator assigns the embedding model. See [Search freshness and the read plane](../concepts/read-plane.md#semantic-search). Without one, records are ranked by their words and the page says so.

In an investigation, **Find evidence** opens the same page with the investigation chosen. Select records and **Cite selected evidence**.

## Keep a search

**Saved views** keeps the search, its fields and its time. Share a view with the realm, or open the page on it. The address of the page holds the search too, so a link opens the same results. A saved link checks your access each time.

## Search from an application

`POST /api/v1/forecast/search/structured` answers the same records to an application with a service account. This body asks for live, high-confidence IP indicators from Feodo Tracker:

{% code title="Structured query request body" %}
```json
{
  "subject": "indicators",
  "match": "all",
  "conditions": [
    { "field": "type", "operator": "equals", "value": "ip" },
    { "field": "source", "operator": "contains", "value": "Feodo" },
    { "field": "confidence", "operator": "gte", "value": "75" },
    { "field": "revoked", "operator": "equals", "value": "false" }
  ]
}
```
{% endcode %}

`GET /api/v1/forecast/search/structured/fields` lists the fields and operators of each subject. A query has at most 12 conditions, and a value at most 200 characters.

## Related

* [Browse the threat landscape](landscape.md)
* [Curate indicators and objects](catalog.md)
* [Review an intelligence profile](intelligence-profile.md)
