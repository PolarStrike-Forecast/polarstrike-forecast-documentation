---
description: "Read the collection behind every active requirement, find gaps and blocked work, and create and task collection work."
tags: [Forecast, Collection plan, Requirements]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Task collection from the collection plan

The collection plan shows, for every requirement being worked on, whether something is collecting for it: which tasks are open, which sources are tasked, and where collection is blocked, late or missing. Use it to find the requirements nobody is collecting for.

| You want to | Read |
| --- | --- |
| See where collection is missing or late | [Read the plan](#read-the-plan) |
| Ask for collection on one question | [Create a collection task](#create-a-collection-task) |
| Choose which sources collect for a task | [Task sources](#task-sources) |

Open **Collection**, then **Requirements**, and choose **Collection plan**.

## Read the plan

<figure><picture><source srcset="../.gitbook/assets/forecast-collection-plan-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-collection-plan.webp" alt="The Collection plan tab with the filters and each requirement with its open tasks, sources and collection posture"></picture><figcaption><p>Collection plan</p></figcaption></figure>

1. **Lifecycle**, **Priority** and **Collection posture** keep some requirements, and **Search directed collection** finds one by its title. The plan lists active, paused and answered requirements only.
2. **Manage requirements** opens the list of requirements.
3. **Requirement** shows each requirement's title, its statement, its kind and priority, and how many essential elements it has. Select one to open its workspace.
4. **Open tasks** and **Sources** count its open collection tasks, the blocked and late ones among them, and the sources tasked for them.
5. **Collection posture** says where collection stands. The list is sorted by it, the worst first.

| Posture | Means |
| --- | --- |
| **Blocked** | A collection task is blocked. |
| **Overdue** | A task passed its due time. |
| **Collection gap** | No collection task is open. |
| **Sources pending** | Tasks are open but no source is tasked yet. |
| **Tasked** | Every open task has a tasked source. |

**Direction due** says when the requirement must be answered. With no active requirement the plan says **No directed collection work**; activate a requirement first. See [Define an intelligence requirement](requirements.md).

## Create a collection task

Open the requirement, go to **Collection** and select **New task**.

1. **Task title**, and the **Essential element** it serves, or **Requirement level** for the whole requirement.
2. **Objective**, **Success criteria** and **Collection instructions**: what evidence is missing and when the task is done.
3. **Method**, **Priority**, **Cadence** and **Due**: how it is collected and by when.
4. **Initial collection source**: a first candidate source, its **Role** and why you chose it.
5. Select **Create task**.

A task moves from draft through approved, queued and in progress to satisfied, or it is blocked with a reason or cancelled. **Retask** creates follow-up work from a task that failed or found too little. A task that failed stands under **Needs you** on Home.

## Task sources

1. In the task, select **Add source**, choose the **Source kind**, the **Role** and give a **Rationale**, then select **Add candidate**.
2. Decide each candidate: **Task collection source** to put it to work, **Decline collection source** to leave it out, or **Mark collection source unavailable** when it cannot collect.
3. Record each collection run on the task with the **Items returned**, so the plan shows what the source brought.

A candidate stays a proposal until someone tasks it. Every decision asks for a reason and is kept.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read the collection plan | `forecast:read` |
| Create and change collection tasks, and task sources | `forecast:requirement.manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No directed collection work** | No requirement is active, paused or answered. | Activate a requirement. See [Define an intelligence requirement](requirements.md). |
| **New task** is missing in a requirement | The requirement is a draft, paused or retired. | Activate or resume it first. |
| A task action is refused | The task is not in a state that allows it, for example queueing a task that was not approved. | Approve the task, then try again. |
| Saving says the task changed | A colleague saved a newer version. | Reload the requirement and make your change again. |

## Next steps

- [Define an intelligence requirement](requirements.md)
- [Add a source](add-a-source.md)
- [Operate sources and runs](operate-sources.md)
