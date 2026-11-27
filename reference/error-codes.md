---
description: "The Forecast error codes you meet in the Console, what each means and how to fix it."
tags: [Forecast, Reference, Errors]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Error codes

When Forecast refuses a request, the Console shows the server message, or the action name followed by the code in words, for example "Source could not be saved: Source name duplicate". The tables below list the codes by area.

## Access and concurrency

| Code | Meaning | Fix |
| --- | --- | --- |
| `CLEARANCE_ASSIGNMENT_REQUIRED`, `CLEARANCE_UNASSIGNED` | You have no valid Forecast clearance | [Assign clearances](../settings/clearances.md) |
| `QUEUE_KIND_FORBIDDEN` | Your role cannot work that queue kind | Ask for the permission in [Permissions](permissions.md) |
| `PRODUCT_READ_LOCKED` | The Forecast (or receiving product) license is not active | Apply the license |
| `IDEMPOTENCY_KEY_REQUIRED`, `IDEMPOTENCY_KEY_INVALID` | An API command was sent without a valid `Idempotency-Key` | Send a unique key with each command |
| `IDEMPOTENCY_KEY_CONFLICT` | The same key was reused with a different body | Use a new key |
| `VERSION_CONFLICT` | The record changed since you loaded it | Reload and repeat |
| `VALIDATION_001` | A field failed validation, for example a search shorter than 2 characters | Correct the field |

## Sources and collection

| Code | Meaning |
| --- | --- |
| `SOURCE_NAME_DUPLICATE`, `SOURCE_NAME_INVALID` | The name is taken or not 2 to 200 characters |
| `SOURCE_CONNECTOR_INVALID`, `SOURCE_FORMAT_INVALID`, `SOURCE_TLP_INVALID`, `SOURCE_TRUST_CLASS_INVALID` | An unsupported connector, wire format, marking or trust class |
| `SOURCE_INTERVAL_INVALID`, `SOURCE_INTERVAL_BELOW_POLICY_MINIMUM` | The interval is out of range or below the policy minimum |
| `SOURCE_CLASS_NOT_ALLOWED` | The trust class is not in `forecast.collection` `source_classes` |
| `SOURCE_MARKING_EXCEEDS_CLEARANCE`, `SOURCE_OWNER_CLEARANCE_INVALID` | Your or the owner's clearance is below the default marking |
| `SOURCE_RECORD_LIMIT_EXCEEDS_POLICY` | Records per run exceed the realm maximum |
| `SOURCE_CREDENTIAL_REFERENCE_INVALID` | The credential reference is malformed |
| `SOURCE_NETWORK_ROUTE_NOT_PRIVATE`, `SOURCE_NETWORK_ROUTE_PROXY_UNAVAILABLE` | The network route refused the endpoint |
| `SOURCE_SAMPLE_FETCH_FAILED`, `SOURCE_SAMPLE_ENDPOINT_REJECTED` | The endpoint could not be reached or answered with an error |
| `SOURCE_SAMPLE_AUTH_REJECTED`, `SOURCE_SAMPLE_AUTH_UNRESOLVED` | The credential was refused or the secret does not resolve |
| `SOURCE_SAMPLE_TOO_LARGE`, `SOURCE_SAMPLE_COLLECTION_UNAVAILABLE` | The document exceeds the 128 MiB fetch limit, or the TAXII server has no readable collection at that address |
| `SOURCE_VALIDATION_KIND_INVALID` | An unknown validation kind |
| `SOURCE_WORKFLOW_STATE_INVALID` | The lifecycle action does not apply to the current state |
| `SOURCE_RUN_FAILED`, `SOURCE_STAGE_RETRY_FAILED` | The run or the stage retry failed |
| `SOURCE_REPLAY_SCOPE_EMPTY`, `SOURCE_REPLAY_SCOPE_TOO_LARGE`, `SOURCE_REPLAY_TIME_WINDOW_INVALID` | The replay scope is empty, too large or invalid |
| `COLLECTION_POLICY_UNAVAILABLE` | The collection policy could not be read |

