---
description: "Follow one record from a source run through the source's rules, the evidence and the decisions people take, to publication and sharing."
tags: [Forecast, Concepts, Sources, Sharing]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# From collection to sharing

Every piece of intelligence in Forecast follows the same path: a source collects it, the source's rules decide whether it is admitted, people decide what is unclear, and sharing delivers what is ready. Each step leaves a record you can open later.

| You want to know | Read |
| --- | --- |
| What happens to one record | [The path of one record](#the-path-of-one-record) |
| How a source goes from draft to running | [The life of a source](#the-life-of-a-source) |
| Who may do each step | [Who can do what](#who-can-do-what) |

## The path of one record

1. **Source runs.** An active source runs on its interval, or when someone selects **Run now**. The Control Plane fetches it and records each stage of the run. See [Operate sources and runs](../collect/operate-sources.md).
2. **Rules check.** The source's rules decide for each record: drop duplicates, reject what is invalid, hold what carries an unknown marking. Held records wait under **Held for review**.
3. **Evidence.** Each admitted record is kept exactly as it came. Forecast reads the claims in it, links them to the record they describe and opens a conflict where sources disagree.
4. **Decisions.** **Needs you** on Home collects everything that waits for a person: held records, conflicts, unclear identities, possible duplicates, approvals and failures. Lists of known good values and automation rules take the routine decisions. See [Filter noise with known good values](../collect/warninglists.md) and [Automate indicator curation](../settings/automation-rules.md).
5. **Publish.** A person or an automation rule publishes what is worth acting on. Published indicators are matched by Nodes and Atlas.
6. **Share.** Requirements, investigations and reports turn the intelligence into answers, and a package or a destination delivers it. Every delivery has a receipt, and a withdrawal reaches the destinations that can take it back. See [Build and seal a package](../produce/packages.md).

## The life of a source

A source is a definition with versions and states. You create it as a draft, preview a sample of what it sends, validate it and mark it ready, and then it is activated, with an approval when Forecast Settings ask for one. Validating it never activates it by itself.

| State | Means |
| --- | --- |
| **Draft** | Being written. Each save makes a new version of its settings. |
| **Ready** | Its last validation passed or warned, and someone marked it ready. |
| **Activation requested** | Waiting for someone to activate it, because Forecast Settings ask for an approval. |
| **Active** | Runs on its interval. |
| **Paused** | Not scheduled. A paused source can be changed; saving sends it back through validation. |
| **Quarantined** | Stopped at once, for example because its records may be poisoned. Its evidence and runs stay for review. **Restore to paused** brings it back. |
| **Retired** | Stopped for good. Its history stays. |

Every change of state records the version it applies to, who made it and why. See [Add a source](../collect/add-a-source.md).

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| Step | You need |
| --- | --- |
| Create, edit and validate a source | `forecast:source.create`, `forecast:source.edit` and `forecast:source.test` |
| Activate a source | `forecast:source.activate` |
| Run a source, cancel, retry or replay a run | `forecast:source.run` |
| Release or reject held records | `forecast:source.quarantine` |
| Decide conflicts and identities | `forecast:intelligence.resolve` |
| Publish staged indicators | `forecast:publish` |
| Publish an intelligence profile | `forecast:intelligence.publish` |
| Build packages and manage destinations | `forecast:share` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A run brought records but no new intelligence | The source's rules held them, or they repeat what Forecast already holds. | Read the run's counts. See [Operate sources and runs](../collect/operate-sources.md). |
| A profile does not change after new evidence | The new claim contradicts others, so it opened a conflict. | Decide the conflict. See [Resolve identities and conflicts](../intelligence/identity-and-conflicts.md). |
| Collected indicators are not matched | They are still **Staged**. | Publish them. See [Work with indicators](../intelligence/catalog.md). |

## Next steps

- [Add a source](../collect/add-a-source.md)
- [Operate sources and runs](../collect/operate-sources.md)
- [Read the Home view](../overview/home.md)
