---
description: "Create automation rules that tag, score, mark or publish matching indicators as they arrive, try them first, and set local event policies and playbooks."
tags: [Forecast, Automation, Indicators]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Automate indicator curation

An automation rule curates indicators as they arrive from sources, imports or by hand: it adds tags, sets the confidence, the severity or the marking, or publishes them. Matching rules run in priority order, once for each new indicator, and a source that reports the indicator again leaves what they set. A rule only makes a marking stricter. Rules change the indicator only; they never delete anything.

| You want to | Read |
| --- | --- |
| See the rules and what they did | [Read the rules](#read-the-rules) |
| Add a rule | [Create a rule](#create-a-rule) |
| Try the rules on a made-up indicator | [Simulate before enabling](#simulate-before-enabling) |
| Act on events without an analyst | [Set event policies and playbooks](#set-event-policies-and-playbooks) |
| Decide a publication a rule asked for | [Decide automation proposals](#decide-automation-proposals) |

Open **Settings** in the Forecast navigation, then **Settings**, then **Automation rules**.

## Read the rules

<figure><picture><source srcset="../.gitbook/assets/forecast-automation-rules-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-automation-rules.webp" alt="Automation rules with the tabs, the filters, Simulate, New rule and each rule with its status, priority, conditions, actions and matches"></picture><figcaption><p>Automation rules</p></figcaption></figure>

1. **Rules**, **Event policy** and **Playbooks** switch between the indicator rules, the local event policies and the imported playbooks.
2. **Status** and **Publishing** keep the **Enabled** or **Disabled** rules, and those that **Auto-publish** or **Curate only**.
3. **Simulate** tries the rules on a made-up indicator. See [Simulate before enabling](#simulate-before-enabling).
4. **New rule** adds one. See [Create a rule](#create-a-rule).
5. **When** says which indicators a rule matches.
6. **Then** says what it does to them.

**Priority** sets the order, lowest first, and **Matches** counts the indicators each rule changed. Select a rule to read its **Conditions**, **Actions** and **Execution**, or to edit, enable, disable or delete it.

## Create a rule

<figure><picture><source srcset="../.gitbook/assets/forecast-automation-rule-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-automation-rule-new.webp" alt="The New rule sheet with the rule name, the priority, the conditions on an indicator, the tags to add and Auto-publish"></picture><figcaption><p>New rule</p></figcaption></figure>

Select **New rule**.

1. **Rule name.** What it does, in a few words.
2. **Priority (lower runs first).** Its place in the order.
3. **When an indicator…** The conditions: **Is one of these types**, **Confidence at least**, **Carries any of these tags**, **Value contains** or **Value regular expression**. **Match conditions** says whether all or any must hold.
4. **Add tags.** The tags it puts on matching indicators. **Set confidence**, **Set severity** and **Set TLP** change those too; blank keeps the value.
5. **Auto-publish.** **No, stage for review** leaves them for an analyst. **Yes, publish immediately (trusted only)** publishes them.

**Create rule** saves it. A rule that publishes counts only if its author may publish.

## Simulate before enabling

Select **Simulate**, describe a made-up indicator by its type, value, confidence and tags, and select **Run simulation**. **Simulation result** shows which rules matched and what each would change, or **No rules matched**. Nothing is saved. Use documentation values for the test, such as `203.0.113.45` or `login.example.com`.

The **Automation limits** policy asks for a simulation before an event policy is approved, sets the daily budget of automated actions (1,000), and holds the kill switch that stops them all. Each tag, confidence, severity, marking and publication that a rule sets takes one action. Indicators that arrive after the budget is spent stay as they arrived, so raise it before you enable a rule that matches much of what a large source brings. See [Change Forecast policy](policy.md).

## Set event policies and playbooks

**Event policy** acts on an event without an analyst. **New event policy** names it, picks what starts it and what it does, and saves it as a draft that another person approves before it acts.

| When | It can |
| --- | --- |
| **Sighting recorded** | Notify the author, enrich the sighted indicator, link evidence to a requirement or an investigation, or propose a handoff for review. |
| **Entity version created** | Notify the author, link evidence, or propose a handoff for review. |
| **Feed-backed source run failed** | Notify the author, or propose a handoff for review. |
| **Requirement match recorded** | Notify the author, link evidence, or propose a handoff for review. |

**Playbooks** imports a CACAO 2.0 playbook as a JSON file up to 256 KiB to read its steps and try it on a made-up indicator. Steps Forecast cannot run stay for reading only.

## Decide automation proposals

When a rule asks to publish an indicator whose confidence is below the approval threshold of the **Automation limits** policy, Forecast holds it and asks a person on Home. **Accept** publishes it with every check of a manual publication; **Reject** needs a reason. See [Read the Home view](../overview/home.md).

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read the rules and simulate | `forecast:read` |
| Create, edit, enable, disable and delete rules, event policies and playbooks | `forecast:automation.edit` |
| Approve an event policy | `forecast:automation.approve` |
| Accept or reject an automation proposal | `forecast:publish` |

A rule may not set a marking above your own clearance. See [Assign clearances](clearances.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The name is refused | Another rule has that name. | Choose another name. |
| The marking is refused | The rule sets a marking above your clearance. | Choose a lower marking, or ask for a higher clearance. |
| A condition is refused | A type is unknown, or the confidence is not between 0 and 100. | Correct the condition. |
| **Then** says publishing is blocked | The author of the rule may not publish. | Have someone who may publish save the rule. |
| Rules stop acting | The daily budget is spent, or the kill switch is on. | Wait for tomorrow, or ask an administrator. |
| The proposal is already decided | Someone decided it while you were reading. | Reload Home. |

## Next steps

- [Filter noise with known good values](../collect/warninglists.md)
- [Work with indicators](../intelligence/catalog.md)
- [Change Forecast policy](policy.md)
