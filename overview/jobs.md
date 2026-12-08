---
description: "Preview and run a bulk action on many records, export intelligence to a file, and follow each job to its result."
tags: [Forecast, Jobs, Export, Bulk actions]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Run bulk actions and exports

A bulk action or an export runs as a job in the background. Before it runs you see exactly which records it touches; each record then goes through the same checks as the single action, and the job keeps a result for every record.

| You want to | Read |
| --- | --- |
| Publish, revoke, tag or decide many records at once | [Run a bulk action](#run-a-bulk-action) |
| Save intelligence to a file | [Export intelligence](#export-intelligence) |
| See what is running and what finished | [Follow your jobs](#follow-your-jobs) |
| Read a job's result, download its file, retry or cancel it | [Open a job](#open-a-job) |

## Run a bulk action

<figure><picture><source srcset="../.gitbook/assets/forecast-bulk-action-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-bulk-action.webp" alt="The Bulk action sheet with the action to run and Preview changes"></picture><figcaption><p>Bulk action</p></figcaption></figure>

On **Indicators**, filter the list or tick the records, then select **Bulk action**. The decisions waiting on **Sources**, **Held for review** and the conflicts in your decisions offer the same sheet.

1. **Action.** What to do to every record. An action your role does not allow reads **(not permitted)**.
2. **Preview changes** shows how many records will change, how many are refused and why, and the first records that will change. Nothing changes yet.

After the preview the button reads **Run on** and the number of records. Select it to start the job; Forecast opens it so you can follow it.

| Action | Works on | Needs |
| --- | --- | --- |
| **Publish (approve staged indicators)** | Staged indicators | `forecast:publish` |
| **Revoke** | Published indicators | `forecast:intelligence.revoke` |
| **Expire now** | Indicators still valid | `forecast:manage` |
| **Add tags** | Indicators. Existing tags are kept. | `forecast:manage` |
| **Add to investigation** | Indicators, added as evidence with a relevance | `forecast:manage` |
| **Release quarantined source records** | Records a source's rules held back | `forecast:source.quarantine` |
| **Reject quarantined source records** | Records a source's rules held back | `forecast:source.quarantine` |
| **Accept conflicts as ambiguity** | Conflicts between sources | `forecast:intelligence.resolve` |
| **Dismiss conflicts** | Conflicts between sources | `forecast:intelligence.resolve` |

Decisions on held records and conflicts need a **Reason**. A preview stays valid for 15 minutes; if the records changed in the meantime, preview again.

## Export intelligence

<figure><picture><source srcset="../.gitbook/assets/forecast-export-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-export.webp" alt="The Export sheet with the file format and Preview export"></picture><figcaption><p>Export</p></figcaption></figure>

Select **Export** on **Indicators** or on a page of the threat landscape, or **Export selection** after ticking rows.

1. **Format.** **CSV**, **JSON** or **STIX 2.1 bundle**. STIX 2.1 is offered for indicators and intelligence records, not for decisions.
2. **Preview export** shows how many records your clearance includes, the fields, the markings and how long the file is kept.

After the preview the button reads **Export** and the number of records. Records above your clearance are never included. One export holds up to 10,000 records, and its file can be downloaded for seven days, only by the person who asked for it.

## Follow your jobs

<figure><picture><source srcset="../.gitbook/assets/forecast-jobs-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-jobs.webp" alt="The Jobs page with the filters and the list of jobs with their state, progress, outcome and requester"></picture><figcaption><p>Jobs</p></figcaption></figure>

Open **Settings**, then **Jobs**.

1. **Job kind**, **Job state** and **Requester** keep some jobs: indicator bulk actions, decisions, exports or enrichment, in one state, yours or other analysts'.
2. **Tag indicators** is one of the jobs, with its kind below it: here an indicator bulk action. Select a job to open it.
3. **Progress** shows the records done, as a bar of succeeded, skipped and failed records.
4. **Outcome.** How many records succeeded, failed or were skipped, or for an export how many records the file holds.

| State | Means |
| --- | --- |
| **Queued** | Waiting to start. |
| **Running** | Working through the records. |
| **Retrying** | A passing failure is being tried again. |
| **Cancelling** | You asked to stop. The record in progress finishes first. |
| **Succeeded** | Every record succeeded. |
| **Partially succeeded** | Some records failed or were skipped. |
| **Failed** | The job stopped. |
| **Cancelled** | The records not started yet were left alone. |

Without `forecast:jobs.read` the list shows only your own jobs.

## Open a job

<figure><picture><source srcset="../.gitbook/assets/forecast-job-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-job.webp" alt="A finished export job with Download file, its progress and its file"></picture><figcaption><p>A job</p></figcaption></figure>

1. **Download file** saves the file of an export.
2. **Progress.** What the job has done and what is left.
3. **File** shows the file of an export: its name, how many records it holds, its size and when it expires.

A bulk action job has **Download receipt** instead, which saves the job's record: what was asked, by whom, and the result of every record. It lists its records under **Items**, each with its outcome and, when it did not change, why. **Item outcome** keeps the records of one outcome.

When some records failed, **Retry failed items** runs those that can be retried again, as a new job; only the person who started the job can retry. **Cancel job** stops a job that is still running. Changes already made stay made.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Open **Jobs** and your own jobs | `forecast:read` |
| See other analysts' jobs | `forecast:jobs.read` |
| Run a bulk action | The permission of the action, in the table above |
| Export and download an export file | `forecast:share` |
| Cancel someone else's job | `forecast:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Nothing to run** after the preview | None of the records can take the action, for example publishing indicators that are already published. | Change the selection or the action. |
| Running says the preview is out of date | The preview is older than 15 minutes, or the records changed. | Select **Preview changes** again. |
| **Some records did not change** | Some records failed or were skipped. | Read the reason on each row of **Items**, then **Retry failed items**. |
| **Download file** is unavailable | The file expired after seven days, you did not ask for it, or your clearance no longer covers it. | Point at the button to read why. Run the export again. |
| The selection is refused as too large | A bulk action takes up to 1,000 records, an export up to 10,000. | Narrow the filters and run it in parts. |

## Next steps

- [Work with indicators](../intelligence/catalog.md)
- [Operate sources and runs](../collect/operate-sources.md)
- [Limits](../reference/limits.md)
