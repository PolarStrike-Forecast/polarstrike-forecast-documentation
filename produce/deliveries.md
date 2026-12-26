---
description: "Follow every delivery and its receipt, retry or cancel one, read the sealed packages, and withdraw a package that should not have gone out."
tags: [Forecast, Sharing, Deliveries]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Track deliveries and withdraw packages

Forecast records every delivery: where it went, how it went, who confirmed it, and a fingerprint of exactly what was sent. When something delivered was wrong, withdrawing the package tells each destination that can be told and keeps the record of the correction.

| You want to | Read |
| --- | --- |
| Follow each delivery | [Read the delivery ledger](#read-the-delivery-ledger) |
| Retry, cancel or confirm a delivery | [Act on a delivery](#act-on-a-delivery) |
| See what was sealed and released | [Read the sealed packages](#read-the-sealed-packages) |
| Recall a package | [Withdraw a package](#withdraw-a-package) |
| Confirm a delivery sent to you | [Confirm a delivery you received](#confirm-a-delivery-you-received) |

## Read the delivery ledger

<figure><picture><source srcset="../.gitbook/assets/forecast-delivery-ledger-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-delivery-ledger.webp" alt="The Delivery ledger in Sharing with the filters and each delivery with its subject, destination, state, attempts, acknowledgements and integrity"></picture><figcaption><p>Delivery ledger</p></figcaption></figure>

Open **Sharing**, then **Delivery ledger**.

1. **Delivery state** and **Destination type** keep some deliveries. **Search subject or destination** finds one.
2. **Subject** is what was delivered, a report or a record, and the audience it was for.
3. **Destination** is where it went, and the destination's type.

**State** says where the delivery stands, and its priority; a delivery held because its destination is paused says so. **Execution** counts the attempts and says how the latest one went, and **Acknowledgements** counts the recipients who confirmed or refused it. **Integrity** shows whether the signature of what was sent checks out, with its fingerprint, and **Timing** says when the delivery was created and completed.

| State | Means |
| --- | --- |
| **Staged** | Recorded, waiting to be released. |
| **Queued** | Waiting for its turn to be sent. |
| **Sending** | Being sent, or waiting to try again. |
| **Succeeded** | Delivered. |
| **Partial** | Delivered, but a recipient refused it or part of it failed. |
| **Failed** | Not delivered. It also stands on Home under the work that needs you. |
| **Cancelled** | Stopped before it was sent. |
| **Withdrawn** | Withdrawn with its package. |

## Act on a delivery

Select a delivery in the ledger to open its **Delivery receipt**: **Delivery details**, **Package integrity** with its **Fingerprint** and **Signature**, the **Publication policy** that allowed it, every one of the **Delivery attempts**, the **Retries and cancellation** with the person and the reason, and the **Acknowledgements**.

| Action | What it does | Offered when |
| --- | --- | --- |
| **Retry delivery** | Sends it again. | The delivery failed or was partial, its destination is active and its package still valid. |
| **Cancel delivery** | Stops it before it is sent. | The delivery is staged or queued. |
| **Request acknowledgement** | Asks a workspace recipient to confirm receipt. | The delivery succeeded or was partial. |
| **Record outcome** | Records a confirmation or a refusal you received another way. | The delivery succeeded, was partial or was withdrawn. |
| **Download signed receipt** | Downloads the receipt, signed, for your records. | Always. |
| **Download file** | Downloads the signed package that a **File export** wrote. After a withdrawal it is the notice of the withdrawal. | The destination is a file export and the delivery succeeded. |
| **Open subject** | Opens the report or the record that was delivered. | Always. |

An action that is not offered says why when you point at it.

## Read the sealed packages

<figure><picture><source srcset="../.gitbook/assets/forecast-sealed-packages-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-sealed-packages.webp" alt="Sealed packages in Sharing with each package as it was released, who could read it, its destinations, the outcome of its deliveries, its integrity and how long it stays valid"></picture><figcaption><p>Sealed packages</p></figcaption></figure>

Open **Sharing**, then **Sealed packages**.

1. **Package lifecycle** keeps the packages **Active**, **Superseded** by a newer version, **Withdrawn** or **Expired**.
2. **Subject** is what the package holds and its version.
3. **Validity** says when it expires and when it was created.

**Authorization** names the audience and the purpose it was released for, and **Destinations** lists where it went. **Outcome** sums up its deliveries, for example how many succeeded. **Handling**, **Integrity** and **Lifecycle** show its markings, its signature and fingerprint, and its state. **Standards fidelity**, on a row, checks how faithfully each format carries the intelligence: **Faithful**, **Lossy** or **Divergent**. **Latest receipt** opens the receipt of its latest delivery.

## Withdraw a package

Withdraw a package when what it carried was wrong or must no longer be used. Open the package in **Package builder** and select **Withdraw** under **More actions**.

1. Read **What withdrawing does**: what happens at each destination. Destinations that cannot be told are listed under **Destinations will not be told**.
2. Give the **Reason**, at least 8 characters.
3. Type the package name exactly to confirm.
4. Select **Withdraw package and deliveries**.

From a delivery receipt, **Withdraw publication** withdraws one release instead: choose the **Withdrawal scope** and, where there is one, the package that replaces it.

{% hint style="info" %}
Withdrawal cannot be undone, and a withdrawn package cannot be edited. The sealed package stays in the ledger as evidence. Atlas recalls what it received: a planned hunt nobody started is archived.
{% endhint %}

## Confirm a delivery you received

When a colleague asks you to confirm a delivery, it waits in **Sharing**, **My acknowledgements**. Select **Confirm receipt** or **Report not received**. **My email digests** lists the audience digests sent to your email, with **Subscribe by email** and **Unsubscribe**.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read the delivery ledger and receipts | `forecast:jobs.read` |
| Retry, cancel, request acknowledgements and record outcomes | `forecast:intelligence.publish` |
| Withdraw a publication from a receipt | `forecast:intelligence.revoke` |
| Withdraw a package | `forecast:package.withdraw` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Delivery ledger** says it is not available to you | Your role cannot read Forecast jobs and receipts. | Ask for the permission in the table above. |
| A delivery stays **Queued** | Its destination is paused. | Resume the destination. See [Set up a delivery destination](destinations.md). |
| A delivery **Failed** | The destination refused it or could not be reached. | Open the receipt, read **Delivery attempts**, fix the destination and select **Retry delivery**. |
| **Retry delivery** is not offered | The destination is not active, or the package expired or was withdrawn. | Activate the destination, or deliver a new package. |
| The withdrawal is refused | The name you typed does not match, or the reason is too short. | Type the name exactly and give a reason of at least 8 characters. |
| A destination is listed as not told | It cannot receive a recall. | Tell its owner yourself. The withdrawal is recorded. |
| A delivery to another technology waits | That technology's License is not active. | Ask an administrator to apply the License. |

## Next steps

- [Build and seal a package](packages.md)
- [Set up a delivery destination](destinations.md)
- [Read the Home view](../overview/home.md)
