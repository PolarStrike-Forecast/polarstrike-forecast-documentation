---
description: "Read the collection plan across active requirements and create, task and track collection tasks."
tags: [Forecast, Collection plan, Requirements]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Task collection from the collection plan

The collection plan shows directed collection across every active requirement: what each requirement needs, which sources are tasked, and where collection is blocked or overdue. Open **Direct & Collect** > **Requirements** and select the **Collection plan** tab.

## Before you begin

* A role with `forecast:read` to read and `forecast:manage` to create and change collection tasks. See [Permissions](../reference/permissions.md).
* At least one active requirement. See [Define an intelligence requirement](requirements.md).
* Sources to task. See [Add a source](add-a-source.md).

## Read the plan

The plan shows **Directed requirements**, **Open tasks**, **Tasked sources** and **Collection gaps**. Filter by **Lifecycle**, **Priority** and **Collection posture**:

| Posture | Meaning |
| --- | --- |
| **Blocked** | A collection task is blocked |
| **Overdue** | A task passed its SLA. Satisfied and cancelled tasks are excluded |
| **Collection gap** | An essential element has no collecting source |
| **Sources pending** | Candidate sources are not yet tasked |
| **Tasked** | Every element has a tasked source |

With no active requirement, the plan shows **No directed collection work** and **Open requirements**.

## Create a collection task

1. Open the requirement and go to **Collection tasks**. Select **New task**.
2. Enter the **Task title**, the type (`source_monitoring`, `targeted_search`, `enrichment`, `partner_request`, `internal_telemetry`, `human_research`, `technical_collection`), **Instructions**, **Success criteria**, the **Response owner** and **Due**.
3. Select **Create task**.

## Task sources

1. In the task, select **Add source** and choose the **Source kind**: `feed`, `taxii_collection`, `import`, `enricher`, `query`, `partner`, `product_bridge` or `manual`. For a feed, pick it in **Select feed**, for example Feodo Tracker botnet C2s (abuse.ch).
2. Choose the role: `primary`, `supporting` or `validation`.
3. Use **Task collection source** to task a candidate, **Decline collection source** to decline it, or **Mark collection source unavailable** when it cannot collect.

## Move a task through its lifecycle

Task states are `draft`, `approved`, `queued`, `in_progress`, `blocked`, `satisfied` and `cancelled`. The task actions approve, queue, start, block (with a **Blockage reason**), resume, satisfy, cancel and reopen it. **Retask** creates follow-up collection work from a failed or insufficient task. A failed collection task appears in the Work Queue under **Collection failures**.

## Troubleshooting

| Code | Cause and fix |
| --- | --- |
| `COLLECTION_TASK_ACTION_INVALID` | The action does not apply to the task state. |
| `VERSION_CONFLICT` | The task changed since you loaded it. Reload and repeat. |

## Related

* [Define an intelligence requirement](requirements.md)
* [Add a source](add-a-source.md)
* [Resolve work in the Work Queue](../overview/work-queue.md)
