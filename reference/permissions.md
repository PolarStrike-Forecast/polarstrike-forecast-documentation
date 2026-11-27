---
description: "Every Forecast permission, what it allows, and which built-in roles hold it."
tags: [Forecast, Reference, Permissions]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Permissions

Forecast checks a named permission on every route. A route that maps to no permission is denied. Permissions are granted through platform roles; see the [platform documentation](/docs/platform/README.md) for assigning roles. Clearances are separate and decide what you can read, see [Assign clearances](../settings/clearances.md).

## Permission catalog

| Permission | Allows | Roles that hold it |
| --- | --- | --- |
| `forecast:read` | Open Forecast; read indicators, sources, sightings, sharing and settings; jobs monitor; Explore and Match values; requirements, investigations and reports | All four built-in roles |
| `forecast:manage` | Create and delete indicators, objects, feeds and reports; edit sources and their lifecycle; investigations and requirements; organizations and organizational context; Watch in SIEM | `realm_owner`, `security_admin`, `security_analyst` |
| `forecast:publish` | Publish staged indicators, objects and reports; reinstate (unrevoke) indicators and objects; seal, schedule and release reports; decide automation proposals | `realm_owner`, `security_admin`, `security_analyst` |
| `forecast:review` | Review decisions on reports, review comments, approvals, requirement answers and investigation attachments | `realm_owner`, `security_admin` |
| `forecast:share` | Audiences, destinations, trusted circles, subscriptions, packages, publication policy previews, object grants, exports and STIX downloads, investigation snapshots | `realm_owner`, `security_admin`, `security_analyst` |
| `forecast:admin_clearances` | Set other users' clearances | `realm_owner`, `security_admin` |
| `forecast:intelligence.read` | Work Queue, intelligence profiles, watches | `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| `forecast:intelligence.assert` | Add evidence, relationships, sightings and verdicts; start the ledger migration | `realm_owner`, `security_admin`, `security_analyst` |
| `forecast:intelligence.review` | Review assertions, identity candidates and conflicts | `realm_owner`, `security_admin`, `security_analyst` |
| `forecast:intelligence.resolve` | Edit resolved fields, override signals, resolve conflicts, merge, split and revert, resolve identity reviews | `realm_owner`, `security_admin`, `security_analyst` |
| `forecast:intelligence.publish` | Publish an intelligence version, decide publication approvals, approve packages and run deliveries, retry, cancel and acknowledge deliveries, reinstate an identity | `realm_owner`, `security_admin`, `security_analyst` |
| `forecast:intelligence.revoke` | Revoke indicators, objects and identities; withdraw packages and reports | `realm_owner`, `security_admin` |
| `forecast:provenance.read` | Read source records, evidence and exact source payloads | All four built-in roles |
| `forecast:integrity.verify` | Verify evidence digests and citation integrity | All four built-in roles |
| `forecast:source.read` | Read sources, runs and health | All four built-in roles |
| `forecast:source.run` | Start, cancel, retry and replay source runs | `realm_owner`, `security_admin`, `security_analyst` |
| `forecast:source.quarantine` | Release or reject quarantined source records | `realm_owner`, `security_admin` |
| `forecast:jobs.read` | Every analyst's jobs, delivery ledger and receipts, product handoffs, ledger migration status | All four built-in roles |
| `forecast:settings.edit` | Draft and simulate policy changes | `realm_owner`, `security_admin`, `security_analyst` |
| `forecast:settings.approve` | Approve a policy version; work policy approvals | `realm_owner`, `security_admin` |
| `forecast:settings.publish` | Publish or cancel a policy rollout | `realm_owner`, `security_admin` |
| `forecast:settings.restore` | Draft a restore from history | `realm_owner`, `security_admin` |
| `forecast:settings.export` | Export signed settings evidence | `realm_owner`, `security_admin`, `auditor` |
| `forecast:settings.emergency` | Activate the emergency stop and recover the runtime | `realm_owner`, `security_admin` |
| `forecast:retention.manage` | Create and release legal holds | `realm_owner`, `security_admin` |
| `forecast:ai.use` | Ask Forecast and AI drafting | `realm_owner`, `security_admin`, `security_analyst` |
| `forecast:reference.load` | Load the reference scenario | `realm_owner`, `security_admin` |

`super_admin` holds every permission.

## Bulk actions

A bulk preview or run carries the permission of the single action it repeats: publish `forecast:publish`, revoke `forecast:intelligence.revoke`, expire, tag and add to investigation `forecast:manage`, release and reject `forecast:source.quarantine`, accept ambiguity and dismiss `forecast:intelligence.resolve`. Cancelling or retrying your own job needs `forecast:read`. Downloading an export needs `forecast:share`.

## Related

* [Before you begin](../get-started/before-you-begin.md)
* [Assign clearances](../settings/clearances.md)
* [Error codes](error-codes.md)
