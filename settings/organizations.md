---
description: "Create partner organizations that own and share intelligence inside the realm, and manage their members."
tags: [Forecast, Organizations, Sharing]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Manage partner organizations

An organization is a sub-tenant ownership boundary inside the realm. Intelligence owned by an organization is visible to its members, subject to their TLP clearance. The realm stays the hard isolation boundary; an organization only narrows visibility inside it. Open **Administration** > **Settings** and select **Organizations**.

## Before you begin

* A role with `forecast:manage` to create organizations and manage members. `forecast:read` shows them. See [Permissions](../reference/permissions.md).
* Members need Forecast clearances. See [Assign clearances](clearances.md).

## Create an organization

1. Select **New organization**.
2. Enter the **Slug** (a stable identifier), the **Name** and an optional **Description**.
3. Select **Add organization**.

## Manage members

1. Select the organization. The detail shows **Members**, **Owned intelligence**, **Sharing references** and **Requirement consumers**.
2. Select **Add member**, choose the user and the role: **Member** or **Admin**. The organization role is local to the organization and separate from the platform roles.
3. Change a member's role from the members list, or **Remove** a member.

Organizations appear as recipients in audiences and as consumers of requirements. See [Define audiences and handling policy](../produce/audiences.md).

## Troubleshooting

| Message | Cause and fix |
| --- | --- |
| An organization with that slug already exists | Choose another slug. |
| Assign another organization administrator before changing this member's role | An organization keeps at least one administrator. |
| Reassign owned intelligence and remove sharing or requirement references before deleting this organization | The organization still owns intelligence or is referenced. |

## Related

* [Assign clearances](clearances.md)
* [Define audiences and handling policy](../produce/audiences.md)
