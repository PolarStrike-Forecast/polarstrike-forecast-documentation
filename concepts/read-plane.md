---
description: "Learn how a Forecast Indexer serves search projections, what happens without one, and how to read freshness on a page."
tags: [Forecast, Concepts, Indexer, Search]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Search freshness and the read plane

A Forecast Indexer keeps searchable copies of intelligence, sightings and queue tasks. Forecast checks each result against the current record and your clearance before displaying it.

## The Forecast indexes

| Index | Holds |
| --- | --- |
| `forecast-intelligence` | Indicators, intelligence objects and relationships, plus the semantic search vectors |
| `forecast-observations` | Indicator sightings |
| `forecast-queue` | Work Queue tasks, recomputed on every projection tick because task priority depends on the clock |

Forecast refreshes these indexes in batches. If an index falls more than 120 seconds behind, supported views read the current records directly.

## Check result freshness

If the underlying records have changed, a result list can show how many records Forecast omitted during its final check or how many recent changes are missing from the indexed results. Refresh the list after the changes have been projected. With no Forecast Indexer, supported lists still show the current records your clearance allows.

For an operational investigation, use the authenticated Forecast API in the affected realm. `GET /api/v1/forecast/read-plane/status` reports the state of each view. `GET /api/v1/forecast/projections/status` reports projection and backfill progress. Indexer enrollment is described in the [platform documentation](/docs/platform/README.md).

## Semantic search

In **Explore** → **Results** → **Semantic and saved searches**, Forecast ranks by meaning when the semantic search service is available. If Forecast uses keyword matching instead, the page explains why and labels the score **Keyword relevance**. An administrator can assign an embedding model in **Smart LLM Pools** → **Assignments**. Use **Query** to search by field or **Catalog** to browse by type.

## Related

* [Search intelligence in Explore](../intelligence/explore.md)
* [Read the Home view](../overview/home.md)
* [Troubleshoot Forecast](../troubleshooting.md)
