---
description: "Diagnose the Forecast problems you are most likely to meet: empty pages, sources that do not collect, missing search results and refused AI."
tags: [Forecast, Troubleshooting]
publishedAt: "2026-11-20"
updatedAt: "2026-12-01"
---

# Troubleshoot Forecast

Start with the symptom. Each row names the check and the fix. Codes are explained in [Error codes](reference/error-codes.md).

## Pages are empty or actions are refused

| Symptom | Check | Fix |
| --- | --- | --- |
| Catalogs and the queue show nothing although sources ran | Your clearance in **Settings** > **Clearances** | A user without a clearance reads no marked intelligence. [Assign clearances](settings/clearances.md) |
| `CLEARANCE_ASSIGNMENT_REQUIRED` on a command | The same | Assign a clearance at or above the record's marking |
| A queue tab is disabled | Its tooltip | Ask for the permission it names. See [Permissions](reference/permissions.md) |
| `PRODUCT_READ_LOCKED` | The installation license | Apply a license that includes Forecast |

## A source does not collect

| Symptom | Check | Fix |
| --- | --- | --- |
| **Fetch sample** fails with `SOURCE_SAMPLE_FETCH_FAILED` | Outbound HTTPS and DNS from the Control Plane to the source host | Open the route, for example to `feodotracker.abuse.ch` or `raw.githubusercontent.com` |
| `SOURCE_SAMPLE_AUTH_REJECTED` on an authenticated template | The stored secret and the header the template expects | Store the credential in the form the template names, for example `Bearer <key>` for Federated PolarStrike Forecast |
| `SOURCE_SAMPLE_TOO_LARGE` | The document size | A fetched document may be up to 128 MiB |
| The source stays `ready` | `forecast.collection` `connector_approval_required` | Select **Request activation**, then **Activate** |
| Runs fail repeatedly | The run's failed stage and the incident | See [Operate sources and runs](collect/operate-sources.md) |
| MITRE ATT&CK Enterprise shows **Review / retire** on Contribution | Expected | It delivers objects, not indicators. See [Measure source contribution](collect/contribution.md) |

## Search results are missing or stale

| Symptom | Check | Fix |
| --- | --- | --- |
| Results mention pending changes or omitted records | Read the freshness notice on the affected result list | Check projection status in the affected realm and refresh after recent changes have been projected. See [Search freshness and the read plane](concepts/read-plane.md). |
| Search by meaning ranks by keyword | The notice gives the reason, such as `EMBEDDINGS_NOT_CONFIGURED` | Use the keyword results or ask an administrator to review the embedding assignment. On older servers that refuse the search, search in Discover. |
| Indicators are not matched in Atlas | Their review status | Only **Published** indicators reach Atlas and TAXII. See [Curate indicators and objects](intelligence/catalog.md) |

## Forecast AI is refused

| Code | Fix |
| --- | --- |
| `FORECAST_AI_DISABLED` | Publish `forecast.ai` with `enabled` on. See [Change Forecast policy](settings/policy.md) |
| `FORECAST_AI_NOT_CONFIGURED` | Configure an LLM in the Forecast or platform assistant runtime settings |
| `FORECAST_AI_CLEARANCE_UNASSIGNED` | Assign yourself a clearance |

## Automation stopped

If sources stop collecting and scheduled releases stop at the same time, check **Settings** > **Runtime controls** for **Emergency stop is active**. See [Use the runtime controls](settings/runtime-controls.md).

## Related

* [Error codes](reference/error-codes.md)
* [Before you begin](get-started/before-you-begin.md)
* [Limits](reference/limits.md)
