---
description: "Read source health, edit a source, run it, inspect run evidence, retry or replay, respond to incidents, and quarantine or retire a source."
tags: [Forecast, Sources, Runs, Incidents]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Operate sources and runs

Once a source is active, the source workspace and the run workspace are where you keep collection healthy. Open **Direct & Collect** > **Sources** and select a source.

## Before you begin

* A role with `forecast:source.read` to read sources and runs, `forecast:manage` to edit, `forecast:source.run` to run, cancel, retry and replay. See [Permissions](../reference/permissions.md).
* An active source. See [Add a source](add-a-source.md).

## Read the inventory

The **Inventory** tab lists every source with its lifecycle and health, and **Last successful collection**. The headline counts **Run issues in 24h**, **Paused or quarantined**, **Drafts** and **Credentials expiring**. Filter by **Lifecycle**, **Health** (**Healthy**, **Degraded**, **Failed**, **Unknown**), **Connector** and **Operational state**.

## Edit a source

The workspace has one continuous form with these sections: **Identity**, **Connection**, **Collection**, **Mapping**, **Sample preview**, **Policy**, **Quality**, **Routing** and **Observability**.

| Section | Key settings |
| --- | --- |
| Connection | **Endpoint URL**, **Network route** (**Default egress**, **Private route**, **Managed proxy**), **Timeout in seconds** (1 to 300) |
| Collection | **Interval in minutes**, **Cursor strategy** (**Incremental high-water mark**, **Provider cursor**, **Time window**, **Full snapshot**), **Concurrency** (1 to 32), **Maximum records per run** (capped by `forecast.collection` `maximum_records_per_run`, 100,000 by default) |
| Mapping | **Normalized target** (**STIX 2.1**, **Native object**, **MISP object**), **Controlled vocabulary**, **Field map**, **Transform chain** (up to 100 steps) |
| Policy | **Deduplicate records**, **Reject invalid records**, **Quarantine unknown markings**, **Allow enrichment**, **Raw evidence retention in days** (1 to 36,500) |
| Quality | **Minimum acceptance percentage**, **Maximum latency in minutes**, **Schema drift detection**, **Validation sample size** (1 to 1,000) |
| Routing | **Review queue**, **Eligible for automatic publication**, **Intelligence requirements** |
| Observability | **Alert on collection failure**, **Consecutive failures before alert** |

A draft, ready, activation-requested or paused source is editable. An active source must be paused first. Enter a **Change summary**, then **Save draft**; **Discard** drops local changes. Saving creates a new configuration version that needs validation and activation again.

## Run a source

Select **Run now** on an active source (needs `forecast:source.run`). Scheduled runs follow the interval. **Run history** lists each run with its **Status** and **Trigger**:

| Status | Meaning |
| --- | --- |
| **Queued** | Waiting to start |
| **Running** | Stages executing |
| **Succeeded** | Every stage completed |
| **Partial** | Some records or stages failed |
| **Failed** | The run failed |
| **Cancelled** | An operator cancelled it |

## Inspect a run

Open a run from **Run history** or **Open exact run evidence**. The run workspace shows:

* Counts: **Received**, **Accepted**, **Quarantined**, **Rejected**, **Duplicates**, **Conflicts**.
* **Stage execution**: connect, collect, parse, map, policy, persist and downstream stages with input, output and errors.
* **Source policy outcome**: what the saved policy decided for every record.
* **Execution contract**: the exact connector and configuration version bound to the run.
* **Cursor and resource state**, **Requirement routing**, **Record manifest** and **Replay lineage**.

Actions on the run:

| Action | Effect |
| --- | --- |
| **Cancel run** | Stops the current cancellable stage. Completed work and partial evidence stay in the receipt |
| **Retry stage** | Re-runs a **Failed stage** as a new run linked to this one |
| **Replay** | Re-processes records as a new run with a **Replay scope**: **Entire run**, **Time window** or **Selected records** |
| **Download receipt** | Downloads the run receipt, without secret values |
| **Open records** | Opens the run's source records |

## Respond to an incident

A failed run opens an **Operational incident** assigned to the source owner when **Alert on collection failure** is on, and a **Collection failure** task in the Work Queue. In the run workspace:

1. Select **Acknowledge** to record ownership while you investigate.
2. Fix the cause and retry or replay. A successful governed retry resolves the incident.
3. Or select **Resolve** to record the verified recovery or accepted disposition. **Reopen** restores an incident when recovery was not enough.

## Quarantine or retire a source

In **Restricted actions**:

* **Quarantine source** stops new downstream use at once. Evidence and run history stay for poisoning review. Select **Restore to paused** later, then **Resume**.
* **Retire source** stops scheduling permanently and keeps history. Review requirement contribution first.

{% hint style="warning" %}
Retirement is terminal. A retired source cannot be resumed; create a new source instead.
{% endhint %}

## Troubleshooting

| Code | Cause and fix |
| --- | --- |
| `SOURCE_RUN_FAILED` | Open the run and read the failed stage. |
| `SOURCE_REPLAY_SCOPE_TOO_LARGE`, `SOURCE_REPLAY_SCOPE_EMPTY` | Narrow or widen the replay scope. |
| `SOURCE_RECORD_LIMIT_EXCEEDS_POLICY` | **Maximum records per run** is above the realm maximum. |
| `SOURCE_INCIDENT_REASON_INVALID` | Enter a decision reason for the incident action. |
| `VERSION_CONFLICT` | The configuration changed. Reload the workspace. |

## Related

* [Add a source](add-a-source.md)
* [Measure source contribution](contribution.md)
* [Resolve work in the Work Queue](../overview/work-queue.md)

## Receive signed webhook or email deliveries

1. In **Sources**, create a source using **Webhook** or **Mailbox**. Select **Signed push from a relay** as the delivery method. For email, configure the relay to send the original RFC 5322 message. Forecast extracts the preferred inline MIME body, checks other inline alternatives and part-level handling headers for stricter TLP, and skips attachment subtrees. For a webhook, select the payload's wire format.
2. In **Signing key**, select a realm secret containing the relay's HMAC-SHA256 key (32 to 4096 bytes). Save the draft. The source workspace shows the intake path and the saved configuration version.
3. Open **Sample preview**, paste a representative delivery, and choose **Preview body**. Review the mapping and handling decisions. A preview accepts up to 256 KiB. Validate the saved configuration, mark it ready, and complete the realm's activation workflow.
4. Have the relay POST the original body over HTTPS to the displayed path. Use an uncompressed body of at most 1 MiB. Send one value for each header below.

| Header | Value |
| --- | --- |
| `X-Forecast-Timestamp` | Current Unix time in seconds, within five minutes of the Control Plane clock |
| `X-Forecast-Delivery` | A unique UUID for this delivery, retained for retries |
| `X-Forecast-Version` | The source configuration version shown in its workspace |
| `X-Forecast-Signature` | `v1=` followed by the hexadecimal HMAC-SHA256 signature |

Construct the signed UTF-8 string from these eight lines, separated by a single LF, with no final newline. Use lowercase hyphenated UUIDs, decimal version and time, and the lowercase SHA-256 digest of the exact body bytes.

```text
forecast-source-v1
POST
<realm UUID>
<source UUID>
<source version>
<Unix timestamp>
<delivery UUID>
<body SHA-256>
```

A successful request returns HTTP 202 with the delivery and run IDs. Follow the run in the source workspace for parsing and policy decisions. A retry with the same delivery ID and bytes returns the retained run. Sign the retry with a fresh timestamp. Reusing an ID with different bytes returns HTTP 409. An overloaded inbox returns HTTP 429, and unavailable storage returns HTTP 503.
