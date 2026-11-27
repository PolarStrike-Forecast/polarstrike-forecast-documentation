---
description: "Add a governed source from the Forecast source catalog, preview a sample, validate it and activate collection."
tags: [Forecast, Sources, Collection]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Add a source

A source is a governed, versioned collection definition. It binds the endpoint, authentication, schedule, mapping, policy, quality thresholds, routing and alerting to an audited lifecycle. Open **Direct & Collect** > **Sources**, or press `g` then `s`.

## Before you begin

* A role with `forecast:manage` to create, validate and activate sources. See [Permissions](../reference/permissions.md).
* A Forecast clearance at or above the source's default marking, for you and for the owner you choose. See [Assign clearances](../settings/clearances.md).
* Outbound HTTPS from the Control Plane to the endpoint. See [Before you begin](../get-started/before-you-begin.md#network-access-for-sources).
* For authenticated sources, a secret in the platform secret store. See the [platform documentation](/docs/platform/README.md).

## The source catalog

**Connection template** offers the built-in templates, in recommended order:

| Template | Wire format | Default trust class | Interval | Authentication |
| --- | --- | --- | --- | --- |
| Federated PolarStrike Forecast | STIX 2.1 | B | 15 minutes | `Authorization: Bearer` with a peer API key holding the `taxii:read` scope |
| MISP instance | MISP attributes | B | 60 minutes | MISP Automation key, raw in `Authorization` |
| MITRE ATT&CK Enterprise | STIX 2.1 | A | 1 day | None |
| MITRE ATT&CK ICS | STIX 2.1 | A | 1 day | None |
| MITRE ATT&CK Mobile | STIX 2.1 | A | 1 day | None |
| Feodo Tracker botnet C2s (abuse.ch) | Mapped JSON | B | 60 minutes | None |
| TAXII 2.1 collection | STIX 2.1 | C | 30 minutes | Provider credential (HTTP Basic or Bearer) sent verbatim in `Authorization` |
| Recorded Future | STIX 2.1 | B | 60 minutes | API token in `X-RFToken` |
| Mandiant Advantage Threat Intelligence | STIX 2.1 | B | 60 minutes | OAuth2 bearer token in `Authorization` |
| CISA Automated Indicator Sharing (AIS) | STIX 2.1 | B | 2 hours | Per AIS enrollment, client certificate and credential |

MITRE ATT&CK Enterprise, MITRE ATT&CK ICS, MITRE ATT&CK Mobile and Feodo Tracker are public and need no account. The [Quickstart](../get-started/quickstart.md) connects all four. The three ATT&CK templates carry knowledge objects, not indicators; Feodo Tracker carries indicators. A fetched document may be up to 128 MiB; the ATT&CK Enterprise bundle is about 47 MiB.

## Create the source draft

1. Select **Add source**.
2. Pick a **Connection template**, or **Start without a template** to configure the connection yourself.
3. Check **Source name** (2 to 200 characters), **Source organization** (for example `abuse.ch` or `MITRE`) and **Collection purpose** (3 to 4,000 characters).
4. Choose the **Owner**. The owner's clearance must cover the default marking.
5. Choose the **Connector** (**TAXII 2.1**, **MISP**, **Vendor API**, **Webhook**, **Managed file**, **Mailbox**, **RSS or Atom**, **STIX bundle**, **Custom connector**), **Trust class** (Class A to F) and **Default marking**.
6. Enter the **Endpoint** and choose the **Wire format** (**STIX 2.1 bundle**, **TAXII 2.1 collection**, **Mapped JSON**, **MISP attributes**).
7. Set **Collection interval in minutes** (1 minute to 30 days, and not below the `forecast.collection` `minimum_schedule_seconds`).
8. In **Authentication**, choose **No authentication**, **API key (header)**, **API key (query parameter)**, **HTTP Basic**, **Bearer token**, **Custom headers** or **OAuth2 (client credentials)**, and select stored secrets by reference.
9. Select **Create source draft**.

{% hint style="danger" %}
Never paste a credential into the endpoint URL or a header value. Store it as a secret and select it in **Credential (secret)**. Resolved secret values never appear in source workspaces, samples, validation reports or receipts.
{% endhint %}

## Map a JSON feed

A **Mapped JSON** source needs a field map in the **Mapping** section. The Feodo Tracker template ships one verified against the live feed, a top-level array with `ip_address` and `malware` fields:

{% code title="Feodo Tracker field map" %}
```json
{ "value_field": "ip_address", "type_default": "ip", "description_field": "malware" }
```
{% endcode %}

## Preview, validate and activate

The draft opens in the source workspace.

<figure><picture><source srcset="../.gitbook/assets/forecast-source-workspace-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-source-workspace.png" alt="The source workspace of Feodo Tracker botnet C2s (abuse.ch) with source controls and the configuration sections"></picture><figcaption><p>The source workspace with Validate, lifecycle and Run now controls.</p></figcaption></figure>

1. In **Sample preview**, set **Records to fetch** and select **Fetch sample**. The preview applies the saved configuration version exactly as a run would and shows **Accepted**, **Flagged**, **Quarantined**, **Rejected or unmapped**, **Duplicates in sample** and **Already collected**. Nothing is ingested. Samples are kept at most 30 days.
2. Select **Validate**. A full validation runs the connection and authentication path and records mapping, policy and routing checks.
3. When the latest validation is `passed` or `warning`, select **Mark ready** and give a reason.
4. Select **Request activation**, then **Activate**. If an administrator turned `connector_approval_required` off, **Activate** appears directly after **Mark ready**.

{% hint style="success" %}
The source header shows `active` and **Configuration impact** shows **Next run**. The source also appears as active in the Sources inventory.
{% endhint %}

## Troubleshooting

| Code | Cause and fix |
| --- | --- |
| `SOURCE_SAMPLE_FETCH_FAILED` | The transport failed: none of the endpoint's vetted addresses answered (each is tried, IPv4 first), the host resolves to a blocked address, or the endpoint redirected (redirects are refused). Check outbound access, DNS and the exact URL. |
| `SOURCE_SAMPLE_AUTH_REJECTED`, `SOURCE_SAMPLE_AUTH_UNRESOLVED` | The endpoint answered 401 or 403, or the secret reference does not resolve. |
| `SOURCE_SAMPLE_ENDPOINT_REJECTED` | The endpoint answered with another HTTP error status. Check the URL, for example the collection ID of a TAXII 2.1 collection. |
| `SOURCE_SAMPLE_COLLECTION_UNAVAILABLE` | The TAXII server has no readable collection at that address. |
| `SOURCE_SAMPLE_TOO_LARGE` | The document exceeds the 128 MiB fetch limit. |
| `SOURCE_NETWORK_ROUTE_NOT_PRIVATE` | The private route refuses public addresses. Use **Default egress**. |
| `SOURCE_NETWORK_ROUTE_PROXY_UNAVAILABLE` | No managed proxy exists. Use **Default egress** or **Private route**. |
| `SOURCE_NAME_DUPLICATE` | Another source has this name. |
| `SOURCE_INTERVAL_BELOW_POLICY_MINIMUM` | Raise the interval to the policy minimum. |
| `SOURCE_CLASS_NOT_ALLOWED` | The trust class is not in `forecast.collection` `source_classes`. |
| `SOURCE_MARKING_EXCEEDS_CLEARANCE`, `SOURCE_OWNER_CLEARANCE_INVALID` | Your or the owner's clearance is below the default marking. |
| `SOURCE_WORKFLOW_STATE_INVALID` | The action does not apply, for example **Mark ready** before a passing validation. |

## Related

* [Operate sources and runs](operate-sources.md)
* [From collection to sharing](../concepts/collection-flow.md)
* [Federate with another Forecast deployment](../other-products/federation.md)
* [Filter noise with warninglists](warninglists.md)
