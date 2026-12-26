---
description: "Write an intelligence requirement with its consumers and essential elements, activate it, match evidence to it, answer it and follow its warnings."
tags: [Forecast, Requirements]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Define an intelligence requirement

A requirement states what somebody needs to know, who needs it and what would count as an answer. Requirements steer the sources, the collection tasks, the investigations and the reports, so collection follows a question instead of collecting everything.

| You want to | Read |
| --- | --- |
| See every requirement and where it stands | [Read the requirements](#read-the-requirements) |
| Write a new requirement | [Create a requirement](#create-a-requirement) |
| Start it, match evidence and answer it | [Activate and answer a requirement](#activate-and-answer-a-requirement) |
| Follow early warnings for a requirement | [Follow scenarios and warnings](#follow-scenarios-and-warnings) |

Open **Collection**, then **Requirements**.

## Read the requirements

<figure><picture><source srcset="../.gitbook/assets/forecast-requirements-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-requirements.webp" alt="The Requirements tab with the filters, New requirement and the list of requirements with their priority, owner, state and progress"></picture><figcaption><p>Requirements</p></figcaption></figure>

1. **Requirements**, **Collection plan** and **Warning board** switch between the requirements, the collection behind them and their early warnings. See [Task collection from the collection plan](collection-plan.md).
2. **State**, **Priority**, **Attention** and **Owner** keep some requirements: those **Overdue**, with a **Coverage gap** or **On track**, and yours or other people's.
3. **New requirement** writes a new one. See [Create a requirement](#create-a-requirement).
4. **Requirement** shows each requirement's kind in short form, such as PIR, its title and its statement. Select one to open its workspace.
5. **Answered** counts the essential elements answered out of all of them, and **Collecting** the sources and tasks working on it.

| Kind | Use it for |
| --- | --- |
| **PIR** | A priority intelligence requirement behind a leadership decision |
| **IR** | An intelligence requirement |
| **SIR** | A specific intelligence requirement, one part of a larger one |
| **RFI** | A request for information: one precise question |
| **Research** | Open research without a fixed decision |

| State | Means |
| --- | --- |
| **Draft** | Being written. Nothing is collected for it yet. |
| **Active** | Steering collection and matching evidence. |
| **Paused** | On hold. |
| **Answered** | Answered, and the answer was validated. |
| **Retired** | Closed for good. |

## Create a requirement

<figure><picture><source srcset="../.gitbook/assets/forecast-requirement-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-requirement-new.webp" alt="The New requirement draft sheet with the title, kind, priority, statement, decision context, cadence, handling and due date"></picture><figcaption><p>New requirement draft</p></figcaption></figure>

Select **New requirement**.

1. **Title.** The question in a few words.
2. **Kind** and **Priority.** What kind of requirement it is, and how urgent: **Low**, **Medium**, **High** or **Critical**.
3. **Requirement statement.** The precise question this requirement must answer.
4. **Decision context.** The decision it supports, when, and what is at stake.
5. **Cadence.** How often it is answered: in real time, daily, weekly, monthly or on demand.
6. **Handling.** Its marking. Only people cleared for it see it.
7. **Due.** When the answer is needed.
8. **Create draft** keeps it as a draft.

<figure><picture><source srcset="../.gitbook/assets/forecast-requirement-elements-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-requirement-elements.webp" alt="The lower part of the sheet with a consumer, an essential element and the matching scope"></picture><figcaption><p>Consumers, elements and scope</p></figcaption></figure>

1. **Consumers.** Who the answer is for, by kind and name, and what they will do with it. **Add consumer** adds one.
2. **Essential elements.** The specific questions that make the requirement answered, each with the condition an answer must meet and how fresh it must be, in hours. **Add EEI** adds one.
3. **Matching scope.** Which intelligence can answer it: kinds of record, records you pick, ATT&CK techniques, a search, words to include or exclude, places and sectors.

A requirement needs at least one consumer, one essential element and a matching scope before it can be activated.

## Activate and answer a requirement

Open a requirement from the list. Its workspace has these sections: **Direction**, **Essential elements**, **Collection**, **Matched evidence**, **Scenarios**, **Answers** and **Coverage and outcomes**.

1. Select **Activate** and give a reason. When something is missing, the workspace names it.
2. In **Matched evidence**, select **Run match**. Forecast proposes the intelligence that fits the scope, the best 100 at a time; accept or reject each proposal, and run the match again for the next ones.
3. In **Answers**, write an answer for the whole requirement or for one essential element, cite the evidence you accepted, and submit it for review.
4. A reviewer validates the answer or returns it with a reason. When every element is answered and validated, the requirement reads **Answered**.
5. Ask the consumers how useful the answer was, and record what they say about its usefulness, its timeliness and the decision it informed.

**Coverage and outcomes** shows how many elements are covered, how fresh the matches are, how many sources contributed, and what is still open. From the workspace you also create a child RFI, an investigation that answers the requirement, or a collection task, and link the report or package that answered it. **Pause**, **Resume**, **Reopen** and **Retire** each ask for a reason, and every change adds a version to the **Version ledger**.

To route a source's records to a requirement, choose the requirement in the source's routing. See [Operate sources and runs](operate-sources.md).

## Follow scenarios and warnings

In the requirement's **Scenarios** section you record the ways a situation could develop, the signposts that would show which one is happening, and your estimate of how likely each is.

* A **signpost** is something you can observe, with a threshold, an owner and how often it is reviewed. Record observations by hand, or link a watch so matches are recorded by themselves.
* An **estimate** gives a likelihood as a percentage, cites an observation and says why it changed from the one before.

**Warning board** lists the observations that crossed a signpost's threshold, for every requirement you may read. Open one to read its evidence, and acknowledge it with a note and what you will do next. Home shows the three newest open warnings.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read requirements, the collection plan and the warning board | `forecast:read` |
| Create a requirement or a copy of one | `forecast:requirement.create` |
| Edit a draft | `forecast:requirement.edit` |
| Activate, resume and reopen | `forecast:requirement.activate` |
| Pause, and manage its collection tasks | `forecast:requirement.manage` |
| Retire | `forecast:requirement.retire` |
| Run a match and decide matched evidence | `forecast:requirement.match` |
| Submit an answer | `forecast:requirement.answer` |
| Validate or return an answer | `forecast:requirement.review` |

You only see requirements marked at or below your Forecast clearance. See [Assign clearances](../settings/clearances.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Activate** says something is missing | The requirement has no consumer, no essential element or no matching scope. | Edit the draft and add what is named. |
| **No matched evidence** after a match | Nothing Forecast holds fits the scope yet. | Widen the scope, or task a source in the collection plan. |
| Saving says someone else changed the requirement | A colleague saved a newer version while you edited. | Reload the requirement and make your change again. |
| A requirement you expect is missing | It is marked above your clearance. | Ask an administrator about your clearance. |

## Next steps

- [Task collection from the collection plan](collection-plan.md)
- [Run an investigation](../intelligence/investigations.md)
- [Write and release a report](../produce/finished-intelligence.md)
