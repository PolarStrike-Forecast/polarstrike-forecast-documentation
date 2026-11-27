---
description: "Define audiences with a TLP ceiling, permitted purposes and handling rules, register recipients, and preview publication policy."
tags: [Forecast, Sharing, Audiences, Policy]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Define audiences and handling policy

An audience is a governed set of recipients with one handling policy: how restricted intelligence may be, what it may be used for, and how it may travel. Every release, destination and package names an audience. Open **Produce & Share** > **Sharing** and select **Audience policy**.

## Before you begin

* A role with `forecast:share` to create and change audiences. `forecast:read` shows them. See [Permissions](../reference/permissions.md).
* For organization recipients, a partner organization. See [Manage partner organizations](../settings/organizations.md).
* For TAXII recipients, an API key with the `taxii:read` scope. See the [platform documentation](/docs/platform/README.md).

## Create an audience

1. Select **New audience**.
2. Enter the **Audience name** and **Description**.
3. Set the **TLP ceiling**. Nothing above it reaches the audience.
4. Choose the **Purposes** it may use intelligence for: `operational_defense`, `threat_hunting`, `vulnerability_management`, `strategic_planning`, `trusted_sharing`, `research`.
5. Set **Attribution**, **Redistribution** (**Permitted**, **Prohibited** or **Audience only**), **Encrypted delivery** (**Encryption required** or **Standard transport**) and **Handling tags**.
6. Save. The **Status** is **Active**, **Inactive** or **Suspended**.

## Register recipients

In **Recipient registry**, add recipients by **Recipient type**:

| Type | Picker |
| --- | --- |
| Workspace user | A user of this realm |
| Organization | **Select an organization** |
| TAXII subscriber | **Select an API key**, an active key with the `taxii:read` scope |

**Remove** removes a recipient. An audience with approval, destination, preview, subscription or package history cannot be deleted; deactivate it instead.

## Preview publication policy

Select **Policy preview** to test a release before you make it. Choose the intelligence, an audience, a destination and a purpose. The preview reports whether the current policy allows it and why not, for example "This audience does not permit the selected purpose." or "This audience prohibits redistribution to external destinations."

**Active releases** on the audience lists what is currently released to it. **Digest** (needs `forecast:share`) shows the intelligence the audience can receive within its ceiling.

## Troubleshooting

| Message or code | Cause and fix |
| --- | --- |
| An audience with that name already exists | Choose another name. |
| That audience member already exists | The recipient is already registered. |
| Deactivate this audience instead | The audience has retained history and cannot be deleted. |
| `CLEARANCE_ASSIGNMENT_REQUIRED` | You need a clearance to read an audience digest. |

## Related

* [Set up a delivery destination](destinations.md)
* [Build and seal a package](packages.md)
* [Manage trusted circles and subscriptions](circles-and-subscriptions.md)
