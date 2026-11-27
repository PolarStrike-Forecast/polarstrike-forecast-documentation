---
description: "Define an intelligence requirement with consumers and essential elements, activate it, match evidence, and submit cited answers."
tags: [Forecast, Requirements, Direction]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Define an intelligence requirement

A requirement states a question that steers collection and analysis, who needs the answer, and what would count as an answer. Requirements drive the collection plan, source routing, investigations and reports. Open **Direct & Collect** > **Requirements**, or press `g` then `r`.

## Before you begin

* A role with `forecast:read` to read and `forecast:manage` to create and change requirements. See [Permissions](../reference/permissions.md).
* `forecast:review` to validate or return submitted answers.
* A Forecast clearance at or above the requirement marking. See [Assign clearances](../settings/clearances.md).
* An [organizational context](../settings/organizational-context.md), so matched evidence is ranked by relevance.

## Requirement kinds and lifecycle

| Kind | Use |
| --- | --- |
| PIR | Priority intelligence requirement for a leadership decision |
| IR | Intelligence requirement |
| SIR | Specific intelligence requirement |
| RFI | Request for information: one precise question |
| Research | Open research |

| State | Meaning |
| --- | --- |
| **Draft** | Being defined |
| **Active** | Steering collection and matching evidence |
| **Paused** | On hold |
| **Answered** | Answered and validated |
| **Retired** | Closed. Nothing transitions out of retired |

## Create a requirement

1. Select **New draft** (or press `c` then `r`).
2. Choose the **Kind**, then enter the **Title**, **Requirement statement** and **Decision context**.
3. Set **Priority** (low, medium, high, critical), **Cadence** (`realtime`, `daily`, `weekly`, `monthly`, `on_demand`), **Handling** (marking) and **Due time**.
4. **Add consumer**: **Consumer kind** (`user`, `group`, `audience`, `organization`, `external`), **Consumer name**, **Expected use** and delivery preference (`workspace`, `email_brief`, `report`, `package`, `meeting`).
5. **Add EEI**: each essential element has a question, an **Answer condition**, a priority and **Freshness hours**.
6. Define the **Matching scope**: **Include terms**, **Exclude terms**, **Search expression**, **Entity types**, **ATT&CK techniques**, **Sectors** and **Geographies**.
7. Save the draft.

{% code title="Example requirement" %}
```yaml
kind: pir
title: Which botnet C2 servers are active against our sector this quarter?
decision_context: Decides which C2 addresses to push to blocking controls
cadence: weekly
marking: amber
essential_elements:
  - question: Which Feodo Tracker C2 addresses are live?
    answer_condition: A dated list of live C2 addresses with their malware family
    freshness_hours: 72
scope:
  include_terms: [botnet, c2, emotet, qakbot]
```
{% endcode %}

## Activate and match evidence

1. Select **Activate** and give a reason. A draft must be ready: the readiness check names any blocker.
2. In **Matched evidence**, select **Run match**. Forecast proposes canonical intelligence that matches the scope. Accept or reject each proposal (**Accept evidence**, **Reject proposal**).
3. **Coverage and outcomes** shows **EEIs covered**, **Fresh matches**, **Distinct sources**, **Open contradictions** and **Open coverage gaps**.

Sources can route accepted records into the requirement: set **Intelligence requirements** in the source **Routing** section. See [Operate sources and runs](operate-sources.md).

## Answer the requirement

1. Select **Submit answer**. Choose the answer target (the whole requirement or one essential element), write the answer and cite accepted evidence.
2. Select **Submit for review**.
3. A reviewer selects **Review** and chooses **Validate** or **Return** with a reason.
4. Select **Request feedback** to ask consumers how useful the answer was, and **Record feedback** to log their response (**Usefulness**, **Timeliness**, **Decision impact**).

## Scenarios and warnings

Open a draft or active requirement and select **Scenarios**. Choose **Create scenario** to record assumptions, alternative pathways, a horizon, decision implications and what would disconfirm the scenario. Select **Compare scenario** on two records to read their assumptions, signposts, evidence, decisions and current estimates side by side.

Choose **Add signpost** to define an observable, source plan, threshold, owner, review cadence and decision lead time. Select a pathway or leave the indicator attached to the whole requirement. For a manual signpost, use **Record observation** to enter the measured value, observation time and evidence reference. A linked entity watch records new matches automatically. Its signpost and observations are visible only to its owner within their current clearance.

Choose **Record estimate** and cite a recorded manual observation. Enter likelihood as a percentage and state confidence in the evidence separately. A new estimate retains its predecessor and requires an explanation of the change.

The **Warning board** tab under **Requirements** lists observations that meet a signpost's threshold. Filter by status, relevance, lead time, source reliability or readiness. Open the requirement to inspect the original evidence. The signpost owner or a Forecast manager with access can acknowledge a warning from the board or home with a note and intended follow-up. Forecast home shows the three most recent open warnings visible to you.

## Derive work

| Action | Result |
| --- | --- |
| **Create RFI** | A child RFI draft with the lineage to this requirement |
| **Create investigation** | An investigation draft that answers this requirement |
| **New task** | A collection task. See [Task collection from the collection plan](collection-plan.md) |
| **Link deliverable** | Links a report or package that answers the requirement |

Pause, resume, retire and reopen from the requirement header. Every change records a reason and a new version in the **Version ledger**.

## Troubleshooting

| Code | Cause and fix |
| --- | --- |
| `REQUIREMENT_KIND_INVALID`, `REQUIREMENT_CADENCE_INVALID` | Use a listed kind or cadence. |
| `REQUIREMENT_CONSUMER_INVALID` | Check the consumer kind and delivery preference; names are at most 160 characters. |
| `REQUIREMENT_LIFECYCLE_STATE_INVALID` | The transition does not apply, for example pausing a draft or retiring twice. |
| `RFI_QUESTION_REQUIRED` | Enter the RFI question. |
| `VERSION_CONFLICT` | Someone changed the requirement. Reload and repeat. |

## Related

* [Task collection from the collection plan](collection-plan.md)
* [Run an investigation](../intelligence/investigations.md)
* [Write and release a report](../produce/finished-intelligence.md)
