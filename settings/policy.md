---
description: "Change a Forecast policy section through draft, simulation, independent approval and publication, and restore an earlier version."
tags: [Forecast, Settings, Policy]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Change Forecast policy

Forecast settings are versioned policy, not immediate toggles. Each section is a settings domain named `forecast.<section>`. A change is drafted, simulated, approved by a second person and published; Forecast then acts on the new active version. Open **Administration** > **Settings**. **Policy** opens first.

## Before you begin

* `forecast:settings.edit` to draft and simulate, `forecast:settings.approve` to approve, `forecast:settings.publish` to publish, `forecast:settings.restore` to restore. `forecast:read` shows the policy. See [Permissions](../reference/permissions.md).
* A second person to approve. Every Forecast domain requires simulation, approval and a separate approver.

## Policy sections

| Domain | Controls (defaults in parentheses) |
| --- | --- |
| `forecast.general` | `default_marking` (amber), `default_confidence` (50) |
| `forecast.intelligence` | `default_tlp` (amber), `default_ttl_seconds` (7,776,000 = 90 days), `decay_enabled` (on), `decay_floor` (10), `decay_per_day` (2), `identity_resolution_mode` (`review_ambiguous`), confidence scale, verdicts |
| `forecast.analytic_standards` | Required judgment fields, review rubric, structured techniques, `require_citations` (on), `require_alternatives` (on) |
| `forecast.collection` | `default_schedule_seconds` (3,600), `minimum_schedule_seconds` (60), `maximum_records_per_run` (100,000), `connector_approval_required` (on), `enrichment_budget_per_day` (10,000), `source_classes` (A to F) |
| `forecast.dissemination` | `default_format` (`stix_2_1`), `approval_required` (on), `transforms_enabled` (off), `package_expiry_days` (30), `withdrawal_propagation` (on), `destination_health_required` (on) |
| `forecast.automation` | `simulation_required` (on), `daily_action_budget` (1,000), `kill_switch` (off), `approval_threshold` (100) |
| `forecast.ai` | `enabled` (off), `provider_refs`, `allowed_tasks`, `external_processing_allowed` (off), `evidence_required` (on) |
| `forecast.retention` | `source_records_days` (365), `assertions_days` (1,095), `reports_days` (2,555), `audit_days` (2,555), `legal_hold_blocks_deletion` (on), `archive_before_delete` (on) |
| `forecast.integrations` | `node_pushback_enabled` (off), `misp_url`, `misp_verify_tls` (on), `misp_auth_secret_ref`, `misp_default_tlp` (amber), `misp_default_sharing` |
| `forecast.scoring` | Weights: relevance 35, impact 25, freshness 20, activity 20; thresholds: critical 80, high 60, medium 35; `freshness_horizon_days` (90), `override_expiry_days` (90) |
| `forecast.taxonomies` | Sectors, regions, curated tags, `enforce_tags` (off), `attack_domains` (`enterprise`), `kill_chain` (`mitre_attack`) |
| `forecast.notifications` | Assignments, watch changes, job completion, source failures, delivery failures (all on), `requirement_due_days` (3), `delivery_mode` (`immediate`) |

Until a version is published, Forecast uses these defaults. With `node_pushback_enabled` on, published indicators are pushed to Nodes for inline matching.

## Draft and publish a change

1. Choose the domain and select **Start draft**. Give a reason for the change.
2. Edit the values and select **Save draft**.
3. Select **Simulate**. The simulation reads the realm's sources, objects, indicators, destinations, automation rules, open reports, retention candidates and approvers, and reports the impact.
4. Select **Submit for approval**.
5. A second person reviews the exact version and selects **Approve**, or **Reject version** with a reason.
6. Select **Publish**. Publication starts a rollout.

`forecast.intelligence` and `forecast.integrations` apply to the runtime through a staged rollout. The rollout panel offers **Advance**, **Halt**, **Resume** and **Cancel rollout** for a queued rollout. **Withdraw** abandons an open version.

## Restore an earlier version

Open the version history, select a version and **Restore**. **Draft the restore** creates a new draft with those values. It goes through the same simulation, approval and publication; history is never edited.

{% hint style="info" %}
`PUT /api/v1/forecast/settings` does not change live settings either. Each changed field goes into a draft of `forecast.intelligence` or `forecast.integrations` and needs approval and publication.
{% endhint %}

## Troubleshooting

| Code | Cause and fix |
| --- | --- |
| `SETTINGS_POLICY_OPEN_VERSION_EXISTS` | A version of that domain is already open. Decide it before drafting another change. |
| `SETTINGS_CHANGE_EMPTY` | The change contains no field. |
| `MISP_URL_BLOCKED` | The MISP URL resolves to a blocked address. |

## Related

* [Use the runtime controls](runtime-controls.md)
* [Manage retention and legal holds](retention.md)
* [Ask Forecast a question](../intelligence/ask-forecast.md)
