---
description: "Check the license, roles, clearance, network access and optional components Forecast needs before you connect a source."
tags: [Forecast, Prerequisites, Access]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Before you begin

Forecast runs inside the Control Plane. It needs no Node to collect intelligence: the Control Plane fetches every source itself. Complete the checks on this page before you follow the [Quickstart](quickstart.md).

## License

Forecast is licensed under the product key `forecast`. Without an active license the Forecast navigation is not offered and Forecast data reads are refused with `PRODUCT_READ_LOCKED`. Apply the license as described in the [platform documentation](/docs/platform/getting-started.md).

## Roles and permissions

Every Forecast page and action checks a named permission. The built-in platform roles receive these Forecast permissions:

| Role | Forecast permissions |
| --- | --- |
| `realm_owner`, `security_admin` | Every Forecast permission, including `forecast:admin_clearances`, `forecast:settings.approve`, `forecast:settings.publish`, `forecast:settings.emergency`, `forecast:retention.manage` and `forecast:reference.load` |
| `security_analyst` | `forecast:read`, `forecast:manage`, `forecast:publish`, `forecast:share`, `forecast:settings.edit`, `forecast:ai.use` and the intelligence permissions except `forecast:intelligence.revoke` and `forecast:source.quarantine` |
| `auditor` | `forecast:read`, `forecast:settings.export`, `forecast:intelligence.read`, `forecast:provenance.read`, `forecast:integrity.verify`, `forecast:source.read`, `forecast:jobs.read` |
| `super_admin` | Every permission |

The complete list, with the action each permission controls, is in [Permissions](../reference/permissions.md). Roles are assigned in the platform identity settings, see the [platform documentation](/docs/platform/README.md).

## Clearance

Permissions decide what you can do. A Forecast clearance decides what you can read. Every user needs a clearance with a role tier (`analyst`, `reviewer`, `consumer` or `admin`) and a TLP ceiling. A user without a clearance reads no marked intelligence and is refused with `CLEARANCE_ASSIGNMENT_REQUIRED` or `CLEARANCE_UNASSIGNED` on most commands.

In a realm where no clearance exists yet, the first assignment must be `admin` with a `TLP:RED` ceiling. See [Assign clearances](../settings/clearances.md).

## Network access for sources

Sources are fetched by the Control Plane over HTTPS. The Control Plane needs outbound access to each source endpoint:

| Source template | Endpoint host |
| --- | --- |
| MITRE ATT&CK Enterprise, MITRE ATT&CK ICS, MITRE ATT&CK Mobile | `raw.githubusercontent.com` |
| Feodo Tracker botnet C2s (abuse.ch) | `feodotracker.abuse.ch` |

Without a route, **Fetch sample** fails with `SOURCE_SAMPLE_FETCH_FAILED` and runs fail at the connect stage. The Control Plane resolves the endpoint host, refuses it if any resolved address is in a blocked range (unless the source uses the private network route), and then tries every vetted address, IPv4 first. Redirects are refused. See [Add a source](../collect/add-a-source.md).

## Secrets for authenticated sources

Credentials are never typed into a source. You store them in the platform secret store and select them by reference in the **Authentication** field. The Federated PolarStrike Forecast, MISP instance, TAXII 2.1 collection, Recorded Future, Mandiant Advantage Threat Intelligence and CISA Automated Indicator Sharing (AIS) templates need a stored secret. The four free templates in the [Quickstart](quickstart.md) need none. See the [platform documentation](/docs/platform/README.md) for the secret store.

## Optional components

| Component | What it adds | Without it |
| --- | --- | --- |
| A Forecast Indexer | Search projections for indicators, objects, relationships, sightings and the Work Queue, plus semantic search vectors | Supported lists show the current records your clearance allows. See [Search freshness and the read plane](../concepts/read-plane.md) |
| An LLM for Forecast AI | **Ask Forecast** answers, merge proposals and report drafts | AI is refused with `FORECAST_AI_NOT_CONFIGURED`. AI is also off by default in the `forecast.ai` policy. See [Ask Forecast a question](../intelligence/ask-forecast.md) |
| Atlas on the same Control Plane | Detection Rules from indicators, the `forecast_indicators` lookup, received intelligence | The Atlas lanes are not offered. See [Use Forecast intelligence in Atlas](../other-products/atlas.md) |

## Next steps

* [Quickstart](quickstart.md)
* [Assign clearances](../settings/clearances.md)
* [Permissions](../reference/permissions.md)
