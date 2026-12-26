---
description: "Define who may receive intelligence: an audience's marking ceiling, purposes and handling, its recipients, and a preview of what the policy allows."
tags: [Forecast, Sharing, Audiences, TLP]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Define audiences and handling policy

An audience is a group of recipients with one handling policy: the most restricted marking it may receive, what it may use the intelligence for, and whether it may pass it on. Every destination, package, release and subscription names an audience, and Forecast checks its policy each time.

| You want to | Read |
| --- | --- |
| See the audiences and their policy | [Read the audiences](#read-the-audiences) |
| Create one | [Create an audience](#create-an-audience) |
| Add the people, organizations and subscribers in it | [Register recipients](#register-recipients) |
| Check a release before you make it | [Preview what the policy allows](#preview-what-the-policy-allows) |

Open **Sharing**, then **Audience policy**.

## Read the audiences

<figure><picture><source srcset="../.gitbook/assets/forecast-audiences-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-audiences.webp" alt="Audience policy in Sharing with the filters, New audience and each audience with its TLP ceiling, policy and protection"></picture><figcaption><p>Audience policy</p></figcaption></figure>

1. **Status**, **TLP ceiling** and **Protection** keep some audiences. **Search audiences** finds one by its name or its policy.
2. **New audience** creates one. See [Create an audience](#create-an-audience).
3. **Audience** names each one. Select a row to open it.
4. **TLP ceiling** is the most restricted marking the audience may receive. Nothing above it reaches the audience.
5. **Policy** sums up the purposes it may use intelligence for, its attribution and its redistribution.
6. **Protection** says whether deliveries to it must be encrypted (**Encryption required**) or not (**Standard transport**).

## Create an audience

<figure><picture><source srcset="../.gitbook/assets/forecast-audience-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-audience-new.webp" alt="The New audience sheet with the audience name, the TLP ceiling, the description, the allowed purposes, attribution and redistribution"></picture><figcaption><p>New audience</p></figcaption></figure>

Select **New audience**.

1. **Audience name.** A name your team recognizes.
2. **TLP ceiling.** The most restricted marking the audience may receive, from **TLP:CLEAR** to **TLP:RED**.
3. **Description.** Who is in the audience and what they need.
4. **Allowed purposes.** What the audience may use intelligence for: **Operational defense**, **Threat hunting**, **Vulnerability management**, **Strategic planning**, **Trusted sharing** or **Research**. A release for another purpose is refused.
5. **Attribution.** Whether a release must name where the intelligence comes from: **Required**, **Permitted** or **Prohibited**.
6. **Redistribution.** Whether the audience may pass it on: **Prohibited**, **Audience only** or **Permitted**. An audience that may not pass it on receives nothing through an outside destination.

Further down, **Encrypted delivery** allows only encrypted destinations, and **Handling tags** add handling instructions that travel with every release. **Create audience** saves it as active. When you edit it later, **Audience status** makes it inactive: an inactive audience cannot be chosen for a release.

## Register recipients

<figure><picture><source srcset="../.gitbook/assets/forecast-audience-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-audience.webp" alt="An audience opened, with its boundary, its handling policy and its recipient registry"></picture><figcaption><p>An audience</p></figcaption></figure>

Select an audience in the list.

1. **Audience boundary** shows its **Status**, its **TLP ceiling** and its **Description**.
2. **Handling policy** shows its **Purposes**, **Attribution**, **Redistribution**, **Encrypted delivery** and **Handling tags**.
3. **Recipient registry** lists who receives what the audience receives. A release is refused when no active recipient is cleared for it.
4. **Add recipient** adds one.
5. **More actions** holds **Delete**, which removes an audience that was never used. **Edit**, at the bottom right, changes the audience.

Each recipient in the registry has **Suspend**, **Edit** and **Remove**.

When you add a recipient, choose its **Recipient type**:

| Recipient type | Who it is |
| --- | --- |
| **Workspace user** | A person of this tenant. |
| **Organization** | A partner organization. See [Manage partner organizations](../settings/organizations.md). |
| **TAXII subscriber** | An API key that reads the Forecast TAXII server. |

Give each recipient a **TLP ceiling**, which may not be above the audience's, and a **Status**: **Active** or **Suspended**. Lower in the sheet, **Scheduled email destinations** sends a workspace member a **Daily** or **Weekly** digest of what the audience received; the member must agree under **My email digests** first. **Active releases** lists the approved packages that are still valid for the audience.

An audience that has releases, destinations, previews, subscriptions or packages cannot be deleted. Make it inactive instead.

## Preview what the policy allows

Open **Policy preview** in **Sharing** to check a release before anyone makes it. Choose the **Intelligence**, the **Audience**, the **Destination** and the **Purpose**, then select **Evaluate**. **Release readiness** says whether the policy allows the release, and **Policy reasons** says why not, for example when the audience does not allow that purpose or may not receive intelligence through an outside destination. Nothing is sent.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read audiences | `forecast:read` |
| Create, edit and delete audiences, register recipients, set email destinations and preview the policy | `forecast:share` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The name is refused | Another audience has that name. | Choose another name. |
| The recipient is refused | It is already registered in this audience. | Edit the recipient that is already there. |
| The audience cannot be deleted | It has releases or other history Forecast keeps. | Make it inactive in **Audience status**. |
| A release to the audience is refused | No active recipient is cleared for its marking, or the purpose is not allowed. | Add or reactivate a recipient, or check **Allowed purposes**. Use **Policy preview** to see the reason. |
| **Select an organization** offers nothing | No partner organization is registered. | Add one first. See [Manage partner organizations](../settings/organizations.md). |
| **Select an API key** offers nothing | No active API key may read the TAXII server. | Create one with the preset **Forecast TAXII subscriber key**, or ask an administrator for it. See [Create an API key](/docs/platform/identity/create-an-api-key.md). |

## Next steps

- [Set up a delivery destination](destinations.md)
- [Build and seal a package](packages.md)
- [Manage trusted circles and subscriptions](circles-and-subscriptions.md)
