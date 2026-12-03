---
description: "Browse threats, arsenal, techniques, indicators, targets and how they are connected."
tags: [Forecast, Threat landscape, ATT&CK]
publishedAt: "2026-11-20"
updatedAt: "2026-12-02"
---

# Browse the threat landscape

The threat landscape is the library of everything Forecast knows, one page for each kind of record. Every page is a table you search, filter and open. Select a record to open its profile.

## Before you begin

* A role with `forecast:read`. See [Permissions](../reference/permissions.md).
* A Forecast clearance. See [Assign clearances](../settings/clearances.md).
* An active MITRE ATT&CK Enterprise source. It brings the groups, software and techniques and most of their connections. See [Add a source](../collect/add-a-source.md).

## Find the page

| Page | Holds |
| --- | --- |
| **Threats** | Groups, threat actors, campaigns and incidents |
| **Arsenal** | Malware, tools, vulnerabilities and malware analyses |
| **Techniques** | The ATT&CK matrix, techniques, mitigations and MITRE ATLAS |
| **Indicators** | Indicators, observables and infrastructure |
| **Targets** | Organizations and sectors, locations, the map and who targets whom |
| **Graph** | Records and how they are connected, as a graph |

The table's own button adds a record of the kind you are reading, for example **Add campaign**. Select several records to add them to an investigation, export them, or act on all of them.

## Read ATT&CK and ATLAS coverage

Open **Techniques**. **ATT&CK matrix** shows every technique under its tactic. A technique is covered when at least one record you may see names it or is connected to it. Select a technique, or a tactic, to search for it in Discover. **MITRE ATLAS** shows techniques against AI systems. When a knowledge base is not here yet, **Add MITRE ATLAS** or **Add MITRE ATT&CK** adds its public source, checks it, activates it and starts the collection; the matrix fills as soon as it has landed. It needs permission to add, activate and run sources.

<figure><picture><source srcset="../.gitbook/assets/forecast-attack-coverage-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-attack-coverage.png" alt="Forecast ATT&amp;CK coverage by tactic and the visible technique references"></picture><figcaption><p>Select a technique to read what is known about it.</p></figcaption></figure>

**Use a layer as scope** takes an Enterprise Navigator 4.5 file and narrows the matrix to its techniques for this session. **Navigator layer** saves the matrix as a layer and needs permission to share. A score of 1 marks a technique with a visible reference and 0 a gap.

## See who targets whom

Open **Targets** and choose **Who targets whom**. The charts rank the targets and the threats with the most recorded `targets` connections. **Map** draws the world: countries are shaded by how much is connected to the locations in them, and locations with coordinates are marked. Select a country or a point to open it.

## Explore connections

Open **Graph**, or **Explore current and historical relationships** on a profile.

1. Choose where to start, the direction, the kinds of connection, how far to go and how many records to draw.
2. **Valid at** keeps connections whose evidence held at that moment. **As recorded at** reads the connections as Forecast knew them then. Markings are always checked as they are today.
3. Select a record to expand it, pin it, hide it, or find a path to another.
4. **Load next relationships** reads the next page. **Capture comparison** keeps what is drawn, so a later change shows what was added or removed.

## Related

* [Search intelligence in Discover](search.md)
* [Curate indicators and objects](catalog.md)
* [Review an intelligence profile](intelligence-profile.md)
