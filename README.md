---
description: "What Forecast does, who uses it, and the order in which to set it up."
tags: [Forecast, Threat intelligence]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Forecast overview

Forecast is the threat intelligence product of PolarStrike. It collects intelligence from governed sources such as MITRE ATT&CK Enterprise, MITRE ATT&CK ICS and Feodo Tracker botnet C2s (abuse.ch), keeps every source record as immutable evidence, and turns that evidence into indicators, intelligence objects and relationships. Cyber threat intelligence analysts use it to direct collection with requirements, analyze threats in investigations, and release reports and packages. Security operations teams consume the result in Atlas Detection Rules, lookups and received intelligence, and partner teams pull it over TAXII 2.1.

**Start here**

1. [Before you begin](get-started/before-you-begin.md): license, permissions, a clearance and network access.
2. [Quickstart](get-started/quickstart.md): connect the four free catalog sources and publish your first indicators.
3. [Intelligence, markings and clearances](concepts/intelligence-model.md): how Forecast decides who sees what.
4. [Resolve work in the Work Queue](overview/work-queue.md): the daily desk for decisions that block analysis.
5. [Use Forecast intelligence in Atlas](other-products/atlas.md): turn published indicators into detection.

## Prerequisites at a glance

| You need | Why | Where it is documented |
| --- | --- | --- |
| A Forecast license on the installation | Forecast routes and data reads are licensed | [Before you begin](get-started/before-you-begin.md#license) |
| A role with `forecast:read` | Opens the Forecast navigation | [Permissions](reference/permissions.md) |
| A Forecast clearance | Marked intelligence is hidden from users without one | [Assign clearances](settings/clearances.md) |
| Outbound HTTPS from the Control Plane | Sources are fetched by the Control Plane | [Add a source](collect/add-a-source.md) |
| A Forecast Indexer (optional) | Speeds up searches and enables semantic ranking | [Search freshness and the read plane](concepts/read-plane.md) |

## How Forecast fits together

<figure><picture><source srcset=".gitbook/assets/forecast-overview-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/forecast-overview.svg" alt="Sources feed collection runs, admitted records become indicators, objects and relationships, and requirements, investigations and reports turn them into packages delivered to Atlas, TAXII subscribers and peer Forecast deployments."></picture><figcaption><p>Forecast from source to consumer. A Forecast Indexer serves the search projections.</p></figcaption></figure>

The Console groups Forecast into five areas, in the order of the intelligence cycle:

| Navigation group | Pages | What you do there |
| --- | --- | --- |
| Overview | Home, Work Queue, Jobs | Read the operating picture, resolve blocking decisions, follow bulk work and exports |
| Intelligence | Explore, Investigations, Watches | Search and pivot, analyze questions, follow identities that matter to you |
| Direct & Collect | Requirements, Sources | State what you need to know and connect the sources that answer it |
| Produce & Share | Reports, Sharing | Release finished intelligence and deliver it to audiences and products |
| Administration | Settings | Policy, runtime controls, retention, context, automation, clearances, organizations |

Keyboard shortcuts move between pages: press `g` then `h` (Home), `q` (Work Queue), `e` (Explore), `i` (Investigations), `r` (Requirements), `p` (Reports), `s` (Sources) or `d` (Sharing). Press `c` then `i`, `r` or `p` to create an investigation, a requirement or a report.

## Next steps

* [Before you begin](get-started/before-you-begin.md)
* [Quickstart](get-started/quickstart.md)
* [From collection to sharing](concepts/collection-flow.md)
* [Working with other products](other-products/README.md)
