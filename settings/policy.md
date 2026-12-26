---
description: "Change a Forecast policy section through a draft, a simulation, an independent approval and publication, follow its rollout, and restore an earlier version."
tags: [Forecast, Settings, Policy]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Change Forecast policy

Forecast policy is versioned, not a set of switches. A change is drafted with a reason, simulated, approved by a second person and published; Forecast then acts on the new version. Until a section has a published version, it runs on its default values.

| You want to | Read |
| --- | --- |
| Find a setting | [Read a policy section](#read-a-policy-section) |
| Change it | [Draft and publish a change](#draft-and-publish-a-change) |
| See where a published change has reached | [Follow a rollout](#follow-a-rollout) |
| Go back to an earlier version | [Restore an earlier version](#restore-an-earlier-version) |

Open **Settings** in the Forecast navigation, then **Settings**.

## Read a policy section

<figure><picture><source srcset="../.gitbook/assets/forecast-policy-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-policy.webp" alt="The Intelligence policy in Forecast Settings with the list of sections, Discard changes, Review changes, Start a draft, the tabs of the section and its settings"></picture><figcaption><p>A Forecast policy section</p></figcaption></figure>

1. **Intelligence** is one of the sections in the list, which groups them by the work they govern. The table below says what each section holds.
2. **Discard changes** drops the changes you have not saved.
3. **Review changes** shows your changes beside the values in force, then saves the draft.
4. **Start a draft** opens a version you can change. See [Draft and publish a change](#draft-and-publish-a-change).
5. **Policy**, **Versions** and **Activity** show the values, every version and every decision. **Rollout** and **Drift**, the last two tabs, appear only on the sections Forecast delivers to running components.
6. **Default indicator marking** is one of the settings of the section. Each setting shows its allowed range below it.

**Status** says what is **In force**: **The default values**, or the version published. **Open version** names a version that waits for a decision.

| Group | Section | What it holds |
| --- | --- | --- |
| Intelligence | **Intelligence** | The default marking and lifetime of indicators, how confidence decays over time, whether unclear identity matches wait for review, the confidence scale and the verdicts. |
| Intelligence | **Defaults** | The marking (Amber) and the confidence (50) used when a source gives none. |
| Intelligence | **Scoring** | How priority is weighed from relevance, impact, freshness and activity, the bands for **Critical**, **High** and **Medium**, and how long a signal override lasts (90 days). |
| Intelligence | **Taxonomies** | Sectors, regions, curated tags and the kill chain, and whether only curated tags may be used. |
| Collection | **Collection** | The default and shortest interval of a source, the most records a run may take (100,000), whether a new connector needs approval, and the daily enrichment budget (10,000). |
| Collection | **Integrations** | Whether published indicators are pushed to Nodes, and the MISP server they go to. See [Send indicators to a MISP server](#send-indicators-to-a-misp-server). |
| Analysis and sharing | **Analytic standards** | The fields a judgment needs, the review rubric, the structured techniques, and whether citations and alternatives are required. |
| Analysis and sharing | **Dissemination** | Whether a release needs approval, the default format, how long a package lasts (30 days), and whether a withdrawal reaches the recipients. |
| Automation | **Automation limits** | Whether an event policy must be simulated before its review, the daily budget of automated actions (1,000), the threshold for an approval, and the kill switch that stops them all. |
| Automation | **Notifications** | Which events notify whom: assignments, watch changes, finished jobs, failing sources and deliveries, and how many days before a requirement is due. |
| Governance | **Retention periods** | How long each kind of record stays. See [Manage retention and legal holds](retention.md). |

The other entries of the list are pages of their own: [Organizational context](organizational-context.md), [Organizations](organizations.md), [Automation rules](automation-rules.md), [Clearances](clearances.md), [Legal holds](retention.md#place-a-legal-hold), [Audit and Runtime controls](runtime-controls.md) and [Reference data](reference-data.md).

## Draft and publish a change

<figure><picture><source srcset="../.gitbook/assets/forecast-policy-draft-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-policy-draft.webp" alt="The Start draft dialog with the reason for the change"></picture><figcaption><p>Start a draft</p></figcaption></figure>

Select **Start a draft**.

1. **Reason for this change.** Why the change is needed. Reviewers read it with the change.
2. **Start draft** opens the draft.

Then:

1. Change the values. **Review changes** lists each **Setting** with its **Saved draft** and **New value**. **Save draft** keeps them.
2. Select **Simulate**. The simulation tries the exact values on what the tenant holds and reports the effect. A change after the simulation makes it a **Stale simulation**; simulate again.
3. Select **Submit for approval**.
4. Another person reviews the exact version and selects **Approve**, or **Reject** with a reason that the author is told.
5. Select **Publish**. The version goes into force, or starts a rollout on the sections that have one.

**Validation** lists what must change before the version can be published. **Withdraw** abandons an open version. A section holds one open version at a time.

## Follow a rollout

On **Integrations**, a published version is delivered to the running components ring by ring. **Rollout** shows each ring and target as **Not yet delivered**, **Awaiting acknowledgement**, **Applied**, **Rejected** or **Failed**. **Halt rollout** stops the promotion, and **Cancel rollout** ends it, each with a reason; targets that already applied the version keep it.

**Drift** compares what each target runs with the active version: **In sync**, **Drifted**, **Ahead of active** or **Not observed**. **Accept** keeps a difference you agree with.

## Send indicators to a MISP server

Under **Integrations**, Forecast sends its published indicators to one MISP server of yours and keeps them current there.

1. **MISP URL.** The address of the server, with `https`.
2. **Verify MISP TLS.** Leave it on, unless the server has a certificate nobody else signed.
3. **MISP credential secret reference.** The stored key of a MISP user who may add events.
4. **Highest marking sent to MISP.** Indicators up to this marking go there, and none above it. It is TLP:AMBER until you change it.
5. **MISP distribution.** Who may read the indicators there: **Server default**, **Organisation**, **Community**, **Connected communities**, **All communities** or **Sharing group**.
6. **MISP sharing group ID.** The number of the group, for the distribution **Sharing group**. MISP lists it under **Sharing Groups**.

Forecast looks every few minutes for what is new and adds it as an event of up to 500 indicators, each with its TLP marking and its verdict as tags. The events are not published in MISP. A person there reviews and publishes them. When an indicator expires, is revoked, deleted, or gets another marking or verdict, Forecast deletes its attribute in MISP. With another marking or verdict that is still allowed, it is added anew.

**Runtime controls** shows how the last push ended and what to do when it failed.

When you enter another address, the new server gets every published indicator. What the earlier one has stays there, also when you remove the address.

## Restore an earlier version

On **Versions**, **Policy versions** lists each **Version**, its **State**, **Reason**, **Fields changed** and when it was **Drafted** and **Published**. Select **Restore** on a version, give the reason, and select **Draft the restore**. The restore is a new draft with those values, and goes through the same simulation, approval and publication. History is never edited.

**Activity** lists every change and decision on the section.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read the policy | `forecast:read` |
| Start, change and simulate a draft | `forecast:settings.edit` |
| Approve or reject a version | `forecast:settings.approve` |
| Publish a version | `forecast:settings.publish` |
| Restore an earlier version | `forecast:settings.restore` |

The person who approves a version must not be the person who drafted it.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Start a draft** cannot be selected | The section already has an open version. | Decide or withdraw the open version first. |
| **Submit for approval** cannot be selected | The draft is not saved, has validation errors, or was not simulated with these exact values. | Save, fix the errors, then simulate again. |
| **Approve** cannot be selected | You drafted the version. | Ask another person with the permission. |
| Indicators do not arrive in MISP | The server does not answer, does not accept the key, or refuses the event. | Read **Result** under **MISP server** in [Runtime controls](runtime-controls.md#read-the-runtime-controls). It says what to do. |
| The MISP address is refused | It leads somewhere Forecast may not connect to. | Use the server's reachable public address. |
| **Rollout halted** | Someone halted it, or a target failed to apply the version. | Read the targets, fix the cause, then resume or cancel the rollout. |

## Next steps

- [Use the runtime controls](runtime-controls.md)
- [Manage retention and legal holds](retention.md)
- [Automate indicator curation](automation-rules.md)
