---
description: "Preview and run bulk actions over indicators and queue items, export intelligence, and follow each job to its receipt."
tags: [Forecast, Jobs, Export, Bulk actions]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Run bulk actions and exports

Bulk actions and exports run as durable jobs. Each job previews exactly which records it will touch, runs every record through the same checks as the single action, and keeps a receipt. Follow jobs in **Overview** > **Jobs**, or select **Open job monitor** in the Forecast header.

## Before you begin

* A role with `forecast:read` to open **Jobs**. Seeing other analysts' jobs needs `forecast:jobs.read`. See [Permissions](../reference/permissions.md).
* The permission of the single action a bulk command repeats, listed in [Bulk verbs](#bulk-verbs).
* `forecast:share` for exports and for downloading an export file.
* A Forecast clearance. Records above your ceiling are never included. See [Assign clearances](../settings/clearances.md).

## Run a bulk action on indicators

1. Open **Explore** > **Catalog** > **Indicators**.
2. Select indicators, or filter the list and use select all matching.
3. Select **Bulk action** and choose the **Action**.
4. Fill the parameters: **Tags to add** (separate tags with commas; existing tags are kept), or the **Investigation** and relevance for **Add to investigation**.
5. Select **Preview changes**. Nothing changes until you run the job.
6. Review **Selected**, **Refused** and **Preview expires**. Expand **Show refused records** to see why each was refused.
7. Select **Run on N records**.

A preview stays valid for 15 minutes. If the records changed since the preview, running is refused with `JOB_PREVIEW_STALE`; preview again.

### Bulk verbs

| Action | Applies to | Permission |
| --- | --- | --- |
| **Publish (approve staged indicators)** | Staged indicators | `forecast:publish` |
| **Revoke** | Published indicators | `forecast:intelligence.revoke` |
| **Expire now** | Unexpired indicators | `forecast:manage` |
| **Add tags** | Indicators (1 to 20 tags of 1 to 64 characters) | `forecast:manage` |
| **Add to investigation** | Indicators, cited as evidence | `forecast:manage` |
| **Release quarantined source records** | Queue items | `forecast:source.quarantine` |
| **Reject quarantined source records** | Queue items | `forecast:source.quarantine` |
| **Accept conflicts as ambiguity** | Queue items | `forecast:intelligence.resolve` |
| **Dismiss conflicts** | Queue items | `forecast:intelligence.resolve` |

Queue verbs need a reason of 8 to 2,000 characters. An action you cannot run shows "(not permitted)".

## Export intelligence

1. From the indicator catalog, an object catalog or the Work Queue, select **Export** or **Export selection**.
2. Choose the **Format**: **CSV**, **JSON** or **STIX 2.1 bundle**. STIX 2.1 is offered for indicators and intelligence objects only.
3. Select **Preview export**. The preview shows how many records your clearance includes, the fields, the markings, and how long the file is kept.
4. Select **Export N records**.

One export contains at most 10,000 records. The file stays downloadable for 168 hours (7 days) and only to the person who requested it, at a clearance that still covers it.

## Follow a job

The job list shows **Job kind** (**Indicator bulk action**, **Queue bulk decision**, **Export**), **Job state** and **Requester**. Without `forecast:jobs.read` the list shows "Showing your jobs".

| State | Meaning |
| --- | --- |
| **Queued** | Waiting for the dispatcher |
| **Running** | Processing items, 50 per claim |
| **Retrying** | A transient failure is being retried |
| **Cancelling** | Cancellation requested; the item in progress finishes first |
| **Succeeded** | Every item succeeded |
| **Partially succeeded** | Some items failed or were skipped |
| **Failed** | The job failed |
| **Cancelled** | Items not yet started were cancelled |

Open a job to see per-item outcomes (succeeded, failed, skipped with the detail). From the job page:

* **Download file** for an export (needs `forecast:share`).
* **Download receipt** for the job receipt.
* **Retry failed items**, available to the requester when something failed.
* **Cancel job**, available to the requester or a user with `forecast:manage`. Changes already made are not undone.

## Troubleshooting

| Code | Cause and fix |
| --- | --- |
| `BULK_SELECTION_TOO_LARGE` | More than 1,000 records. Narrow the filter. |
| `BULK_NOTHING_ELIGIBLE` | No selected record can take the action, for example publishing indicators that are not staged. |
| `JOB_PREVIEW_STALE`, `JOB_PREVIEW_NOT_FOUND` | The preview expired or the records changed. Preview again. |
| `EXPORT_TOO_LARGE` | More than 10,000 records. Narrow the export. |
| `JOB_ARTIFACT_EXPIRED` | The 7-day download window ended. Run the export again. |
| `JOB_ARTIFACT_REQUESTER_ONLY`, `JOB_ARTIFACT_CLEARANCE_INSUFFICIENT` | Only the requester, at a sufficient clearance, can download the file. |
| `JOB_RETRY_REQUESTER_ONLY`, `JOB_CANCEL_NOT_PERMITTED` | Only the requester can retry; cancel needs the requester or `forecast:manage`. |

## Related

* [Curate indicators and objects](../intelligence/catalog.md)
* [Resolve work in the Work Queue](work-queue.md)
* [Limits](../reference/limits.md)
