---
description: "Browse threats, malware, tools, vulnerabilities and targets, add a record by hand, see where attacks aim and explore how records are connected."
tags: [Forecast, Threat landscape]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Browse the threat landscape

The threat landscape is the library of everything Forecast knows, one page for each kind of record. Every page is a list you search, filter, sort and open; select a record to open its profile.

| You want to | Read |
| --- | --- |
| Find a threat group, an actor, a campaign or an incident | [Browse threats](#browse-threats) |
| Add a record that no source brings | [Add a record by hand](#add-a-record-by-hand) |
| Find malware, tools and vulnerabilities | [Browse the arsenal](#browse-the-arsenal) |
| See who is attacked and where | [See who is targeted](#see-who-is-targeted) |
| See how records are connected | [Explore the graph](#explore-the-graph) |

Open **Threat landscape**. Its pages are:

| Page | Holds |
| --- | --- |
| **Threats** | Groups, threat actors, campaigns and incidents |
| **Arsenal** | Malware, tools, vulnerabilities and malware analyses |
| **Techniques** | The MITRE ATT&CK and MITRE ATLAS matrices, techniques and mitigations. See [Read ATT&CK and ATLAS coverage](techniques.md). |
| **Indicators** | Indicators, observables and infrastructure. See [Work with indicators](catalog.md). |
| **Targets** | Organizations and sectors, locations, the map and who targets whom |
| **Graph** | The records and their connections, drawn as a graph |

## Browse threats

<figure><picture><source srcset="../.gitbook/assets/forecast-threats-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-threats.webp" alt="The Threats page on the Groups tab with the filters, the search, Export and the list of groups with their aliases"></picture><figcaption><p>Threats</p></figcaption></figure>

**Groups**, **Threat actors**, **Campaigns** and **Incidents** at the top switch between the kinds of threat.

1. **Source** and **TLP** keep the records of some sources or some markings.
2. **Search groups** finds a record by its name or an alias.
3. **Export** saves the records found as a file. See [Run bulk actions and exports](../overview/jobs.md). **Add group**, beside it, adds a record by hand. See [Add a record by hand](#add-a-record-by-hand).
4. **Kimsuky** is one of the groups, with the other names sources give it below its name. Select a group to open its profile. See [Review an intelligence profile](intelligence-profile.md).
5. **Connections** says how many records a group is connected to: the malware it uses, the techniques it runs, the campaigns it led. Select the column name to sort by it.

Tick rows to act on several records at once: add them to an investigation or a report, link them to a requirement, or watch them. **Export** at the top of the page saves the page as a PDF report.

## Add a record by hand

<figure><picture><source srcset="../.gitbook/assets/forecast-threat-add-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-threat-add.webp" alt="The Add group sheet with the name, aliases, description, ATT&CK references and workspace visibility"></picture><figcaption><p>Add group</p></figcaption></figure>

Select the add button of the list you are reading, for example **Add group** or **Add malware**.

1. **Name.** What the record is called.
2. **Aliases.** The other names it goes by. Add each one and press Enter.
3. **Description.** What is known about it.
4. **ATT&CK references.** The ATT&CK numbers of the techniques, groups or software it matches, such as `T1566` or `G0016`.
5. **Workspace visibility.** Who may see it: **Private**, a **Group**, an **Organization** or **Tenant-wide**.
6. **Add** creates the record. Its connections and its evidence are added on its own page afterwards.

A record added by hand shows **Added by hand** in the **Source** column. Incidents and malware analyses come from sources and partners only, so their lists have no add button.

## Browse the arsenal

<figure><picture><source srcset="../.gitbook/assets/forecast-arsenal-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-arsenal.webp" alt="The Arsenal page on the Malware tab with the platform filter and the platforms each malware runs on"></picture><figcaption><p>Arsenal</p></figcaption></figure>

**Malware**, **Tools**, **Vulnerabilities** and **Malware analyses** at the top switch between what attackers use.

1. **Platform** keeps the malware or tools that run on some platforms.
2. **Platforms** lists where each one runs. When there are many, select the count to see them all.

**Vulnerabilities** shows how serious each one is: its **CVSS** score, how **Likely exploited** it is and whether **Exploitation** has been reported. **Tools** holds legitimate software that attackers misuse.

## See who is targeted

<figure><picture><source srcset="../.gitbook/assets/forecast-targets-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-targets.webp" alt="The Targets page on the Organizations and sectors tab with the class filter and the targeted sectors and organizations"></picture><figcaption><p>Targets</p></figcaption></figure>

**Organizations and sectors**, **Locations**, **Map** and **Who targets whom** at the top switch between the views of targets.

1. **Class** keeps the targets of one kind, for example whole sectors or single organizations.
2. **Financial services** is one of the targets, with its class and how many records are connected to it. Select a target to open its profile.

<figure><picture><source srcset="../.gitbook/assets/forecast-targets-map-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-targets-map.webp" alt="The Map tab with a world map shaded by the connections of each country and the list of locations below it"></picture><figcaption><p>Map</p></figcaption></figure>

1. **Where the intelligence points.** Each country is shaded by how many records are connected to the locations in it. Locations a source gave coordinates for are marked.
2. **Location** lists the same places below the map, with the country and region of each under **Place**, and its **Connections**.

Select a country to search for its locations in Discover, or a marked point to open its profile. **Who targets whom** ranks, in two charts, the most targeted records and the threats with the most connections. Select a bar to open it in **Graph**.

## Explore the graph

<figure><picture><source srcset="../.gitbook/assets/forecast-graph-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-graph.webp" alt="The Graph page with the search, the relationship types filter, the relationship canvas and the entities ranked by visible connections"></picture><figcaption><p>Graph</p></figcaption></figure>

1. **Search entities by name** keeps the records whose name matches, with what they are connected to.
2. **Relationship types** keeps some kinds of connection, such as uses or targets.
3. **Relationship canvas** draws every record and connection within your access as points, coloured by kind: technique, adversary, capability, operation, exposure, infrastructure, observable or context. Above it, a line says how many records and connections are drawn. Scroll to zoom, drag to move around, and select a kind in the legend to hide or show it. **Reset view** fits everything drawn back into the canvas.
4. **Entities by visible connections** ranks what is drawn by its number of connections.

Select a point, or a record in the list, to trace its connections: they stand out on the canvas and the list shows each one with its kind of connection and direction. Select a connected record to move on to it, **Open profile** to open the selected record, or **All entities** to go back to the ranking. A double click on a point opens its profile directly.

Records keep their place on the canvas while you search and filter. To follow one record's connections step by step, or to read them as they stood at a date, open the record's profile. See [Review an intelligence profile](intelligence-profile.md).

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Browse the pages and open records | `forecast:read` |
| Add a record by hand | `forecast:manage` |
| Export a list | `forecast:share` |
| Add records to an investigation | `forecast:investigation.edit` |
| Add records to a report | `forecast:report.edit` |
| Link records to a requirement | `forecast:requirement.match` |

Every page shows only what your clearance lets you read. See [Assign clearances](../settings/clearances.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A list says it has no records yet | No source has brought this kind of record. | Add a source that brings it. See [Add a source](../collect/add-a-source.md). |
| **Nothing matches** | The search or the filters leave nothing. | Select **Clear filters**. |
| A filter says **There is nothing to filter by yet.** | No record of this list has a value for that filter. | Nothing to do. The filter fills when records have values. |
| **No location is recorded yet.** below the map | No source brings locations, and no description of an actor names one. | Add locations by hand on **Locations**, or a source that names them. |
| **Add group** or **Export** is missing | You lack the permission. | Ask for the permission in the table above. |

## Next steps

- [Read ATT&CK and ATLAS coverage](techniques.md)
- [Work with indicators](catalog.md)
- [Review an intelligence profile](intelligence-profile.md)
