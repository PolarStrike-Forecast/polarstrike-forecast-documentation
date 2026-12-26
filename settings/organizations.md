---
description: "Create partner organizations, add their members, and see what depends on an organization before you delete it."
tags: [Forecast, Organizations, Sharing]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Manage partner organizations

An organization is a boundary inside the tenant: intelligence it owns is visible to its members, within their clearance. Organizations also receive packages through audiences and consume requirements. The tenant stays the hard boundary; an organization only narrows who sees what inside it.

| You want to | Read |
| --- | --- |
| See the organizations | [Read the organizations](#read-the-organizations) |
| Add one | [Create an organization](#create-an-organization) |
| Add or remove people | [Manage members](#manage-members) |

Open **Settings** in the Forecast navigation, then **Settings**, then **Organizations**.

## Read the organizations

<figure><picture><source srcset="../.gitbook/assets/forecast-organizations-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-organizations.webp" alt="Organizations with New organization and each partner organization with its description and creation date"></picture><figcaption><p>Organizations</p></figcaption></figure>

1. **New organization** adds one. See [Create an organization](#create-an-organization).
2. **Organization** names each organization, with its slug below.
3. **Description** says who it is.

**Created** filters by when they were added. Select an organization to edit its name and description, manage its members, and read what depends on it.

## Create an organization

<figure><picture><source srcset="../.gitbook/assets/forecast-organization-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-organization-new.webp" alt="The New organization sheet with the slug, the name, the description and Add organization"></picture><figcaption><p>New organization</p></figcaption></figure>

Select **New organization**.

1. **Slug.** A short, permanent name in lowercase with hyphens. It cannot change later.
2. **Name.** The name people read.
3. **Description (optional).** Who the organization is.
4. **Add organization** creates it.

## Manage members

Select an organization. **Members** lists who belongs to it and their role in it.

1. Select **Add member**, choose the user, and choose **Member** or **Admin**. This role applies only to this organization.
2. Change a member's role in the list, or select **Remove**, then **Remove member**.

An organization keeps at least one administrator. Members still need a clearance to read marked intelligence. See [Assign clearances](clearances.md).

Below the members, **Organization dependencies** counts what refers to it: **Intelligence records**, **Reports**, **Sharing grants**, **Audience memberships** and **Requirement consumers**. **Delete** needs all of them to be reassigned or removed first.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read the organizations | `forecast:read` |
| Create, edit and delete organizations, and manage members | `forecast:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The slug is refused | Another organization has it. | Choose another slug. |
| **Assign another organization administrator first** | The member is its last administrator. | Make another member an administrator, then change this one. |
| **Delete** is refused | Records, reports, grants, audiences or requirements still refer to it. | Reassign or remove them, as **Organization dependencies** lists. |
| **Every user is already a member** | Nobody else can be added. | Add the user to the tenant first in **Identity & Access**. |

## Next steps

- [Assign clearances](clearances.md)
- [Define audiences and handling policy](../produce/audiences.md)
- [Manage trusted circles and subscriptions](../produce/circles-and-subscriptions.md)
