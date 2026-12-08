---
description: "Add a source from a template or from scratch, preview a sample, validate it, and activate it."
tags: [Forecast, Sources, Collection]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Add a source

A source is a feed, a server or a service Forecast collects intelligence from. You add it as a draft, look at a sample of what it sends, validate it, and activate it; from then on it runs on its schedule and every run is recorded.

| You want to | Read |
| --- | --- |
| See the sources and how they are doing | [Read the sources](#read-the-sources) |
| Add one | [Create a source draft](#create-a-source-draft) |
| Check it and start collecting | [Preview, validate and activate](#preview-validate-and-activate) |

Open **Collection**, then **Sources**.

## Read the sources

<figure><picture><source srcset="../.gitbook/assets/forecast-sources-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-sources.webp" alt="The Sources page with its tabs, the filters, Import, Add source and each source with its kind, state, health and records"></picture><figcaption><p>Sources</p></figcaption></figure>

1. **State**, **Health**, **Kind** and **Problems** keep some sources. **Search sources** finds one by its name.
2. **Add source** adds one. **Import** brings in a file or a text instead. See [Import intelligence](import.md).
3. **Source** names each source, and **Kind** says how Forecast reads it. Select a row to open the source workspace.
4. **Health** says how its latest runs went.

**Accepted** is the share of what the source sent that Forecast kept, and **Records** counts what it holds now. **Last read** and **Next read** say when it last ran and when it runs next. The tabs **Sources**, **Held for review**, **What each brings**, **Enrichment** and **Known good values** switch between the sources, the records that wait for a decision, what each source contributes, enrichment and the values never to treat as threats.

## Create a source draft

<figure><picture><source srcset="../.gitbook/assets/forecast-source-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-source-new.webp" alt="The Add source sheet with the connection template, the source name, the organization, the collection purpose, the owner, the connector, the trust class and the default marking"></picture><figcaption><p>Add source</p></figcaption></figure>

Select **Add source**.

1. **Connection template.** A ready-made source, such as a MITRE ATT&CK matrix, a MISP instance, a TAXII 2.1 collection or another Forecast deployment. It fills the fields below. Choose none to fill them yourself.
2. **Source name** and **Source organization.** The name, from 2 to 200 characters, and who publishes the feed.
3. **Collection purpose.** Why you collect it: the requirement or the question it serves.
4. **Owner.** Who answers for the source. Their clearance must cover its default marking.
5. **Connector.** How Forecast reads it: **TAXII 2.1**, **MISP**, **Vendor API**, **Webhook**, **Managed file**, **Mailbox**, **RSS or Atom**, **STIX bundle** or **Custom connector**.
6. **Trust class** and **Default marking.** How far its records are trusted, from **Class A** to **Class F**, and the marking they get when they carry none.

Further down, give the **Endpoint**, the **Wire format** (**STIX 2.1 bundle**, **TAXII 2.1 collection**, **Mapped JSON** or **MISP attributes**), the **Collection interval in minutes** and the **Authentication**. **Create source draft** saves it as a **Draft**.

| Authentication | What Forecast sends |
| --- | --- |
| **No authentication** | Nothing. For public feeds. |
| **API key (header)** or **API key (query parameter)** | A stored key, in a header or in the address. |
| **HTTP Basic** or **Bearer token** | A stored credential, the way the provider expects. |
| **Custom headers** | Headers you name, with stored values. |
| **OAuth2 (client credentials)** | A token Forecast asks the provider for with a stored client secret. |

{% hint style="info" %}
Choose credentials from those stored for the platform. Never paste a credential into the endpoint or a header value: the stored value never appears in the source workspace, a sample, a validation report or a receipt.
{% endhint %}

A **Mapped JSON** source needs a field map, in the **Mapping** section of its workspace: **Where the records are**, **Field of the value**, **Field of its type** or **Type when there is none**, **Field of the confidence**, **Field of the description** and **Field that groups values**. For a feed that lists addresses with the malware they serve, the value is the address field, the type is an address, and the description is the malware field.

## Preview, validate and activate

<figure><picture><source srcset="../.gitbook/assets/forecast-source-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-source.webp" alt="A source workspace with its controls, its sections and its definition"></picture><figcaption><p>A source</p></figcaption></figure>

The draft opens in its workspace.

1. **Source controls** holds **Validate**, **Discard**, **Clone source**, **Save draft** and the next step of the source's life, such as **Mark ready** or **Activate**. **Run now** appears once the source is active.
2. **Source**, **Records**, **Governance** and **Running** group the parts of the source: **Identity**, **Connection**, **Collection**, **Mapping**, **Sample preview**, **Policy**, **Quality**, **Routing** and **Observability**. Select one to go to it.
3. **Source definition** starts the settings of **Identity**. Change a value where it stands: **Save draft** keeps your changes with a **Change summary**, and **Discard** drops them.

Then:

1. In **Sample preview**, set **Records to fetch** and select **Fetch sample**. The sample shows what a run would accept, flag, hold, reject or find already collected. Nothing is kept as intelligence, and the sample itself is deleted after 30 days.
2. Select **Validate**. Validation tries the connection and the sign-in and checks the mapping, the policy and the routing.
3. When validation passed, or passed with warnings, select **Mark ready** and give a reason.
4. Select **Request activation**. Someone with the permission to approve selects **Activate**. When an administrator turned off the approval of connectors, **Activate** follows **Mark ready** directly.

The source then shows **Active**, and **Next read** says when it runs. To run, pause and replay it, see [Operate sources and runs](operate-sources.md).

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read sources | `forecast:source.read` |
| Create a source, or clone one | `forecast:source.create` |
| Edit it and mark it ready | `forecast:source.edit` |
| Choose its stored credential | `forecast:source.secret.bind` |
| Fetch a sample and validate it | `forecast:source.test` |
| Request activation | `forecast:source.activate.request` |
| Activate it | `forecast:source.activate` |

You and the owner you choose need a clearance at or above the source's default marking. See [Assign clearances](../settings/clearances.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The sample cannot reach the endpoint | The address does not answer, resolves to an address Forecast may not reach, or redirects elsewhere. | Check the exact address and that the Control Plane can reach it. See [Before you begin](../get-started/before-you-begin.md). |
| The provider refuses the credential | The credential is wrong, expired, or cannot be read. | Store a valid credential and choose it again. |
| The provider answers with an error | The address is wrong, such as the collection of a TAXII server. | Check the address with the provider. |
| The document is too large | One fetched document is larger than 128 MiB. | Ask the provider for a smaller feed or page. |
| The interval is refused | It is shorter than the **Collection** policy allows. | Choose a longer interval, or ask an administrator. See [Change Forecast policy](../settings/policy.md). |
| The trust class is refused | The **Collection** policy does not allow it. | Choose an allowed class. |
| The marking is refused | Your clearance or the owner's is below the default marking. | Choose a lower marking or another owner. |
| **Mark ready** is not offered | The latest validation did not pass. | Fix what the validation names and validate again. |
| The name is refused | Another source has that name. | Choose another name. |

## Next steps

- [Operate sources and runs](operate-sources.md)
- [From collection to sharing](../concepts/collection-flow.md)
- [Federate with another Forecast deployment](../other-products/federation.md)
