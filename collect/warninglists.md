---
description: "Create warninglists of known-good values so matching indicators are tagged as likely false positives at ingest."
tags: [Forecast, Warninglists, Data quality]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Filter noise with warninglists

A warninglist holds known-good values, such as your own address space or popular domains. When an incoming or manually added indicator matches an enabled list, Forecast tags it `warninglist` so you can filter it as a likely false positive. Open **Direct & Collect** > **Sources** and select **Data quality**.

## Before you begin

* A role with `forecast:read` to read and `forecast:manage` to create, edit and delete lists. See [Permissions](../reference/permissions.md).

## Create a warninglist

1. Select **New warninglist**.
2. Enter the **Name**, an optional description, and the match type:

   | Match type | Matches when |
   | --- | --- |
   | `exact` | The value equals an entry |
   | `cidr` | An IP value falls inside an entry such as `10.0.0.0/8` |
   | `hostname_suffix` | A domain ends with an entry |
   | `substring` | The value contains an entry, ignoring case |

3. Enter **Entries (one per line)**.
4. Select **Create**.

{% code title="Entries for a cidr list of private address space" %}
```text
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
```
{% endcode %}

## Manage lists

Filter by **Status** (**Enabled**, **Disabled**), **Origin** (**Built-in**, **Custom**) and **Match type**. Select a list to see its **Definition**, **Entries**, **Lifetime hits** and the values it evaluates. **Edit** changes the definition; **Save entries** updates the entries; **Delete** removes a custom list. Built-in list entries are curated by the platform and cannot be edited or deleted.

Lists tag indicators; they do not delete them. The tag feeds the false-positive rate on the [Contribution](contribution.md) tab and the **Noise filtered (warninglist)** figure on Home.

## Troubleshooting

| Code | Cause and fix |
| --- | --- |
| `WARNINGLIST_CIDR_INVALID` | An entry in a `cidr` list is not a valid CIDR. |
| `WARNINGLIST_HOSTNAME_INVALID` | An entry in a `hostname_suffix` list is not a valid hostname. |
| `WARNINGLIST_MATCH_TYPE_INVALID` | Use `exact`, `cidr`, `hostname_suffix` or `substring`. |
| `WARNINGLIST_ENTRY_LIMIT_EXCEEDED`, `WARNINGLIST_ENTRIES_TOO_LARGE` | Split the entries across lists. |
| `WARNINGLIST_BUILTIN_CONTENT_IMMUTABLE` | Built-in lists cannot be changed. Create a custom list. |

## Related

* [Measure source contribution](contribution.md)
* [Automate indicator curation](../settings/automation-rules.md)
* [Curate indicators and objects](../intelligence/catalog.md)
