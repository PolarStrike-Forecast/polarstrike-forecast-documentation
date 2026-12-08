---
description: "Open an investigation, set its direction, test hypotheses against evidence, have findings reviewed by someone else and conclude it."
tags: [Forecast, Investigations, Analysis]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Run an investigation

An investigation takes one question from its direction to findings backed by evidence. It holds the question, the people working on it, their notes, hypotheses, evidence, findings, tasks and comments, and a record of every decision. Use it when a question needs more than a search: several analysts, several sources and a reviewed answer.

| You want to | Read |
| --- | --- |
| See the investigations and their progress | [Read the investigations](#read-the-investigations) |
| Start a new one | [Create an investigation](#create-an-investigation) |
| Work the analysis | [Work the analysis](#work-the-analysis) |
| Have findings reviewed and conclude | [Review findings and conclude](#review-findings-and-conclude) |

Open **Analysis**, then **Investigations**.

## Read the investigations

<figure><picture><source srcset="../.gitbook/assets/forecast-investigations-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-investigations.webp" alt="The Investigations page with the filters, New investigation and each investigation with its priority, lead, state, evidence, findings and open tasks"></picture><figcaption><p>Investigations</p></figcaption></figure>

1. **Whose**, **State** and **Priority** keep some investigations: yours, those with **Findings for review**, those in one state or of one priority. **Search investigations** finds one by its title.
2. **New investigation** starts one. See [Create an investigation](#create-an-investigation).
3. **Investigation** shows each one's marking, its title and objective, and the requirement it answers. **Directed** marks an investigation that serves a requirement. Select one to open its workspace.

In each row, **Findings** counts the accepted findings and how many wait for review, and **Open tasks** counts the analysis tasks still open and the blocked ones.

| State | Means |
| --- | --- |
| **Draft** | Being defined. |
| **Active** | Analysis in progress. |
| **Paused** | Work on hold. |
| **Concluded** | Its accepted findings are recorded. It can be reopened. |
| **Archived** | Closed after it was concluded. |

## Create an investigation

<figure><picture><source srcset="../.gitbook/assets/forecast-investigation-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-investigation-new.webp" alt="The New investigation sheet with the title, the analytic objective, the working summary, the handling, the priority, the due time and the primary requirement"></picture><figcaption><p>New investigation</p></figcaption></figure>

Select **New investigation**.

1. **Title.** The question in a few words.
2. **Analytic objective.** What the investigation must find out, and where it stops.
3. **Working summary.** Optional. What is known so far.
4. **Handling** is its marking: only people cleared for it see the investigation. Beside it, **Priority** is **Critical**, **High**, **Medium** or **Low**, and **Due time** says when the answer is needed.
5. **Primary requirement.** Optional. The requirement the investigation answers, so its findings count for that requirement. Search the list and select one.

Below them, **Lead analyst** says who owns the investigation.

**Create draft** keeps it as a draft. A requirement can also start an investigation from its own workspace, and the link between them is kept.

## Work the analysis

Open the investigation. Its workspace has these sections, listed at its side: **Direction**, **Analyst notebook**, **Research canvas**, **Hypotheses**, **Evidence**, **Attachments**, **Structured analysis**, **Findings**, **Analysis tasks**, **Review comments** and **Activity and lineage**.

| Section | What you do there |
| --- | --- |
| **Direction** | Read the objective, the handling, the priority, the owner and the **Collaborators**. **Add collaborator** brings someone in as lead, analyst, reviewer or observer. **Activate** starts the work once it has an owner and its scope is written. |
| **Analyst notebook** | Write the scope, the timeline, the analysis, the assessment, the gaps and the next steps. **Add section** adds one. |
| **Research canvas** | **Add event** builds the chronology. **Expand one hop** grows the graph around a record, and **Save canvas snapshot** keeps the graph as it is now. |
| **Hypotheses** | State what might explain the facts, with its rationale and how sure you are. Mark each one supported, refuted, inconclusive or retired. |
| **Evidence** | **Add evidence** cites a source record, a claim, a version of a record, a report, a requirement answer or an outside reference, and says whether it supports, contradicts, gives context or shows a gap. |
| **Attachments** | **Attach file** adds a file. It waits in quarantine until a reviewer releases it. |
| **Structured analysis** | **Add assumption** lists a key assumption, **Add gap** a collection gap. |
| **Analysis tasks** | Hand out work, and mark it blocked, completed or cancelled. |
| **Review comments** | **Add comment** on the investigation or any part of it. |

You can also send records to an investigation from elsewhere: **Add to investigation** in Discover and in a bulk action on **Indicators**. See [Search intelligence in Discover](search.md) and [Run bulk actions and exports](../overview/jobs.md).

## Review findings and conclude

1. In **Findings**, select **Draft finding**: a title, the hypothesis it answers, your judgment, how sure you are, its caveats and implications, and the evidence behind it. A finding needs at least one piece of evidence.
2. Select **Submit for review**.
3. Someone else selects **Review finding** and accepts it, or rejects it with a reason. The author of a finding cannot accept it.
4. When the open tasks, hypotheses and comments are closed and at least one finding is accepted, select **Conclude**. The workspace lists what is still missing.
5. Write a report from the accepted findings: the report takes their sections and citations. See [Write and release a report](../produce/finished-intelligence.md).

**Pause** and **Resume** hold and restart the work. **Reopen** brings a concluded investigation back to active, and **Archive** closes it for good. Every change adds to the record of decisions.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read investigations | `forecast:read` |
| Create an investigation | `forecast:investigation.create` |
| Change its direction, notebook, evidence and tasks | `forecast:investigation.edit` |
| Activate, pause and resume | `forecast:investigation.manage` |
| Write hypotheses, findings and structured analysis | `forecast:investigation.analyze` |
| Review findings and attachments | `forecast:investigation.review` |
| Conclude and archive | `forecast:investigation.close` |
| Reopen | `forecast:investigation.reopen` |

You also need a clearance at or above the investigation's marking. See [Assign clearances](../settings/clearances.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Activate** or **Conclude** cannot be selected | Something the step needs is missing. | Point at the button, or read the list the workspace shows, and complete what it names. |
| You cannot accept a finding | You wrote it. | Ask another analyst to review it. |
| A finding cannot be submitted | It cites no evidence. | Add at least one piece of evidence. |
| An attachment does not open | It waits in quarantine. | Ask a reviewer to release it. |
| Your change is refused because the investigation changed | Someone changed it after you opened it. | Reload the page and make your change again. |

## Next steps

- [Write and release a report](../produce/finished-intelligence.md)
- [Define an intelligence requirement](../collect/requirements.md)
- [Review an intelligence profile](intelligence-profile.md)
