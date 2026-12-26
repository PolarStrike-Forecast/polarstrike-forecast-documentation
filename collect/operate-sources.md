---
description: "Keep sources healthy: change their settings, run them, read a run and its stages, retry or replay it, answer incidents, decide held records, and quarantine or retire a source."
tags: [Forecast, Sources, Runs, Collection]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Operate sources and runs

Once a source is active, its workspace and the workspace of each run are where you keep collection healthy: what it collects and how, what each run did, and what to do when a run fails or a record is held.

| You want to | Read |
| --- | --- |
| Change how a source collects | [Change a source](#change-a-source) |
| Run it and read what a run did | [Read a run](#read-a-run) |
| Answer a failed run | [Respond to an incident](#respond-to-an-incident) |
| Decide the records that wait for a person | [Decide held records](#decide-held-records) |
| Stop a source | [Quarantine or retire a source](#quarantine-or-retire-a-source) |
| Push deliveries to Forecast from a relay | [Receive signed webhook or email deliveries](#receive-signed-webhook-or-email-deliveries) |

Open **Collection**, then **Sources**, and select a source.

## Change a source

The source workspace is one form in these sections. See [Add a source](add-a-source.md#preview-validate-and-activate) for the workspace itself.

| Section | What you set there |
| --- | --- |
| **Connection** | The endpoint, the **Network route** (**Default**, or **Private addresses only** to refuse an endpoint that resolves to a public address) and the **Timeout in seconds**. |
| **Collection** | The interval, **What a run reads** of a TAXII or MISP server (see [Read everything or only what changed](#read-everything-or-only-what-changed)) and the **Maximum records per run**. |
| **Mapping** | For mapped JSON, the fields that hold each record's value, type, confidence, description and more. For TAXII, the one collection to read. |
| **Policy** | Whether to remove duplicates, reject invalid records, hold records with an unknown marking, allow enrichment, and how many days to keep a sample. |
| **Quality** | The share of records that must be accepted, the latest a run may be, whether to notice changes in the feed's structure, and the size of the validation sample. |
| **Routing** | The requirements its records serve. |
| **Observability** | Whether a failed run alerts its owner, and after how many failures in a row. |

A source that is active must be paused before you change it. Write a **Change summary** and select **Save draft**; **Discard** drops your changes. Each save is a new version of the settings, which must be validated and activated again.

**Changes** at the end of the workspace lists every version that was saved and every change of state, with its reason, who did it and when.

### Read everything or only what changed

A TAXII or MISP server is read page by page. A run that reaches **Maximum records per run** stops there, and the next one goes on behind it, until the whole server is read.

- **What changed since the last run** then reads only new and changed records. An indicator that the server does not change expires at the end of its type's validity.
- **Everything, from the beginning** reads the whole server again. Every indicator it still holds is renewed, so none expires while it is there. Choose this for a server that you want Forecast to mirror.

If you change the endpoint or the wire format, Forecast reads the source from its beginning.

### Indicators a source withdraws

A MISP attribute that is deleted or no longer marked for detection, and a STIX or TAXII object that is revoked, ends the report of that source. When no other source reports the indicator and no analyst confirmed it, its confidence falls to 0 and Nodes stop acting on it. Its page shows when the source withdrew it.

## Read a run

<figure><picture><source srcset="../.gitbook/assets/forecast-source-run-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-source-run.webp" alt="A source run with its counts, Download receipt, Held for review, Replay and the execution of each stage"></picture><figcaption><p>A source run</p></figcaption></figure>

An active source runs on its interval; **Run now** in the source workspace runs it at once. **Run history** at the bottom of the workspace lists every run. Select one to open it.

1. **received** and **accepted** count the records the run received and kept. The counts beside them say how many were held, rejected, duplicates or in conflict.
2. **Download receipt** saves the record of the run. It never holds a credential.
3. **Held for review** opens the records that wait for a decision. See [Decide held records](#decide-held-records).
4. **Replay** processes the records again as a new run, for the **Entire run**, a **Time window** or **Selected records**. **Retry stage** runs a failed stage again, and **Cancel run** stops a run that is still going.
5. **Stage execution** shows each stage, from connecting to keeping the records, with what went in, what came out and any error.

Further down, **Source policy outcome** says what the policy decided for the records, **Execution contract** the connector and settings the run used, **Cursor and resources** where it started and stopped, **Requirement routing** the requirements its records matched, **Record manifest** every record and its outcome, and **Replay lineage** its retries and replays.

| Run state | Means |
| --- | --- |
| **Queued** | Waiting to start. |
| **Running** | Its stages are running. |
| **Succeeded** | Every stage completed. |
| **Partial** | Some records or stages failed. |
| **Failed** | The run failed. |
| **Cancelled** | Someone stopped it. |

## Respond to an incident

When **Observability** asks for alerts, a failed run opens an **Operational incident** for the source owner and adds the run to the work that needs you on Home. In the run:

1. Select **Acknowledge** to say you are on it.
2. Fix the cause, then retry or replay. A retry that succeeds resolves the incident.
3. Or select **Resolve** with what you did. **Reopen** brings the incident back if the fix did not hold.

## Decide held records

<figure><picture><source srcset="../.gitbook/assets/forecast-held-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-held.webp" alt="Held for review in Sources with each record that waits for a person, what it needs, its priority, who has it and since when"></picture><figcaption><p>Held for review</p></figcaption></figure>

Open **Collection**, then **Sources**, then **Held for review**.

1. **Search** finds a held record by its title.
2. **203.0.113.77 marked TLP:RED by a Class C source** is one held record. Its title says what is held, and the line below says why. Select a row to decide it.
3. **High** is its priority: how urgent it is.

**What it needs** says what kind of decision waits: **Held record**, **Conflicting values**, **Which record is it**, **Possible duplicate**, **Expires soon** or **Source failed**. **With** says who has it, and **Since** how long it has waited.

<figure><picture><source srcset="../.gitbook/assets/forecast-held-record-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-held-record.webp" alt="A held record opened, with its priority, state, source, marking and detail, why it has its priority, and Release"></picture><figcaption><p>A held record</p></figcaption></figure>

1. **Work item** shows its **Priority**, **State**, **Records**, **Marking**, **Source** and **Detail**.
2. **Why this priority** lists what made it urgent.
3. **Release** lets the record count, with your reason. **Reject**, under **More actions**, discards it with your reason. **Assign or defer** gives it to someone or sets it aside until a time, new evidence or a higher priority.

Conflicting values and records that may be the same thing are decided where the record is. See [Resolve identities and conflicts](../intelligence/identity-and-conflicts.md).

## Quarantine or retire a source

Under **Restricted actions** in the source workspace:

- **Quarantine source** stops its records from being used at once, and keeps its evidence and run history for review. **Restore to paused**, then **Resume**, brings it back.
- **Retire source** stops it for good and keeps its history. Check what it brings to your requirements first. See [Measure source contribution](contribution.md).

{% hint style="info" %}
Retiring cannot be undone. A retired source cannot be resumed; add a new source instead.
{% endhint %}

## Receive signed webhook or email deliveries

A **Webhook** or **Mailbox** source can receive deliveries that a relay pushes to Forecast, instead of Forecast collecting them.

1. Add the source with the delivery method **Signed push from a relay**. For email, have the relay send the original message; Forecast reads its text and skips attachments. For a webhook, choose the wire format of what it sends.
2. In **Signing key**, choose the stored secret that holds the relay's signing key. Save the draft. The workspace shows where the relay sends deliveries and the version of the settings.
3. In **Sample preview**, paste a typical delivery and select **Preview body**. Then validate, mark ready and activate as for any source.
4. Have the relay send each delivery over HTTPS to the address the workspace shows, uncompressed, up to 1 MiB, with these headers:

| Header | Value |
| --- | --- |
| `X-Forecast-Timestamp` | The current time in seconds since 1970, within five minutes of the Control Plane's clock. |
| `X-Forecast-Delivery` | A new unique identifier for the delivery, kept the same when the relay retries. |
| `X-Forecast-Version` | The version of the source settings shown in the workspace. |
| `X-Forecast-Signature` | `v1=` and the HMAC-SHA256 signature, in hexadecimal, of the text below. |

The signed text is these eight lines, separated by a line feed, without a final line feed. Identifiers are lowercase with hyphens, and the last line is the lowercase SHA-256 of the exact body.

```text
forecast-source-v1
POST
<realm identifier>
<source identifier>
<source version>
<time in seconds>
<delivery identifier>
<body SHA-256>
```

Each accepted delivery starts a run you can follow in the source workspace. A retry with the same delivery identifier and body returns the same run; sign it with a new time. The same identifier with a different body is refused.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read sources and runs | `forecast:source.read` |
| Change a source | `forecast:source.edit` |
| Pause a source | `forecast:source.manage` |
| Run, cancel, retry and replay | `forecast:source.run` |
| Release or reject held records, quarantine a source and restore it | `forecast:source.quarantine` |
| Retire a source | `forecast:source.retire` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A run **Failed** | A stage failed. | Open the run, read **Stage execution**, fix the cause and retry the stage. |
| The replay is refused | It covers no records, or too many. | Widen or narrow the **Replay scope**. |
| **Maximum records per run** is refused | It is above what the **Collection** policy allows. | Choose a lower number, or ask an administrator. |
| The incident action is refused | It needs a reason. | Write why. |
| Your change is refused because the source changed | Someone saved a new version after you opened it. | Reload the workspace and make your change again. |
| **Release** cannot be selected | Your role cannot decide held records. | Ask for the permission in the table above. |

## Next steps

- [Add a source](add-a-source.md)
- [Measure source contribution](contribution.md)
- [Read the Home view](../overview/home.md)
