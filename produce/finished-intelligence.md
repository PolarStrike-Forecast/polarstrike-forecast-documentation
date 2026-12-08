---
description: "Write a report from sections, citations and judgments, have it reviewed and approved by others, release it to an audience, and withdraw or supersede it."
tags: [Forecast, Reports, Finished intelligence]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Write and release a report

A report is finished intelligence: sections written for a reader, each claim cited, and judgments with how sure you are. Someone other than the author reviews it, it is approved version by version, and it is released to an audience in a sealed package.

| You want to | Read |
| --- | --- |
| See the reports and where each stands | [Read the reports](#read-the-reports) |
| Start a report | [Create a report](#create-a-report) |
| Write it | [Write the report](#write-the-report) |
| Have it reviewed and approved | [Review and approve](#review-and-approve) |
| Release it | [Release the report](#release-the-report) |
| Change it after release | [After release](#after-release) |

Open **Analysis**, then **Reports**.

## Read the reports

<figure><picture><source srcset="../.gitbook/assets/forecast-reports-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-reports.webp" alt="The Reports page with the filters, New report and each report with its type, owner, state, contents, open reviews and audience"></picture><figcaption><p>Reports</p></figcaption></figure>

1. **State**, **Type** and **Owner** keep some reports. **Search reports** finds one by its title.
2. **New report** starts one. See [Create a report](#create-a-report).
3. **Report** shows each report's type, title and purpose, and the requirement or investigation it serves. Select one to open its workspace.
4. **State** says where it stands in its life, with its marking.
5. **Contents** counts its sections and citations, and **Reviews open** the reviews still waiting.

**For** names the audience it will be released to, and **Due** when it is needed or scheduled.

| State | Means |
| --- | --- |
| **Draft** | Being written. |
| **In review** | Frozen at a version and with its reviewers. |
| **Changes requested** | Returned to the author. |
| **Approved** | This exact version may be released. |
| **Scheduled** | Its release is set for a time. |
| **Published** | Released. |
| **Superseded** | Replaced by a newer report. |
| **Withdrawn** | Released, then withdrawn. Its record is kept. |
| **Archived** | Closed. |

## Create a report

<figure><picture><source srcset="../.gitbook/assets/forecast-report-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-report-new.webp" alt="The New report sheet with the title, the decision purpose, the product type, the marking, the release audience and the due time"></picture><figcaption><p>New report</p></figcaption></figure>

Select **New report**.

1. **Title.** What the report is about.
2. **Decision purpose.** The decision the report informs.
3. **Product type.** **Daily brief**, **Intelligence note**, **Threat advisory**, **Actor profile**, **Campaign report**, **Vulnerability advisory**, **Intelligence estimate**, **Executive brief**, **RFI response** or **Machine package**.
4. **Marking.** From **TLP:CLEAR** to **TLP:RED**. Only people cleared for it see the report.
5. **Release audience.** Optional now; the audience must be chosen before release.
6. **Due time.** When the report is needed.

Further down, **Primary requirement** and **Primary investigation** link the report to the question it answers. **Create report** saves it as a draft.

An investigation can also start a report: open the investigation, select **Create report**, and choose its accepted findings. The draft takes their sections and citations. See [Run an investigation](../intelligence/investigations.md).

## Write the report

Open the report. Its workspace has these sections: **Direction**, **Analytic judgments**, **Composition**, **Sources**, **Review**, **Approval and release** and **Versions and lineage**.

| Section | What you do there |
| --- | --- |
| **Direction** | Read and change what the report is for. **Edit** changes its title, purpose, type, marking, audience and links. |
| **Analytic judgments** | **Add judgment** records each judgment, how sure you are, and the citations that support it, with **Alternative analysis** and **Limitations**. |
| **Composition** | **Add section** adds a part of the report; **Save section** keeps a new version of it. **Add evidence block** pins a table, a timeline, indicators, techniques or a graph from the cited records; **Pin block to report** freezes their values in a new report version. |
| **Sources** | **Add citation** cites a record, a piece of evidence or a source. A citation never changes once added; remove it and add another instead. |
| **Versions and lineage** | **Compare versions** shows what changed between two versions, and where the report came from or what replaced it. |

## Review and approve

1. Select **Submit for review**. The report needs written sections and at least one citation. Submitting freezes a new version.
2. **Assign reviewer** asks someone else to review that version. The author cannot review their own report.
3. The reviewer selects **Submit review** with a decision. **Add comment** adds comments anchored to the report; all must be resolved before approval.
4. **Record approval** approves the exact version. When the release authority approves, the report becomes **Approved**.

## Release the report

1. **Preview audience** and **Generate preview** check the report against the audience's policy: the marking against its ceiling, the purpose, attribution, redistribution, encryption and handling tags. A preview is valid for 30 minutes.
2. **Seal package** seals the approved version into a release package.
3. **Release** releases it now (**Release approved report**), or **Schedule release** sets a time. **Cancel schedule** stops a scheduled release.

At release time Forecast checks the policy again; a preview never overrides the policy in force. Each delivery appears in the **Delivery ledger**. See [Track deliveries and withdraw packages](deliveries.md).

## After release

| Action | What it does |
| --- | --- |
| **Withdraw** | Withdraws the released report. Its record is kept and its destinations are told. |
| **Create successor** | Starts a draft that replaces this report, linked to it. |
| **Archive** | Closes a published, withdrawn or superseded report. |

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read reports | `forecast:read` |
| Create a report | `forecast:report.create` |
| Write and edit it | `forecast:report.edit` |
| Submit it for review | `forecast:report.review.request` |
| Review it | `forecast:report.review` |
| Approve it | `forecast:report.approve` |
| Release or schedule it | `forecast:report.publish` |
| Withdraw it | `forecast:report.withdraw` |

You also need a clearance at or above the report's marking. See [Assign clearances](../settings/clearances.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Submit for review** is refused | A section is empty, or no citation is active. | Write the sections and add a citation. |
| **Record approval** is refused | A review is still open, or a comment is unresolved. | Wait for the review and resolve the comments. |
| You cannot review the report | You wrote it. | Ask another analyst. |
| The release is refused | The preview expired after 30 minutes, the policy refused it, or the sealed package holds an older version. | Generate a new preview and seal the package again. |
| A citation cannot be removed | An evidence block uses it. | Retire the block first. |
| Your change is refused because the report changed | Someone changed it after you opened it. | Reload the page and make your change again. |

## Next steps

- [Build and seal a package](packages.md)
- [Track deliveries and withdraw packages](deliveries.md)
- [Run an investigation](../intelligence/investigations.md)
