---
description: "Read Forecast Home: the library, what needs a person, what is rising and the sources."
tags: [Forecast, Home]
publishedAt: "2026-11-20"
updatedAt: "2026-12-01"
---

# Read the Home view

Home answers three questions: what does Forecast know, what needs you, and are the sources bringing new intelligence. Open it from **Overview** > **Home**.

## Before you begin

* A role with `forecast:read`. See [Permissions](../reference/permissions.md).
* A Forecast clearance, so marked intelligence is counted for you. See [Assign clearances](../settings/clearances.md).

## Read the page

<figure><picture><source srcset="../.gitbook/assets/forecast-home-overview-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-home-overview.png" alt="Forecast Home with the library, what needs you and the sources"></picture><figcaption><p>Home starts with the library and what needs a person.</p></figcaption></figure>

| Part | Read it to |
| --- | --- |
| **Threats**, **Malware and tools**, **Vulnerabilities**, **Techniques**, **Indicators**, **Targets** | See how many records of each kind you may read. Select one to open its page. |
| **Records added per day** | See whether intelligence keeps arriving. |
| **Needs you** | Open what waits for a decision: a held record, conflicting values, a report to review, a release to approve, a question to answer, a source or a delivery that failed. **All** lists every one. |
| **Rising this week** | See what gained connections in the last seven days. |
| **Sources** | See which sources are active and which failed. |
| **Your work** | Return to the investigations, requirements and reports assigned to you. |

## Take a decision

Select an item of **Needs you**. A decision that only needs your answer opens in a sheet: release or reject a held record, accept or dismiss an automation proposal, resolve an identity. Anything else opens the record it is about. Every decision is kept with your name and your reason.

Records held back by a source's rules also stand under **Sources** > **Held for review**. Select several and choose **Bulk decision** to decide them together. See [Run bulk actions and exports](jobs.md).

| Decision | Permission |
| --- | --- |
| See what waits | `forecast:intelligence.read` |
| Release or reject held records | `forecast:source.quarantine` |
| Accept, dismiss or resolve conflicts and identities | `forecast:intelligence.resolve` |
| Approve releases | `forecast:intelligence.publish` |
| Approve policy changes | `forecast:settings.approve` |
| Decide automation proposals | `forecast:publish` |
| See failed sources | `forecast:source.read` |
| See failed deliveries | `forecast:jobs.read` |

## Read Analytics and Program value

**Analytics** breaks the indicators down by type, marking, age, severity, confidence, source and technique. Select the link in a chart's header to read the records behind it.

**Program value** compares the program with the period before, over 7, 30 or 90 days. **Not measured** means there is no value. **Not comparable** means the two values do not make a trend. Select a measure to open its records.

## Troubleshooting

| Message or code | Cause and fix |
| --- | --- |
| **Not for your role** | Your role takes none of these decisions. Ask an administrator for a permission in the table above. |
| `SOURCE_RECORD_NOT_QUARANTINED` | Another analyst already decided the record. |
| `CONFLICT_NOT_OPEN` | The conflict was resolved since you opened the page. |

## Related

* [Search intelligence in Discover](../intelligence/search.md)
* [Operate sources and runs](../collect/operate-sources.md)
* [Measure source contribution](../collect/contribution.md)
