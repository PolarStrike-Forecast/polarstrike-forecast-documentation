---
description: "Follow deliveries in the delivery ledger, retry or cancel them, record acknowledgements, and withdraw a package and its deliveries."
tags: [Forecast, Sharing, Deliveries, Withdrawal]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Track deliveries and withdraw packages

Every delivery is recorded in the delivery ledger with its destination, state, attempts, acknowledgements and an integrity digest. When something delivered was wrong, withdrawal recalls it from the destinations that support recall and records the correction. Open **Produce & Share** > **Sharing** and select **Delivery ledger**.

## Before you begin

* A role with `forecast:jobs.read` to read deliveries and receipts. Without it the tab shows **Delivery ledger restricted**. See [Permissions](../reference/permissions.md).
* `forecast:intelligence.publish` to retry, cancel or acknowledge a delivery.
* `forecast:intelligence.revoke` to withdraw a package.
* A delivered package. See [Build and seal a package](packages.md).

## Read the ledger

Each row shows the **Subject**, **Destination**, **State**, **Execution**, **Acknowledgements**, **Integrity** and **Timing**. Filter by state or by **Workspace** releases.

| State | Meaning |
| --- | --- |
| `staged` | Recorded, not yet queued |
| `queued` | Waiting for the transport worker |
| `sending` | Dispatch started; the transport outcome will be recorded |
| `succeeded` | Delivered |
| `partial` | Some attempts failed |
| `failed` | Delivery failed. A **Delivery failure** task appears in the Work Queue |
| `cancelled` | Cancelled before dispatch |
| `withdrawn` | Withdrawn with its package |

## Act on a delivery

| Action | Allowed when |
| --- | --- |
| **Retry** | The delivery is `failed` or `partial`, its destination is active, and its package is still active. Workspace releases have no transport to retry |
| **Cancel** | The delivery is `staged` or `queued` |
| **Record outcome** | A recipient confirms receipt. Records an acknowledgement as accepted or rejected |

A disabled action says why, for example "Only staged or queued deliveries can be cancelled."

Open a delivery for its **Delivery receipt**: transport, priority, **Attempts** and **Acknowledgements**. **Open subject** opens the delivered intelligence; **All deliveries** returns to the ledger.

## Withdraw a package

1. Open the package from **Sealed packages** or **Package builder** and select **Withdraw package**.
2. Read the withdrawal preview: the manifestations and the destinations that will be told. Destinations that cannot recall are listed under **Destinations will not be told**.
3. Enter a reason of at least 8 characters, and type the package name exactly to confirm.
4. Select **Withdraw package and deliveries**.

For an intelligence publication delivered over TAXII, the withdrawal dialog lets you stop selected delivery paths and name a replacement package, or **No replacement package**. The sealed package itself stays in the ledger as evidence.

{% hint style="warning" %}
Withdrawal is permanent. Withdrawing again is refused with `PACKAGE_ALREADY_WITHDRAWN`, and a withdrawn package cannot be edited.
{% endhint %}

Atlas receivers support recall: an untouched planned hunt is archived, and a received package is marked recalled. See [Use Forecast intelligence in Atlas](../other-products/atlas.md).

## Troubleshooting

| Code | Cause and fix |
| --- | --- |
| `PACKAGE_WITHDRAWAL_CONFIRMATION_MISMATCH` | Type the package name exactly. |
| `PACKAGE_WITHDRAWAL_REASON_INVALID`, `PUBLICATION_WITHDRAWAL_REASON_INVALID` | Give a reason of at least 8 characters. |
| `PUBLICATION_WITHDRAWAL_SCOPE_INVALID` | Choose a listed withdrawal scope. |
| `WITHDRAWAL_RECALL_UNSUPPORTED` | The receiving product cannot recall this package. The withdrawal is recorded. |
| `PRODUCT_READ_LOCKED` | The receiving product's license is not active; the delivery is deferred. |

## Related

* [Build and seal a package](packages.md)
* [Set up a delivery destination](destinations.md)
* [Resolve work in the Work Queue](../overview/work-queue.md)
