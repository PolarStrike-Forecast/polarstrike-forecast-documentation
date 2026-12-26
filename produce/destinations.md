---
description: "Add a delivery destination for an audience, test it, activate it, and pause, resume or retire it."
tags: [Forecast, Sharing, Destinations, TAXII]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Set up a delivery destination

A destination is where Forecast delivers intelligence for one audience: a TAXII collection that subscribers read, a MISP instance, a web address, an index in a security analytics product, a file export, or another technology of the platform. A destination delivers only after a test of its current settings has passed.

| You want to | Read |
| --- | --- |
| See the destinations and how they are doing | [Read the destinations](#read-the-destinations) |
| Add one | [Add a destination](#add-a-destination) |
| Test it and start delivering | [Test and activate a destination](#test-and-activate-a-destination) |
| Hold or stop deliveries | [Pause, resume or retire a destination](#pause-resume-or-retire-a-destination) |

Open **Sharing**. **Destinations** opens first.

## Read the destinations

<figure><picture><source srcset="../.gitbook/assets/forecast-destinations-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-destinations.webp" alt="The Destinations section of Sharing with the filters and each destination with its audience, endpoint, policy, health and deliveries"></picture><figcaption><p>Destinations</p></figcaption></figure>

1. **Lifecycle**, **Destination type** and **Health** keep some destinations. **Search destinations** finds one by its name.
2. **Destination** names each destination, its lifecycle and its type. Select a row to open it.
3. **Failing** is this destination's health: how its latest deliveries and tests went, **Healthy**, **Degraded**, **Failing** or **Unknown** before anything ran. The line below it says how its latest test went.

**New destination** adds one. See [Add a destination](#add-a-destination). **Deliveries** counts the deliveries waiting to go, and those on their way. The other columns show the **Audience** it serves, its **Endpoint**, the **Policy** that limits it, how Forecast signs in to it (**Authentication**) and its **Last activity**.

## Add a destination

<figure><picture><source srcset="../.gitbook/assets/forecast-destination-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-destination-new.webp" alt="The New delivery destination sheet with the destination name, the transport, the audience, the subscriber API key and the collection ceiling"></picture><figcaption><p>New delivery destination</p></figcaption></figure>

Select **New destination**.

1. **Destination name.** A name your team recognizes.
2. **Transport.** How the intelligence travels. See the table below.
3. **Audience.** The audience the destination serves. Only active audiences are offered, and the destination never receives more than the audience may. See [Define audiences and handling policy](audiences.md).
4. **Subscriber API key.** For a TAXII collection: the key the subscriber reads with. The key must be registered as a recipient of the audience.
5. **Collection ceiling.** For a TAXII collection: **TLP:CLEAR only** or **Up to TLP:AMBER**.

Below the fields, the sheet shows what the transport promises: how it protects the transport, how a delivery is acknowledged and how a failed one is retried. **Create destination** adds the destination as a **Draft**.

| Transport | What it does | What it asks for |
| --- | --- | --- |
| **TAXII collection** | Subscribers read the intelligence from the Forecast TAXII server. The destination shows the **Collection address** to give them. | **Subscriber API key**, **Collection ceiling** |
| **MISP** | Forecast sends events to a MISP instance. | **Endpoint URL**, **Destination TLP ceiling**, the stored credential |
| **Webhook** or **HTTP API** | Forecast sends each package to a web address. | **Endpoint URL**, **Destination TLP ceiling**, the stored credential |
| **Elastic Security index** or **OpenSearch Security Analytics index** | Forecast adds signed intelligence and withdrawal notices to an index. | **HTTPS index URL**, **Destination TLP ceiling**, the stored credential |
| **File export** | Forecast writes each package as a signed JSON file and keeps it. Select **Download file** on the delivery, and bring the file where it is needed. See [Follow deliveries](deliveries.md). | **Export reference**, a name for the files, and **Destination TLP ceiling** |
| **PolarStrike technology** | Forecast hands hunt packages and detection proposals to another technology of this deployment, such as Atlas. It takes no intelligence packages or subscriptions: technologies read live indicators directly. | **Receiver**, **Destination TLP ceiling** |

For the transports that send, you also set **Verify TLS certificates**, **Timeout, seconds** and **Maximum attempts**. Credentials are chosen from those stored for the platform; the sheet never shows their values. See [Use Forecast intelligence in Atlas](../other-products/atlas.md) for the PolarStrike technology transport.

{% hint style="info" %}
Turn off **Verify TLS certificates** only for an internal endpoint whose certificate your organization issues itself.
{% endhint %}

## Test and activate a destination

<figure><picture><source srcset="../.gitbook/assets/forecast-destination-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-destination.webp" alt="A destination opened, with its readiness, the checks of its latest test and its routing"></picture><figcaption><p>A destination</p></figcaption></figure>

Select the destination in the list.

1. **Readiness** shows its **Health**, its **Lifecycle**, its **Latest test**, whether that test covered the current settings (**Tested configuration**), and its **Deliveries**.
2. **Latest test checks** lists each check of the latest test and whether it passed.
3. **Routing** shows the **Transport**, the **Audience** and the **Release ceiling**.
4. **Test** checks the transport and the sign-in, without sending any intelligence.
5. **Activate** starts deliveries. It is offered once a test of the current settings has passed in the last 24 hours.

**Delivery contract** below shows the **Authentication**, the **Transport security**, the **Acknowledgement**, the **Retry model**, the **Timeout** and the **Maximum attempts**. **Activity** lists every change of state. **Edit** changes the settings; a change asks for a new test before the destination delivers again.

## Pause, resume or retire a destination

| State | Means | What you can do |
| --- | --- | --- |
| **Draft** | Not delivering yet. | **Test**, then **Activate**. |
| **Active** | Delivering. | **Pause** holds new deliveries; they wait and leave when you resume. |
| **Paused** | Holding deliveries. | **Resume** starts them again. |
| **Retired** | Stopped for good. | Nothing. Retiring cannot be undone; add a new destination instead. |

**Retire** asks you to confirm and names how many deliveries are still on their way.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read destinations | `forecast:read` |
| Add, test, edit, activate, pause, resume and retire destinations | `forecast:share` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Activate** cannot be selected | No test of the current settings passed in the last 24 hours. | Select **Test**, fix what **Latest test checks** names, and test again. |
| The test says the address is not allowed | The address leads somewhere Forecast may not connect to, such as an internal service address, or does not resolve. | Use the public address of the receiving service. |
| The export reference is refused | It points outside the export location. | Give a name inside the export location, without steps such as `../`. |
| **Receiver** offers nothing | No other technology of this deployment receives Forecast packages. | Ask an administrator which technologies are installed and licensed. |
| **Audience** offers nothing | No audience is active. | Create or activate an audience first. See [Define audiences and handling policy](audiences.md). |
| **Subscriber API key** offers nothing | The audience has no active recipient with a subscriber key. | Add the key as a recipient of the audience. |
| The name is refused | Another destination has that name. | Choose another name. |

## Next steps

- [Build and seal a package](packages.md)
- [Track deliveries and withdraw packages](deliveries.md)
- [Federate with another Forecast deployment](../other-products/federation.md)
