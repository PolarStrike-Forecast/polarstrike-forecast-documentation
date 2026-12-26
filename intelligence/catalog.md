---
description: "Read, add, publish, revoke and reinstate indicators, follow where each one was seen, and turn published indicators into an Atlas Detection Rule."
tags: [Forecast, Indicators]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Work with indicators

An indicator is a value to look for: an address, a domain, a link, an email address, a file hash or a Windows account. Sources bring most of them as **Staged**; a person or an automation rule publishes those worth acting on, and only published indicators are matched and shared.

| You want to | Read |
| --- | --- |
| Find indicators and read their scores | [Read the indicators](#read-the-indicators) |
| See where an indicator comes from and where it was seen | [Open an indicator](#open-an-indicator) |
| Add one indicator by hand | [Add an indicator](#add-an-indicator) |
| Publish, revoke, reinstate, edit or delete | [Change an indicator's state](#change-an-indicators-state) |
| Look for published indicators in your own Telemetry | [Watch indicators in Atlas](#watch-indicators-in-atlas) |

Open **Threat landscape**, then **Indicators**.

## Read the indicators

<figure><picture><source srcset="../.gitbook/assets/forecast-indicators-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-indicators.webp" alt="The Indicators page with the filters, the alert choice, Bulk action, Import, Add indicator and the list of indicators with their priority and status"></picture><figcaption><p>Indicators</p></figcaption></figure>

1. **Indicators**, **Observables** and **Infrastructure** switch between the indicators, the raw values seen in evidence, and the servers and networks attackers run.
2. **Type**, **Review status** and **Validity** keep the indicators of some kinds, those **Staged** or **Published**, and those **Active**, **Expiring in 7 days**, **Expired** or **Revoked**. **Search value or type** beside them finds an indicator by its value or its type.
3. **Alert me on** sends you a notification when new indicators are published at or above a severity and your clearance lets you read them. Many at once, such as an import, are one notification. It starts at **Alerts off**.
4. **Bulk action** runs one action on every indicator found. See [Run bulk actions and exports](../overview/jobs.md).
5. **Import** brings in a table, a file or a text. See [Import intelligence](../collect/import.md).
6. **Add indicator** adds one by hand. See [Add an indicator](#add-an-indicator).
7. **Priority** scores each indicator from 0 to 100 from its confidence, its severity, the reliability of its source, how fresh it is and how often it was seen. Point at the score to read its parts.

**Status** says whether the indicator is **Staged** or **Published**; one revoked or expired also reads **Not active**. **Sightings** counts where it was observed, and **Expires** when its validity ends. **Export** saves the indicators found as CSV, JSON or a STIX 2.1 bundle.

Tick rows to act on only those: **Bulk action**, **Export selection**, **Watch in SIEM** and **Delete drafts**.

## Open an indicator

<figure><picture><source srcset="../.gitbook/assets/forecast-indicator-sheet-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-indicator-sheet.webp" alt="The Indicator provenance sheet with the value, its source, the suggested attribution, the sightings and Publish"></picture><figcaption><p>Indicator provenance</p></figcaption></figure>

Select an indicator to open **Indicator provenance**.

1. **Open intelligence profile** opens the indicator's full page. Below it: the type and value, how many sightings it has, its marking, its verdict and its state.
2. **Suggested attribution.** Threat groups and campaigns connected to it in the graph, with why and how sure. **Inspect graph evidence** shows the connections behind a suggestion, and **Review relationship proposal** records the link.
3. **Sightings.** Where the indicator was observed or reported, newest first: a source run, an Atlas alert, a Node match or an Atlas Detection Rule built from Forecast.
4. **Publish** publishes a staged indicator; on a revoked one the button reads **Reinstate**. **More actions** holds **Enrich**, **Edit**, **Revoke** and **Delete**.

**Provider history**, under the value, lists what each enrichment provider found when it looked the value up. See [Configure enrichment providers](../collect/enrichment-providers.md).

## Add an indicator

<figure><picture><source srcset="../.gitbook/assets/forecast-indicator-add-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-indicator-add.webp" alt="The Add indicator sheet with the type, the value, the severity, the verdict and the TLP"></picture><figcaption><p>Add indicator</p></figcaption></figure>

1. **Type.** **IP**, **CIDR**, **Domain**, **URL**, **Email**, **MD5**, **SHA-1**, **SHA-256** or **Windows account SID**.
2. **Value.** Forecast checks that it matches the type. A value written so nobody opens it by accident is read as meant: `hxxps://` is `https://` and `[.]` is a dot.
3. **Severity.** **Low**, **Medium**, **High** or **Critical**.
4. **Verdict.** What the value is judged to be, for example malicious or suspicious.
5. **TLP.** Who it may be shared with.
6. **Add indicator** adds it as **Staged**.

A new indicator takes the default confidence and the default marking of Forecast Settings when you leave them out. A value that matches a list of known good values is tagged so, and automation rules run on it. See [Filter noise with known good values](../collect/warninglists.md) and [Automate indicator curation](../settings/automation-rules.md).

## Change an indicator's state

Open the indicator and use the action for its state. **Publish**, **Revoke**, **Reinstate** and **Delete** ask you to confirm first.

| Action | From | What it does |
| --- | --- | --- |
| **Publish** | Staged | The indicator is matched by Nodes and Atlas and can be shared with partners. |
| **Revoke** | Published | It stops matching at once, and partners who received it are told to withdraw it. Its history stays. |
| **Reinstate** | Revoked | It is matched and shared again. An expired validity is cleared. |
| **Edit** | Staged or published | Change its severity, verdict, confidence, TLP, tags and description. The value itself never changes. |
| **Delete** | Staged | The draft is removed. Published and revoked indicators are kept. |
| **Enrich** | Any | The enrichment providers add what they know about the value. See [Configure enrichment providers](../collect/enrichment-providers.md). |

A revoked indicator cannot be edited until it is reinstated. To change many at once, select them and choose **Bulk action**; to remove several drafts, choose **Delete drafts**. Revoking or reinstating an indicator that an Atlas Detection Rule was built from also changes or retires that rule.

## Watch indicators in Atlas

<figure><picture><source srcset="../.gitbook/assets/forecast-indicator-watch-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-indicator-watch.webp" alt="The Watch in SIEM sheet with the rule name, the severity and how often the rule runs"></picture><figcaption><p>Watch in SIEM</p></figcaption></figure>

With Atlas in the same deployment, tick published indicators and select **Watch in SIEM**.

1. **Rule name (optional).** What the Detection Rule is called. Forecast names it when you leave it empty.
2. **Severity.** **Auto (highest of the indicators)** or a fixed severity for the alerts the rule raises.
3. **Run every.** How often the rule searches your Telemetry: **1 minute**, **5 minutes**, **15 minutes** or **1 hour**.
4. **Create detection rule** sends the rule to Atlas.

The rule arrives in Atlas **Detection Rules** turned off, so you review it before you enable it. The sheet then shows the **Handoff receipt** and the **Generated StrikeQL**. One rule takes up to 500 indicators; staged, revoked and expired ones are left out. See [Use Forecast intelligence in Atlas](../other-products/atlas.md).

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read indicators and their sightings | `forecast:read` |
| Add, import, edit, enrich and delete indicators | `forecast:manage` |
| Publish and reinstate | `forecast:publish` |
| Revoke | `forecast:intelligence.revoke` |
| Export indicators | `forecast:share` |
| Create an Atlas Detection Rule | `forecast:manage` |

You can only give an indicator a marking up to your own Forecast clearance. See [Assign clearances](../settings/clearances.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The value is refused when you add it | It is not a value of the chosen type. | Choose the type the value really is. |
| **Publish** is missing on an indicator | It is already published, or you lack `forecast:publish`. | Read its **Status**. Ask for the permission. |
| Editing says revoked intelligence cannot change | The indicator is revoked. | **Reinstate** it first, then edit it. |
| **No eligible indicators** in **Watch in SIEM** | None of the ticked indicators is published and still valid. | Publish them first, or tick published ones. |
| **Not expressible as a telemetry match** in the receipt | Some indicators have no field to match in Telemetry. | Nothing to do. The rule watches the others. |

## Next steps

- [Run bulk actions and exports](../overview/jobs.md)
- [Review an intelligence profile](intelligence-profile.md)
- [Use Forecast intelligence in Atlas](../other-products/atlas.md)
