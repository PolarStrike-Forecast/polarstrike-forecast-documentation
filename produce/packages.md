---
description: "Build a dissemination package for one audience, choose what it holds, have its revision approved, and deliver it to its destinations."
tags: [Forecast, Sharing, Packages]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Build and seal a package

A package carries chosen intelligence to one audience, within a marking ceiling, for a stated purpose, until it expires. Someone other than its author approves it; the approved revision is sealed so that it cannot change, and its destinations deliver it.

| You want to | Read |
| --- | --- |
| See the packages being built | [Read the package builder](#read-the-package-builder) |
| Start a package | [Create a package](#create-a-package) |
| Fill it, check it, have it approved and deliver it | [Fill, approve and deliver a package](#fill-approve-and-deliver-a-package) |

Open **Sharing**, then **Package builder**.

## Read the package builder

<figure><picture><source srcset="../.gitbook/assets/forecast-package-builder-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-package-builder.webp" alt="The Package builder in Sharing with the lifecycle filter, New package and each package with its lifecycle, ceiling, contents and whether it can be delivered"></picture><figcaption><p>Package builder</p></figcaption></figure>

1. **Package lifecycle** keeps the packages in one state: **Draft**, **In review**, **Changes requested**, **Approved**, **Withdrawn** or **Archived**.
2. **New package** starts one. See [Create a package](#create-a-package).
3. **Package** names each package and its audience. Select a row to open it.
4. **Contents** counts what it holds and how many destinations it goes to.
5. **Deliverable** says whether an approved revision can be delivered now.

**Lifecycle**, **Ceiling** and **Last run** show where it stands, its marking ceiling and when it was last delivered.

## Create a package

<figure><picture><source srcset="../.gitbook/assets/forecast-package-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-package-new.webp" alt="The New dissemination package sheet with the package kind, the name, the purpose, the audience, the marking ceiling and the format"></picture><figcaption><p>New dissemination package</p></figcaption></figure>

Select **New package**.

1. **Package kind.** What the package carries. See the table below.
2. **Name.** A name its recipients recognize.
3. **Purpose.** One of the purposes the audience allows. **Why these recipients need it** says it in your words.
4. **Audience.** Who receives it. See [Define audiences and handling policy](audiences.md).
5. **Marking ceiling.** The most restricted marking the package may hold. It cannot be above the audience's ceiling.
6. **Format.** **STIX 2.1**, **MISP event** or **Forecast JSON**.

Further down, add **Handling caveats**, choose when it **Expires**, and tick the destinations it goes to. Only the audience's active destinations are offered. **Create draft** saves it as a **Draft**.

| Package kind | What it carries | Where it goes |
| --- | --- | --- |
| **Intelligence package** | The intelligence you add to it. | Any destination of the audience except a PolarStrike technology. |
| **Hunt package** | A **Hypothesis**, a **Scope** and at least one **Query** in **StrikeQL**, **Sigma** or **STIX pattern**, with the intelligence behind them. | A PolarStrike technology, such as Atlas, where it becomes a planned hunt. |
| **Detection proposal** | **Logic** in one of the same formats, tests with an **Expected** result of **Match** or **No match**, and the intelligence behind it. | A PolarStrike technology, where it becomes a disabled draft rule that waits for review. |

A hunt query in StrikeQL looks like this. See the [StrikeQL documentation](/docs/strikeql/README.md).

{% code title="All data | a hunt query for one address" %}
```strikeql
dst_endpoint.ip: "203.0.113.45" OR src_endpoint.ip: "203.0.113.45"
```
{% endcode %}

## Fill, approve and deliver a package

<figure><picture><source srcset="../.gitbook/assets/forecast-package-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-package.webp" alt="A package opened, with its definition, what it holds and More actions"></picture><figcaption><p>A package</p></figcaption></figure>

Select the package in the list.

1. **Definition** shows its **Lifecycle**, **Marking ceiling**, **Version**, purpose, format, destinations and expiry.
2. **Contents** and the count beside it list what the package holds: intelligence, reports and relationships. While the package can still be edited, **What to add** below it adds records. A record above the marking ceiling cannot be added.
3. **More actions** holds **Submit for approval**, which freezes the current contents as a revision for review, **Run delivery now**, **Archive** and **Withdraw**.

**Release review and audience comparison**, below the definition, shows what a frozen revision would release. Choose the **Frozen revision** and up to four destinations, then select **Compare release effects**: each item shows what each audience and destination would receive. For an item that a destination's ceiling holds back, **Request ceiling exception** asks an **Independent publisher** to approve or deny a scoped draft, and **Propose derivative** drafts a private report at a marking that destination may receive. **Your exception requests and reviews** lists your requests and those that wait for your decision. While the package can still be edited, **Summary transforms** can remove an item's summary, defang its links or replace it with general wording.

<figure><picture><source srcset="../.gitbook/assets/forecast-package-review-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-package-review.webp" alt="A package scrolled to what each destination receives and its revisions"></picture><figcaption><p>What each destination receives, and the revisions</p></figcaption></figure>

Scroll down the package.

1. **What each destination receives** previews, for each destination, what is **Included**, **Omitted** or has **Values redacted** after its own ceiling and format apply.
2. **Revisions** lists every frozen revision and its approval. Each revision needs an approver other than its author.

Then:

1. An approver opens the revision under **Revisions** and approves it, or returns it with a reason. A returned package shows **Changes requested** and goes back to its author.
2. The approved revision is sealed with its fingerprint (**Revision SHA-256**) and becomes deliverable.
3. **Run delivery now** delivers it to its destinations. **Runs and receipts** lists each run. Each delivery also appears in the **Delivery ledger**. See [Track deliveries and withdraw packages](deliveries.md).

Editing an approved package returns it to **Draft**; its approved revision stays deliverable until a new one is approved. **Archive** closes a package and keeps it for audit.

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Create a package | `forecast:package.create` |
| Edit it and add or remove what it holds | `forecast:package.edit` |
| Preview what each destination receives | `forecast:package.preview` |
| Submit it for approval | `forecast:package.review.request` |
| Approve or return a revision | `forecast:package.approve` |
| Deliver it | `forecast:package.deliver` |
| Withdraw it | `forecast:package.withdraw` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The package cannot be submitted | It has no destination. | Edit it and tick at least one destination. |
| The expiry is refused | It is too soon or too far away. | Choose another date. |
| A hunt package is refused | It has no hypothesis, scope or query. | Fill all three. |
| The purpose is refused | The audience does not allow it. | Choose one of the audience's purposes. |
| You cannot approve a revision | You wrote it. | Ask another approver. |
| The package cannot be edited | It is withdrawn or archived. | Create a new package. |
| A record cannot be added | Its marking is above the package's ceiling, or hunt packages and detection proposals take only intelligence. | Choose another record, or raise the ceiling within the audience's. |

## Next steps

- [Track deliveries and withdraw packages](deliveries.md)
- [Set up a delivery destination](destinations.md)
- [Use Forecast intelligence in Atlas](../other-products/atlas.md)
