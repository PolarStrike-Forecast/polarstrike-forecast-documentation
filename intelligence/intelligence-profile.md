---
description: "Read an intelligence profile, weigh its signals, add evidence, publish a version, and revoke or reinstate the identity."
tags: [Forecast, Intelligence profile, Evidence]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Review an intelligence profile

An intelligence profile is everything Forecast holds about one identity: an actor, a campaign, a piece of malware, a vulnerability, a technique, a target or an indicator. It shows the current assessment, the evidence behind each field, and every version and decision. You reach a profile from Discover, the threat landscape and the catalog.

| You want to | Read |
| --- | --- |
| Read what is known and where it comes from | [Read a profile](#read-a-profile) |
| Understand or correct a score | [Read and override a signal](#read-and-override-a-signal) |
| Record what a source says | [Add evidence](#add-evidence) |
| Release the current assessment | [Publish a version](#publish-a-version) |
| Weigh competing explanations | [Weigh attribution](#weigh-attribution) |
| Stop the identity from being used | [Revoke or reinstate](#revoke-or-reinstate) |

## Read a profile

<figure><picture><source srcset="../.gitbook/assets/forecast-profile-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-profile.webp" alt="An intelligence profile with Add to, Watch, Edit, More actions and Publish, and the sections of the record"></picture><figcaption><p>An intelligence profile</p></figcaption></figure>

1. **Add to** puts the identity in an investigation, a report or a requirement, or opens a new investigation from it.
2. **Watch** tells you when others change it. See [Watch intelligence for changes](watches.md).
3. **Edit** changes the name, the aliases, the summary, the confidence and the marking. **Record edit** keeps the change with your rationale. The value of an indicator cannot be edited.
4. **More actions** holds the actions in the table below.
5. **Publish** releases the current version. See [Publish a version](#publish-a-version).
6. **Field decisions** and the other entries of the side list jump to each section of the record.

Under the name, **Marking** is the strictest marking on the identity, with its **Confidence** and source **Reliability** beside it.

| Section | What it holds |
| --- | --- |
| The assessment | What is known: type, status, verdict, summary, aliases and every resolved field. Its title follows the type, such as **Actor assessment** or **Observable assessment**. |
| **Where it was used** | The packages and deliveries that carried it, and what their recipients did. |
| **Signals** | Source reliability, confidence, verdict, relevance and priority. See [Read and override a signal](#read-and-override-a-signal). |
| **Sightings** | Where and when it was seen. **Record sighting** adds one. |
| **Relationships** | Links to other identities, with their direction and valid period. **Add relationship** adds one. |
| **Field decisions** | How each field was decided, and the evidence behind it. |
| **Evidence** | Every source record and the claims taken from it. **Download the source document** saves the original record. **Verify now** reads the documents again and compares them with what was received; with many documents it checks a part each time, the oldest checks first. Forecast also checks each one every day. |
| **Conflicts** | Claims that contradict each other and wait for a decision. See [Resolve identities and conflicts](identity-and-conflicts.md). |
| **Versions** | Every version, what it changed, and **Compare** for any two. |
| **Activity** | Every recorded change and decision, newest first. |
| **Identity** | The identifiers that lead here, and every merge and split. |

| In More actions | What it does |
| --- | --- |
| **Add evidence** | Records a claim with its source. See [Add evidence](#add-evidence). |
| **Set verdict** | Records your verdict on an indicator for a period. **Record verdict** keeps it. |
| **Propose a detection**, **Hand to a hunt** | Opens the package builder with this version, for an indicator. See [Build and seal a package](../produce/packages.md). |
| **Export as STIX** | Downloads the identity as a STIX 2.1 bundle. |
| **Who may see it** | Opens the access of the record in the catalog. |
| **Merge**, **Split** | Joins two identities that are the same, or separates one that holds two. See [Resolve identities and conflicts](identity-and-conflicts.md). |
| **Revoke**, **Reinstate** | See [Revoke or reinstate](#revoke-or-reinstate). |

A banner at the top shows any handling rules on the identity, such as whether outside lookups and blocking are allowed.

## Read and override a signal

<figure><picture><source srcset="../.gitbook/assets/forecast-profile-signal-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-profile-signal.webp" alt="A signal opened, with the factors behind its value, its measurement, More actions and Override"></picture><figcaption><p>A signal and its factors</p></figcaption></figure>

In **Signals**, select a row.

1. **Factors** lists what made the value: each factor, why, what was measured and how many points it gave.
2. **Measurement** shows the version of the measurement and its newest input, and **Limits of this measurement** what it could not take into account.
3. **More actions** holds **History**, every measurement and override, and **Clear override** when one is set.
4. **Override** sets the value yourself, with an optional score from 0 to 100, an optional expiry and your reason. **Record override** keeps it. The measured value stays on record next to yours.

An override ends after 90 days unless you set an earlier expiry, or an administrator changed the period in the **Scoring** policy. See [Change Forecast policy](../settings/policy.md).

## Add evidence

<figure><picture><source srcset="../.gitbook/assets/forecast-profile-evidence-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-profile-evidence.webp" alt="The Add evidence sheet with the field, the value, the valid period, the source reference and the rationale"></picture><figcaption><p>Add evidence</p></figcaption></figure>

Select **More actions**, then **Add evidence**.

1. **Field.** What the claim is about, such as the description, the aliases or the name, or **Another field**.
2. **Value.** What the source states. Fields that hold a list, such as aliases, take one value per line.
3. **Valid from (optional)** and **Valid until (optional).** The period the claim holds for.
4. **Source reference.** Where it comes from: a report title, an address, a case number or the digest of a file.
5. **Rationale.** Why you record it.

Choose the confidence and the marking, then select **Record evidence**. A claim that contradicts other evidence for the same period opens a conflict instead of changing the profile.

## Publish a version

<figure><picture><source srcset="../.gitbook/assets/forecast-profile-publish-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-profile-publish.webp" alt="The Publish intelligence version sheet with the purpose, the audience, the publication context, the delivery and its priority, and Evaluate release"></picture><figcaption><p>Publish intelligence version</p></figcaption></figure>

Select **Publish**. The current version and the exact evidence behind it are sealed into a package.

1. **Purpose.** Why you release it. The audience must allow the purpose.
2. **Audience.** Who receives it. See [Define audiences and handling policy](../produce/audiences.md).
3. **Publication context.** What the recipients need to know about this release.
4. **Workspace** publishes it inside this tenant. **Configured destination** delivers it through a destination of the audience. See [Set up a delivery destination](../produce/destinations.md).
5. **Delivery priority.** **Low**, **Normal**, **High** or **Critical**.
6. **Evaluate release** checks the release against the policy. The button then becomes **Request approval** when an independent approval is needed, or publishes when nothing blocks it. **Release blocked** lists what stops it.

**Publish** cannot be selected while the identity has open conflicts, no source-backed evidence, or a marking Forecast does not recognize. Its tooltip says which.

## Weigh attribution

On an actor, a campaign or another threat profile, **Attribution judgments** keeps who is believed to be behind it, and why. Select **Create attribution judgment**, write the hypothesis and at least one alternative, give a confidence and its reasoning, and pick the claims that support or challenge it. **Record judgment** keeps it with its author, version and citations. **Compare attribution** puts two judgments side by side.

## Revoke or reinstate

Under **More actions**, **Revoke** stops the identity from being used for matching and sharing. The dialog shows what it touches: **Active publication packages**, **Deliveries of those packages**, **Indicators revoked with it**, **Objects revoked with it**, **Requirement evidence citing it** and **Analysts watching it**. Write the **Reason** and confirm. Its evidence and versions stay on record.

{% hint style="info" %}
Revoking does not withdraw packages already published. Withdraw each one to correct what recipients received. See [Track deliveries and withdraw packages](../produce/deliveries.md).
{% endhint %}

**Reinstate** makes it usable again, with the indicators and objects revoked with it.

## Enrich and hand off an indicator

On an indicator profile, **Enrich observables** previews which values would be sent to which provider. **Confirm enrichment job** starts the lookups and opens the job. Each answer becomes a source record and a proposed claim. **Analyst enrichment history** lists earlier answers. See [Configure enrichment providers](../collect/enrichment-providers.md).

On a vulnerability profile, **Remediation proposals** records the action you ask for, the affected scope, the proposed owner, the deadline and the evidence. A second analyst can review it.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read the profile and watch it | `forecast:intelligence.read` |
| Read the evidence and download source records | `forecast:provenance.read` |
| Add evidence, set a verdict, record a sighting, a relationship or a judgment | `forecast:intelligence.assert` |
| Edit, override a signal, merge, split | `forecast:intelligence.resolve` |
| Revoke | `forecast:intelligence.revoke` |
| Reinstate, publish a version | `forecast:intelligence.publish` |
| Evaluate a release and export STIX | `forecast:share` |
| Hand an indicator to a detection or a hunt | `forecast:package.create` and `forecast:package.edit` |
| Enrich observables | `forecast:manage` |

You also need a clearance at or above the marking of the identity. See [Assign clearances](../settings/clearances.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **You followed a link to a merged identity** | The identity was merged into another one. | Read the surviving profile you were taken to. |
| **Publish** cannot be selected | The identity has open conflicts, no source-backed evidence, or an unknown marking. | Decide the conflicts, add evidence, or correct the marking. |
| **Release blocked** | The marking is above what the audience may receive, or the audience has no destination. | Choose another audience, or set up a destination. |
| **Awaiting independent approval** | You asked for the approval; another analyst must give it. | Wait for the approval, or ask a colleague. |
| **Handling markings could not be loaded** | Forecast could not read the handling rules this time. | Reload the page before you share or block anything. |
| Your edit is refused because the profile changed | Someone recorded a new version after you opened it. | Reload the profile and make your change again. |

## Next steps

- [Resolve identities and conflicts](identity-and-conflicts.md)
- [Intelligence, markings and clearances](../concepts/intelligence-model.md)
- [Build and seal a package](../produce/packages.md)
