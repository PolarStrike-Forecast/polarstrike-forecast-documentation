---
description: "Define your sectors, technology, threat concerns, geographies and crown-jewel assets so Forecast ranks intelligence by relevance."
tags: [Forecast, Relevance, Settings]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Set the organizational context

The relevance profile describes your organization. Forecast uses it to rank intelligence, collection work and analyst attention, and to measure the organizational relevance signal on every intelligence profile. Open **Administration** > **Settings** and select **Organizational context**.

## Before you begin

* A role with `forecast:manage` to edit the profile. `forecast:read` shows it. See [Permissions](../reference/permissions.md).
* The sector and region vocabularies come from the `forecast.taxonomies` policy. See [Change Forecast policy](policy.md).

## Edit the relevance profile

1. Select edit on **Relevance profile** to open **Edit relevance profile**.
2. Add values to each dimension:

   | Dimension | Example values |
   | --- | --- |
   | **Sectors** | `manufacturing`, `energy` (from the default taxonomy: energy, finance, government, healthcare, manufacturing, technology, telecommunications, transportation) |
   | **Technology stack** | The products and platforms you run |
   | **Threat concerns** | For example ransomware or supplier access |
   | **Geographies** | Regions from the taxonomy: africa, asia_pacific, europe, latin_america, middle_east, north_america |
   | **Crown-jewel assets** | The systems whose compromise matters most |

3. Select **Save profile**.

Until at least one dimension is defined, the profile shows **Relevance scoring is not configured**.

## Where relevance appears

* The **Organizational relevance** signal on intelligence profiles. See [Review an intelligence profile](../intelligence/intelligence-profile.md).
* The relevance weight (35%) in operational priority, from `forecast.scoring`.
* Requirement matching. See [Define an intelligence requirement](../collect/requirements.md).

## Related

* [Intelligence, markings and clearances](../concepts/intelligence-model.md)
* [Define an intelligence requirement](../collect/requirements.md)
