---
description: "Resolve quarantined records, conflicts, identity reviews, approvals, requests and failures from the Forecast Work Queue."
tags: [Forecast, Work Queue, Triage]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Resolve work in the Work Queue

The Work Queue collects the intelligence decisions that block trusted analysis and delivery. Each item names what to decide and opens the place where you decide it. Open it from **Overview** > **Work Queue**, or press `g` then `q`.

## Before you begin

* A role with `forecast:intelligence.read`, which opens the queue. See [Permissions](../reference/permissions.md).
* A Forecast clearance. See [Assign clearances](../settings/clearances.md).
* The permission for each kind of decision, listed in [Permissions for each queue](#permissions-for-each-queue).
* At least one active source, so collection produces work. See [Add a source](../collect/add-a-source.md).

## Read the queue

Each queue tab shows its count. When work is blocking a decision or awaiting assignment, select the blocking or unassigned count to open the matching tasks. If the selected view has no results, **Show all work** clears its filters.

The tabs switch the work list:

| Tab | Task kinds |
| --- | --- |
| **All work** | Every kind you may work |
| **Assigned to me** | Open tasks assigned to you |
| **Deferred** | Tasks you may see that are waiting to resume |
| **Reviews** | Report review |
| **Approvals** | Publication approval, policy approval, automation proposal |
| **Conflicts** | Conflict |
| **Identity** | Identity |
| **Duplicates** | Possible duplicates |
| **Quarantine** | Quarantined record |
| **Expiring** | Expiring intelligence |
| **Requests** | Request for information, feedback request, mention |
| **Collection failures** | Collection failure |
| **Delivery failures** | Delivery failure |

<figure><picture><source srcset="../.gitbook/assets/forecast-work-queue-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-work-queue.png" alt="The All work tab and its queue of items"></picture><figcaption><p>Choose an item in All work to review its next action.</p></figcaption></figure>

A tab you cannot work is disabled, and its tooltip says why, for example "Requires permission to inspect intelligence sources." Filter by **Priority**, **Status** and **Assignment**. A **Blocking** badge marks items that stop downstream work.

Choose **Filter and organize** to combine conditions across fields. **All conditions** requires every condition in a group. **Any condition** requires at least one. Use **Add group** to nest conditions or **Exclude this group** to invert a match. Choose a group field, a primary sort and an optional secondary sort, then select **Apply**. The group selector shows up to 50 groups ordered by size. **All groups** includes the full result set. **Saved views** restores these settings.

## Decide an item

Open a work item to reach its decision.

| Kind | Action | Where it happens |
| --- | --- | --- |
| Quarantined record | **Release** or **Reject** | In the queue. Enter a **Decision rationale** of 8 to 2,000 characters, then **Release record** or **Reject record** |
| Identity | **Resolve identity** (or **Review identity** without `forecast:intelligence.resolve`) | In the queue. See [Resolve identities and conflicts](../intelligence/identity-and-conflicts.md) |
| Automation proposal | **Accept** or **Reject** | In the queue |
| Mention | **Read note**, then **Acknowledge** | The investigation review section |
| Report review | **Open review** | The report workspace |
| Publication approval | **Decide release** | The intelligence profile |
| Policy approval | **Review policy** | **Settings** > **Policy** |
| Expiring intelligence | **Review expiring** | The indicator catalog filtered to expiring indicators |
| Possible duplicates | **Compare and merge** | The intelligence profile |
| Request for information | **Direct request** | The requirement workspace |
| Feedback request | **Give feedback** | The requirement workspace |
| Collection failure | **Open run** or **Open collection** | The source run or the requirement collection section |
| Delivery failure | **Open delivery** | The delivery receipt |
| Conflict | **Open profile** | The intelligence profile |

A released record is admitted to the intelligence pipeline. A rejected record stays preserved as evidence but contributes no active intelligence. Both decisions are recorded with your identity.

Choose **Use in workflow** on a row, in its inspector, or after selecting several rows. You can start or update an investigation, link a requirement, cite evidence in a report, create a watch, or record a sighting. The menu shows which actions your selected records and permissions allow. The action sheet resolves the records and checks the destination's marking before you confirm.

## Decide many items at once

Bulk decisions apply to conflicts and quarantined records only.

1. Select rows, then select **Bulk decision**, or select **Decide all matching** to act on every item that matches the tab and search.
2. Choose the action: **Release quarantined source records**, **Reject quarantined source records**, **Accept conflicts as ambiguity** or **Dismiss conflicts**. Enter the reason.
3. Select **Preview changes**, review the eligible and refused counts, then select **Run on N records**.

The decision runs as a job you follow in **Jobs**. One bulk command touches at most 1,000 records. See [Run bulk actions and exports](jobs.md).

## Permissions for each queue

| Work | Permission |
| --- | --- |
| Read the queue | `forecast:intelligence.read` |
| Release or reject quarantined records | `forecast:source.quarantine` |
| Accept ambiguity, dismiss or resolve conflicts, resolve identities | `forecast:intelligence.resolve` |
| Publication approvals | `forecast:intelligence.publish` |
| Policy approvals | `forecast:settings.approve` |
| Automation proposals | `forecast:publish` |
| Collection failures | `forecast:source.read` |
| Delivery failures | `forecast:jobs.read` |
| Export queue items | `forecast:share` |

Requesting a kind your role cannot work is refused with `QUEUE_KIND_FORBIDDEN`.

## Troubleshooting

| Message or code | Cause and fix |
| --- | --- |
| **This queue is not available to you** | Your role holds none of the permissions the tab needs. Ask an administrator for the permission in the table above. |
| `SOURCE_RECORD_NOT_QUARANTINED` | Another analyst already decided the record. Refresh the queue. |
| `CONFLICT_NOT_OPEN` | The conflict was resolved since you loaded the page. |
| **Bulk decisions apply to conflicts and quarantined source records.** | Your selection contains other kinds. Select only conflicts or only quarantined records. |

## Related

* [Run bulk actions and exports](jobs.md)
* [Resolve identities and conflicts](../intelligence/identity-and-conflicts.md)
* [Operate sources and runs](../collect/operate-sources.md)
