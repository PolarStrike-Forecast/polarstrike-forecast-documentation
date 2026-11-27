---
description: "Compose finished intelligence from sections and citations, get it independently reviewed and approved, and release it to an audience."
tags: [Forecast, Reports, Production]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Write and release a report

Reports are finished intelligence. A report is composed of structured sections and immutable citations, reviewed by someone other than the author, approved, and released to an audience through a sealed package. Open **Produce & Share** > **Reports**, or press `g` then `p`.

## Before you begin

* A role with `forecast:read` to read and `forecast:manage` to compose. See [Permissions](../reference/permissions.md).
* `forecast:review` for review decisions and approvals; `forecast:share` for audience previews; `forecast:publish` to seal, schedule and release; `forecast:intelligence.revoke` to withdraw.
* A Forecast clearance at or above the report marking. See [Assign clearances](../settings/clearances.md).
* An active audience and, for external delivery, an active destination. See [Define audiences and handling policy](audiences.md) and [Set up a delivery destination](destinations.md).
* A second person to review. Reviewers cannot be the author.

## Lifecycle

| State | Meaning |
| --- | --- |
| **Draft** | Being composed |
| **In review** | Frozen at a version and assigned for review |
| **Changes requested** | Returned to the author for edits |
| **Approved** | Release authority approved this exact version |
| **Scheduled** | Release is set for a time |
| **Published** | Released |
| **Withdrawn** | Released, then withdrawn; evidence is kept |
| **Superseded** | Replaced by a successor report |
| **Archived** | Closed |

## Compose the report

1. Select **New report** (or press `c` then `p`). Choose the type: **Daily brief**, **Intelligence note**, **Threat advisory**, **Actor profile**, **Campaign report**, **Vulnerability advisory**, **Intelligence estimate**, **Executive brief**, **RFI response** or **Machine package**. Set the title, marking and direction (requirement and investigation links).
2. **Add section** for each part of the report and write its content. **Save section** creates a new section version.
3. **Add citation** to cite intelligence, evidence or a source. Citations are immutable; remove one with **Remove citation**.
4. In **Analytic judgments**, record each judgment with its confidence (**Save judgment**).

To generate a draft from existing analysis, open the investigation and select **Create report**. Set the report title, type and decision purpose, choose at least one accepted finding and enter a conversion rationale. Select **Create report draft**. Open the resulting draft to review its sections and trace the citations back to the accepted findings and evidence before submitting it for review. **Ask Forecast** also supports creating a draft from a conversation. See [Run an investigation](../intelligence/investigations.md).

## Review and approve

1. Select **Submit for review**. The report needs drafted section content and at least one active citation. Submitting freezes a new version.
2. **Assign reviewer** assigns an independent review (**Assign review**).
3. The reviewer selects **Submit review** and records the decision. **Add comment** anchors review comments; resolve them before approval.
4. Select **Record approval** to record a version-bound approval. Release-authority approval moves the report to **Approved**.

Approval needs an approved or waived analytic review, no pending reviews on the current version, and no unresolved comments.

## Release the report

1. **Preview audience**, choose the audience and select **Generate preview**. The preview checks marking, the audience TLP ceiling, permitted use, attribution, redistribution, encryption and handling tags. A preview expires after 30 minutes.
2. **Seal package** seals the exact report version into a release package.
3. Select **Release** to release now (**Release approved report**), or **Schedule** to set a **Release time** (**Schedule release**). Choose **Package only** to release without external delivery, or a delivery of the sealed package.

At release time Forecast evaluates audience, purpose, markings, memberships, handling rules and the destination contract again. A preview is evidence of intent, not a bypass of live policy. A scheduled release is revalidated when it is due; **Cancel schedule** cancels it.

## After release

* **Withdraw** a published report. Publication evidence is kept and withdrawal intents are sent to the package destinations.
* **Create successor** starts a draft that supersedes this report, with directed lineage.
* **Compare versions** shows the differences between two versions.
* **Archive** closes a published, withdrawn or superseded report.

## Troubleshooting

### Pin evidence in a report section

Open **Evidence blocks**, select **Add evidence block**, and choose a section. An evidence table keeps the citation label, locator and excerpt. A timeline uses the recorded time of each selected source or version. An indicator block needs indicator or observable entity versions. An ATT&CK block needs attack-pattern versions with a recorded technique ID. A graph snapshot needs a relationship assertion and one entity version for each endpoint. Alternatives and intelligence gaps use the alternatives or limitations recorded in the selected judgment version.

**Pin block to report** freezes the selected values, source IDs and a SHA-256 digest in a new report version. **Evidence pins and snapshot SHA-256** shows the sources for each row. Retire a block before removing a citation it uses. Earlier report versions retain their copies.

The workspace and signed JSON package carry the frozen rows. A MISP EventReport includes the block under its section. A STIX package with included object references carries the blocks on its report object in the `x_polarstrike_evidence_blocks` property. A standalone STIX report requires a package with referenced objects. Forecast's signed file-export transport preserves the JSON manifest. For an external audience that prohibits source attribution, use the package builder to redact block contents and source pins.

### Review a delivered version

In **Publication ledger**, select **Check released version** on a delivered or partially delivered publication. The check uses the citation index for that version, the current source handling, and the release's audience and destination. **View released blocks** opens the copies sealed with that version.

An editor can choose **Preview update**. A reviewer can confirm **No material change** after reviewing the result, entering a rationale and choosing a future review time. The preview expires after fifteen minutes. A changed dependency requires another preview. Unavailable evidence, conflicting handling or an unresolved delivery or audience issue requires investigation. The decision records the review without editing or resending the release.

| Situation | Cause and fix |
| --- | --- |
| Submit for review is refused | Add section content and at least one active citation. |
| Approval is refused | An analytic review is pending or a comment is unresolved. |
| Release is refused | The preview expired (30 minutes), was denied, or the package does not contain the current version. Generate a new preview and seal again. |
| `VERSION_CONFLICT` | The report changed. Reload and repeat. |

### Download a released report

In **Publication ledger**, open a delivered release and select **Report exports**. The panel lists the formats already saved for this release. Choose a format and select **Download saved file** or **Prepare and download**. **Preview web page** prepares an HTML copy. **Preview saved web page** opens the retained copy. The email brief downloads as a file you can open in a mail client.

If a connection ends before the result arrives, select **Refresh saved exports**. A completed export is available to download again. **Download signature** saves the signed receipt for the selected format. The receipt identifies the release, source manifest, renderer and output digest. Each download checks your current access, the original audience and the release's handling rules.

Releases without historical recipient proof, withdrawn releases, and releases requiring encryption or source anonymization are ineligible for these local exports. The PDF uses an embedded font. Choose Word or Web if a passage requires a script the PDF renderer cannot reproduce.

## Related

* [Build and seal a package](packages.md)
* [Track deliveries and withdraw packages](deliveries.md)
* [Run an investigation](../intelligence/investigations.md)
