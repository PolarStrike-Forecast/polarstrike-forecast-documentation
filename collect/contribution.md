---
description: "See what each source brings, which ones overlap, which may be poisoned, and which to review or retire."
tags: [Forecast, Sources, Contribution]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Measure source contribution

**What each brings** shows, for each source, what it contributed, how much of it was published, how much matched known good values, and what it costs. It also compares sources with each other and warns when a source may be poisoned.

| You want to | Read |
| --- | --- |
| See what each source contributes | [Read the contribution](#read-the-contribution) |
| Find sources that repeat each other | [Compare sources](#compare-sources) |
| Act on a source that may be poisoned | [Watch for poisoning](#watch-for-poisoning) |

Open **Collection**, then **Sources**, then **What each brings**.

## Read the contribution

<figure><picture><source srcset="../.gitbook/assets/forecast-contribution-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-contribution.webp" alt="What each brings in Sources with the filters and each source with its indicators, published share, warning-list rate, last activity and recommendation"></picture><figcaption><p>What each brings</p></figcaption></figure>

1. **Status** and **Recommendation** keep the enabled or disabled sources, or those to **Review or retire**.
2. **Source** names each source and its **State**.
3. **Recommendation** says whether to keep the source or review it, and why.

**Warning-list rate** is the share of its indicators that matched known good values: a high rate means noise. **Indicators**, **Published** and **Published share** count what it brought and how much of it was published. **Last seen** says when it last brought something new. For those who may read source costs, **Source cost** shows what each costs.

| Recommendation | When |
| --- | --- |
| **Keep** | None of the cases below. |
| **Review or retire** | At least 40% of its indicators, and at least 25 of them, matched known good values. |
| **Review or retire** | Nothing new in more than 90 days. |
| **Review or retire** | Enabled, but it never brought an indicator. |

{% hint style="info" %}
A MITRE ATT&CK source brings techniques, groups and software, not indicators, so it reads as never having brought an indicator. Judge it by the coverage it gives instead. See [Read ATT&CK and ATLAS coverage](../intelligence/techniques.md).
{% endhint %}

Counts include only what your clearance lets you see.

## Compare sources

Below the table, **Overlap** compares sources you pick in **Choose sources**: what each says that no other does (**Only from this source**) and the claims they share (**Shared claims**). The order says when each claim reached Forecast; identical content does not tell who copied whom.

**Behavior and reviews** shows how one source's claims changed over time. **Verify** checks the signatures of its records, **New sample** takes a sample of its records to review, and **Record finding** keeps what you found. **Lineage integrity** checks each of its records: the stored document, the run it came with, its signature, and the exact place of every claim in it. **Verify lineage** starts the check in the background, says how many records are checked, and then what how many of them lack. **Download signed receipt** saves the signed result, and **Download results** a file with one line for each record; the receipt names the SHA-256 of that file.

## Watch for poisoning

Above the table, Forecast warns when a source may be poisoned:

- **A flood.** The last 24 hours brought more than five times its usual daily volume, and at least 20 indicators.
- **Known good values.** At least half of what it brought in the last 24 hours matched known good values.

Open the source and look at its latest runs. If it is poisoned, quarantine it and withdraw what it published. See [Operate sources and runs](operate-sources.md#quarantine-or-retire-a-source).

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read what each source brings | `forecast:read` |
| See and set what a source costs | `forecast:source.cost.read`, and `forecast:source.cost.manage` to change it |
| Compare sources | `forecast:source.contribution.read` and `forecast:source.read` |
| Review a source's behavior, take samples and record findings | `forecast:source.security.read` and `forecast:source.security.review` |
| Verify signatures and lineage | `forecast:integrity.verify` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Feed poisoning signals are unavailable** | Forecast could not run the check this time. | Reload the page later. Look at the sources' latest runs meanwhile. |
| **No source performance yet** | No source brought anything yet. | Wait for the first runs. See [Add a source](add-a-source.md). |
| **Warning-list rate** stays at zero | No list of known good values is enabled. | Enable the lists. See [Filter noise with known good values](warninglists.md). |

## Next steps

- [Operate sources and runs](operate-sources.md)
- [Filter noise with known good values](warninglists.md)
- [Read the Home view](../overview/home.md)
