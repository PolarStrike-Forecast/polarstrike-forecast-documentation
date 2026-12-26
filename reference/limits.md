---
description: "The limits Forecast enforces on sources, searches, imports, bulk work, exports, investigations and sharing."
tags: [Forecast, Reference, Limits]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Limits

Forecast refuses a change or a request that goes past one of these limits, and the screen says which limit it met. Some limits come from Forecast Settings; the table says so, with the value Forecast uses until an administrator changes it.

| You want to know the limits of | Read |
| --- | --- |
| Sources and their runs | [Sources](#sources) |
| Searches and lookups | [Search and lookup](#search-and-lookup) |
| Imports, bulk actions and exports | [Indicators, imports and jobs](#indicators-imports-and-jobs) |
| Investigations and analysis | [Investigations and analysis](#investigations-and-analysis) |
| Sharing and automation | [Sharing and automation](#sharing-and-automation) |

## Sources

| Limit | Value |
| --- | --- |
| Source name | 2 to 200 characters |
| Collection purpose | 3 to 4,000 characters |
| Source organization | Up to 240 characters |
| Endpoint URL | 8 to 2,000 characters |
| Interval | 1 minute to 30 days, and never below the **Minimum schedule** of the **Collection** policy (60 seconds unless changed) |
| Timeout | 1 to 300 seconds |
| Records per run | Up to **Records per run** of the **Collection** policy (100,000 unless changed) |
| Validation sample size | 1 to 1,000 records |
| A kept sample | 1 to 30 days |
| One fetched document (a feed file, a page of results, a sample) | 128 MiB |

## Search and lookup

| Limit | Value |
| --- | --- |
| Conditions in one search | 12 |
| One search value | 200 characters |
| Results per page | Up to 200 |
| Date range | Up to 3,650 days |
| **A search** | 60,000 conditions, each value of a list counting as one, and 64 levels of brackets. One database statement carries no more. |

## Indicators, imports and jobs

| Limit | Value |
| --- | --- |
| A file to import | 4 MB |
| A table of indicators | 1 GB. The import stops after 10,000 refused rows. |
| A table that stopped | Can be continued for 7 days |
| One bulk action | 1,000 records |
| A bulk action preview | Valid for 15 minutes; preview again after that |
| Tags in one **Add tags** action | 1 to 20 tags of 1 to 64 characters |
| A reason for a decision | 8 to 2,000 characters |
| One export | A file of up to 4 GB |
| An export file | Downloadable for 7 days |
| **Watch in SIEM** | 500 indicators per Detection Rule; a rule name of up to 200 characters |

## Investigations and analysis

| Limit | Value |
| --- | --- |
| Attachments | 100 files per investigation, 25 MB each |
| Key assumptions and collection gaps | 500 of each per investigation |
| People mentioned in one comment | 20 |
| An analyst's override of a signal | Ends after the **Override expiry** of the **Scoring** policy (90 days unless changed) |
| Operational priority | Measured again every 24 hours |

## Sharing and automation

| Limit | Value |
| --- | --- |
| A destination test | Counts for activation for 24 hours |
| A report audience preview | Valid for 30 minutes |
| A reason to withdraw a package | At least 8 characters |
| Automation rule name | Up to 160 characters |
| **Value contains** in an automation rule | Up to 500 characters |
| Indicators Atlas matches at once | 20,000 published indicators; the strongest are kept |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A value is refused as too large or too long | It is above a limit on this page. | Lower it, or split the work into smaller parts. |
| A limit set in a policy refuses a value | An administrator set a stricter limit in Forecast policy. | Ask an administrator. See [Change Forecast policy](../settings/policy.md). |

## Next steps

- [Error codes](error-codes.md)
- [Change Forecast policy](../settings/policy.md)
- [Troubleshoot Forecast](../troubleshooting.md)
