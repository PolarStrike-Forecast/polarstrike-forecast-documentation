---
description: "Follow a record from a source run through policy, the evidence ledger and analysis to a delivered package."
tags: [Forecast, Concepts, Sources, Sharing]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# From collection to sharing

Every piece of intelligence in Forecast follows the same path: a governed source collects it, policy decides whether it is admitted, analysts review it, and a package or lane delivers it. Each step leaves evidence that you can open later.

## The path of one record

1. **Collect.** An active source runs on its interval, or when you select **Run now**. The Control Plane fetches the endpoint and records each stage: connect, collect, parse, map, policy, persist and downstream.
2. **Apply policy.** The source's saved policy decides per record: deduplicate, reject invalid records, quarantine unknown markings. Records outside the policy are rejected or held in quarantine. Admitted records that needed a repair carry the tag `forecast:policy-flagged`.
3. **Record evidence.** Each admitted record becomes an immutable source record. Forecast derives assertions from it, resolves canonical identities and opens conflicts where assertions contradict.
4. **Curate.** Warninglists tag known-good values `warninglist`. Automation rules add tags, set confidence, severity or TLP, and can publish trusted matches.
5. **Decide.** The Work Queue collects every decision that blocks trusted use: quarantined records, conflicts, identity reviews, duplicates, approvals and failures.
6. **Analyze and produce.** Requirements state what you need to know. Investigations test hypotheses against evidence. Reports turn accepted findings into finished intelligence.
7. **Share.** A sealed package, a destination or a product lane delivers the result. Every delivery has a receipt, and withdrawal propagates to the destinations that support it.

## Source lifecycle

A source is a versioned definition with an explicit lifecycle. Validation never activates a source by itself.

<figure><picture><source srcset="../.gitbook/assets/forecast-source-lifecycle-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-source-lifecycle.svg" alt="Source states draft, ready, activation_requested, active and paused, with quarantined returning to paused and retired as the terminal state."></picture><figcaption><p>Source lifecycle and the Console action for each transition.</p></figcaption></figure>

| State | Meaning |
| --- | --- |
| `draft` | Editable. Each **Save draft** creates a new configuration version. |
| `ready` | The latest validation passed or warned, and an operator marked it ready. |
| `activation_requested` | Waiting for activation, because `forecast.collection` `connector_approval_required` is on (the default). |
| `active` | Runs on its interval. |
| `paused` | Scheduling stopped. A paused source can be revised; saving returns it to the validation path. |
| `quarantined` | New downstream use stopped. Evidence and run history stay for poisoning review. **Restore to paused** returns it. |
| `retired` | Terminal. Scheduling stops and history is kept. |

Every transition records the configuration version it applies to, the actor, a reason and an idempotency receipt.

## What each step needs

| Step | Permission |
| --- | --- |
| Create, edit, validate and change the lifecycle of a source | `forecast:manage` |
| Start a run, cancel it, retry a stage or replay | `forecast:source.run` |
| Release or reject a quarantined record | `forecast:source.quarantine` |
| Resolve conflicts and identities | `forecast:intelligence.resolve` |
| Publish staged indicators and objects | `forecast:publish` |
| Publish an intelligence version | `forecast:intelligence.publish` |
| Manage audiences, destinations and packages | `forecast:share` |

## Related

* [Add a source](../collect/add-a-source.md)
* [Operate sources and runs](../collect/operate-sources.md)
* [Resolve work in the Work Queue](../overview/work-queue.md)
* [Build and seal a package](../produce/packages.md)
