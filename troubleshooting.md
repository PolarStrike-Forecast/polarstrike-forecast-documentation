---
description: "Find the cause and the fix for the Forecast problems you are most likely to meet: missing intelligence, sources that do not collect, missing search results, sharing that stops and automation that stops."
tags: [Forecast, Troubleshooting]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Troubleshoot Forecast

Start with what you see. Each row says why it happens and what to do, and links to the page that explains more. When a screen offers **Copy error details**, the details it copies include a code you can look up in [Error codes](reference/error-codes.md).

| You have a problem with | Read |
| --- | --- |
| Seeing intelligence, or being allowed to act | [Access and clearance](#access-and-clearance) |
| A source that does not collect | [Sources and collection](#sources-and-collection) |
| Indicators that are not matched or shared | [Indicators](#indicators) |
| Search results | [Search](#search) |
| Packages and deliveries | [Sharing](#sharing) |
| Automation, policy and the emergency stop | [Settings and automation](#settings-and-automation) |

## Access and clearance

| You see | Why | What to do |
| --- | --- | --- |
| Forecast is not in the navigation | The License does not include Forecast, or your role holds no Forecast permission. | See [Before you begin](get-started/before-you-begin.md). |
| Pages open but show no intelligence, although sources ran | You have no clearance, or one below the records' marking. | See [Assign clearances](settings/clearances.md). |
| A button cannot be selected | Your role lacks the permission, or the record is not in the right state. Its tooltip says which. | Point at the button and read the tooltip. See [Permissions](reference/permissions.md). |
| Your change is refused because the record changed | Someone saved a new version after you opened it. | Reload the page and make your change again. |
| Approving your own work is refused | Approvals must come from someone else. | Ask a colleague who may approve. |

## Sources and collection

| You see | Why | What to do |
| --- | --- | --- |
| **Fetch sample** fails | The Control Plane cannot reach the endpoint, the endpoint resolves to an address Forecast refuses, or it redirects. | See [Network access for sources](get-started/before-you-begin.md#network-access-for-sources). |
| The sample is refused for its credential | The stored credential is wrong, expired or not in the form the provider expects. | Store it again. See [Add a source](collect/add-a-source.md). |
| A source stays **Ready** | Its activation must be requested and approved. | Select **Request activation**; someone who may activate sources then selects **Activate**. See [Add a source](collect/add-a-source.md#preview-validate-and-activate). |
| A run **Failed** | A stage failed. | Open the run and read **Stage execution**. See [Operate sources and runs](collect/operate-sources.md#read-a-run). |
| Records wait in **Held for review** | The source's rules held them back. | Release or reject them. See [Decide held records](collect/operate-sources.md#decide-held-records). |
| A MITRE source shows few results in **What each brings** | It brings threats and techniques, not indicators. | Nothing to do. See [Measure source contribution](collect/contribution.md). |

## Indicators

| You see | Why | What to do |
| --- | --- | --- |
| Indicators are not matched in Atlas or by Nodes | They are still **Staged**, expired or revoked. | Publish them. See [Work with indicators](intelligence/catalog.md). |
| An indicator you expect never appears | It matches a known good value, or a rule changed it. | See [Filter noise with known good values](collect/warninglists.md) and [Automate indicator curation](settings/automation-rules.md). |
| **Watch in SIEM** is not offered | None of the ticked indicators is published, or Atlas is not part of this deployment. | See [Use Forecast intelligence in Atlas](other-products/atlas.md). |
| A bulk action reads **(not permitted)** | Your role cannot run that action. | See [Run bulk actions and exports](overview/jobs.md). |

## Search

| You see | Why | What to do |
| --- | --- | --- |
| A record you expect is missing | It is marked above your clearance, or the time range leaves it out. | Set the time to **All time**, and check your clearance. See [Search intelligence in Discover](intelligence/search.md). |
| The results say some recent changes are not in them yet | Forecast is still bringing its search copy up to date. | Run the search again in a moment. See [Search freshness](concepts/read-plane.md). |

## Sharing

| You see | Why | What to do |
| --- | --- | --- |
| **Release blocked** when you publish | The marking is above what the audience may receive, or the audience has no destination. | See [Define audiences and handling policy](produce/audiences.md). |
| A delivery stays **Queued** | Its destination is paused. | Resume it. See [Set up a delivery destination](produce/destinations.md). |
| A delivery **Failed** | The destination refused it or could not be reached. | Read the receipt and retry. See [Track deliveries and withdraw packages](produce/deliveries.md). |
| A peer Forecast receives nothing | Its key is not in a trusted circle, or nothing published fits the ceiling. | See [Federate with another Forecast deployment](other-products/federation.md). |

## Settings and automation

| You see | Why | What to do |
| --- | --- | --- |
| Sources stop collecting and releases stop at the same time | Someone used the emergency stop. | Read **Runtime controls**. See [Use the runtime controls](settings/runtime-controls.md). |
| Automation rules stop acting | The daily budget is spent, or the kill switch in **Automation limits** is on. | See [Automate indicator curation](settings/automation-rules.md). |
| A policy change does not take effect | It is a draft, waits for approval, or is not published yet. | See [Change Forecast policy](settings/policy.md). |
| Deleting old records is refused | A legal hold covers them. | See [Manage retention and legal holds](settings/retention.md). |

## Next steps

- [Error codes](reference/error-codes.md)
- [Before you begin](get-started/before-you-begin.md)
- [Limits](reference/limits.md)
