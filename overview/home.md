---
description: "Read Forecast Home: how much intelligence there is, what came in, what needs you, the analytics charts and the program measures."
tags: [Forecast, Home]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Read the Home view

Home is where a Forecast day starts. It shows how much intelligence you may read, what came in, what waits for a decision and which sources bring it. Two more tabs hold the analytics charts and the measures of the intelligence program.

| You want to | Read |
| --- | --- |
| See what Forecast knows and what came in | [Read the overview](#read-the-overview) |
| Take the decisions that wait for you | [Act on what needs you](#act-on-what-needs-you) |
| Choose the charts on your Home | [Customize your Home](#customize-your-home) |
| Break the indicators down by type, marking or age | [Read the analytics](#read-the-analytics) |
| Measure the program over time | [Read the program measures](#read-the-program-measures) |

Open **Overview**, then **Home**.

## Read the overview

<figure><picture><source srcset="../.gitbook/assets/forecast-home-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-home.webp" alt="Forecast Home on the Overview tab with the six counts, the Records added per day chart and the Needs you list"></picture><figcaption><p>Home</p></figcaption></figure>

1. **Overview**, **Analytics** and **Program** switch between the three views of Home.
2. **Customize** puts the analytics charts you use most on your own Home. See [Customize your Home](#customize-your-home).
3. **Export** saves Home as a PDF report. A page with tabs becomes one report of every tab.
4. **Threats** and the counts beside it say how many threats, malware and tools, vulnerabilities, techniques, indicators and targets you may read. Select one to open its list.
5. **Newest records** opens the newest records in Discover. The chart beside it, **Records added per day (count)**, shows what came in over the last 30 days, by kind.
6. **Needs you.** Decisions that wait for a person, and anything late or failing. See [Act on what needs you](#act-on-what-needs-you).

The counts include only what your clearance lets you read, so two people can see different numbers. **Updated just now** says when the figures were read; they refresh by themselves.

<figure><picture><source srcset="../.gitbook/assets/forecast-home-lower-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-home-lower.webp" alt="The lower part of Home with Rising this week, Sources and Your work"></picture><figcaption><p>Rising, sources and your work</p></figcaption></figure>

1. **Rising this week.** Records that gained the most connections compared with the week before. Select one to open it.
2. **Sources.** When each source was last read and how many records it brought. **All sources** opens **Sources**.
3. **Your work.** Reports to review, investigation tasks and feedback requests assigned to you, most urgent first. It shows only when something is assigned to you.

## Act on what needs you

**Needs you** lists two kinds of rows:

* **Late or failing**: a source run that failed or finished partly, a delivery that failed, a requirement past its due time, an indicator that expires within seven days. Select the row to open the record it is about.
* **Decisions**: a row with the kind of decision and how long it has waited. Select it to decide in a sheet without leaving Home. Every decision is kept with your name and your reason.

| Decision | What you do |
| --- | --- |
| **Held record** | A source's rules held a record back. Release it so it counts, or reject it. |
| **Conflicting values** | Two sources disagree. Choose the right value, keep both, or dismiss. See [Resolve identities and conflicts](../intelligence/identity-and-conflicts.md). |
| **Which record is it** | A record could belong to more than one known thing. Link it or create a new one. |
| **Possible duplicate** | Two records may describe the same thing. |
| **Report to review** | A report waits for your review. See [Write and release a report](../produce/finished-intelligence.md). |
| **Release to approve** | A release waits for an approval. |
| **Policy to approve** | A change to Forecast settings waits for a second person. See [Change Forecast policy](../settings/policy.md). |
| **Expires soon** | Intelligence whose validity ends soon. |
| **Question to answer** | A request for information waits for an answer. |
| **Feedback asked** | Someone asked how useful an answer was. |
| **Source failed** | A source could not collect. See [Operate sources and runs](../collect/operate-sources.md). |
| **Delivery failed** | A delivery did not arrive. See [Track deliveries and withdraw packages](../produce/deliveries.md). |
| **Automation proposal** | An automation rule asks to publish an indicator. See [Automate indicator curation](../settings/automation-rules.md). |
| **You were mentioned** | Someone mentioned you in an investigation. |

When more than six rows wait, **All** with the number opens every one in a list. When nothing waits, the panel says **Nothing needs a decision**. The decisions a source's rules hold back also stand on **Sources**, **Held for review**. See [Operate sources and runs](../collect/operate-sources.md#decide-held-records).

## Customize your Home

<figure><picture><source srcset="../.gitbook/assets/forecast-home-customize-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-home-customize.webp" alt="The Customize Home sheet with the list of charts, the Place choice and Save"></picture><figcaption><p>Customize Home</p></figcaption></figure>

1. **Charts.** Tick up to six charts from **Analytics** to show on your Home.
2. **Place.** **Before the overview** puts them above the counts; **After the overview** below everything else.
3. **Save** keeps the layout. It is yours: other people keep their own Home.

## Read the analytics

<figure><picture><source srcset="../.gitbook/assets/forecast-home-analytics-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-home-analytics.webp" alt="The Analytics tab of Home with its charts, among them the indicators added per day, vulnerabilities by exploitation and indicator types"></picture><figcaption><p>Analytics</p></figcaption></figure>

Select **Analytics** at the top of Home. It breaks the intelligence down in charts.

1. **Browse indicators**, the link in a chart's header, opens the records behind the chart. Each chart has its own.
2. **More actions** on a chart changes its **Chart type**, shows it as a table with **Show as table**, opens it larger with **Maximize**, or saves it with **Export PNG** and **Export CSV**.

On **Most referenced ATT&CK techniques**, **Most connected threat actors** and **Most targeted entities**, select a bar to open what it counts: the technique in Discover, or the threat or target in **Graph**.

| Chart | Shows |
| --- | --- |
| **Indicators added per day** | How many indicators arrived each day, over the time range in its header. |
| **Vulnerabilities by exploitation** | Vulnerabilities known to be exploited against the rest. |
| **Indicator types** | Indicators by kind of value: address, domain, link, hash and so on. |
| **Intelligence object types** | Threat groups, malware, techniques and the other kinds of record. |
| **Indicator severity** | Indicators by severity. |
| **Sharing markings** | Indicators by sharing label, from TLP:CLEAR to TLP:RED. |
| **Indicator age** | How long ago the indicators arrived. |
| **Indicator confidence** | How sure the sources are. |
| **Source reliability grades** | Sources by their trust class, from A (reliable) to F (cannot be judged). |
| **Largest source contributions** | The sources that brought the most indicators. |
| **Most referenced ATT&CK techniques** | The techniques most records point to. |
| **Most connected threat actors** | The threats with the most connections. |
| **Most targeted entities** | The organizations, sectors and places most often targeted. |

## Read the program measures

<figure><picture><source srcset="../.gitbook/assets/forecast-home-program-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-home-program.webp" alt="The Program tab of Home with the period comparison table of measures grouped by role"></picture><figcaption><p>Program</p></figcaption></figure>

1. **Period comparison**, **Current inventory** and **Quality debt** switch between the three program views.
2. **Last 7 days**, **Last 30 days** or **Last 90 days** sets the period to compare with the one before it.
3. **Search measures** finds a measure by its name.
4. **Measure** names each measure, grouped by the role that owns it. **Definition** says what it counts, **Previous** and **Current** give its value in the two periods, and **Trend** compares them.

**Trend** reads **Improved**, **Worsened** or **Unchanged**. **Not measured** means there is nothing to count yet, for example no requirement was answered. **Not comparable** means one of the two periods has no value, so no trend can be drawn.

| View | Shows |
| --- | --- |
| **Period comparison** | Requirements answered, time to answer, source run success, records accepted, the share held back, conflicts opened and resolved, and more, for this period and the one before. |
| **Current inventory** | What there is today: indicators added, indicators awaiting review, values flagged as known good, watches, intelligence objects and reports, and how much of each inventory is in use. |
| **Quality debt** | Evidence whose quality needs work, and what it affects. Only shown with `forecast:quality.read`. |

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Open Home and read the counts, charts and program | `forecast:read` |
| See the decisions in **Needs you** | `forecast:intelligence.read` |
| Release or reject held records | `forecast:source.quarantine` |
| Decide conflicts and identities | `forecast:intelligence.resolve` |
| Approve releases | `forecast:intelligence.publish` |
| Approve policy changes | `forecast:settings.approve` |
| Decide automation proposals | `forecast:publish` |
| Read **Quality debt** | `forecast:quality.read` |

A Forecast clearance decides which records count for you. See [Assign clearances](../settings/clearances.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The counts are zero although sources ran | You have no Forecast clearance, or a low one. | Ask an administrator for a clearance. See [Assign clearances](../settings/clearances.md). |
| **Nothing needs a decision** while colleagues have decisions | Your role takes none of these decisions. | Ask for the permission in the table above. |
| A decision says it was already decided | A colleague decided it after your page loaded. | Nothing to do. The list updates by itself. |

## Next steps

- [Search intelligence in Discover](../intelligence/search.md)
- [Operate sources and runs](../collect/operate-sources.md)
- [Run bulk actions and exports](jobs.md)
