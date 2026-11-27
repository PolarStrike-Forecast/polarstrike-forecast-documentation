---
description: "Build an intelligence, hunt or detection package, preview what each destination receives, get it approved and run its delivery."
tags: [Forecast, Sharing, Packages]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Build and seal a package

A dissemination package bundles selected intelligence for one audience, with a marking ceiling, a purpose and an expiry. It is approved, sealed into an immutable version, and delivered to its destinations. Open **Produce & Share** > **Sharing** and select **Package builder**.

## Before you begin

* A role with `forecast:share` to build packages. Approving and running delivery needs `forecast:intelligence.publish`; withdrawal needs `forecast:intelligence.revoke`. See [Permissions](../reference/permissions.md).
* An active audience and at least one active destination. See [Define audiences and handling policy](audiences.md) and [Set up a delivery destination](destinations.md).
* Published intelligence to include. See [Curate indicators and objects](../intelligence/catalog.md).

## Package kinds

| Kind | Content | Formats |
| --- | --- | --- |
| **Intelligence package** | Selected intelligence | **STIX 2.1**, **MISP event**, **Forecast JSON** |
| **Hunt package** | A hypothesis, a scope and at least one query | Query logic in **StrikeQL**, **Sigma** or **STIX pattern** |
| **Detection proposal** | Detection logic with test evidence | Logic in **StrikeQL**, **Sigma** or **STIX pattern** |

Hunt packages and detection proposals travel as a product bundle to a PolarStrike product destination. In Atlas, a hunt package becomes a planned hunt and a detection proposal becomes a disabled draft rule awaiting review. See [Use Forecast intelligence in Atlas](../other-products/atlas.md).

## Build a package

1. Select **New dissemination package**.
2. Choose the **Package kind**, enter the name and **Purpose**, and choose the **Audience**, the **Marking ceiling**, the **Format** and the expiry. The default expiry comes from `forecast.dissemination` `package_expiry_days` (30).
3. For a hunt package, enter the hypothesis, the scope and the queries. For StrikeQL queries see the [StrikeQL documentation](/docs/strikeql/README.md).
4. Choose the destinations.
5. In **What to add**, pick the **Intelligence to add**.
6. Save. The package is **Draft**.

{% code title="Hunt package query for Feodo Tracker C2 traffic (StrikeQL)" %}
```strikeql
dst_endpoint.ip: "203.0.113.45" OR src_endpoint.ip: "203.0.113.45"
```
{% endcode %}

## Preview and submit

1. Open the package and run a preview. **What each destination receives** shows, per destination, the included, omitted and redacted items. **Standards fidelity** rates the conversion **Faithful**, **Lossy** or **Divergent**.
2. Select **Submit for approval**. A package without a destination is refused with `PACKAGE_DESTINATIONS_REQUIRED`.
3. An approver approves it or selects **Return for changes**.

## Run delivery

An approved package is sealed into a **Package version** with a revision SHA-256. Select **Run delivery now** to deliver it. **Runs and receipts** lists each run and its receipts. Delivered packages appear under **Sealed packages** with their manifestations. Follow each delivery in the **Delivery ledger**. See [Track deliveries and withdraw packages](deliveries.md).

## Package states

| State | Meaning |
| --- | --- |
| **Draft** | Editable |
| **In review** | Submitted for approval |
| **Changes requested** | Returned for changes |
| **Approved** | Approved and sealed |
| **Withdrawn** | Withdrawn; delivered copies were recalled where the destination supports it |
| **Archived** | Closed (**Archive package**) |

## Troubleshooting

| Code | Cause and fix |
| --- | --- |
| `PACKAGE_DESTINATIONS_REQUIRED` | Choose at least one destination before you submit. |
| `PACKAGE_EXPIRY_INVALID` | The expiry is too soon. Choose a later date. |
| `PACKAGE_HUNT_QUERIES_INVALID`, `PACKAGE_HUNT_HYPOTHESIS_INVALID` | A hunt package needs a hypothesis, a scope and at least one query. |
| `PUBLICATION_PURPOSE_CODE_INVALID` | Use one of the audience purposes. |
| `PACKAGE_NOT_APPROVED` | Only an approved package has an approved preview. |
| `PACKAGE_NOT_EDITABLE` | A withdrawn or sealed package cannot be edited. |

## Related

* [Track deliveries and withdraw packages](deliveries.md)
* [Set up a delivery destination](destinations.md)
* [Use Forecast intelligence in Atlas](../other-products/atlas.md)