## Indicators, search and jobs

| Code | Meaning |
| --- | --- |
| `INDICATOR_VALUE_INVALID`, `INDICATOR_TYPE_VALUE_MISMATCH` | The value is not an observable, or not of the chosen type |
| `INDICATOR_CONFIDENCE_INVALID` | Confidence is not 0 to 100 |
| `INDICATOR_NOT_STAGED`, `INDICATOR_NOT_REVOCABLE`, `INDICATOR_REVOKED` | The indicator is not in the state the action needs |
| `CSV_EMPTY`, `CSV_TOO_LARGE`, `CSV_INVALID_HEADER`, `CSV_DUPLICATE_COLUMN`, `CSV_VALUE_COLUMN_REQUIRED`, `CSV_ROW_LIMIT_EXCEEDED` | The CSV import is empty, too large or malformed |
| `MATCH_BATCH_TOO_LARGE`, `MATCH_VALUE_INVALID` | More than 1,000 values, or a value above 4,096 characters |
| `EXPLORE_SUBJECT_INVALID` | An unknown structured query subject |
| `EMBEDDINGS_NOT_CONFIGURED` | Semantic search has no embedding model |
| `BULK_SELECTION_TOO_LARGE`, `BULK_SELECTION_EMPTY`, `BULK_NOTHING_ELIGIBLE` | The bulk selection is too large, empty, or has no eligible record |
| `BULK_REASON_INVALID`, `BULK_TAGS_INVALID`, `BULK_INVESTIGATION_REQUIRED` | A bulk parameter is missing or invalid |
| `JOB_PREVIEW_STALE`, `JOB_PREVIEW_NOT_FOUND`, `JOB_PREVIEW_MISMATCH` | The preview expired, changed or does not match the run |
| `EXPORT_TOO_LARGE`, `EXPORT_FORMAT_UNSUPPORTED` | More than 10,000 records, or STIX 2.1 for queue items |
| `JOB_ARTIFACT_EXPIRED`, `JOB_ARTIFACT_REQUESTER_ONLY`, `JOB_ARTIFACT_CLEARANCE_INSUFFICIENT` | The export file is gone or not yours to download |
| `JOB_NOT_CANCELLABLE`, `JOB_CANCEL_NOT_PERMITTED`, `JOB_RETRY_REQUESTER_ONLY`, `JOB_NOTHING_TO_RETRY` | The job cannot be cancelled or retried by you |
| `WATCH_NO_PUBLISHABLE_INDICATORS`, `WATCH_NO_EXPRESSIBLE_INDICATORS`, `WATCH_INDICATOR_LIMIT_EXCEEDED` | Watch in SIEM has no published, expressible indicators, or more than 500 |

## Analysis

| Code | Meaning |
| --- | --- |
| `INVESTIGATION_READINESS_BLOCKED` | A lifecycle readiness control is unmet |
| `INVESTIGATION_INDEPENDENT_REVIEW_REQUIRED` | An author cannot accept their own finding |
| `INVESTIGATION_FINDING_EVIDENCE_INVALID` | A finding needs at least one evidence item |
| `INVESTIGATION_WORKFLOW_STATE_INVALID`, `INVESTIGATION_TASK_STATE_INVALID` | The transition does not apply |
| `INVESTIGATION_PRIORITY_INVALID`, `INVESTIGATION_MARKING_INVALID` | An unsupported priority or marking |
| `REQUIREMENT_KIND_INVALID`, `REQUIREMENT_CADENCE_INVALID`, `REQUIREMENT_CONSUMER_INVALID` | An unsupported kind, cadence or consumer |
| `REQUIREMENT_LIFECYCLE_STATE_INVALID` | The transition does not apply |
| `RFI_QUESTION_REQUIRED` | An RFI needs a question |
| `COLLECTION_TASK_ACTION_INVALID` | The collection task action does not apply |

## Sharing

