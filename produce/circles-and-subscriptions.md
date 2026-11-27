---
description: "Group TAXII subscribers into trusted circles with one release ceiling, and set up recurring dissemination subscriptions."
tags: [Forecast, Sharing, TAXII, Subscriptions]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Manage trusted circles and subscriptions

A trusted circle binds TAXII subscriber identities to one outbound handling ceiling. A dissemination subscription is a recurring, policy-gated publication contract for an audience. Open **Produce & Share** > **Sharing** and select **Trusted circles** or **Subscriptions**.

## Before you begin

* A role with `forecast:share`. See [Permissions](../reference/permissions.md).
* API keys with the `taxii:read` scope for each subscriber, issued in the platform API key settings. See the [platform documentation](/docs/platform/README.md).
* An active audience for subscriptions. See [Define audiences and handling policy](audiences.md).

## Create a trusted circle

1. Select **Trusted circles**, then **New circle**.
2. Enter the **Circle name** and the release ceiling (TLP:CLEAR, TLP:GREEN or TLP:AMBER) and an operating note.
3. Save.
4. Open the circle and select **Add subscriber**. Choose an active `taxii:read` key in **Select an API key**.

Each subscriber identity belongs to one circle at most. **Remove** takes a subscriber out of the circle; the API key stays active. Filter circles by **Release ceiling** and **Membership** (**Has subscribers**, **No subscribers**).

Subscribers read the Forecast TAXII 2.1 server at `/taxii2/api/collections/`. It serves two collections and never exposes TLP:AMBER+STRICT or TLP:RED:

| Collection | Contents |
| --- | --- |
| `tlp-clear` | TLP:CLEAR indicators |
| `tlp-amber` | Indicators up to TLP:AMBER |

A peer Forecast deployment subscribes with its **Federated PolarStrike Forecast** source template. See [Federate with another Forecast deployment](../other-products/federation.md).

## Create a dissemination subscription

1. Select **Subscriptions**, then **New subscription**.
2. Enter the **Name** and **Purpose**, and choose the audience in **Select audience**.
3. Choose the **Output format**: **STIX 2.1**, **MISP event**, **Forecast JSON**, **CSV** or **Product bundle**.
4. Choose the **Cadence**: **Near real time**, **Hourly**, **Daily** or **Weekly**.
5. Define what it selects with a **Text query** and filters, and choose **Match all** if every filter must apply.
6. Run the **Policy preview**, then save.

Pause, resume or renew a subscription from its row. **Renew subscription** sets the next expiry boundary. An expired subscription returns to paused. Filter by **Subscription state**.

## Troubleshooting

| Message | Cause and fix |
| --- | --- |
| A Trusted Circle with that name already exists | Choose another name. |
| This TAXII subscriber already belongs to another Trusted Circle | Remove it from the other circle first. |
| `TAXII_LIMIT_INVALID` | A TAXII request asked for more than 1,000 objects per page. |

## Related

* [Federate with another Forecast deployment](../other-products/federation.md)
* [Define audiences and handling policy](audiences.md)
* [Set up a delivery destination](destinations.md)
