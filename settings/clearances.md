---
description: "Give each person a Forecast role tier and the highest marking they may read, starting with the first administrator."
tags: [Forecast, Clearances, TLP, Access]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Assign clearances

Clearance is explicit in Forecast. A person without a clearance cannot read marked intelligence. A person with one reads only up to their TLP ceiling, and only within the organizations and circles they belong to. Roles give the actions; the clearance gives the markings.

| You want to | Read |
| --- | --- |
| See who may read what | [Read the clearances](#read-the-clearances) |
| Give or change a clearance | [Set a clearance](#set-a-clearance) |
| Start a new tenant | [Assign the first administrator](#assign-the-first-administrator) |

Open **Settings** in the Forecast navigation, then **Settings**, then **Clearances**.

## Read the clearances

<figure><picture><source srcset="../.gitbook/assets/forecast-clearances-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-clearances.webp" alt="Clearances with the filters, Set a clearance and each user with their role tier and TLP ceiling"></picture><figcaption><p>Clearances</p></figcaption></figure>

1. **Role** keeps the people of one role tier.
2. **TLP ceiling** keeps the people of one ceiling.
3. **Set a clearance** gives one. See [Set a clearance](#set-a-clearance).
4. **Role** is the person's tier in Forecast: **Analyst**, **Reviewer**, **Consumer** or **Admin**.
5. **TLP ceiling** is the highest marking they may read.

Select a person to read or change their clearance.

## Set a clearance

<figure><picture><source srcset="../.gitbook/assets/forecast-clearance-set-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-clearance-set.webp" alt="The Set a clearance sheet with the user, the role tier, the TLP ceiling and Save clearance"></picture><figcaption><p>Set a clearance</p></figcaption></figure>

Select **Set a clearance**.

1. **User.** An active user of the tenant.
2. **Role tier.** **Analyst**, **Reviewer**, **Consumer** or **Admin**.
3. **TLP ceiling.** The highest marking they may read. It starts at **TLP:AMBER**.
4. **Save clearance** keeps it. Lowering a ceiling hides the higher-marked intelligence from them at once.

## Assign the first administrator

In a tenant with no clearance yet, the first one is fixed to **Admin** with **TLP:RED**, and it is the only time you may give a clearance to yourself. Select **Set a clearance**, choose yourself, and select **Save clearance**.

After that, nobody can change their own clearance, and nobody can grant a ceiling above their own.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read the clearances | `forecast:read` |
| Set and change clearances | `forecast:admin_clearances` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Save clearance** cannot be selected on your own clearance | Clearance administrators cannot change their own. | Ask another clearance administrator. |
| The ceiling is refused | It is above your own ceiling. | Choose a lower ceiling, or ask someone with a higher one. |
| The clearance is refused because you have none | You have no valid clearance yourself. | Ask a clearance administrator for one. |
| The user is refused | They are not an active user of this tenant. | Check the user in **Identity & Access**. |
| A person cannot see intelligence they should | Their ceiling is below its marking, or they are outside its organization or circle. | Raise the ceiling, or add them to the organization. See [Manage partner organizations](organizations.md). |

## Next steps

- [Intelligence, markings and clearances](../concepts/intelligence-model.md)
- [Manage partner organizations](organizations.md)
- [Permissions](../reference/permissions.md)
