---
description: "Read an intelligence profile, add evidence, set a verdict, override a signal, revoke and publish an intelligence version."
tags: [Forecast, Intelligence profile, Evidence]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Review an intelligence profile

An intelligence profile is the analyst-governed view of one canonical identity: an actor, campaign, malware, vulnerability, attack pattern, targeted identity or indicator. You reach profiles from Explore results, the Work Queue and search; they have no navigation item of their own.

## Before you begin

* A role with `forecast:intelligence.read`. See [Permissions](../reference/permissions.md).
* A Forecast clearance at or above the identity's marking. See [Assign clearances](../settings/clearances.md).
* For the actions on this page: `forecast:intelligence.assert`, `forecast:intelligence.resolve`, `forecast:intelligence.revoke`, `forecast:intelligence.publish` or `forecast:share`, as listed in [Permissions for profile actions](#permissions-for-profile-actions).
* An active audience to publish to. See [Define audiences and handling policy](../produce/audiences.md).

## Read the profile

The header shows the identity, its lifecycle and version, and the trust strip with markings, source reliability and confidence. The metrics show **Sources**, **Assertions**, **Active evidence** and **Open conflicts**.

| Section | What it holds |
| --- | --- |
| **Intelligence record** | The current resolved view |
| **Signals** | Source reliability, assertion confidence, technical verdict, organizational relevance and operational priority, each with its factors |
| **Sightings** | Where and when it was seen |
| **Relationships** | Typed, directed edges to other identities, with their valid period and claims |
| **Field decisions** | The evidence and method behind every resolved field |
| **Evidence** | Immutable source records and the assertions derived from them. **Download exact source payload** fetches the original bytes (needs `forecast:provenance.read`) |
| **Conflicts** | Contradictions that need an explicit decision |
| **Versions** | Every immutable version, what it changed, and a comparison of any two |
| **Activity** | Versions, evidence, decisions, sightings and publications, newest first |
| **Identity** | The identifiers that resolve here, and every merge, split and revert |

## Assess and compare attribution

On a threat-knowledge profile, open **Attribution judgments** and select **Create attribution judgment**. Enter the hypothesis, at least one distinct alternative, confidence, confidence rationale and minimum marking. Select at least one supporting assertion. Select **Challenges** for evidence that weakens the hypothesis. The recorded marking covers the subject and all cited evidence.

Select **Record judgment**. Each judgment retains its author, profile version, date and citations. Choose another entry under **Compare attribution** to inspect competing explanations and their evidence side by side. Reading requires intelligence and provenance access. Creating requires assertion permission. The list rechecks which citations you can see.

From an indicator's provenance sheet, **Suggested attribution** shows visible graph candidates with their reason and confidence. **Inspect graph evidence** identifies the relationships and intermediate record behind the suggestion. **Review relationship proposal** opens a draft between the canonical records. Check the direction, confidence and validity period, enter an independent source reference, and select **Record relationship** to make an analyst claim.

## Add a claim

* **Add evidence** records a source-backed assertion with optional **Valid from** and **Valid until**. Select **Record evidence**.
* **Set verdict** records a technical verdict with **Valid from** and **Expires**. Select **Record verdict**.
* In **Sightings**, **Record sighting** records first seen and last seen.
* In **Relationships**, **Add relationship** searches identities and records a typed edge. Select **Record relationship**.

These need `forecast:intelligence.assert` and an active identity.

## Edit or override

* **Edit** changes the resolved fields. Select **Record edit**. An observable's value cannot be edited.
* In **Signals**, select the override control on a signal, enter the **Value**, an optional **Score** (0 to 100), an optional **Expires** and a **Reason**, then **Record override**. **Clear override** ends it. The measured value stays on record, and the history keeps every override.

Overrides expire after the `forecast.scoring` `override_expiry_days` (90 days) unless you set an earlier expiry.

## Revoke or reinstate

**Revoke** withdraws the identity from matching and sharing; **Reinstate** returns it. Before you revoke, the dialog lists **Published packages carry this identity**. Revoking does not withdraw those packages: withdraw each one from Sharing to correct what recipients received. See [Track deliveries and withdraw packages](../produce/deliveries.md).

## Publish an intelligence version

1. Select **Publish**. The dialog shows the pinned **Version**, the **Evidence** count and open **Conflicts**.
2. Choose a **Purpose** and an **Audience**, and describe the **Publication context**.
3. Choose the delivery: **Workspace** (seal and publish inside this realm) or **Governed destination** (deliver through a bound pull, push, export or product lane). Pick the destination and the **Delivery priority** (**Low**, **Normal**, **High**, **Critical**).
4. Confirm when the policy check says "The current version and release scope satisfy the published policy."

The policy check refuses the release with a reason, for example "This intelligence exceeds the audience TLP ceiling." or "This audience has no active governed delivery destination." When the `forecast.dissemination` policy requires approval (the default), the release becomes a **Publication approval** in the Work Queue.

## Export and watch

* **Export STIX** downloads the identity as a STIX 2.1 bundle (needs `forecast:share`).
* **Watch** starts a watch on the identity. See [Watch intelligence for changes](watches.md).

## Enrichment and operational handoffs

On a technical profile, select **Enrich observables**, choose a provider and preview the exact values and destination. Forecast's local classifier works within the deployment. A configured provider must still permit the lookup when the job runs. Select **Confirm enrichment job** to open the job monitor. Each successful item links to a source record and a proposed assertion. The **Analyst enrichment history** section includes earlier provider observations linked through the evidence ledger. In the Queue, an explicit selection of up to 25 canonical observables uses the same preview and job.

**Prepare detection proposal** and **Prepare hunt handoff** open the package builder with the reviewed entity version pinned. Choose the audience, destination and format, validate the candidate, then follow the package review and release workflow. The destination records its own acceptance.

On a vulnerability profile, **Signals** shows operational-priority factors and the reason for any analyst override. **Remediation proposals** records the requested action, reported affected scope, proposed owner, deadline, evidence and any cited governance exception. A second analyst can record an internal review. Pitfall currently exposes findings with a free-text asset field. Its asset registry, control coverage and receipt-bearing remediation intake need product-owned contracts before Forecast can display those outcomes.

## Permissions for profile actions

| Action | Permission |
| --- | --- |
| Read the profile, watch | `forecast:intelligence.read` |
| Download source payloads, split | `forecast:provenance.read` (plus `forecast:intelligence.resolve` to split) |
| Add evidence, set verdict, record sighting or relationship | `forecast:intelligence.assert` |
| Edit, override a signal, merge, split, revert | `forecast:intelligence.resolve` |
| Revoke | `forecast:intelligence.revoke` |
| Reinstate, publish a version, decide a publication approval | `forecast:intelligence.publish` |
| Preview or start canonical enrichment | `forecast:manage`, `forecast:intelligence.read` and `forecast:read` |
| Read analyst enrichment history | `forecast:provenance.read`, `forecast:intelligence.read` and `forecast:read` |
| Create operational drafts from the profile | `forecast:package.create`, `forecast:package.edit` and `forecast:intelligence.read` |
| Propose or independently review remediation | `forecast:intelligence.assert` or `forecast:intelligence.review`, with current intelligence and provenance access |
| Export STIX, preview publication policy | `forecast:share` |

## Related

* [Resolve identities and conflicts](identity-and-conflicts.md)
* [Intelligence, markings and clearances](../concepts/intelligence-model.md)
* [Build and seal a package](../produce/packages.md)
