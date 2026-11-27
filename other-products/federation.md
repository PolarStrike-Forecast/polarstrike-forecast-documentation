---
description: "Share published indicators with another Forecast deployment over TAXII 2.1 and subscribe to a peer with the Federated PolarStrike Forecast template."
tags: [Forecast, Federation, TAXII, Cross-product]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Federate with another Forecast deployment

Two Forecast deployments federate over TAXII 2.1. The publishing side serves its indicators from its TAXII server; the subscribing side collects them with the **Federated PolarStrike Forecast** source template. Both ends speak the same STIX profile.

## Before you begin

* On the publishing deployment: an API key with the `taxii:read` scope for the subscriber, issued in the platform API key settings. See the [platform documentation](/docs/platform/README.md).
* `forecast:share` on the publishing side to manage trusted circles and audiences. See [Permissions](../reference/permissions.md).
* `forecast:manage` on the subscribing side to add the source.
* Outbound HTTPS from the subscribing Control Plane to the publishing Control Plane.

## Publish to a peer

1. Issue an API key with the `taxii:read` scope for the peer.
2. In **Sharing** > **Trusted circles**, create a circle with the release ceiling you want to share and add the key as a subscriber. See [Manage trusted circles and subscriptions](../produce/circles-and-subscriptions.md).
3. Give the key to the peer's administrator through a secure channel.

The TAXII server publishes two collections: `tlp-clear` (TLP:CLEAR indicators) and `tlp-amber` (indicators up to TLP:AMBER). TLP:AMBER+STRICT and TLP:RED are never exposed. The server authenticates the bearer key itself and serves only published indicators of the key's realm.

## Subscribe to a peer

1. On the subscribing deployment, store the peer's key as a secret in the form `Bearer <key>`.
2. Open **Sources** > **Add source** and pick the template **Federated PolarStrike Forecast**.
3. Set the **Endpoint** to the peer's collection, for example `https://<peer-control-plane>/taxii2/api/collections/tlp-amber/objects/`, replacing the host with the peer Control Plane.
4. In **Authentication**, the template sets **API key (header)** with header `Authorization`. Select the stored secret.
5. Keep the default trust class (Class B) and interval (15 minutes), or adjust them.
6. Select **Create source draft**, then **Fetch sample**, **Validate**, **Mark ready** and activate. See [Add a source](../collect/add-a-source.md).

{% hint style="info" %}
A federated source is an ordinary governed source: its records pass the collection policy, land as immutable evidence and arrive as **Staged** indicators until you publish them.
{% endhint %}

## Troubleshooting

| Code | Cause and fix |
| --- | --- |
| `SOURCE_SAMPLE_AUTH_REJECTED` | The key is wrong, revoked, or lacks the `taxii:read` scope. |
| `SOURCE_SAMPLE_COLLECTION_UNAVAILABLE` | The collection ID is wrong. Use `tlp-clear` or `tlp-amber`. |
| `TAXII_LIMIT_INVALID` | A page size outside 1 to 1,000 was requested. |

## Related

* [Manage trusted circles and subscriptions](../produce/circles-and-subscriptions.md)
* [Add a source](../collect/add-a-source.md)
* [Working with other products](README.md)
