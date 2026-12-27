---
description: "Keep lists of known good values, such as your own addresses and popular domains, so that indicators matching them are flagged as likely false positives."
tags: [Forecast, Warninglists, Noise]
publishedAt: "2026-11-20"
updatedAt: "2026-12-27"
---

# Filter noise with known good values

A warninglist holds values that are known to be good: your own address ranges, popular domains, public resolvers. When an indicator that a source reports for the first time or that someone adds matches an enabled list, Forecast tags it as a likely false positive. Lists tag indicators; they never delete them.

| You want to | Read |
| --- | --- |
| See the lists and what they catch | [Read the lists](#read-the-lists) |
| Add your own list | [Create a warninglist](#create-a-warninglist) |
| Check whether a value is on a list | [Test a value](#test-a-value) |

Open **Collection**, then **Sources**, then **Known good values**.

## Read the lists

<figure><picture><source srcset="../.gitbook/assets/forecast-warninglists-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-warninglists.webp" alt="Known good values in Sources with the filters, Test value, New warninglist and each list with its match type, entries, hits and status"></picture><figcaption><p>Known good values</p></figcaption></figure>

1. **Status**, **Origin** and **Match type** keep some lists: enabled or disabled, **Built-in** or **Custom**, and how they match.
2. **Test value** checks one value against every enabled list. See [Test a value](#test-a-value).
3. **New warninglist** adds a list of your own. See [Create a warninglist](#create-a-warninglist).
4. **Warninglist** names each list. Select it to see its **Definition**, its **Entries** and its **Lifetime hits**.
5. **Hits** counts the indicators the list has flagged.

The flags feed the warning-list rate of each source in **What each brings**, and the noise filtered on Home. See [Measure source contribution](contribution.md).

## Create a warninglist

<figure><picture><source srcset="../.gitbook/assets/forecast-warninglist-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-warninglist-new.webp" alt="The New warninglist sheet with the name, the match type and the entries"></picture><figcaption><p>New warninglist</p></figcaption></figure>

Select **New warninglist**.

1. **Name.** What the list holds.
2. **Match type.** How a value matches an entry. See the table below.
3. **Entries (one per line).** The known good values. Type or paste them, or select **Choose a file** below the field to read them from a text file on your computer.

**Create** saves the list, enabled. Open it later to **Edit** its definition, change its entries with **Save entries**, or **Delete** it. The entries of a list of your own can be read from a file there too. The lists Forecast provides cannot be changed or deleted; disable one instead, or create your own.

| Match type | A value matches when |
| --- | --- |
| **Exact** | It equals an entry. |
| **Cidr** | It is an address inside a range such as `10.0.0.0/8`. |
| **Hostname suffix** | It is a domain that ends with an entry. |
| **Substring** | It contains an entry, whatever the case. |

Entries for a list of private address ranges:

```text
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
```

## Test a value

Select **Test value**, type the **Value** and select **Test value** in the sheet. Forecast lists every enabled list that matches it, or says **No enabled warninglist matched this value**. Nothing is changed.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read the lists and test a value | `forecast:read` |
| Create, edit, enable, disable and delete lists | `forecast:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| An entry of a **Cidr** list is refused | It is not a valid address range. | Write it as an address and a prefix length, such as `192.0.2.0/24`. |
| An entry of a **Hostname suffix** list is refused | It is not a valid domain. | Write the domain alone, without a scheme or a path. |
| The entries are refused as too many or too large | One list holds a limited number of entries. | Split them across several lists. |
| A list cannot be changed | Forecast provides it. | Disable it, or create your own list. |

## Next steps

- [Measure source contribution](contribution.md)
- [Automate indicator curation](../settings/automation-rules.md)
- [Work with indicators](../intelligence/catalog.md)
