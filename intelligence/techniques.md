---
description: "Read how much of MITRE ATT&CK and MITRE ATLAS your intelligence covers, narrow the matrix to a Navigator layer, and browse techniques and mitigations."
tags: [Forecast, Techniques, ATT&CK, ATLAS]
publishedAt: "2026-12-05"
updatedAt: "2026-12-05"
---

# Read ATT&CK and ATLAS coverage

**Techniques** shows how attacks are carried out and what stops them. The two matrices show, technique by technique, whether any intelligence or indicator you may read names it, so you see at once where Forecast knows a lot and where it knows nothing.

| You want to | Read |
| --- | --- |
| See which ATT&CK techniques your intelligence covers | [Read the ATT&CK matrix](#read-the-attck-matrix) |
| Narrow the matrix to the techniques that matter to you | [Use a Navigator layer](#use-a-navigator-layer) |
| See techniques against AI systems | [Read the ATLAS matrix](#read-the-atlas-matrix) |
| Browse techniques and mitigations as a list | [Browse techniques and mitigations](#browse-techniques-and-mitigations) |

Open **Threat landscape**, then **Techniques**.

## Read the ATT&CK matrix

<figure><picture><source srcset="../.gitbook/assets/forecast-techniques-attack-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-techniques-attack.webp" alt="The MITRE ATT&CK matrix with the coverage summary, the search, the coverage legend and the techniques under each tactic"></picture><figcaption><p>MITRE ATT&CK</p></figcaption></figure>

**MITRE ATT&CK**, **MITRE ATLAS**, **Techniques** and **Mitigations** at the top switch between the two matrices and the two lists.

1. **Use a layer as scope** narrows the matrix to the techniques of a Navigator layer. See [Use a Navigator layer](#use-a-navigator-layer).
2. **Navigator layer** saves the matrix as a layer file for the ATT&CK Navigator.
3. **Techniques covered** and the rows below it: how many techniques and tactics have at least one record, how many have none, and whether you read the whole matrix or a layer.
4. **Search tactics or techniques** keeps the tactics and techniques whose name or number matches.
5. **Colour by coverage** colours each technique by its state. **Colour by number of references** shades it by how many records name it instead.
6. **Covered**, **At risk**, **Gap** and **Disabled** say how many techniques are in each state. Select a state to hide or show it, or **Only** beside it to show nothing else. **Show all** brings every state back.

Below, each column is a tactic with its techniques. Each technique shows its number, its name and how many records name it.

A technique is **Covered** when at least one intelligence record or indicator you may read names it or is connected to it, and a **Gap** when none does. Select a technique to open the records that name it in Discover. Select a tactic to search for every technique of that tactic.

**Coverage** filters the matrix by state like the legend does, and **Hide sub-techniques** shows the parent techniques only. The matrix counts only what your clearance lets you read, so two people can see different coverage.

## Use a Navigator layer

A layer from the MITRE ATT&CK Navigator lists the techniques that matter to you, for example those used against your sector.

1. Select **Use a layer as scope** and choose an Enterprise layer file, saved from Navigator version 4.5.
2. The matrix keeps only the layer's techniques, and **Scope** reads **Navigator layer**.
3. Select **Clear layer** to read the whole matrix again.

The layer stays for this visit only and is not saved. **Navigator layer** does the reverse: it saves the matrix as a layer, with a score of 1 for each technique that has a reference and 0 for a gap, so you can open your coverage in Navigator.

## Read the ATLAS matrix

<figure><picture><source srcset="../.gitbook/assets/forecast-techniques-atlas-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-techniques-atlas.webp" alt="The MITRE ATLAS matrix with techniques against AI systems under each tactic"></picture><figcaption><p>MITRE ATLAS</p></figcaption></figure>

1. **MITRE ATLAS** holds the techniques used against AI and machine learning systems.
2. **Techniques covered** says how many have at least one record.
3. **Search tactics or techniques** keeps the tactics and techniques whose name or number matches. The colouring and the legend work as on the ATT&CK matrix.

Below, each column is a tactic with its techniques. Select a technique to open the records that name it.

When a knowledge base is not in Forecast yet, its tab says so and offers **Add MITRE ATLAS** or **Add MITRE ATT&CK**. It adds the public source, checks it, activates it and starts the first collection; the matrix fills as soon as the records have landed. It needs the permissions to add, activate and run sources.

## Browse techniques and mitigations

<figure><picture><source srcset="../.gitbook/assets/forecast-techniques-list-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-techniques-list.webp" alt="The Techniques list with the technique number, tactics, platforms and connections of each technique"></picture><figcaption><p>Techniques</p></figcaption></figure>

1. **Tactic** and **Platform** keep the techniques of some tactics or some platforms. **Source** and **TLP** keep those of some sources or markings, and **Search techniques**, before them, finds a technique by its name.
2. **Export** saves the techniques found as a file, and **Add technique** adds a technique by hand, for one that no source brings yet.
3. **Connections** counts the records linked to each technique. The list is sorted by it, so the techniques that come up most are first.

Each row is a technique, such as **Deobfuscate/Decode Files or Information**, with its ATT&CK number under **ID**, its **Tactics** and the **Platforms** it applies to. Select a name to open its profile.

Select the column names to sort. Tick rows to add them to an investigation or a report, or to watch them. **Mitigations** lists what stops the techniques, in the same kind of table, without **Export** or adding by hand. See [Run bulk actions and exports](../overview/jobs.md).

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read the matrices and the lists | `forecast:read` |
| Save the matrix as a Navigator layer | `forecast:share` |
| Export the techniques found | `forecast:share` |
| Add a technique by hand | `forecast:manage` |
| Add the ATT&CK or ATLAS source from an empty matrix | `forecast:source.create`, `forecast:source.test`, `forecast:source.edit`, `forecast:source.activate.request`, `forecast:source.activate` and `forecast:source.run` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **MITRE ATT&CK is not here yet** | No ATT&CK source is active. | Select **Add MITRE ATT&CK**, or ask someone who manages sources. See [Add a source](../collect/add-a-source.md). |
| **MITRE ATLAS is being collected** | The ATLAS source was added and its first collection has not landed yet. | Wait a few minutes. The matrix fills by itself. |
| Every technique is a gap although the source ran | Your clearance is below the marking of the records. | Ask an administrator about your clearance. See [Assign clearances](../settings/clearances.md). |
| **Navigator layer** is missing | Saving a layer needs `forecast:share`. | Ask for the permission. |
| The layer file is refused | It is not an Enterprise layer, or not from Navigator version 4.5. | Save the layer again in Navigator as an Enterprise layer. |

## Next steps

- [Browse the threat landscape](landscape.md)
- [Search intelligence in Discover](search.md)
- [Review an intelligence profile](intelligence-profile.md)
