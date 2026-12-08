---
description: "Share published indicators with another Forecast deployment over TAXII 2.1, and collect from a peer with the Federated PolarStrike Forecast template."
tags: [Forecast, Federation, TAXII, Cross-product]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Federate with another Forecast deployment

Two Forecast deployments share intelligence over TAXII 2.1. The publishing side serves its published indicators from its TAXII server; the subscribing side collects them as an ordinary source, with the **Federated PolarStrike Forecast** template.

## Before you begin

- On the publishing side: someone who may create API keys, and `forecast:share` to manage trusted circles. See [Create an API key](/docs/platform/identity/create-an-api-key.md).
- On the subscribing side: `forecast:manage` to add the source, and a way to store a credential for the platform. See [Store and rotate secrets](/docs/platform/administration/manage-secrets.md).
- Outbound HTTPS from the subscribing Control Plane to the publishing Control Plane.

## Publish to a peer

<figure><picture><source srcset="../.gitbook/assets/forecast-circle-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-circle-new.webp" alt="The New Trusted Circle sheet with the circle name, the operating note and the release ceiling"></picture><figcaption><p>New Trusted Circle</p></figcaption></figure>

First create an API key for the peer, with the `taxii:read` scope. Then, in Forecast, open **Sharing**, then **Trusted circles**, and select **New circle**.

1. **Circle name.** The peer or the group of peers.
2. **Operating note.** Optional. Why you share with them.
3. **Release ceiling.** The most restricted marking the peer receives: **TLP:CLEAR**, **TLP:GREEN** or **TLP:AMBER**.

Select **Create circle**, open the circle, and add the key under **TAXII subscribers**. Give the key and the address of your TAXII collection to the peer's administrator through a secure channel.

Your TAXII server offers two collections: **TLP:CLEAR indicators** and **TLP:AMBER indicators**, which holds everything up to TLP:AMBER. It never serves TLP:AMBER+STRICT or TLP:RED, it serves only published indicators of the key's realm, and the circle's ceiling narrows what the key receives further. See [Manage trusted circles and subscriptions](../produce/circles-and-subscriptions.md).

## Subscribe to a peer

<figure><picture><source srcset="../.gitbook/assets/forecast-source-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-source-new.webp" alt="The Add source sheet with the connection template, the source name, the organization, the collection purpose, the owner, the connector, the trust class and the default marking"></picture><figcaption><p>Add source</p></figcaption></figure>

Store the peer's key for the platform first, as the whole header value: the word Bearer, a space, then the key. Then open **Collection**, then **Sources**, and select **Add source**.

1. **Connection template.** Choose **Federated PolarStrike Forecast**.
2. **Source name** and **Source organization.** The peer, as your analysts know it.
3. **Collection purpose.** Why you collect from this peer.
4. **Owner.** Who answers for the source.
5. **Connector.** The template sets **TAXII 2.1**.
6. **Trust class** and **Default marking.** The template sets **Class B**. Keep it, or change it to how far you trust the peer.

Further down, set **Endpoint** to the address of the peer's collection, as its administrator gave it. **Authentication** is set to send the key in a header: choose the credential you stored. The source reads the peer every 15 minutes unless you change **Collection interval in minutes**. Select **Create source draft**, then fetch a sample, validate, mark it ready and activate it. See [Add a source](../collect/add-a-source.md).

{% hint style="info" %}
A federated source is like any other source: its records pass your collection policy, are kept as evidence, and arrive as **Staged** indicators until you or an automation rule publishes them.
{% endhint %}

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The sample is refused for its credential | The key is wrong, revoked, expired, lacks the `taxii:read` scope, or was stored without the word Bearer. | Ask the peer for a new key, and store the whole header value. |
| The sample cannot find the collection | The address names a collection that does not exist. | Use the address of **TLP:CLEAR indicators** or **TLP:AMBER indicators** the peer gave you. |
| The sample is refused for your address | The peer's key only accepts calls from listed addresses. | Ask the peer to add your Control Plane's address to the key. |
| The peer receives fewer indicators than expected | Only published indicators are served, within the collection and the circle's ceiling. | Publish them, or raise the circle's **Release ceiling**. |

## Next steps

- [Manage trusted circles and subscriptions](../produce/circles-and-subscriptions.md)
- [Add a source](../collect/add-a-source.md)
- [Working with other products](README.md)
