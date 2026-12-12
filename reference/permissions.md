---
description: "Every Forecast permission, what it allows, and which built-in roles hold it."
tags: [Forecast, Reference, Permissions]
publishedAt: "2026-11-20"
updatedAt: "2026-12-08"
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
| **Platform administrator** | Every permission, in every realm. |
| **Realm administrator** | Every Forecast permission in its realm. It is the only built-in role that reads and records source cost bands. |
| **Security engineer** | Every Forecast permission except the source cost bands: feeds and sources, curation, publication, sharing and Forecast settings. |
| **Security analyst** | Reads indicators and intelligence it is cleared for, verifies evidence, tries automation rules, and works investigations: opens, analyzes, closes and exports them and asks for reviews. It changes no configuration, publishes nothing and approves nothing. |

In the tables below, **All three** means Realm administrator, Security engineer and Security analyst. **Admin, Engineer** means Realm administrator and Security engineer. **Admin, Engineer, Analyst** adds Security analyst. The Platform administrator holds every permission and is not repeated.

## The broad permissions

These cover whole areas. The built-in roles hold them, and the fine-grained permissions in the next sections follow them.

| Permission | Allows | Built-in roles |
| --- | --- | --- |
| `forecast:read` | Open Forecast and read indicators, sources, sightings, sharing, settings, requirements, investigations, reports and your own jobs. Search in Discover. | All three |
| `forecast:manage` | Create and delete indicators, objects and sources, run investigations and requirements, write reports, manage organizations and the organizational context, start enrichment, and send Detection Rules to Atlas. | Admin, Engineer |
| `forecast:publish` | Publish staged indicators, objects and reports, reinstate them, and decide automation proposals. | Admin, Engineer |
| `forecast:review` | Review and approve others' work before it is published: reports, requirement answers, investigation reviews and event policies. | Admin, Engineer |
| `forecast:share` | Manage audiences, destinations, trusted circles, packages and per-record grants. Export, download STIX and evaluate releases. | Admin, Engineer |
| `forecast:admin_clearances` | Set other people's clearances. | Admin, Engineer |

## Intelligence

| Permission | Allows | Built-in roles |
| --- | --- | --- |
| `forecast:intelligence.read` | Read intelligence profiles, decisions and watches. | All three |
| `forecast:intelligence.create` | Add intelligence by hand. | Admin, Engineer |
| `forecast:intelligence.assert` | Add evidence, sightings, relationships, verdicts and attribution judgments. | Admin, Engineer |
| `forecast:intelligence.review` | Review claims, identity candidates and conflicts. | Admin, Engineer |
| `forecast:intelligence.resolve` | Edit a profile, override a signal, decide conflicts, merge, split and revert. | Admin, Engineer |
| `forecast:intelligence.publish` | Publish an intelligence version, decide publication approvals, deliver packages, and reinstate an identity. | Admin, Engineer |
| `forecast:intelligence.revoke` | Revoke indicators, objects and identities, and withdraw packages and reports. | Admin, Engineer |
| `forecast:provenance.read` | Read source records, evidence and the exact source payloads. | All three |
| `forecast:integrity.verify` | Verify evidence digests and citations. | All three |
| `forecast:graph.read` | Read the relationships between intelligence in **Graph**. | All three |

## Sources

| Permission | Allows | Built-in roles |
| --- | --- | --- |
| `forecast:source.read` | Read sources, their runs and their health. | All three |
| `forecast:source.create` | Add a source. | Admin, Engineer |
| `forecast:source.edit` | Change a source's definition. | Admin, Engineer |
| `forecast:source.test` | Fetch a sample and validate a source. | Admin, Engineer |
| `forecast:source.secret.bind` | Choose the stored credential a source uses. | Admin, Engineer |
| `forecast:source.activate.request` | Mark a source ready and ask for its activation. | Admin, Engineer |
| `forecast:source.activate` | Activate a source. | Admin, Engineer |
| `forecast:source.manage` | Pause, resume and otherwise operate a source. | Admin, Engineer |
| `forecast:source.retire` | Retire a source. | Admin, Engineer |
| `forecast:source.import` | Import intelligence from a file or a text. | Admin, Engineer |
| `forecast:source.run` | Start, cancel, retry and replay source runs. | Admin, Engineer |
| `forecast:source.quarantine` | Release or reject records held for review. | Admin, Engineer |
| `forecast:source.review` | Draw and review samples of a source's records. | Admin, Engineer |
| `forecast:source.security.read` | Read changes in a source's behavior. | All three |
| `forecast:source.security.review` | Challenge where a source's records came from. | Admin, Engineer |
| `forecast:source.contribution.read` | Compare what each source brings. | All three |
| `forecast:source.cost.read` | Read the cost band of a source contract. | Realm administrator |
| `forecast:source.cost.manage` | Record a new cost band. | Realm administrator |

