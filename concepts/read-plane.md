---
description: "How a Forecast Indexer makes searches faster, what a page shows when its results lag behind, and what happens without an Indexer."
tags: [Forecast, Concepts, Indexer, Search]
publishedAt: "2026-11-20"
updatedAt: "2027-01-01"
---

# Search freshness

Forecast can keep a searchable copy of its intelligence, sightings and decisions on a Forecast Indexer. Searches then answer faster. Before showing a result, Forecast still checks it against the current record and your clearance.

| You want to know | Read |
| --- | --- |
| What the Indexer holds | [What the Indexer holds](#what-the-indexer-holds) |
| What a note about missing changes means | [Read a freshness note](#read-a-freshness-note) |

## What the Indexer holds

| Copy | Holds |
| --- | --- |
| Intelligence | Indicators, intelligence records and their connections. |
| Sightings | Where indicators were observed. |
| Decisions | What waits for a person, recalculated often because how urgent a decision is depends on the time. |
| Activity | What people and services did in Forecast. |

Forecast brings the copies up to date in batches. When a copy falls more than two minutes behind, the pages that can read the records directly do so. With several Forecast Indexers, one of them keeps these copies, and the platform names it. An Indexer that [keeps a copy](/docs/platform/infrastructure/plan-your-indexers.md#keep-a-copy-on-another-computer) can go on for it when it is lost. Otherwise Forecast makes the copies again on another one. Until they are complete, and while the Indexer does not answer, Forecast reads the records directly. Without a Forecast Indexer, every list still shows the current records your clearance allows. To add one, see [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md). To decide where it runs, see [Plan your Indexers](/docs/platform/infrastructure/plan-your-indexers.md).

## Read a freshness note

A list or a search can show a note above its results:

| The note says | Means | What to do |
| --- | --- | --- |
| Some recent changes are not in the results yet | The copy is still catching up with changes made in the last moments. | Run the search again in a moment. |
| Some records were left out at the final check | Records changed or were restricted after the copy was made, so Forecast left them out. | Run the search again. The list then matches the records. |
| Results come from the records directly | The copy is too far behind, or there is no Indexer. The list is complete and current. | Nothing to do. |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The results say some recent changes are not in them yet | The search copy is still catching up. | Run the search again in a moment. |
| Searches are slow on large lists | There is no Indexer, so lists are read directly. | Ask an administrator to enroll an Indexer. See [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md). |

## Next steps

- [Search intelligence in Discover](../intelligence/search.md)
- [Read the Home view](../overview/home.md)
- [Troubleshoot Forecast](../troubleshooting.md)
