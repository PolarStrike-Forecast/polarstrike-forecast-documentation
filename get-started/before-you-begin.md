---
description: "Check the License, roles, clearance, network access and optional components Forecast needs before you connect a source."
tags: [Forecast, Prerequisites, Access]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Before you begin

Forecast runs inside the Control Plane. It needs no Node to collect intelligence: the Control Plane reads every source itself. Check the points on this page before you follow the [Quickstart](quickstart.md).

| You want to | Read |
| --- | --- |
| Make Forecast available | [License](#license) |
| Give people the right actions | [Roles and permissions](#roles-and-permissions) |
| Let people read marked intelligence | [Clearance](#clearance) |
| Let the Control Plane reach your sources | [Network access for sources](#network-access-for-sources) |
| Connect a source that needs an account | [Credentials for authenticated sources](#credentials-for-authenticated-sources) |
| Know what else adds to Forecast | [Optional components](#optional-components) |

## License

Forecast needs an active License that includes it. Without one, Forecast is not offered in the navigation and its pages cannot be read. See [Import a License](/docs/platform/administration/import-a-license.md).

The License limits two things. **Indicators** counts active indicators only, once each however many feeds bring them; an indicator stops counting when its validity ends or its confidence decays. **Feeds** counts external sources that are collecting; a draft, paused or retired source and a file or text import do not count. The built-in trial allows 5,000 indicators and 3 feeds. At the feed limit a source cannot be activated, and at the indicator limit new indicators are not stored until others stop counting. See [Licensing states](/docs/platform/concepts/licensing-states.md).

## Roles and permissions

Every Forecast page and action checks a permission, and an administrator grants permissions in roles under **Identity & Access**. The built-in roles cover the usual jobs:

| Role | In Forecast |
| --- | --- |
| **Platform administrator**, **Tenant administrator** | Everything, including clearances, policy approval and publication, the emergency stop, legal holds and the reference scenario. Only these two read and record source cost bands. |
| **Security engineer** | Runs Forecast: feeds and sources, curation, publication, sharing, clearances and Forecast settings. |
| **Security analyst** | Reads indicators and intelligence, and works investigations. Changes no configuration and publishes nothing. |

The complete list is in [Permissions](../reference/permissions.md). To give someone a role, see [Assign a role](/docs/platform/identity/assign-a-role.md).

## Clearance

A permission says what a person may do; a Forecast clearance says what they may read. Each person needs a clearance with a role tier (**Analyst**, **Reviewer**, **Consumer** or **Admin**) and a TLP ceiling. Without one, they read no marked intelligence and most actions are refused.

In a tenant with no clearance yet, the first one must be **Admin** with **TLP:RED**. See [Assign clearances](../settings/clearances.md).

## Network access for sources

The Control Plane reads each source over HTTPS, from the **Endpoint** the source names. Allow outbound HTTPS from the Control Plane to every endpoint you use; the free templates in the [Quickstart](quickstart.md) fill theirs in for you.

- An endpoint inside your network works as well. Set the source's **Network route** to **Private addresses only**, and Forecast refuses it as soon as its name resolves to a public address.
- If the Control Plane reaches the internet through a proxy, an administrator names the proxy in its settings. Every source with an https address then uses it.
- Forecast never follows a redirect. Give the final address.
- When the Control Plane cannot reach the endpoint, **Fetch sample** fails and runs stop at their first stage.

See [Add a source](../collect/add-a-source.md) and [Operate sources and runs](../collect/operate-sources.md).

## Credentials for authenticated sources

Nobody types a credential into a source. Store it for the platform first, then choose it in the source's **Authentication**. The templates for another Forecast deployment, a MISP instance, a TAXII 2.1 collection and the commercial providers need one; the free templates need none. Enrichment providers and delivery destinations choose their credentials the same way. See [Store and rotate secrets](/docs/platform/administration/manage-secrets.md).

## Optional components

| Component | What it adds | Without it |
| --- | --- | --- |
| An Indexer for Forecast | Fast search over indicators, threat records, relationships, sightings and decisions. | Lists show the current records your clearance allows, read directly. See [Search freshness](../concepts/read-plane.md) and [Enroll an Indexer](/docs/platform/infrastructure/enroll-an-indexer.md). |
| Atlas in the same deployment | Detection Rules from indicators, indicator matches on your Telemetry, hunt and detection packages Atlas receives, and questions from Atlas analysts. | Forecast still collects, curates and shares. See [Use Forecast intelligence in Atlas](../other-products/atlas.md). |
| Enrichment providers | Context from outside services for the indicators you choose. | Indicators carry only what sources and analysts gave them. See [Configure enrichment providers](../collect/enrichment-providers.md). |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| Forecast is not in the navigation | The License does not include Forecast, or your role holds no Forecast permission. | Import a License that includes Forecast, or ask for a role. |
| Pages open but show no intelligence | You have no clearance. | Ask a clearance administrator, or assign the first one. See [Assign clearances](../settings/clearances.md). |
| **Fetch sample** fails | The Control Plane cannot reach the endpoint, or the endpoint resolves to an address Forecast refuses. | Open outbound HTTPS to it, or choose the right **Network route**. |
| **Authentication** offers no credential | No credential is stored for the platform. | Store it first. See [Store and rotate secrets](/docs/platform/administration/manage-secrets.md). |

## Next steps

- [Quickstart](quickstart.md)
- [Assign clearances](../settings/clearances.md)
- [Permissions](../reference/permissions.md)
