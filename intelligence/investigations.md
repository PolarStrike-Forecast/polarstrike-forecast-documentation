---
description: "Create an investigation, define its scope, test hypotheses against evidence, get findings independently reviewed and conclude."
tags: [Forecast, Investigations, Analysis]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Run an investigation

An investigation directs analytical work from a bounded question to evidence-backed findings. It holds a versioned direction, collaborators, notebook sections, hypotheses, immutable evidence, findings, tasks, comments, a timeline, graph snapshots and an append-only decision ledger. Open **Intelligence** > **Investigations**, or press `g` then `i`.

## Before you begin

* A role with `forecast:read` to read and `forecast:manage` to create and change investigations. See [Permissions](../reference/permissions.md).
* `forecast:review` to review attachments; `forecast:share` to export a snapshot.
* A Forecast clearance at or above the investigation marking. See [Assign clearances](../settings/clearances.md).
* A second analyst to review your findings. Authors cannot accept their own findings.
* Optional: an active requirement to answer. See [Define an intelligence requirement](../collect/requirements.md).

## Lifecycle

| State | Meaning |
| --- | --- |
| **Draft** | Being defined |
| **Active** | Analysis in progress |
| **Paused** | Work on hold |
| **Concluded** | Accepted findings recorded. Can be reopened |
| **Archived** | Closed after conclusion |

The **Lifecycle readiness** panel lists the server-enforced controls for the next transition. Activation needs an owner and a non-empty scope section. Conclusion also needs at least one independently accepted finding, no unresolved findings, and no open hypotheses, tasks or review comments.

## Create and activate

1. Select **New draft** (or press `c` then `i`).
2. Enter the **Title**, **Analytic objective**, **Working summary**, **Handling** (marking), **Priority** (**Critical**, **High**, **Medium**, **Low**), **Due time**, an optional **Primary requirement** and the **Lead analyst**.
3. In **Analyst notebook**, add a section of kind `scope` and describe what the investigation covers. Other section kinds are `timeline`, `analysis`, `assessment`, `gaps`, `next_steps` and `custom`.
4. Select **Activate**.

A requirement can also create an investigation: in the requirement workspace select **Create investigation**. The lineage to the requirement is kept.

## Work the analysis

| Section | Action |
| --- | --- |
| **Collaborators** | **Add collaborator** with role `lead`, `analyst`, `reviewer` or `observer`. The owner is always the active lead |
| **Hypotheses** | **Add hypothesis** with a statement, rationale and confidence. States: `open`, `supported`, `refuted`, `inconclusive`, `retired` |
| **Evidence** | **Add evidence** citing a source record, assertion, entity version, report version, requirement answer version, or an external reference. Each item has a contribution: `supports`, `contradicts`, `context` or `gap` |
| **Attachments** | **Attach file**, then **Upload to quarantine**. A reviewer releases or rejects it. Up to 100 files of at most 25 MB each, of types such as PDF, CSV, JSON, STIX, PCAP and Office documents |
| **Structured analysis** | **Add assumption** (key assumptions) and **Add gap** (collection gaps) |
| **Research canvas** | **Add event** to the chronology and **Preserve graph** to save an immutable graph snapshot |
| **Analysis tasks** | **Add task**. Task states: `in_progress`, `blocked`, `completed`, `cancelled` |
| **Review comments** | **Add comment** on the investigation or any part of it |

In **Direction**, select **Find evidence in Explore**. Search, select the records to cite, then choose **Cite selected evidence**. The sheet opens with this investigation selected. You can also add indicators in bulk from the catalog with **Add to investigation**. See [Run bulk actions and exports](../overview/jobs.md).

## Draft and review findings

1. In **Findings**, draft an analytical finding: **Finding title**, **Related hypothesis**, **Analytical judgment**, **Confidence** (0 to 100), **Caveats**, **Implications**, and the evidence with its contribution and rationale. A finding needs at least one evidence item.
2. Select **Submit for review**.
3. Another analyst selects **Review finding** and chooses **Accept** or **Reject** with a reason. A rejected finding returns for revision.

## Conclude and report

1. Close open tasks, hypotheses and comments until **Lifecycle readiness** shows "All required controls are satisfied."
2. Select **Conclude**.
3. Select **Create report**, choose the accepted findings, and select **Create report draft**. The report gets structured sections and citations from the findings. See [Write and release a report](../produce/finished-intelligence.md).

**Export snapshot** downloads the investigation (needs `forecast:share`). **Reopen** returns a concluded investigation to active without discarding its decision ledger. **Archive** closes it.

## Troubleshooting

| Code | Cause and fix |
| --- | --- |
| `INVESTIGATION_READINESS_BLOCKED` | A readiness control is unmet. The panel names it, for example **Define a non-empty scope section** or **Accept at least one independently reviewed finding**. |
| `INVESTIGATION_INDEPENDENT_REVIEW_REQUIRED` | You tried to accept your own finding. Ask another analyst. |
| `INVESTIGATION_FINDING_EVIDENCE_INVALID` | Add at least one evidence item to the finding. |
| `INVESTIGATION_WORKFLOW_STATE_INVALID` | The action does not apply to the current state, for example pausing a paused investigation. |
| `VERSION_CONFLICT` | Someone changed the investigation. Reload and repeat. |

## Related

* [Define an intelligence requirement](../collect/requirements.md)
* [Write and release a report](../produce/finished-intelligence.md)
* [Review an intelligence profile](intelligence-profile.md)
