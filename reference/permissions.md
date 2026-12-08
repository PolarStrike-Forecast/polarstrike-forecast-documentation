---
description: "Every Forecast permission, what it allows, and which built-in roles hold it."
tags: [Forecast, Reference, Permissions]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Permissions

Every Forecast page and action checks a permission. An administrator grants permissions in roles under **Identity & Access**; the names below are the ones listed there under **Permissions**. A clearance is separate: the permission says what you may do, the clearance what you may read. See [Assign clearances](../settings/clearances.md).

| You want to | Read |
| --- | --- |
| Know what the built-in roles can do | [Built-in roles](#built-in-roles) |
| Find the permission behind an action | [The broad permissions](#the-broad-permissions) and the sections after it |
| Know what a bulk action needs | [Bulk actions](#bulk-actions) |
| Give someone one action and nothing more | [Grant one action](#grant-one-action) |

## Built-in roles

| Role | What it holds in Forecast |
| --- | --- |
| **Super Admin** | Every permission. |
| **Realm Owner** | Every Forecast permission. It is the only built-in role that reads and records source cost bands. |
| **Security Administrator** | Every Forecast permission except the source cost bands. |
| **Security Analyst** | Reads, curates, publishes and shares. It cannot review or approve others' work, revoke, release held records, administer clearances, or approve, publish or restore policy. |
| **Auditor** | Reads everything it is cleared for, and exports signed settings evidence. It changes nothing. |

In the tables below, **All four** means Realm Owner, Security Administrator, Security Analyst and Auditor. **Owner, Admin** means Realm Owner and Security Administrator. **Owner, Admin, Analyst** adds Security Analyst. Super Admin holds every permission and is not repeated.

## The broad permissions

These cover whole areas. The built-in roles hold them, and the fine-grained permissions in the next sections follow them.

| Permission | Allows | Built-in roles |
| --- | --- | --- |
| `forecast:read` | Open Forecast and read indicators, sources, sightings, sharing, settings, requirements, investigations, reports and your own jobs. Search in Discover. | All four |
| `forecast:manage` | Create and delete indicators, objects and sources, run investigations and requirements, write reports, manage organizations and the organizational context, start enrichment, and send Detection Rules to Atlas. | Owner, Admin, Analyst |
| `forecast:publish` | Publish staged indicators, objects and reports, reinstate them, and decide automation proposals. | Owner, Admin, Analyst |
| `forecast:review` | Review and approve others' work before it is published: reports, requirement answers, investigation reviews and event policies. | Owner, Admin |
| `forecast:share` | Manage audiences, destinations, trusted circles, packages and per-record grants. Export, download STIX and evaluate releases. | Owner, Admin, Analyst |
| `forecast:admin_clearances` | Set other people's clearances. | Owner, Admin |

## Intelligence

| Permission | Allows | Built-in roles |
| --- | --- | --- |
| `forecast:intelligence.read` | Read intelligence profiles, decisions and watches. | All four |
| `forecast:intelligence.create` | Add intelligence by hand. | Owner, Admin, Analyst |
| `forecast:intelligence.assert` | Add evidence, sightings, relationships, verdicts and attribution judgments. | Owner, Admin, Analyst |
| `forecast:intelligence.review` | Review claims, identity candidates and conflicts. | Owner, Admin, Analyst |
| `forecast:intelligence.resolve` | Edit a profile, override a signal, decide conflicts, merge, split and revert. | Owner, Admin, Analyst |
| `forecast:intelligence.publish` | Publish an intelligence version, decide publication approvals, deliver packages, and reinstate an identity. | Owner, Admin, Analyst |
| `forecast:intelligence.revoke` | Revoke indicators, objects and identities, and withdraw packages and reports. | Owner, Admin |
| `forecast:provenance.read` | Read source records, evidence and the exact source payloads. | All four |
| `forecast:integrity.verify` | Verify evidence digests and citations. | All four |
| `forecast:graph.read` | Read the relationships between intelligence in **Graph**. | All four |

## Sources

| Permission | Allows | Built-in roles |
| --- | --- | --- |
| `forecast:source.read` | Read sources, their runs and their health. | All four |
| `forecast:source.create` | Add a source. | Owner, Admin, Analyst |
| `forecast:source.edit` | Change a source's definition. | Owner, Admin, Analyst |
| `forecast:source.test` | Fetch a sample and validate a source. | Owner, Admin, Analyst |
| `forecast:source.secret.bind` | Choose the stored credential a source uses. | Owner, Admin, Analyst |
| `forecast:source.activate.request` | Mark a source ready and ask for its activation. | Owner, Admin, Analyst |
| `forecast:source.activate` | Activate a source. | Owner, Admin, Analyst |
| `forecast:source.manage` | Pause, resume and otherwise operate a source. | Owner, Admin, Analyst |
| `forecast:source.retire` | Retire a source. | Owner, Admin, Analyst |
| `forecast:source.import` | Import intelligence from a file or a text. | Owner, Admin, Analyst |
| `forecast:source.run` | Start, cancel, retry and replay source runs. | Owner, Admin, Analyst |
| `forecast:source.quarantine` | Release or reject records held for review. | Owner, Admin |
| `forecast:source.review` | Draw and review samples of a source's records. | Owner, Admin, Analyst |
| `forecast:source.security.read` | Read changes in a source's behavior. | All four |
| `forecast:source.security.review` | Challenge where a source's records came from. | Owner, Admin, Analyst |
| `forecast:source.contribution.read` | Compare what each source brings. | All four |
| `forecast:source.cost.read` | Read the cost band of a source contract. | Realm Owner |
| `forecast:source.cost.manage` | Record a new cost band. | Realm Owner |

## Requirements, investigations and reports

| Permission | Allows | Built-in roles |
| --- | --- | --- |
| `forecast:requirement.read` | Read requirements and the collection plan. | All four |
| `forecast:requirement.create`, `forecast:requirement.edit` | Create and change requirements. | Owner, Admin, Analyst |
| `forecast:requirement.activate`, `forecast:requirement.retire` | Activate and retire requirements. | Owner, Admin, Analyst |
| `forecast:requirement.match`, `forecast:requirement.answer` | Link evidence to a requirement and answer it. | Owner, Admin, Analyst |
| `forecast:requirement.manage` | Task collection and manage the requirement's work. | Owner, Admin, Analyst |
| `forecast:requirement.review` | Review a requirement answer. | Owner, Admin |
| `forecast:investigation.read` | Read investigations. | All four |
| `forecast:investigation.create`, `forecast:investigation.edit` | Open and change investigations. | Owner, Admin, Analyst |
| `forecast:investigation.analyze` | Record hypotheses, findings and evidence. | Owner, Admin, Analyst |
| `forecast:investigation.manage` | Assign and manage an investigation's work. | Owner, Admin, Analyst |
| `forecast:investigation.review.request` | Ask for a review. | Owner, Admin, Analyst |
| `forecast:investigation.review` | Review an investigation. | Owner, Admin |
| `forecast:investigation.close`, `forecast:investigation.reopen` | Close and reopen investigations. | Owner, Admin, Analyst |
| `forecast:investigation.export` | Export an investigation snapshot. | Owner, Admin, Analyst |
| `forecast:report.read` | Read reports. | All four |
| `forecast:report.create`, `forecast:report.edit` | Write and change reports. | Owner, Admin, Analyst |
| `forecast:report.review.request` | Ask for a review. | Owner, Admin, Analyst |
| `forecast:report.review`, `forecast:report.approve` | Review and approve a report. | Owner, Admin |
| `forecast:report.publish` | Release a report. | Owner, Admin, Analyst |
| `forecast:report.withdraw` | Withdraw a released report. | Owner, Admin |

## Sharing

| Permission | Allows | Built-in roles |
| --- | --- | --- |
| `forecast:destination.read` | Read destinations. | All four |
| `forecast:destination.create`, `forecast:destination.manage` | Add and change destinations. | Owner, Admin, Analyst |
| `forecast:destination.secret.bind` | Choose the stored credential a destination uses. | Owner, Admin, Analyst |
| `forecast:destination.test` | Test a destination. | Owner, Admin, Analyst |
| `forecast:destination.activate`, `forecast:destination.retire` | Activate and retire destinations. | Owner, Admin, Analyst |
| `forecast:package.read` | Read packages and deliveries. | All four |
| `forecast:package.create`, `forecast:package.edit` | Build and change packages. | Owner, Admin, Analyst |
| `forecast:package.preview`, `forecast:package.transform` | Check a package against the policy and prepare its content for the audience. | Owner, Admin, Analyst |
| `forecast:package.review.request` | Ask for a package review. | Owner, Admin, Analyst |
| `forecast:package.approve` | Approve a package. | Owner, Admin, Analyst |
| `forecast:package.deliver` | Deliver a sealed package. | Owner, Admin, Analyst |
| `forecast:package.withdraw` | Withdraw a package. | Owner, Admin |

## Automation, quality and jobs

| Permission | Allows | Built-in roles |
| --- | --- | --- |
| `forecast:automation.simulate` | Try automation rules on a made-up indicator. | All four |
| `forecast:automation.edit` | Create, change, enable, disable and delete automation rules and event policies. | Owner, Admin, Analyst |
| `forecast:automation.import` | Import playbooks. | Owner, Admin, Analyst |
| `forecast:automation.approve` | Approve an event policy. | Owner, Admin |
| `forecast:quality.read` | Read quality debt on Home. | All four |
| `forecast:quality.remediate` | Prepare remediation proposals. | Owner, Admin, Analyst |
| `forecast:quality.waive` | Ask for and review time-limited quality waivers. | Owner, Admin |
| `forecast:jobs.read` | Read every analyst's jobs, the delivery ledger and product handoffs. | All four |

## Settings and governance

| Permission | Allows | Built-in roles |
| --- | --- | --- |
| `forecast:settings.edit` | Draft and simulate policy changes and submit them for approval. | Owner, Admin, Analyst |
| `forecast:settings.approve` | Approve a policy version someone else drafted. | Owner, Admin |
| `forecast:settings.publish` | Publish or cancel an approved policy rollout. | Owner, Admin |
| `forecast:settings.restore` | Draft a restore from an earlier version. | Owner, Admin |
| `forecast:settings.export` | Export signed settings evidence. | Owner, Admin, Auditor |
| `forecast:settings.emergency` | Use the emergency stop and recover from it. | Owner, Admin |
| `forecast:retention.manage` | Create and release legal holds. | Owner, Admin |
| `forecast:reference.load` | Load the reference scenario. | Owner, Admin |

## Bulk actions

A bulk action needs the permission of the single action it repeats, and every record is checked again as it runs. See [Run bulk actions and exports](../overview/jobs.md).

| Bulk action | You need |
| --- | --- |
| **Publish (approve staged indicators)** | `forecast:publish` |
| **Revoke** | `forecast:intelligence.revoke` |
| **Expire now**, **Add tags**, **Add to investigation** | `forecast:manage` |
| **Release quarantined source records**, **Reject quarantined source records** | `forecast:source.quarantine` |
| **Accept conflicts as ambiguity**, **Dismiss conflicts** | `forecast:intelligence.resolve` |

Cancelling or retrying your own job needs `forecast:read`. Downloading an export needs `forecast:share`.

## Grant one action

The built-in roles receive each fine-grained permission through the broad one it belongs to. A role you create can hold a fine-grained permission alone, for example `forecast:report.publish` without `forecast:publish`, to allow that one action. Separation still applies: nobody approves their own work, and nobody grants a clearance above their own.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A button cannot be selected, and its tooltip names a permission | Your role does not hold it. | Ask an administrator to add it to your role. |
| A page or a tab is missing from the navigation | Your role holds none of the permissions it needs. | Ask for the read permission of that area. |
| You hold the permission but see no records | You have no clearance, or one below the records' marking. | Ask a clearance administrator. See [Assign clearances](../settings/clearances.md). |
| Approving your own work is refused | Approvals must come from someone else. | Ask a colleague who holds the approval permission. |

## Next steps

- [Assign clearances](../settings/clearances.md)
- [Before you begin](../get-started/before-you-begin.md)
- [Error codes](error-codes.md)
