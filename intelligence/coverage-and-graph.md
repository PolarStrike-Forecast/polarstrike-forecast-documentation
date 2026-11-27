---
description: "Measure ATT&CK technique coverage, read targeting concentration, and explore the relationship graph."
tags: [Forecast, ATT&CK, Graph, Targeting]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Analyze coverage, targeting and the graph

**ATT&CK**, **Targeting**, **Graph** and **Map** use the selection and filters in Explore. The coverage and targeting workspaces also provide an overview of the knowledge base.

## Before you begin

* A role with `forecast:read`. See [Permissions](../reference/permissions.md).
* A Forecast clearance. See [Assign clearances](../settings/clearances.md).
* An active MITRE ATT&CK Enterprise source. It supplies the technique inventory and most relationships. See [Add a source](../collect/add-a-source.md).

## Measure ATT&CK or ATLAS coverage

<figure><picture><source srcset="../.gitbook/assets/forecast-attack-coverage-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-attack-coverage.png" alt="Forecast ATT&amp;CK coverage by tactic and the visible technique references"></picture><figcaption><p>Select a tactic to inspect its techniques and supporting intelligence.</p></figcaption></figure>

1. Open **Explore** > **ATT&CK** and select **Coverage and matrices**. **Coverage** uses the ATT&CK inventory. **MITRE ATLAS** switches to AI and machine-learning techniques.
2. **Coverage by tactic** shows how many techniques have at least one visible intelligence reference. Select a tactic in the chart or use **Tactic** above **Technique references**. Select a technique to search its ID in Explore.
3. In ATT&CK **Coverage**, use **Import Navigator layer as scope** to select an Enterprise Navigator 4.5 JSON file. Enabled technique IDs intersect the visible Enterprise inventory. An entry with a tactic limits that technique to that tactic. Importing a file changes this view for the current session.
4. **Export coverage layer** requires sharing permission. The file contains the selected layer and tactic scope, with a score of 1 for a visible reference and 0 for a coverage gap. The service checks current clearance and Enterprise domain metadata at download. The table's search and coverage filters only affect the table. **Clear layer scope** restores the matrix inventory. [MITRE layer format 4.5](https://github.com/mitre-attack/attack-navigator/blob/master/layers/spec/v4.5/layerformat.md)

## Read targeting

Open **Explore** > **Targeting** and choose **Targeting workspace**. It shows **Tracked targets**, **Targeting links**, the **Leading target** and the **Top concentration** (share of measured targeting links). **Most-targeted entities by targeting links (count)** ranks sectors and organizations named in `targets` relationships. The **Identities** table lets you relate tracked actors to targeted sectors and organizations.

## Explore the graph

1. Select records in **Results**, then open **Graph**. Use **Inspect result node** and **Relationships in this selection** to review the same nodes and edges by keyboard.
2. Choose **Explore neighbors** for an identity, or **Explore from the selected roots** for up to eight identities. From an intelligence profile, select **Explore current and historical relationships** in its relationship table.
3. Choose direction, predicates, depth and node limit. **Valid at** restricts the graph to relationships with currently active evidence valid at the chosen UTC instant. **As recorded at** reads the relationship and endpoint versions recorded by the UTC checkpoint. Current markings still apply.
4. Select one or more evidence states. A disputed relationship has visible conflicting support. Retracted or superseded support can coexist with an active relationship when another source still supports it.
5. Use **Load next relationships** to read the next page. For a high-degree node choose **Next neighbors of this node**. Use the node and relationship selectors for details, path finding, pinning, hiding, focus and expansion. **Undo traversal** and **Redo traversal** restore earlier roots and filters.
6. When all pages are loaded, **Capture comparison** records the nodes, relationship versions and states in this browser view. Change the traversal to see what was added, removed or changed.

**Browse object relationships** opens the original object and indicator graph.

## Map recorded locations

Choose **Map** in Explore. Select a time window and time basis in the shared filter controls. Set **Minimum claim confidence** to narrow the displayed points. The map and its table use complete geographic coordinate pairs from visible location records. A recorded country or region can be selected in the result facets even when the record has no coordinates.

## Related

* [Search intelligence in Explore](explore.md)
* [Curate indicators and objects](catalog.md)
* [Set the organizational context](../settings/organizational-context.md)
