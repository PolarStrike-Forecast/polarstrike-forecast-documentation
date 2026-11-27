---
description: "Create a governed delivery destination, test its transport, activate it, and pause or retire it."
tags: [Forecast, Sharing, Destinations, TAXII]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Set up a delivery destination

A destination is a governed lane that delivers intelligence: a pull, a push, an export or a handoff to another PolarStrike product. A destination is bound to one audience and must pass a test before it can be activated. Open **Produce & Share** > **Sharing**, or press `g` then `d`. **Destinations** opens first.

## Before you begin

* A role with `forecast:share`. See [Permissions](../reference/permissions.md).
* An active audience. See [Define audiences and handling policy](audiences.md).
* For authenticated push destinations, credentials in the platform secret store. See the [platform documentation](/docs/platform/README.md).
* For a TAXII collection destination, a TAXII subscriber identity registered on the audience.

<figure><picture><source srcset="../.gitbook/assets/forecast-sharing-destinations-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-sharing-destinations.png" alt="The Sharing page with the Destinations view and the sharing tabs"></picture><figcaption><p>Sharing opens on the Destinations view.</p></figcaption></figure>

## Destination types

| Type | What it does |
| --- | --- |
| **TAXII collection** | A subscriber pulls from the Forecast TAXII 2.1 server with its API key. The **Collection ceiling** is **TLP:CLEAR only** (`tlp-clear`) or **Up to TLP:AMBER** (`tlp-amber`) |
| **MISP** | Pushes to a MISP instance |
| **Webhook** | Pushes to an HTTPS endpoint |
| **HTTP API** | Pushes to an HTTP API |
| **File export** | Writes an export file under an export reference |
| **PolarStrike product** | Hands packages to a product composed in this Control Plane, such as Atlas. See [Use Forecast intelligence in Atlas](../other-products/atlas.md) |

## Create and activate a destination

1. Select **New destination**.
2. Enter the **Destination name** and choose the **Governed audience** and **Destination type**.
3. Fill the type's fields: **Endpoint URL** or **Export reference**, **Destination TLP ceiling**, **Authentication** with stored secrets, **Verify TLS certificates**, **Timeout, seconds** and maximum attempts. For a TAXII collection, choose the **Subscriber API key** and the **Collection ceiling**. For a PolarStrike product, choose the **Receiving product**.
4. Save. The destination starts as **Draft**.
5. Select **Test**. The test proves the transport and authentication path; no intelligence is sent. **Latest test checks** lists each check.
6. When the test passed, select **Activate** (**Activate destination**).

Activation needs a passing test of the current configuration from the last 24 hours. Otherwise the button explains why, for example "Test the destination before activating it."

{% hint style="warning" %}
Turn off **Verify TLS certificates** only for an internal endpoint with a managed private certificate.
{% endhint %}

## Lifecycle

| State | Meaning |
| --- | --- |
| **Draft** | Not delivering. Test, then activate |
| **Active** | Delivering |
| **Paused** | Holding deliveries. **Resume** (**Resume destination**) restarts them |
| **Retired** | Terminal. **Retire** (**Retire destination**) cannot be undone |

The detail sheet shows **Readiness**, **Routing** (transport, audience, release ceiling), the **Delivery contract** (authentication, transport security, acknowledgement, retry model, timeout, maximum attempts) and **Activity**. Filter the list by **Destination type**, **Health** (**Healthy**, **Degraded**, **Failing**, **Unknown**) and **Lifecycle**.

## Troubleshooting

| Code | Cause and fix |
| --- | --- |
| `DELIVERY_DESTINATION_TEST_REQUIRED` | Test the destination before activating it. |
| `DELIVERY_DESTINATION_TEST_FAILED` | Fix the configuration and test again. The test names the failed check and its code. |
| `DELIVERY_DESTINATION_URL_BLOCKED` | The URL resolves to a blocked address such as `169.254.169.254`, or does not resolve. |
| `DELIVERY_DESTINATION_EXPORT_REF_INVALID` | The export reference contains a path such as `../`. |
| `DELIVERY_DESTINATION_PRODUCT_UNAVAILABLE` | No composed product registered that receiver. |
| `DELIVERY_DESTINATION_TRANSITION_INVALID` | The action does not apply, for example pausing a paused destination. |
| `DELIVERY_DESTINATION_RETIRED` | A retired destination accepts no action. Create a new one. |
| A delivery destination with that name already exists | Choose another name. |

## Related

* [Build and seal a package](packages.md)
* [Track deliveries and withdraw packages](deliveries.md)
* [Federate with another Forecast deployment](../other-products/federation.md)