| Code | Meaning |
| --- | --- |
| `DELIVERY_DESTINATION_TEST_REQUIRED`, `DELIVERY_DESTINATION_TEST_FAILED` | Activation needs a fresh passing test |
| `DELIVERY_DESTINATION_URL_BLOCKED`, `DELIVERY_DESTINATION_EXPORT_REF_INVALID` | The destination address or export reference is refused |
| `DELIVERY_DESTINATION_KIND_INVALID`, `DELIVERY_DESTINATION_PRODUCT_UNAVAILABLE` | An unknown type, or no product registered that receiver |
| `DELIVERY_DESTINATION_TRANSITION_INVALID`, `DELIVERY_DESTINATION_RETIRED` | The lifecycle action does not apply |
| `PACKAGE_DESTINATIONS_REQUIRED`, `PACKAGE_EXPIRY_INVALID`, `PACKAGE_KIND_INVALID`, `PACKAGE_FORMAT_INVALID` | The package definition is incomplete or invalid |
| `PACKAGE_HUNT_QUERIES_INVALID`, `PACKAGE_HUNT_HYPOTHESIS_INVALID` | A hunt package needs a hypothesis, a scope and a query |
| `PACKAGE_NOT_APPROVED`, `PACKAGE_NOT_EDITABLE`, `PACKAGE_ALREADY_WITHDRAWN` | The package is not in the state the action needs |
| `PACKAGE_WITHDRAWAL_CONFIRMATION_MISMATCH`, `PACKAGE_WITHDRAWAL_REASON_INVALID` | Type the package name exactly and give a reason of at least 8 characters |
| `PUBLICATION_PURPOSE_CODE_INVALID`, `PUBLICATION_WITHDRAWAL_SCOPE_INVALID`, `PUBLICATION_WITHDRAWAL_REASON_INVALID` | An unsupported purpose, withdrawal scope or reason |
| `TAXII_LIMIT_INVALID` | A TAXII page size outside 1 to 1,000 |
| `INTELLIGENCE_REQUEST_CLEARANCE_UNASSIGNED` | A product request came from a user without a Forecast clearance |

## Settings, automation and AI

| Code | Meaning |
| --- | --- |
| `SETTINGS_POLICY_OPEN_VERSION_EXISTS`, `SETTINGS_CHANGE_EMPTY` | An open version exists, or the change is empty |
| `MISP_URL_BLOCKED` | The MISP URL resolves to a blocked address |
| `CLEARANCE_SELF_MODIFY_FORBIDDEN`, `CLEARANCE_CEILING_EXCEEDS_GRANTOR`, `CLEARANCE_USER_INVALID` | Clearance rules, see [Assign clearances](../settings/clearances.md) |
| `AUTOMATION_TLP_EXCEEDS_CLEARANCE`, `AUTOMATION_PROPOSAL_NOT_PENDING`, `AUTOMATION_PROPOSAL_REASON_REQUIRED` | Automation rule or proposal refused |
| `ENRICHER_URL_BLOCKED`, `ENRICHER_AUTH_UNRESOLVED`, `ENRICHER_HTTP_REJECTED`, `ENRICHMENT_DAILY_BUDGET_EXHAUSTED` | Enrichment provider refused or the daily budget is spent |
| `WARNINGLIST_CIDR_INVALID`, `WARNINGLIST_HOSTNAME_INVALID`, `WARNINGLIST_BUILTIN_CONTENT_IMMUTABLE` | Warninglist entry invalid or a built-in list edited |
| `FORECAST_AI_DISABLED`, `FORECAST_AI_NOT_CONFIGURED`, `FORECAST_AI_TASK_DISABLED`, `FORECAST_AI_PROVIDER_NOT_APPROVED`, `FORECAST_AI_EXTERNAL_PROCESSING_DISABLED`, `FORECAST_AI_CLEARANCE_UNASSIGNED` | Forecast AI refused, see [Ask Forecast a question](../intelligence/ask-forecast.md) |

## Related

* [Troubleshoot Forecast](../troubleshooting.md)
* [Limits](limits.md)
* [Permissions](permissions.md)
