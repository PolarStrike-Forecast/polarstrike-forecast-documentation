---
description: "The numeric limits Forecast enforces on sources, searches, bulk work, exports, investigations and sharing."
tags: [Forecast, Reference, Limits]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Limits

These limits are enforced by the Forecast backend. A request above a limit is refused with the code shown on the related page.

## Sources

| Limit | Value |
| --- | --- |
| Source name | 2 to 200 characters |
| Collection purpose | 3 to 4,000 characters |
| Source organization | Up to 240 characters |
| Endpoint | 8 to 2,000 characters |
| Collection interval | 1 minute to 30 days, and at least `forecast.collection` `minimum_schedule_seconds` (60 seconds by default) |
| Connection timeout | 1 to 300 seconds |
| Concurrency | 1 to 32 |
| Records per run | Up to `forecast.collection` `maximum_records_per_run` (100,000 by default) |
| Transform chain | Up to 100 steps |
| Raw evidence retention | 1 to 36,500 days |
| Validation sample size | 1 to 1,000 records |
| Sample retention | At most 30 days |
| Fetched document (feed download, MISP search, TAXII page, sample) | 128 MiB, refused with `SOURCE_SAMPLE_TOO_LARGE` on a sample. The MITRE ATT&CK Enterprise bundle is about 47 MiB |

## Search and lookup

| Limit | Value |
| --- | --- |
| Structured query conditions | 12 |
| Structured query value | 200 characters |
| Structured query page | Up to 200 results (50 by default) |
| Date conditions | Up to 3,650 days |
| Match values batch | 1,000 values, each up to 4,096 characters |
| TAXII 2.1 page | 1 to 1,000 objects (100 by default) |

## Indicators and jobs

| Limit | Value |
| --- | --- |
| CSV import | 5,000 rows and 5,000,000 bytes |
| Bulk command | 1,000 records |
| Bulk preview validity | 15 minutes |
| Tags per bulk tag action | 1 to 20 tags of 1 to 64 characters |
| Queue decision reason | 8 to 2,000 characters |
| Export | 10,000 records |
| Export file availability | 168 hours |
| Watch in SIEM | 500 indicators per rule; rule name up to 200 characters; interval 30 seconds to 1 day |

## Investigations and analysis

| Limit | Value |
| --- | --- |
| Attachments | 100 active files per investigation, 25 MB each |
| Key assumptions, collection gaps | 500 each |
| Mentions per comment | 20 |
| Signal override expiry | `forecast.scoring` `override_expiry_days` (90) |
| Operational priority validity | 24 hours |

## Sharing and automation

| Limit | Value |
| --- | --- |
| Destination test validity for activation | 24 hours |
| Report audience preview validity | 30 minutes |
| Package withdrawal reason | At least 8 characters |
| Automation rule name | Up to 160 characters |
| Automation value contains | Up to 500 characters |
| Atlas lookup table | 20,000 live indicators (the strongest are kept) |
| Detection handoff sweep | 50 handoffs per change or sweep |

## Related

* [Error codes](error-codes.md)
* [Change Forecast policy](../settings/policy.md)