## Requirements, investigations and reports

| Permission | Allows | Built-in roles |
| --- | --- | --- |
| `forecast:requirement.read` | Read requirements and the collection plan. | All three |
| `forecast:requirement.create`, `forecast:requirement.edit` | Create and change requirements. | Admin, Engineer |
| `forecast:requirement.activate`, `forecast:requirement.retire` | Activate and retire requirements. | Admin, Engineer |
| `forecast:requirement.match`, `forecast:requirement.answer` | Link evidence to a requirement and answer it. | Admin, Engineer |
| `forecast:requirement.manage` | Task collection and manage the requirement's work. | Admin, Engineer |
| `forecast:requirement.review` | Review a requirement answer. | Admin, Engineer |
| `forecast:investigation.read` | Read investigations. | All three |
| `forecast:investigation.create`, `forecast:investigation.edit` | Open and change investigations. | Admin, Engineer, Analyst |
| `forecast:investigation.analyze` | Record hypotheses, findings and evidence. | Admin, Engineer, Analyst |
| `forecast:investigation.manage` | Assign and manage an investigation's work. | Admin, Engineer, Analyst |
| `forecast:investigation.review.request` | Ask for a review. | Admin, Engineer, Analyst |
| `forecast:investigation.review` | Review an investigation. | Admin, Engineer |
| `forecast:investigation.close`, `forecast:investigation.reopen` | Close and reopen investigations. | Admin, Engineer, Analyst |
| `forecast:investigation.export` | Export an investigation snapshot. | Admin, Engineer, Analyst |
| `forecast:report.read` | Read reports. | All three |
| `forecast:report.create`, `forecast:report.edit` | Write and change reports. | Admin, Engineer |
| `forecast:report.review.request` | Ask for a review. | Admin, Engineer |
| `forecast:report.review`, `forecast:report.approve` | Review and approve a report. | Admin, Engineer |
| `forecast:report.publish` | Release a report. | Admin, Engineer |
| `forecast:report.withdraw` | Withdraw a released report. | Admin, Engineer |

## Sharing

| Permission | Allows | Built-in roles |
| --- | --- | --- |
| `forecast:destination.read` | Read destinations. | All three |
| `forecast:destination.create`, `forecast:destination.manage` | Add and change destinations. | Admin, Engineer |
| `forecast:destination.secret.bind` | Choose the stored credential a destination uses. | Admin, Engineer |
| `forecast:destination.test` | Test a destination. | Admin, Engineer |
| `forecast:destination.activate`, `forecast:destination.retire` | Activate and retire destinations. | Admin, Engineer |
| `forecast:package.read` | Read packages and deliveries. | All three |
| `forecast:package.create`, `forecast:package.edit` | Build and change packages. | Admin, Engineer |
| `forecast:package.preview`, `forecast:package.transform` | Check a package against the policy and prepare its content for the audience. | Admin, Engineer |
| `forecast:package.review.request` | Ask for a package review. | Admin, Engineer |
| `forecast:package.approve` | Approve a package. | Admin, Engineer |
| `forecast:package.deliver` | Deliver a sealed package. | Admin, Engineer |
| `forecast:package.withdraw` | Withdraw a package. | Admin, Engineer |

## Automation, quality and jobs

| Permission | Allows | Built-in roles |
| --- | --- | --- |
| `forecast:automation.simulate` | Try automation rules on a made-up indicator. | All three |
| `forecast:automation.edit` | Create, change, enable, disable and delete automation rules and event policies. | Admin, Engineer |
| `forecast:automation.import` | Import playbooks. | Admin, Engineer |
| `forecast:automation.approve` | Approve an event policy. | Admin, Engineer |
| `forecast:quality.read` | Read quality debt on Home. | All three |
| `forecast:quality.remediate` | Prepare remediation proposals. | Admin, Engineer |
| `forecast:quality.waive` | Ask for and review time-limited quality waivers. | Admin, Engineer |
| `forecast:jobs.read` | Read every analyst's jobs, the delivery ledger and product handoffs. | All three |

## Settings and governance

| Permission | Allows | Built-in roles |
| --- | --- | --- |
| `forecast:settings.edit` | Draft and simulate policy changes and submit them for approval. | Admin, Engineer |
| `forecast:settings.approve` | Approve a policy version someone else drafted. | Admin, Engineer |
| `forecast:settings.publish` | Publish or cancel an approved policy rollout. | Admin, Engineer |
| `forecast:settings.restore` | Draft a restore from an earlier version. | Admin, Engineer |
| `forecast:settings.export` | Export signed settings evidence. | Admin, Engineer |
| `forecast:settings.emergency` | Use the emergency stop and recover from it. | Admin, Engineer |
| `forecast:retention.manage` | Create and release legal holds. | Admin, Engineer |
| `forecast:reference.load` | Load the reference scenario. | Admin, Engineer |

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
