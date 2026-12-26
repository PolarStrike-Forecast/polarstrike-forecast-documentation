---
description: "Watch an identity, a saved search or a workflow record, and read every change each watch matched."
tags: [Forecast, Watches, Notifications]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Watch intelligence for changes

A watch tells you when something you care about changes: new evidence about an actor, a sighting of an indicator, a decision, a publication. Watches are personal: each one belongs to the analyst who started it, and it reports only changes made by others after it started.

| You want to | Read |
| --- | --- |
| Start watching an identity | [Start a watch](#start-a-watch) |
| See your watches | [Read your watches](#read-your-watches) |
| See what a watch matched | [Read the matches](#read-the-matches) |
| Watch a search, a requirement, a report, a source or a destination | [Watch searches and workflow](#watch-searches-and-workflow) |

## Start a watch

<figure><picture><source srcset="../.gitbook/assets/forecast-watch-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-watch-new.webp" alt="The Watch intelligence sheet with what to be told about, the severity to be notified at and when the watch expires"></picture><figcaption><p>Watch intelligence</p></figcaption></figure>

Open the intelligence profile of the actor, campaign, indicator or other record, and select **Watch**.

1. **Notify me about.** The changes that count: **New evidence**, **New versions**, **Conflicts opened or decided**, **Sightings**, **Verdicts**, **Relationship changes**, **Revocation, merge and split**, **Signal overrides** and **Publications**.
2. **Notify at or above.** The lowest severity that notifies you. Changes below it are still recorded.
3. **Expires (optional).** When the watch ends by itself.

**Start watching** starts it, and the button on the profile becomes **Watching**. To change or end it, select **Watching**: **Save watch** keeps your changes, and **Stop watching** ends the watch.

## Read your watches

<figure><picture><source srcset="../.gitbook/assets/forecast-watches-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-watches.webp" alt="Intelligence watches with each watched identity, what it watches for, the severity it notifies at, its state and its matches"></picture><figcaption><p>Intelligence watches</p></figcaption></figure>

Open **Analysis**, then **Watches**.

1. **Searches and workflow** lists your watches on saved searches and workflow records. **Intelligence** lists your watches on identities.
2. **Credential phishing campaign** is one watched identity, with its type below. Select a name to open its profile.
3. **Watching for** lists the changes that count.
4. **Notify at** is the lowest severity that notifies you.
5. **Matches** counts the changes the watch matched, and when it last matched. Select a row to read them.

**State** says whether the watch is **Active**, **Expired** or **Disabled**. The search box and the **Notify at** filter above the list narrow it.

## Read the matches

<figure><picture><source srcset="../.gitbook/assets/forecast-watch-matches-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-watch-matches.webp" alt="The matches of one watch, with each change, what triggered it, its severity, whether you were notified and when it happened"></picture><figcaption><p>Watch matches</p></figcaption></figure>

1. **Change** says what happened, with its detail.
2. **Trigger** is the kind of change that matched.
3. **Notification** says whether you were notified, whether the change was below your severity and only recorded, or whether the notification failed.
4. **Open profile** opens the watched identity.

**Severity** and **Happened** say how serious the change was and when it happened.

## Watch searches and workflow

On **Searches and workflow**, **Start a watch** watches a saved search, a requirement, a report, a source or a destination. Choose the **Type** and the **Subject**, when to **Notify** you, and what to **Watch for**. The list shows each watch's **Subject**, **Type**, what it **Watches for**, whom it **Notifies** and when it was **Last checked**.

A watch on a saved search looks at every record the search finds for you, whatever the time range of the search. It tells you when a record joins or leaves them. With **Every change, including revisions** it also tells you when one of them changed.

Other notifications are set elsewhere: **Alert me on** on **Indicators** tells you about new indicators at or above a severity. See [Work with indicators](catalog.md).

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Watch identities and read your watches | `forecast:intelligence.read` |

You also need a clearance at or above the marking of what you watch. See [Assign clearances](../settings/clearances.md). Whether watch changes send a notification at all is set in the **Notifications** policy. See [Change Forecast policy](../settings/policy.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No watches** | You watch nothing yet. | Open a profile and select **Watch**. |
| **No matches yet** | Nobody else changed the identity since the watch started. | Wait; your own changes never match. |
| A match says it was only recorded | The change was below **Notify at or above**. | Lower the severity of the watch. |
| A watch shows **Expired** | Its expiry passed. | Select **Watching** on the profile and give a later expiry. |
| You are not notified of any match | Watch notifications are turned off for the tenant, or in your notification preferences. | Ask an administrator, or check your preferences. |

## Next steps

- [Review an intelligence profile](intelligence-profile.md)
- [Search intelligence in Discover](search.md)
- [Work with indicators](catalog.md)
