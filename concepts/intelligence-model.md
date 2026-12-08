---
description: "The words every Forecast page uses: evidence, indicators, records, review states, markings, clearances, source reliability and the signals Forecast measures."
tags: [Forecast, Concepts, TLP, Clearances]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Intelligence, markings and clearances

Forecast keeps intelligence in two layers: the evidence, which is what sources said, and the intelligence, which is what analysts accept. Markings and clearances decide who sees which part. This page explains the words the other pages use.

| You want to know | Read |
| --- | --- |
| What Forecast keeps | [What Forecast keeps](#what-forecast-keeps) |
| What Staged, Published, Revoked and Expired mean | [Review states and validity](#review-states-and-validity) |
| Who sees what | [Markings and clearances](#markings-and-clearances) |
| How sources and records are judged | [Reliability and signals](#reliability-and-signals) |

## What Forecast keeps

| Word | Means |
| --- | --- |
| **Source record** | One record exactly as a source delivered it. It is never edited, so you can always show where something came from. |
| **Claim** | Something a source record says, such as "this address belongs to this botnet". |
| **Indicator** | A value to look for: an address, a network range, a domain, a link, an email address, a file hash or a Windows account. Its value never changes once it exists. |
| **Intelligence record** | A threat group, threat actor, campaign, incident, malware, tool, technique, mitigation, vulnerability, target or place. |
| **Connection** | A link with a direction between two records, such as a group that uses a malware, with the time it held and the claims behind it. |
| **Sighting** | A note that something observed an indicator, with when it was first and last seen. |
| **Intelligence profile** | The page of one record: what is accepted about it, and every source record and decision behind it. See [Review an intelligence profile](../intelligence/intelligence-profile.md). |

When two sources describe the same thing, Forecast links them to one profile. When it is not sure, it asks a person. See [Resolve identities and conflicts](../intelligence/identity-and-conflicts.md).

## Review states and validity

| State | Means |
| --- | --- |
| **Staged** | Collected or added, waiting for review. Not matched and not shared. |
| **Published** | Approved. Matched by Nodes and Atlas, and shareable with partners. |
| **Revoked** | Withdrawn from matching and sharing. Its history stays, and it can be reinstated. |
| **Expired** | Its validity ended. |

A new indicator is valid for the **Default indicator lifetime** of Forecast Settings, 90 days unless an administrator changed it. Its confidence can also fall over time: by the **Decay per day**, down to the **Decay floor**. See [Change Forecast policy](../settings/policy.md).

## Markings and clearances

Every record carries a Traffic Light Protocol marking, from the most open to the most restricted:

| Marking | May be shared with |
| --- | --- |
| **TLP:CLEAR** | Anyone. |
| **TLP:GREEN** | Your community, not the public. |
| **TLP:AMBER** | Your organization and the people it works with who need it. New indicators and sources take it unless told otherwise. |
| **TLP:AMBER+STRICT** | Your organization only. |
| **TLP:RED** | The people named, nobody else. |

A record refreshed by its source can become more restricted, never less. Partners who pull from Forecast never receive TLP:AMBER+STRICT or TLP:RED.

A clearance gives each person a highest marking they may read. Forecast shows only the records at or below it, narrowed further by organization and trusted circle. Someone without a clearance reads nothing marked. A clearance also limits what you write: you cannot mark a source, a rule or an indicator above your own clearance. See [Assign clearances](../settings/clearances.md).

## Reliability and signals

Each source has a **Trust class**, the Admiralty grade of how reliable it is:

| Class | Means |
| --- | --- |
| **A** | Reliable |
| **B** | Usually reliable |
| **C** | Fairly reliable |
| **D** | Not usually reliable |
| **E** | Unreliable |
| **F** | Reliability cannot be judged |

An intelligence profile measures five signals and never folds them into one score:

| Signal | Measures |
| --- | --- |
| **Source reliability** | How trustworthy the sources behind the record are. |
| **Assertion confidence** | How strongly the evidence supports what is said. |
| **Technical verdict** | Whether the value is malicious, suspicious, unknown, benign or a false positive. |
| **Organizational relevance** | How closely it matches your organization and your requirements. See [Set the organizational context](../settings/organizational-context.md). |
| **Operational priority** | How urgent it is now. It is measured again every day. |

Each measurement keeps what it was based on. An analyst can override a signal with a reason and an end date; the measured value stays on record. The indicator **Priority** you see in lists combines confidence, severity, source reliability, freshness and sightings into a score from 0 to 100.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A colleague sees a record you cannot | It is marked above your TLP ceiling, or it belongs to an organization you are not in. | Ask a clearance administrator. See [Assign clearances](../settings/clearances.md). |
| A record cannot be shared with an audience | Its marking is above what the audience may receive. | See [Define audiences and handling policy](../produce/audiences.md). |
| A revoked indicator is still listed | Revoking keeps its history. It is no longer matched or shared. | Nothing to do, or reinstate it. |

## Next steps

- [From collection to sharing](collection-flow.md)
- [Assign clearances](../settings/clearances.md)
- [Review an intelligence profile](../intelligence/intelligence-profile.md)
