---
description: "See which version of each Forecast policy section is in force, stop Forecast's automated work in an emergency, recover it, export signed evidence of the settings, and read the settings audit."
tags: [Forecast, Settings, Emergency stop, Audit]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Use the runtime controls

The runtime controls show which version of each policy section Forecast runs, stop its automated and outside work at once when something goes wrong, and bring it back. **Audit** keeps every settings decision.

| You want to | Read |
| --- | --- |
| See what is in force, and stop or recover | [Read the runtime controls](#read-the-runtime-controls) |
| Stop Forecast's automated work now | [Stop Forecast automation](#stop-forecast-automation) |
| Prove which settings were in force | [Export signed settings evidence](#export-signed-settings-evidence) |
| Read who changed settings | [Read the settings audit](#read-the-settings-audit) |

Open **Settings** in the Forecast navigation, then **Settings**, then **Runtime controls**.

## Read the runtime controls

<figure><picture><source srcset="../.gitbook/assets/forecast-runtime-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-runtime.webp" alt="Runtime controls with the running state, Export signed evidence, Emergency stop and the sections in force with their version"></picture><figcaption><p>Runtime controls</p></figcaption></figure>

1. **Running**, or **Emergency stop active** when the stop is on.
2. **Export signed evidence** saves a signed record of the settings in force. See [Export signed settings evidence](#export-signed-settings-evidence).
3. **Emergency stop** stops automated and outside work. See [Stop Forecast automation](#stop-forecast-automation).
4. **In force** shows the version each section runs, or **Defaults** when none was published. **Published** says when.
5. **Open version** names a version that waits for a decision. Select a section to open it. See [Change Forecast policy](policy.md).

When a MISP server is set, **MISP server** shows its address, how the **Last push** ended, and a **Result** that says how many indicators were sent or taken back, or why the push failed and what to do. See [Send indicators to a MISP server](policy.md#send-indicators-to-a-misp-server).

## Stop Forecast automation

Select **Emergency stop**. The stop halts at once:

- new automated collection from sources;
- automation rules;
- scheduled releases and deliveries, including to MISP;
- pushing indicators to Nodes;
- settings rollouts.

Analysis and evidence stay available. Give the **Emergency reason**, confirm who you are, type the confirmation phrase the dialog shows, and select **Activate emergency stop**. The page then shows **Emergency stop is active**, with the reason, who stopped it and when.

{% hint style="warning" %}
While the stop is on, sources do not collect and nothing is released. Recover as soon as the cause is contained.
{% endhint %}

To recover, select **Recover runtime**, give the **Recovery reason**, confirm who you are and type the phrase, then select **Recover runtime**. Forecast puts the published **Integrations** in force again, then resumes.

## Export signed settings evidence

Select **Export signed evidence**, give the reason, and confirm. The file holds every section in force with the version that supplies it. References to stored secrets are left out, and the file is signed and checked before it downloads.

## Read the settings audit

Select **Audit**. **Settings audit** lists every settings decision and emergency command, newest first: each **Decision**, its **Section**, who made it (**By**), the **Reason** and when it was **Recorded**. Filter by any of them, or search. Nothing on it can be changed or removed.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read the sections in force and the audit | `forecast:read` |
| Stop and recover the runtime | `forecast:settings.emergency`, and a recent sign-in proof |
| Export signed evidence | `forecast:settings.export` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Emergency stop** cannot be selected | Your role cannot use the emergency controls, or another settings command is running. | Ask for `forecast:settings.emergency`, or wait for the command to finish. |
| The stop or the recovery is refused | Your proof of identity is missing or too old, or the phrase does not match. | Sign in again when asked, and type the phrase exactly. |
| **Export signed evidence** cannot be selected | Your role cannot export settings. | Ask for `forecast:settings.export`. |
| **No settings decisions yet** | No section was drafted, reviewed or published, and the stop was never used. | Nothing to do. |

## Next steps

- [Change Forecast policy](policy.md)
- [Manage retention and legal holds](retention.md)
- [Troubleshoot Forecast](../troubleshooting.md)
