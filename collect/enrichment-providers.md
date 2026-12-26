---
description: "Add external enrichment providers that look up indicators with your own API keys, test them, and keep them within the daily budget."
tags: [Forecast, Enrichment]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Configure enrichment providers

Enrichment adds outside context to indicators: reputation, the hosts behind a domain, what other services know about a file. Forecast's own lookups always run. External providers are web services you add with your own API key.

| You want to | Read |
| --- | --- |
| See the providers | [Read the providers](#read-the-providers) |
| Add one | [Add a provider](#add-a-provider) |
| Check, change or remove one | [Test and maintain a provider](#test-and-maintain-a-provider) |

Open **Collection**, then **Sources**, then **Enrichment**.

## Read the providers

<figure><picture><source srcset="../.gitbook/assets/forecast-enrichers-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-enrichers.webp" alt="Enrichment in Sources with the filters, New enricher and each provider with its request, the indicator types it applies to and its status"></picture><figcaption><p>Enrichment</p></figcaption></figure>

1. **Status** and **Coverage** keep the enabled or disabled providers, and those for **All indicator types** or **Selected types**.
2. **New enricher** adds one. See [Add a provider](#add-a-provider).
3. **Provider** names each provider and the address it calls.
4. **Applies to** lists the indicator types it looks up; **All types** when none is chosen.

**Request** shows the method and the timeout, and **Authentication** how Forecast signs in to the provider. Each row has **Edit**, **Test** and **Delete**.

## Add a provider

<figure><picture><source srcset="../.gitbook/assets/forecast-enricher-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-enricher-new.webp" alt="The New enricher sheet with the preset, the name, the request URL and the observable scope"></picture><figcaption><p>New enricher</p></figcaption></figure>

Select **New enricher**.

1. **Start from a preset.** A ready-made provider that fills the fields below, or **Custom configuration** to fill them yourself.
2. **Name.** A name your team recognizes.
3. **Request URL.** The address Forecast calls. `{value}` stands for the indicator and `{type}` for its type.
4. **Observable scope.** The indicator types it looks up: **Domain**, **IP address**, **URL**, **Email address**, **MD5**, **SHA-1** or **SHA-256**. Leave it empty for all of them.

Below, choose the stored credential that holds your API key. **Add enricher** saves the provider, enabled.

A request URL for a domain lookup looks like this:

```text
https://reputation.example.com/api/v3/lookup/{value}
```

## Test and maintain a provider

- **Test** calls the provider once and shows what it answered.
- **Edit** changes its **Name**, **Request URL**, **Observable scope**, **Method** (GET, or POST that also sends the value) and **Timeout (seconds)**. **Save enricher** keeps the change.
- **Delete** removes it after you confirm.

What you promote from an alert is looked up right after, a few indicators at a time. **Enrich** on an indicator asks the providers again at once.

Calls to providers count against the daily enrichment budget of the **Collection** policy (10,000 a day unless changed). See [Change Forecast policy](../settings/policy.md). What providers answer appears on the indicator and in Discover. See [Search intelligence in Discover](../intelligence/search.md).

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read the providers | `forecast:read` |
| Add, test, edit and delete providers | `forecast:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The address is refused | It leads somewhere Forecast may not connect to. | Use the provider's public address. |
| The request URL is refused | It does not contain `{value}`. | Put `{value}` where the indicator goes. |
| The test says the credential cannot be read | The stored credential is missing or cannot be used. | Choose another stored credential. |
| The test says the provider refused the request | The API key is wrong or has no rights. | Check the key with the provider and store it again. |
| The test failed or the answer cannot be read | The provider did not answer, or answered too much or not in JSON. | Check the address and try again. |
| Enrichment stops for the day | Today's budget is spent. | Wait for tomorrow, or ask an administrator to raise the budget. |

## Next steps

- [Search intelligence in Discover](../intelligence/search.md)
- [Change Forecast policy](../settings/policy.md)
- [Work with indicators](../intelligence/catalog.md)
