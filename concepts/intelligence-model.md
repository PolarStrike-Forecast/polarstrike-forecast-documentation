---
description: "Understand indicators, objects, evidence, markings, clearances, reliability and the five signals Forecast measures."
tags: [Forecast, Concepts, TLP, Clearances]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Intelligence, markings and clearances

Forecast keeps intelligence in two layers. The evidence layer holds what sources said. The intelligence layer holds what analysts accept as true. This page defines the terms every other page uses.

## What Forecast stores

| Term | Meaning |
| --- | --- |
| Source record | One immutable record a source run received, stored with its SHA-256 digest. It is never edited. |
| Assertion | A claim derived from a source record, such as "this IP resolves to this domain". |
| Indicator | An observable: `ip`, `cidr`, `domain`, `url`, `email`, `md5`, `sha1` or `sha256`. The value is immutable after creation. |
| Intelligence object | A STIX domain object: `threat-actor`, `intrusion-set`, `campaign`, `malware`, `tool`, `attack-pattern`, `vulnerability`, `identity` or `location`. |
| Relationship | A typed, directed edge between two identities, with a valid period and the claims behind it. |
| Sighting | A record that something observed an indicator, with first seen, last seen and provenance. |
| Canonical identity | The resolved entity an intelligence profile shows. Merge, split and revert decisions change it. |

## Review status and validity

An indicator or object moves through these states:

| Badge | Meaning |
| --- | --- |
| **Staged** | Collected or created, waiting for review. Not matchable, not shared. |
| **Published** | Approved. Matchable, shareable over TAXII and MISP, and offered to Atlas. |
| **Revoked** | Withdrawn from matching and sharing. The record is kept for provenance and can be reinstated. |
| **Expired** | Its validity ended. New indicators get a time to live from `forecast.intelligence` `default_ttl_seconds` (default 90 days). |

Confidence decays while `decay_enabled` is on: by `decay_per_day` points per day (default 2) down to `decay_floor` (default 10).

## Markings

Every record carries a Traffic Light Protocol marking. Forecast ranks them from most open to most restricted:

| Marking | Rank |
| --- | --- |
| TLP:CLEAR | 0 |
| TLP:GREEN | 1 |
| TLP:AMBER | 2 (the default for new indicators and sources) |
| TLP:AMBER+STRICT | 3 |
| TLP:RED | 4 |

A refreshed staged indicator can become more restricted, never less. The TAXII 2.1 server never exposes TLP:AMBER+STRICT or TLP:RED.

## Clearances

A clearance is a role tier and a TLP ceiling per user. Reads return only records at or below your ceiling, narrowed further by organization and trusted circle scope. A user without a clearance reads nothing marked.

| Role tier | Default ceiling |
| --- | --- |
| `consumer` | TLP:GREEN |
| `analyst` | TLP:AMBER |
| `reviewer` | TLP:RED |
| `admin` | TLP:RED |

The clearance also bounds what you can write: you cannot create a source, rule or indicator marked above your own ceiling (`SOURCE_MARKING_EXCEEDS_CLEARANCE`, `AUTOMATION_TLP_EXCEEDS_CLEARANCE`).

## Source reliability

Sources carry an Admiralty reliability class, shown as the **Trust class**:

| Class | Meaning |
| --- | --- |
| A | Reliable |
| B | Usually reliable |
| C | Fairly reliable |
| D | Not usually reliable |
| E | Unreliable |
| F | Reliability cannot be judged |

The `forecast.collection` policy lists the classes the realm accepts (all six by default). A source with another class is refused with `SOURCE_CLASS_NOT_ALLOWED`.

## The five signals

An intelligence profile measures five separate signals and never collapses them into one score:

| Signal | What it measures |
| --- | --- |
| Source reliability | How trustworthy the sources behind the identity are |
| Assertion confidence | How strongly the evidence supports the claims |
| Technical verdict | `malicious`, `suspicious`, `unknown`, `benign` or `false_positive` |
| Organizational relevance | How closely it matches your [organizational context](../settings/organizational-context.md) and requirements |
| Operational priority | How urgent it is now. It expires after 24 hours and is measured again |

Each measurement keeps its factors, limitations and calculation version. An analyst with `forecast:intelligence.resolve` can record an override with a reason and an optional expiry; the measured value stays on record. The `forecast.scoring` policy sets the priority weights (relevance 35, impact 25, freshness 20, activity 20) and the band thresholds (critical 80, high 60, medium 35).

## Related

* [From collection to sharing](collection-flow.md)
* [Assign clearances](../settings/clearances.md)
* [Review an intelligence profile](../intelligence/intelligence-profile.md)
* [Permissions](../reference/permissions.md)
