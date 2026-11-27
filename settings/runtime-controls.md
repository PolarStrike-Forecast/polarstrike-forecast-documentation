---
description: "Stop Forecast automated work with the emergency stop, recover the runtime, export signed settings evidence and read the settings audit."
tags: [Forecast, Settings, Emergency stop, Audit]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Use the runtime controls

The runtime controls stop and recover Forecast's automated work, export signed evidence of the settings in force, and show the settings audit. Open **Administration** > **Settings** and select **Runtime controls** or **Audit**.

## Before you begin

* `forecast:settings.emergency` to stop or recover the runtime. Both need recent proof of identity. See [Permissions](../reference/permissions.md).
* `forecast:settings.export` to export signed evidence (granted to `auditor` too).
* `forecast:read` to read the sections in force and the audit.

## Read the sections in force

**Sections in force** lists each settings domain and the version Forecast runs. A section with no published version runs on its defaults. See [Change Forecast policy](policy.md).

## Stop Forecast automation

1. Select **Emergency stop**.
2. Read the effect: new automated collection, rule execution, scheduled release, dissemination, MISP delivery, Node push-back and settings rollouts stop. Analysis and evidence stay available.
3. Re-authenticate if asked, enter a decision reason, and select **Activate emergency stop**.

The page shows **Emergency stop is active**, by whom and when.

{% hint style="warning" %}
While the stop is active, sources do not collect, scheduled releases do not run, and settings rollouts halt. Recover as soon as the cause is contained.
{% endhint %}

## Recover the runtime

1. Select **Recover runtime**.
2. Re-authenticate if asked, enter a reason, and select **Recover runtime**.

Recovery restores the runtime projection from the active `forecast.intelligence` and `forecast.integrations` versions, then resumes automated and external work.

## Export signed settings evidence

Select **Export signed evidence**. The export contains every section in force with the version that supplies it. Secret references are redacted, and the file is signed and verified before download.

## Read the audit

The **Audit** tab is append-only and read-only. It lists the 200 most recent settings decisions and emergency commands, newest first. With no decisions yet it shows **No settings decisions yet**.

## Related

* [Change Forecast policy](policy.md)
* [Manage retention and legal holds](retention.md)
