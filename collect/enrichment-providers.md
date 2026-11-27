---
description: "Add external enrichment providers such as VirusTotal, AbuseIPDB, AlienVault OTX and GreyNoise, test them and scope them to indicator types."
tags: [Forecast, Enrichment, Integrations]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Configure enrichment providers

Enrichment providers attach external context to indicators. The built-in local and self-lookup enrichers always run; external providers are HTTP services you add with your own API key. Open **Direct & Collect** > **Sources** and select **Enrichment providers**.

## Before you begin

* A role with `forecast:manage`. See [Permissions](../reference/permissions.md).
* An API key from the provider, stored in the platform secret store. See the [platform documentation](/docs/platform/README.md).
* Outbound HTTPS from the Control Plane to the provider.

## Provider presets

**Start from a preset** fills the URL template, method and authentication header:

| Preset | Applies to | Auth header |
| --- | --- | --- |
| VirusTotal \| Domain | `domain` | `x-apikey` |
| VirusTotal \| IP | `ip` | `x-apikey` |
| VirusTotal \| File hash | `md5`, `sha1`, `sha256` | `x-apikey` |
| AbuseIPDB \| IP check | `ip` | `Key` |
| AlienVault OTX \| Domain | `domain` | `X-OTX-API-KEY` |
| AlienVault OTX \| IP | `ip` | `X-OTX-API-KEY` |
| GreyNoise \| Community | `ip` | `key` |

## Add a provider

1. Select **New enricher**.
2. Pick a preset in **Start from a preset**, or **Custom configuration**.
3. Check the **Name** and the URL template. `{value}` is replaced by the observable, for example `https://www.virustotal.com/api/v3/domains/{value}`.
4. Set the observable scope (empty means all observable types) and the **Timeout (seconds)**.
5. In **Authentication**, select the secret that holds the API key.
6. Select **Add enricher**.

## Test and maintain

Select a provider to see its **Request** and **Coverage and access**. Select **Test** to call it once. **Edit** opens the form again (**Save enricher**); **Delete** removes it. Filter the list by **Status** and **Coverage** (**All indicator types**, **Selected types**).

Provider calls count against the `forecast.collection` `enrichment_budget_per_day` (10,000 by default). Enrichment results appear in **Match values** as the **Enrichment document** and raise **Enrichment coverage** on Home.

## Troubleshooting

| Code | Cause and fix |
| --- | --- |
| `ENRICHER_URL_BLOCKED` | The URL resolves to a blocked address. Use the provider's public endpoint. |
| `ENRICHER_URL_TEMPLATE_INVALID` | The template must contain `{value}`. |
| `ENRICHER_AUTH_UNRESOLVED` | The secret reference does not resolve. |
| `ENRICHER_HTTP_REJECTED` | The provider rejected the call, often an invalid API key. |
| `ENRICHER_TRANSPORT_FAILED`, `ENRICHER_RESPONSE_TOO_LARGE`, `ENRICHER_RESPONSE_INVALID_JSON` | The call failed or answered with an unusable body. |
| `ENRICHMENT_DAILY_BUDGET_EXHAUSTED` | The daily budget is spent. It resets the next day, or raise it in policy. |

## Related

* [Search intelligence in Explore](../intelligence/explore.md)
* [Change Forecast policy](../settings/policy.md)
