---
description: "Group TAXII subscribers in a trusted circle with one handling limit, and set up subscriptions that publish to an audience on a schedule."
tags: [Forecast, Sharing, TAXII, Subscriptions]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Manage trusted circles and subscriptions

A trusted circle is a group of TAXII subscribers, such as partner organizations, that share one handling limit. A subscription publishes intelligence to an audience on a schedule: whatever matches its scope, in its format, through one destination, each time within the audience's policy.

| You want to | Read |
| --- | --- |
| Group TAXII subscribers under one limit | [Create a trusted circle](#create-a-trusted-circle) |
| Publish to an audience on a schedule | [Create a subscription](#create-a-subscription) |
| Pause, resume or renew a subscription | [Run a subscription](#run-a-subscription) |

## Create a trusted circle

<figure><picture><source srcset="../.gitbook/assets/forecast-circle-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-circle-new.webp" alt="The New Trusted Circle sheet with the circle name, the operating note and the release ceiling"></picture><figcaption><p>New Trusted Circle</p></figcaption></figure>

Open **Sharing**, then **Trusted circles**, and select **New circle**.

1. **Circle name.** A name the members recognize.
2. **Operating note.** Optional. Why the circle exists and how it shares.
3. **Release ceiling.** The most restricted marking its subscribers receive: **TLP:CLEAR**, **TLP:GREEN** or **TLP:AMBER**.

**Create circle** saves it. Then open the circle and select **Add subscriber** under **TAXII subscribers** to add a subscriber's API key from **Select an API key**. A subscriber belongs to one circle at most. A circle only narrows: the subscriber reads what its **TAXII collection** destination offers, and the destination shows the address. See [Add a destination](destinations.md#add-a-destination). **Remove subscriber** takes it out of the circle; its API key stays active. When somebody [rotates the key](/docs/platform/identity/create-an-api-key.md#check-or-rotate-a-key), the subscriber stays in the circle and in its audiences, and only needs the new secret.

The list keeps circles by **Release ceiling** and by **Membership**: **Has subscribers** or **No subscribers**. Subscribers read the Forecast TAXII server, which offers a collection of TLP:CLEAR intelligence and a collection up to TLP:AMBER, and never serves TLP:AMBER+STRICT or TLP:RED. A peer Forecast deployment reads it the same way. See [Federate with another Forecast deployment](../other-products/federation.md).

## Create a subscription

<figure><picture><source srcset="../.gitbook/assets/forecast-subscription-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-subscription-new.webp" alt="The New dissemination subscription sheet with the name, the purpose, the audience, the destination, the output format, the cadence and the match scope"></picture><figcaption><p>New dissemination subscription</p></figcaption></figure>

Open **Sharing**, then **Subscriptions**, and select **New subscription**.

1. **Name** and **Purpose.** What the subscription is and which of the audience's purposes it serves.
2. **Audience.** Who receives it. See [Define audiences and handling policy](audiences.md).
3. **Destination.** One of the audience's destinations that can take the format.
4. **Output format.** **STIX 2.1**, **MISP event**, **Forecast JSON**, **CSV** or **PolarStrike bundle**.
5. **Cadence.** **Near real time**, **Hourly**, **Daily** or **Weekly**.
6. **Match scope.** Which published intelligence it sends: a **Text query** and filters. **Match all** sends only what meets every filter, and **Require no open conflicts** leaves out records whose values are still disputed.

**Preview policy** checks the subscription against the audience's policy and shows the result under **Policy preview**. When the policy allows it, the button becomes **Create subscription**.

## Run a subscription

The **Subscriptions** list shows each one's **Contract**, its **Match scope**, its **Activity**, its **Outcomes**, its **Schedule** and its **State**. **Subscription state** keeps some of them, and **Search subscription, audience, or destination** finds one.

A run sends everything that matches and was not sent yet. When the destination does not answer for a record, Forecast tries it again after 10 minutes, then after 40 and 90 minutes and after 2 hours and 40 minutes. A record that the policy or the destination refuses is not sent again until it changes.

| Action | What it does |
| --- | --- |
| **Pause** | Stops publishing. Give a **Reason**. |
| **Resume** | Starts publishing again. |
| **Renew** | Sets a later end for the subscription. An expired subscription is paused until it is renewed. |

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read circles and subscriptions | `forecast:read` |
| Create and change circles and their subscribers | `forecast:share` |
| Create, pause, resume and renew subscriptions | `forecast:share` and `forecast:intelligence.publish` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The circle name is refused | Another circle has that name. | Choose another name. |
| The subscriber is refused | It already belongs to another circle. | Remove it from the other circle first. |
| **Select an API key** offers nothing | No active API key may read the TAXII server. | Create one with the preset **Forecast TAXII subscriber key**, or ask an administrator for it. See [Create an API key](/docs/platform/identity/create-an-api-key.md). |
| **Destination** offers nothing | The audience has no active destination that takes the chosen format. | Choose another format, or add a destination. See [Set up a delivery destination](destinations.md). |
| **Create subscription** does not appear | The policy preview refused the subscription. | Read **Policy preview**, then change the purpose, the audience or the scope. |
| A subscriber's TAXII client is refused a page | It asked for more than 1,000 objects at once. | Ask for 1,000 or fewer per page. |

## Next steps

- [Federate with another Forecast deployment](../other-products/federation.md)
- [Define audiences and handling policy](audiences.md)
- [Set up a delivery destination](destinations.md)
