---
description: "Search the intelligence picture by meaning or by field, switch perspectives, check observed values and save views."
tags: [Forecast, Explore, Search]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Search intelligence in Explore

Explore is the one query surface of Forecast. It searches the intelligence picture and pivots into evidence, relationships and profiles. Open it from **Intelligence** > **Explore**, or press `g` then `e`. Every perspective is a tab with its own address, so you can bookmark or share it.

Global search groups matches by intelligence profile, catalog object, indicator, investigation, requirement, report and source. Select a result to open its workspace. An indicator opens the catalog filtered by its value. Suggestions use your current permissions and clearance.

## Before you begin

* A role with `forecast:read`. See [Permissions](../reference/permissions.md).
* A Forecast clearance. Results stop at your TLP ceiling. See [Assign clearances](../settings/clearances.md).
* Collected intelligence, for example from the four free sources in the [Quickstart](../get-started/quickstart.md).
* For ranking by meaning, an embedding model. See [Search freshness and the read plane](../concepts/read-plane.md#semantic-search).

## Choose a perspective

| Tab | Use it to |
| --- | --- |
| **Results** | Find canonical intelligence, reports, requirements and investigations by name, alias or ATT&CK technique ID |
| **Query** | Build a typed query from fields and operators |
| **Timeline** | See the results of a search in chronological order |
| **Graph** | Explore relationships between entities. See [Analyze coverage, targeting and the graph](coverage-and-graph.md) |
| **ATT&CK** | Inspect recorded techniques among matching records. **Coverage and matrices** opens coverage, technique management and MITRE ATLAS |
| **Targeting** | See recorded targeting relationships within the current selection |
| **Catalog** | Browse intelligence by family, including locations, infrastructure, courses of action, incidents, reports, notes, opinions, observables, groupings and malware analyses |
| **Map** | Plot the recorded latitude and longitude of matching location identities. The coordinate table opens their profiles. |
| **Match values** | Compare observed values with published intelligence |

## Work with matching records

Search **Results** or choose an intelligence family in **Catalog**. Choose **Inspector** for a record alongside the results, **Table** for a compact list, or **Chronology** for creation times grouped by UTC day. The independent **Time basis** control applies to the date filters. Use **Filter by values in these results** to see exact counts for up to 25 values per field. Source and provenance values require access to the source and its lineage. Workflow owner applies to records with an assigned owner.

Select up to 50 records across pages. **Timeline**, **Graph**, **ATT&CK**, **Targeting** and **Map** use that selection. When nothing is selected, those perspectives show the current results page. Dates and filters carry across tabs. Open a result to read its profile or workflow. A saved link rechecks your access each time it opens.

## Search by meaning

1. In **Results**, choose **Semantic and saved searches**, enter at least two characters and select **Search**. An actor name or alias makes a good first query.
2. Narrow by object type. Use **Focus** to inspect one result, **Matrix** to scan attributes across records, or **Chronology** to order them by time.
3. Read the ranking label. **Semantic match** measures similarity. If semantic ranking is unavailable, Forecast falls back to **Keyword relevance** and explains why. Match strength and the intelligence record’s confidence are separate values. In Focus, read **Why this result ranks here** where provided and open the profile to inspect the underlying evidence.
4. Select two records and choose **Compare selected** to compare them side by side. **Selection actions** offers operations available for the selected records and your permissions, including adding evidence to an investigation.
5. To export, select **Export selected** or leave all rows unchecked and choose **Export displayed results**. Choose a format and select **Preview export**. Confirm the eligible record count to start the job. Open the completed job to download the file. The export applies your clearance.

On older deployments that return `EMBEDDINGS_NOT_CONFIGURED` without results, use **Query** or **Catalog** for field or keyword searches.

## Cite evidence in an investigation

In an investigation's **Direction** section, select **Find evidence in Explore**. You can also choose an active investigation under **Find evidence for an investigation** in Explore. Confirm the title under **Current investigation**, select **Search the objective** or enter your own query, select the supporting records and choose **Cite selected evidence**. Review the proposed evidence in the sheet and confirm **Add to investigation**. **Open investigation** takes you back to the investigation.

## Build a structured query

1. Open **Query**. Choose a field, operator and value. For example, set **Type** to **equals** and enter `location`.
2. Use **Add group** to combine **Match all** and **Match any** clauses. **Negate** excludes a matching condition. A tree can contain up to 32 groups and conditions, with at most four nesting levels.
3. Select **Apply conditions**. Filter on created or updated dates in UTC, then open another perspective to inspect the same records.

### Query indicators and objects

1. Select **Query indicators and objects** and choose **Indicators** or **Intelligence objects**.
2. Add conditions. Each condition is a field, an operator and a value. A query has at most 12 conditions; a value has at most 200 characters.
3. Choose **Match every condition** or **Match any condition**.
4. Read the results and the **Type**, **Marking**, **Source**, **Confidence** and **Created** facets. Select **Copy link** to share the query.

| Subject | Fields |
| --- | --- |
| Indicators | Type, Value, Source, Marking, Confidence, Confidence band, Severity, Verdict, Tag, Sightings, Review status, Revoked, Created, Last seen |
| Intelligence objects | Type, Name, Alias, External ID, ATT&CK technique, Known exploited, Source, Marking, Confidence, Confidence band, Review status, Revoked, Created, Last seen |

| Operator | Applies to |
| --- | --- |
| is, is not, contains | Text fields |
| is, is not | Choice fields such as Marking (`clear`, `green`, `amber`, `amber_strict`, `red`), Review status (`staged`, `published`) and object Type |
| is, at least, at most | Numbers such as Confidence and Sightings |
| in the last (days), older than (days) | Created and Last seen (up to 3,650 days) |

Confidence bands are `0-24`, `25-49`, `50-74`, `75-89` and `90-100`.

The Console sends the query to `POST /api/v1/forecast/search/structured`. This body asks for live, high-confidence IP indicators from Feodo Tracker:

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

The query builder searches the current records your clearance allows. For the query language, see the [StrikeQL documentation](/docs/strikeql/README.md).

## Check observed values

1. Select **Match values**.
2. Choose **Single** and enter one IP, domain, URL, email or hash, or choose **Batch** and paste values separated by whitespace, commas or semicolons (up to 1,000 values, each up to 4,096 characters).
3. Select **Run lookup**.

The result shows **Checked**, **Matched values**, **No match** and **Highest severity**. Open a match for **Match evidence** (source, confidence, marking, enrichment time) and the **Enrichment document** from the providers.

## Save a view

Select **Saved views** next to the tabs, then **Save current view**. A view restores the perspective with its query and filters. In **Semantic and saved searches**, **Save view** opens **Save search view** and stores the question, object scope and layout; select **Share with this realm** to make it visible to everyone in the realm. Use **Open this workspace on this view** to make it your default.

## Related

* [Curate indicators and objects](catalog.md)
* [Review an intelligence profile](intelligence-profile.md)
* [Analyze coverage, targeting and the graph](coverage-and-graph.md)
