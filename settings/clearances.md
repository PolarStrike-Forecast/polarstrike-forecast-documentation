---
description: "Assign each user a Forecast role tier and TLP ceiling, including the first administrator in a new realm."
tags: [Forecast, Clearances, Access]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Assign clearances

Clearance is explicit. Unassigned users cannot read marked intelligence. Assigned users see only through their TLP ceiling and the organization or trusted circle scope that applies to them. Open **Administration** > **Settings** and select **Clearances**.

## Before you begin

* `forecast:admin_clearances` to set clearances (granted to `realm_owner` and `security_admin`). `forecast:read` shows the list. See [Permissions](../reference/permissions.md).
* The users must be active users of the realm. See the [platform documentation](/docs/platform/README.md).

## Assign the first administrator

In a realm with no clearance, the list shows **No clearances assigned**. The first assignment must be `admin` with a `TLP:RED` ceiling. It is the only time a user may assign a clearance to themselves.

1. Select **Set a clearance**.
2. Choose yourself in **User**, **Admin** in **Role tier** and **TLP:RED** in **TLP ceiling**.
3. Select **Save clearance**.

## Assign or change a clearance

1. Select **Set a clearance**, or select a user and then **Edit**.
2. Choose the **User** and the **Role tier**: **Analyst**, **Reviewer**, **Consumer** or **Admin**.
3. Choose the **TLP ceiling**, or keep the role default:

   | Role tier | Default ceiling |
   | --- | --- |
   | Consumer | TLP:GREEN |
   | Analyst | TLP:AMBER |
   | Reviewer | TLP:RED |
   | Admin | TLP:RED |

4. Select **Save clearance**.

<figure><picture><source srcset="../.gitbook/assets/forecast-settings-clearances-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-settings-clearances.png" alt="The Clearances tab listing users with their role tier and TLP ceiling"></picture><figcaption><p>Clearances in Forecast Settings.</p></figcaption></figure>

Filter the list by **Role** and **TLP ceiling**. Select a user to see **Identity** and **Access boundary** with the last change.

## Rules

* You cannot change your own clearance after the first assignment.
* You cannot grant a ceiling above your own.
* An unassigned user is read as `unassigned` with ceiling `none`.

## Troubleshooting

| Code | Cause and fix |
| --- | --- |
| `CLEARANCE_SELF_MODIFY_FORBIDDEN` | Ask another clearance administrator to change your clearance. |
| `CLEARANCE_CEILING_EXCEEDS_GRANTOR` | You cannot grant visibility above your own ceiling. |
| `CLEARANCE_ASSIGNMENT_REQUIRED` | You have no valid clearance yourself. |
| `CLEARANCE_USER_INVALID` | The user is not an active user of this realm. |
| `CLEARANCE_ROLE_INVALID`, `CLEARANCE_TLP_INVALID` | Use a listed role tier and TLP ceiling. |

## Related

* [Intelligence, markings and clearances](../concepts/intelligence-model.md)
* [Manage partner organizations](organizations.md)
* [Permissions](../reference/permissions.md)
