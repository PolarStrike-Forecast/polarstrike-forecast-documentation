---
description: "Look up a Forecast code you copied with Copy error details: what it means and what to do."
tags: [Forecast, Reference, Errors]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Error codes

When Forecast refuses something, the screen explains the cause and what to do. **Copy error details** copies the full details for support, and they include a code. Find the code here to read what it means.

| You copied a code about | Read |
| --- | --- |
| Access, clearances or a record that changed | [Access and changes](#access-and-changes) |
| Sources and their runs | [Sources and collection](#sources-and-collection) |
| Indicators, imports, bulk actions and exports | [Indicators, search and jobs](#indicators-search-and-jobs) |
| Investigations and requirements | [Analysis](#analysis) |
| Destinations, packages and deliveries | [Sharing](#sharing) |
| Settings, automation and enrichment | [Settings and automation](#settings-and-automation) |

## Access and changes

| Code | Means | What to do |
| --- | --- | --- |
| `CLEARANCE_ASSIGNMENT_REQUIRED`, `CLEARANCE_UNASSIGNED` | You have no Forecast clearance. | Ask an administrator for one. See [Assign clearances](../settings/clearances.md). |
| `QUEUE_KIND_FORBIDDEN` | Your role does not take this kind of decision. | Ask for the permission. See [Permissions](permissions.md). |
| `FEATURE_NOT_LICENSED`, `PRODUCT_SOFT_LOCKED`, `PRODUCT_HARD_LOCKED` | The Forecast License, or the License of the receiver, is not active. | Ask an administrator to apply the License. |
| `VERSION_CONFLICT` | Someone changed the record after you opened it. | Reload the page and make your change again. |
| `VALIDATION_001` | A field is not valid, for example a search shorter than 2 characters. | Correct the field the screen points to. |

## Sources and collection

| Code | Means |
| --- | --- |
| `SOURCE_NAME_DUPLICATE`, `SOURCE_NAME_INVALID` | The name is taken, or is not 2 to 200 characters. |
| `SOURCE_CONNECTOR_INVALID`, `SOURCE_FORMAT_INVALID`, `SOURCE_TLP_INVALID`, `SOURCE_TRUST_CLASS_INVALID` | The connector type, wire format, marking or trust class is not one Forecast offers. |
| `SOURCE_INTERVAL_INVALID`, `SOURCE_INTERVAL_BELOW_POLICY_MINIMUM` | The interval is out of range, or shorter than the **Collection** policy allows. |
| `SOURCE_CLASS_NOT_ALLOWED` | The **Collection** policy does not allow this trust class. |
| `SOURCE_MARKING_EXCEEDS_CLEARANCE`, `SOURCE_OWNER_CLEARANCE_INVALID` | Your clearance, or the owner's, is below the source's default marking. |
| `SOURCE_RECORD_LIMIT_EXCEEDS_POLICY` | **Maximum records per run** is above what the **Collection** policy allows. |
| `SOURCE_CREDENTIAL_REFERENCE_INVALID` | The credential chosen for the source cannot be used. |
| `SOURCE_NETWORK_ROUTE_NOT_PRIVATE` | The **Network route** allows only private addresses, and the endpoint resolves to a public one. |
| `SOURCE_SAMPLE_FETCH_FAILED`, `SOURCE_SAMPLE_ENDPOINT_REJECTED` | The endpoint could not be reached, or answered with an error. |
| `SOURCE_SAMPLE_AUTH_REJECTED`, `SOURCE_SAMPLE_AUTH_UNRESOLVED` | The provider refused the credential, or the credential could not be read. |
| `SOURCE_SAMPLE_TOO_LARGE`, `SOURCE_SAMPLE_COLLECTION_UNAVAILABLE` | The document is larger than 128 MiB, or the server has no collection Forecast can read at that address. |
| `SOURCE_WORKFLOW_STATE_INVALID` | The source is not in a state that allows this change. |
| `SOURCE_RUN_FAILED`, `SOURCE_STAGE_RETRY_FAILED` | The run, or the retry of one of its stages, failed. Open the run to see the stage. |
| `SOURCE_REPLAY_SCOPE_EMPTY`, `SOURCE_REPLAY_SCOPE_TOO_LARGE`, `SOURCE_REPLAY_TIME_WINDOW_INVALID` | The replay covers nothing, too much, or an invalid time window. |
| `COLLECTION_POLICY_UNAVAILABLE` | Forecast could not read the **Collection** policy. Try again in a moment. |

## Indicators, search and jobs

| Code | Means |
| --- | --- |
| `INDICATOR_VALUE_INVALID`, `INDICATOR_TYPE_VALUE_MISMATCH` | The value is not something to look for, or not of the chosen type. |
| `INDICATOR_CONFIDENCE_INVALID` | Confidence is not between 0 and 100. |
| `INDICATOR_NOT_STAGED`, `INDICATOR_NOT_REVOCABLE`, `INDICATOR_REVOKED` | The indicator is not in the state the action needs. |
| `CSV_EMPTY`, `CSV_INVALID`, `CSV_INVALID_HEADER`, `CSV_DUPLICATE_COLUMN`, `CSV_VALUE_COLUMN_REQUIRED` | The table to import has no rows, is not text in UTF-8, or its first line does not name the columns. |
| `CSV_NAME_INVALID` | The name of the table's file cannot be used. |
| `CSV_ROW_INVALID`, `CSV_ROW_TOO_LONG` | One row of the table cannot be read. The job names the line and the reason. |
| `IMPORT_REFUSED_ROWS` | The import stopped after 10,000 refused rows. |
| `IMPORT_FILE_GONE`, `IMPORT_FILE_DAMAGED` | The stored table expired, or it is not the one that was uploaded. Import the file again. |
| `MATCH_BATCH_TOO_LARGE`, `MATCH_VALUE_INVALID` | More than 1,000 values to look up, or one value longer than 4,096 characters. |
| `BULK_SELECTION_TOO_LARGE`, `BULK_SELECTION_EMPTY`, `BULK_NOTHING_ELIGIBLE` | The selection holds more than 1,000 records, none, or none the action applies to. |
| `BULK_REASON_INVALID`, `BULK_TAGS_INVALID`, `BULK_INVESTIGATION_REQUIRED` | The action needs a reason, valid tags or an investigation. |
| `JOB_PREVIEW_STALE`, `JOB_PREVIEW_NOT_FOUND`, `JOB_PREVIEW_MISMATCH` | The preview is older than 15 minutes, or the records changed. Preview again. |
| `EXPORT_TOO_LARGE`, `EXPORT_FORMAT_UNSUPPORTED` | The file would be larger than 4 GB, or these records cannot take this format. |
| `JOB_ARTIFACT_EXPIRED`, `JOB_ARTIFACT_REQUESTER_ONLY`, `JOB_ARTIFACT_CLEARANCE_INSUFFICIENT` | The export file is gone, belongs to someone else, or holds records above your clearance. |
| `JOB_NOT_CANCELLABLE`, `JOB_CANCEL_NOT_PERMITTED`, `JOB_RETRY_REQUESTER_ONLY`, `JOB_NOTHING_TO_RETRY` | The job has finished, or only the person who started it may cancel or retry it. |
| `WATCH_NO_PUBLISHABLE_INDICATORS`, `WATCH_NO_EXPRESSIBLE_INDICATORS`, `WATCH_INDICATOR_LIMIT_EXCEEDED` | **Watch in SIEM** found no published indicator it can match, or more than 500. |

## Analysis

| Code | Means |
| --- | --- |
| `INVESTIGATION_READINESS_BLOCKED` | The investigation is not ready for this step. The screen lists what is missing. |
| `INVESTIGATION_INDEPENDENT_REVIEW_REQUIRED` | The author of a finding cannot accept it. Ask someone else. |
| `INVESTIGATION_FINDING_EVIDENCE_INVALID` | A finding needs at least one piece of evidence. |
| `INVESTIGATION_WORKFLOW_STATE_INVALID`, `INVESTIGATION_TASK_STATE_INVALID` | The investigation or the task is not in a state that allows this step. |
| `INVESTIGATION_PRIORITY_INVALID`, `INVESTIGATION_MARKING_INVALID` | A priority or marking Forecast does not offer. |
| `REQUIREMENT_KIND_INVALID`, `REQUIREMENT_CADENCE_INVALID`, `REQUIREMENT_CONSUMER_INVALID` | A kind, cadence or consumer Forecast does not offer. |
| `REQUIREMENT_LIFECYCLE_STATE_INVALID` | The requirement is not in a state that allows this step. |
| `COLLECTION_TASK_ACTION_INVALID` | The collection task is not in a state that allows this step. |

## Sharing

| Code | Means |
| --- | --- |
| `DELIVERY_DESTINATION_TEST_REQUIRED`, `DELIVERY_DESTINATION_TEST_FAILED` | A destination is activated only after a test that passed in the last 24 hours. |
| `DELIVERY_DESTINATION_URL_BLOCKED`, `DELIVERY_DESTINATION_EXPORT_REF_INVALID` | The destination address is not allowed, or the export location is not valid. |
| `DELIVERY_DESTINATION_KIND_INVALID`, `DELIVERY_DESTINATION_PRODUCT_UNAVAILABLE` | The destination type is unknown, or the receiver is not installed. |
| `DELIVERY_DESTINATION_TRANSITION_INVALID`, `DELIVERY_DESTINATION_RETIRED` | The destination is not in a state that allows this step, or it is retired. |
| `DELIVERY_FILE_NOT_READY` | The delivery to a file export has not written its file yet. |
| `PACKAGE_DESTINATIONS_REQUIRED`, `PACKAGE_EXPIRY_INVALID`, `PACKAGE_KIND_INVALID`, `PACKAGE_FORMAT_INVALID` | The package is missing a destination, or its lifetime, kind or format is not valid. |
| `PACKAGE_HUNT_QUERIES_INVALID`, `PACKAGE_HUNT_HYPOTHESIS_INVALID` | A hunt package needs a hypothesis, a scope and a query. |
| `PACKAGE_NOT_APPROVED`, `PACKAGE_NOT_EDITABLE`, `PACKAGE_ALREADY_WITHDRAWN` | The package is not in the state the action needs. |
| `PACKAGE_WITHDRAWAL_CONFIRMATION_MISMATCH`, `PACKAGE_WITHDRAWAL_REASON_INVALID` | Type the package name exactly, and give a reason of at least 8 characters. |
| `PUBLICATION_PURPOSE_CODE_INVALID`, `PUBLICATION_WITHDRAWAL_SCOPE_INVALID`, `PUBLICATION_WITHDRAWAL_REASON_INVALID` | The purpose, the withdrawal scope or the reason is not valid. |
| `INTELLIGENCE_REQUEST_CLEARANCE_UNASSIGNED` | An intelligence request came from someone without a Forecast clearance. |

## Settings and automation

| Code | Means |
| --- | --- |
| `SETTINGS_POLICY_OPEN_VERSION_EXISTS` | A version of this policy is already open. Decide it first. |
| `MISP_URL_BLOCKED` | The MISP address leads somewhere Forecast may not connect to. |
| `CLEARANCE_SELF_MODIFY_FORBIDDEN`, `CLEARANCE_CEILING_EXCEEDS_GRANTOR`, `CLEARANCE_USER_INVALID` | You cannot change your own clearance or grant more than your own, or the person is not an active user. See [Assign clearances](../settings/clearances.md). |
| `AUTOMATION_TLP_EXCEEDS_CLEARANCE` | The rule sets a marking above your clearance. |
| `AUTOMATION_PROPOSAL_NOT_PENDING`, `AUTOMATION_PROPOSAL_REASON_REQUIRED` | Someone already decided the proposal, or rejecting it needs a reason. |
| `ENRICHER_URL_BLOCKED`, `ENRICHER_AUTH_UNRESOLVED`, `ENRICHER_HTTP_REJECTED` | The enrichment provider's address is not allowed, its credential cannot be read, or it refused the request. |
| `ENRICHMENT_DAILY_BUDGET_EXHAUSTED` | Today's enrichment budget is spent. Enrichment resumes tomorrow. |
| `WARNINGLIST_CIDR_INVALID`, `WARNINGLIST_HOSTNAME_INVALID`, `WARNINGLIST_BUILTIN_CONTENT_IMMUTABLE` | A known good value is not a valid range or host name, or you tried to change a list Forecast provides. |

## Next steps

- [Troubleshoot Forecast](../troubleshooting.md)
- [Limits](limits.md)
- [Permissions](permissions.md)
