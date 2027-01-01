---
description: "Set how long each kind of Forecast record stays, read the daily retention passes, and protect records from them with legal holds."
tags: [Forecast, Retention, Legal hold]
publishedAt: "2026-11-20"
updatedAt: "2026-12-27"
---

# Manage retention and legal holds

Every day, Forecast archives the finished records that are older than the retention periods allow. It never removes source payloads, the versions of a record or the audit trail. A legal hold keeps records out of that pass for as long as it stands.

| You want to | Read |
| --- | --- |
| Set how long records stay | [Set the retention periods](#set-the-retention-periods) |
| Protect records from retention | [Place a legal hold](#place-a-legal-hold) |
| Read what the daily passes did | [Read the retention passes](#read-the-retention-passes) |

Open **Settings** in the Forecast navigation, then **Settings**.

## Set the retention periods

<figure><picture><source srcset="../.gitbook/assets/forecast-retention-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-retention.webp" alt="Retention periods in Forecast Settings with the days each kind of record stays, and whether legal holds block deletion and records are archived first"></picture><figcaption><p>Retention periods</p></figcaption></figure>

Select **Retention periods**. It is a policy section: changes go through a draft, a simulation and an approval. See [Change Forecast policy](policy.md).

1. **Source records.** Days the records collected from sources stay. 365 unless changed. Finished work that brought nothing new leaves the database with the same days, also before a policy is published: reads of a source without a new record, questions to enrichment services, runs of automation rules, matches of watches and the counts per day.
2. **Assertions.** Days the claims taken from them stay. 1,095 unless changed.
3. **Reports.** Days finished reports stay. 2,555 unless changed.
4. **Governance events.** Days the record of each decision and change stays in the database. 2,555 unless changed. After that, it stays in the Index `forecast-activity`, as long as that Index keeps its records. An Indexer that takes over the Index later does not get what had left the database before.
5. **Legal holds block deletion.** A legal hold stops retention from removing what it covers.
6. **Archive before delete.** Records are archived before they leave the working set.

Each period takes 1 to 36,500 days.

## Place a legal hold

<figure><picture><source srcset="../.gitbook/assets/forecast-legal-hold-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-legal-hold-new.webp" alt="The Create legal hold sheet with the hold name, the scope, the preservation reason and Create legal hold"></picture><figcaption><p>Create legal hold</p></figcaption></figure>

Select **Legal holds**, then **Create legal hold**.

1. **Hold name.** What the hold is for, such as an investigation preservation order.
2. **Scope.** **Tenant** holds everything retention could remove in the tenant. **Report**, **Investigation**, **Source evidence** or **Assertion** holds the exact records you search and select.
3. **Preservation reason.** Why the evidence must stay. At least 8 characters; it becomes audit evidence.
4. **Create legal hold** places it.

**Protected evidence** lists the holds. Select **Release legal hold** on one, give the reason and select **Release hold** to end it. Retention may then archive what it covered on the next pass. Released holds stay listed as evidence.

## Read the retention passes

On **Legal holds**, the top shows **Active holds**, the **Retention version** in force and the **Latest run**. **Retention evidence** lists each daily pass with when it started and how many records it **Archived**. The first pass runs after a retention policy is published.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read the retention periods | `forecast:read` |
| Change the retention periods | `forecast:settings.edit`, then approval and publication |
| Read the passes, place and release legal holds | `forecast:retention.manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Retention governance is restricted** | Your role cannot manage retention. | Ask for `forecast:retention.manage`. |
| **No completed retention pass** | No retention policy was published yet, or the first pass has not run. | Publish the retention periods, then wait a day. |
| **Create legal hold** cannot be selected in the sheet | The name, the reason or the scope is missing. | Give a name, a reason of at least 8 characters, and select the records. |
| **No records under this retention policy** | Nothing of that kind can be removed by retention. | Choose another scope, or **Tenant**. |

## Next steps

- [Change Forecast policy](policy.md)
- [Use the runtime controls](runtime-controls.md)
- [Limits](../reference/limits.md)
