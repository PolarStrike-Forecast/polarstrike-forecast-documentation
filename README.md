---
description: "What Forecast does, who uses it, how its pages fit together and where to start."
tags: [Forecast, Threat intelligence]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Forecast overview

Forecast is the threat intelligence technology of the PolarStrike Security Platform. It collects intelligence from the sources you choose, keeps every source record as evidence, and turns that evidence into indicators, threat records and the connections between them. Analysts direct collection with requirements, analyze threats in investigations and write reports; security teams use the result in Atlas Detection Rules, and partners receive it through governed sharing.

| You want to | Read |
| --- | --- |
| Check what you need before you start | [Before you begin](get-started/before-you-begin.md) |
| Connect your first sources and publish indicators | [Quickstart](get-started/quickstart.md) |
| Understand who sees what | [Intelligence, markings and clearances](concepts/intelligence-model.md) |
| Find any value, name or technique | [Search intelligence in Discover](intelligence/search.md) |
| Turn published indicators into detection | [Use Forecast intelligence in Atlas](other-products/atlas.md) |

## Where things are

<figure><picture><source srcset=".gitbook/assets/forecast-home-dark.webp" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/forecast-home.webp" alt="Forecast Home on the Overview tab with the six counts, the Records added per day chart and the Needs you list"></picture><figcaption><p>Home</p></figcaption></figure>

Forecast opens on **Home**.

1. **Overview**, **Analytics** and **Program** switch between the three views of Home.
2. **Customize** puts the charts you use most on your own Home.
3. **Export** saves Home as a PDF report.
4. **Threats** and the counts beside it say how much you may read of each kind. Select one to open its list.
5. **Records added per day (count)** shows what came in over the last 30 days.
6. **Needs you** lists the decisions that wait for a person. See [Read the Home view](overview/home.md).

Forecast's pages are grouped in the navigation bar. Choose a group's name to switch between groups.

| Group | Pages | What you do there |
| --- | --- | --- |
| **Overview** | **Home**, **Discover** | Read what came in and what needs you, search everything. See [Read the Home view](overview/home.md). |
| **Threat landscape** | **Threats**, **Arsenal**, **Techniques**, **Indicators**, **Targets**, **Graph** | Browse everything Forecast knows, by kind. See [Browse the threat landscape](intelligence/landscape.md). |
| **Analysis** | **Investigations**, **Reports**, **Watches** | Work a question, write what was found, follow what matters to you. See [Run an investigation](intelligence/investigations.md). |
| **Collection** | **Sources**, **Requirements** | Connect sources, import what you have, say what you need to know. See [Add a source](collect/add-a-source.md). |
| **Sharing** | **Sharing** | Decide who receives what, build packages and deliver them. See [Define audiences and handling policy](produce/audiences.md). |
| **Settings** | **Jobs**, **Settings** | Follow bulk work and exports, change Forecast's policies. See [Change Forecast policy](settings/policy.md). |

## What you need

| You need | Why | Read |
| --- | --- | --- |
| A Forecast License on the installation | Forecast's pages and data are licensed. | [Before you begin](get-started/before-you-begin.md) |
| A role with `forecast:read` | It opens the Forecast navigation. | [Permissions](reference/permissions.md) |
| A Forecast clearance | Marked intelligence is hidden from people without one. | [Assign clearances](settings/clearances.md) |
| Outbound HTTPS from the Control Plane | The Control Plane fetches the sources. | [Add a source](collect/add-a-source.md) |
| A Forecast Indexer, optionally | It makes searches faster. | [Search freshness](concepts/read-plane.md) |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| Forecast is not in the navigation | The License does not include Forecast, or your role holds no Forecast permission. | See [Before you begin](get-started/before-you-begin.md). |
| Pages open but show no intelligence | You have no clearance yet. | See [Assign clearances](settings/clearances.md). |
| Something else does not work | The cause depends on the page. | See [Troubleshoot Forecast](troubleshooting.md). |

## Next steps

- [Before you begin](get-started/before-you-begin.md)
- [Quickstart](get-started/quickstart.md)
- [From collection to sharing](concepts/collection-flow.md)
- [Working with other technologies](other-products/README.md)
