---
description: "Assign your clearance, connect the free sources, run the first collection and publish the first indicators."
tags: [Forecast, Quickstart, Sources]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Quickstart

This quickstart connects the free sources Forecast offers as templates, collects from them, and publishes the first indicators that Atlas and your Nodes can match. None of them needs an account or a credential. Plan about 20 minutes; most of it is the first download of the MITRE ATT&CK Enterprise knowledge base.

| You want to | Read |
| --- | --- |
| Be allowed to read marked intelligence | [Assign your clearance](#assign-your-clearance) |
| Connect the free sources | [Add the free sources](#add-the-free-sources) |
| Start collecting | [Validate and activate each source](#validate-and-activate-each-source) |
| See what came in | [Run the first collection](#run-the-first-collection) |
| Make indicators usable | [Publish the first indicators](#publish-the-first-indicators) |

Before you start, check the License, your role and the network access in [Before you begin](before-you-begin.md). The **Security engineer** role holds every permission this quickstart needs.

## Assign your clearance

<figure><picture><source srcset="../.gitbook/assets/forecast-clearance-set-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-clearance-set.webp" alt="The Set a clearance sheet with the user, the role tier, the TLP ceiling and Save clearance"></picture><figcaption><p>Set a clearance</p></figcaption></figure>

Open **Settings** in the Forecast navigation, then **Settings**, then **Clearances**, and select **Set a clearance**.

1. **User.** Choose yourself.
2. **Role tier.** **Admin**.
3. **TLP ceiling.** **TLP:RED**.
4. **Save clearance** keeps it.

In a tenant with no clearance yet, the first one must be **Admin** with **TLP:RED**, and it is the only clearance anyone may give themselves. See [Assign clearances](../settings/clearances.md).

## Add the free sources

<figure><picture><source srcset="../.gitbook/assets/forecast-quickstart-templates-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-quickstart-templates.webp" alt="The connection templates of Add source, searched for MITRE, with the MITRE ATT&CK and MITRE ATLAS templates"></picture><figcaption><p>Connection templates</p></figcaption></figure>

Open **Collection**, then **Sources**, select **Add source**, and open **Connection template**.

1. **Search connection templates** finds a template by its name or its kind.
2. **MITRE ATT&CK Enterprise** is one of the free templates. Pick it.
3. **MITRE ATLAS** is another. Add each free source in turn.

The template fills the name, the purpose, the connector, the format, the trust class, the interval and the authentication. Choose yourself as **Owner**, set **Default marking** to **TLP:CLEAR** because these feeds are public, and select **Create source draft**.

| Free template | What it brings | Runs every |
| --- | --- | --- |
| **MITRE ATT&CK Enterprise** | The techniques, groups, malware and tools seen against enterprise networks, and how they relate. No indicators. | Day |
| **MITRE ATT&CK ICS** | The same for industrial control systems. | Day |
| **MITRE ATT&CK Mobile** | The same for Android and iOS. | Day |
| **MITRE ATLAS** | The techniques used against AI systems. | Day |
| The botnet command server list (its name starts with **Feodo Tracker**) | Addresses of botnet command servers. Each becomes an address indicator that names its malware family. It is the only free template that brings indicators. | Hour |

The other templates connect to another Forecast deployment, a MISP instance, a TAXII 2.1 collection or a commercial provider, and need an account there. See [Add a source](../collect/add-a-source.md) and [Federate with another Forecast deployment](../other-products/federation.md).

## Validate and activate each source

<figure><picture><source srcset="../.gitbook/assets/forecast-source-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-source.webp" alt="A source workspace with its controls, its sections and its definition"></picture><figcaption><p>A source</p></figcaption></figure>

Creating the draft opens its workspace.

1. **Source controls** holds **Validate**, **Save draft** and the next step of the source's life.
2. The menu on the left jumps to **Sample preview** and the other parts of the source.
3. **Identity** shows what the template filled in.

For each source, in this order:

1. In **Sample preview**, select **Fetch sample**. It shows what a run would accept, hold or reject. Nothing is kept.
2. Select **Validate**.
3. Select **Mark ready** and give a reason.
4. Select **Request activation** and give a reason. Someone with the permission to activate sources then selects **Activate**. When an administrator turned off the approval of connectors, the request activates the source at once.

The source now reads **Active** and runs on its interval. See [Add a source](../collect/add-a-source.md#preview-validate-and-activate).

## Run the first collection

<figure><picture><source srcset="../.gitbook/assets/forecast-source-run-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-source-run.webp" alt="A source run with its counts, Download receipt, Held for review, Replay and the execution of each stage"></picture><figcaption><p>A source run</p></figcaption></figure>

Select **Run now** in the workspace of an active source rather than wait for its interval. **Run history** at the bottom of the workspace lists the run; select it.

1. **received** and **accepted** count the records the run received and kept. The counts beside them say how many were held, rejected, duplicates or in conflict.
2. **Download receipt** saves the record of the run.
3. **Held for review** opens the records the source's rules held back.
4. **Replay** processes the records again, if you need to.
5. **Stage execution** shows each stage and any error.

The MITRE sources fill **Threats**, **Arsenal** and **Techniques**. See [Operate sources and runs](../collect/operate-sources.md).

## Publish the first indicators

<figure><picture><source srcset="../.gitbook/assets/forecast-bulk-action-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-bulk-action.webp" alt="The Bulk action sheet with the action to run and Preview changes"></picture><figcaption><p>Bulk action</p></figcaption></figure>

Collected indicators arrive **Staged**: kept, but not yet matched or shared. First decide any records held for review in **Sources**, **Held for review**. See [Decide held records](../collect/operate-sources.md#decide-held-records). Then open **Threat landscape**, then **Indicators**, set **Review status** to **Staged**, tick the indicators to publish, and select **Bulk action**.

1. **Action.** Choose **Publish (approve staged indicators)**.
2. **Preview changes** shows how many indicators will change. Then select **Run on** to publish them.

Published indicators are matched by your Nodes and by Atlas, and can be shared within their marking. To publish indicators as they arrive instead, create an automation rule. See [Automate indicator curation](../settings/automation-rules.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Set a clearance** refuses your own clearance | A clearance already exists in the tenant. | Ask a clearance administrator to set yours. |
| **Fetch sample** fails | The Control Plane cannot reach the feed. | Allow outbound HTTPS from the Control Plane to the feed's **Endpoint**. See [Before you begin](before-you-begin.md#network-access-for-sources). |
| The source waits after **Request activation** | Activation needs someone with the permission to activate sources. | Ask a Security engineer or a Tenant administrator, or see [Permissions](../reference/permissions.md). |
| The indicators list is empty after a run | Only the botnet command server list brings indicators; the MITRE sources bring threats and techniques. | Add that source, or open **Threats** to see what the MITRE sources brought. |
| **Publish (approve staged indicators)** reads **(not permitted)** | Your role cannot publish. | Ask for `forecast:publish`. |

## Next steps

- [Define an intelligence requirement](../collect/requirements.md)
- [Search intelligence in Discover](../intelligence/search.md)
- [Use Forecast intelligence in Atlas](../other-products/atlas.md)
