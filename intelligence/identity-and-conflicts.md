---
description: "Resolve unresolved identities, merge and split canonical identities, revert a decision, and decide conflicting assertions."
tags: [Forecast, Identity resolution, Conflicts]
publishedAt: "2026-11-20"
updatedAt: "2026-12-01"
---

# Resolve identities and conflicts

Different sources name the same thing differently, and sometimes they disagree. Forecast keeps every claim and asks an analyst to decide. Identity decisions say which records describe one real-world entity. Conflict decisions say what to do with contradicting assertions.

## Before you begin

* `forecast:intelligence.resolve` for every decision on this page. Splitting also needs `forecast:provenance.read`. See [Permissions](../reference/permissions.md).
* A Forecast clearance that covers the evidence. See [Assign clearances](../settings/clearances.md).
* An identity or a conflict under **Needs you** on [Home](../overview/home.md).

The `forecast.intelligence` `identity_resolution_mode` policy is `review_ambiguous` by default: unambiguous matches resolve automatically and ambiguous ones become identity reviews.

## Resolve an unresolved identity

1. On Home, open the item under **Needs you**.
2. The sheet **Resolve intelligence identity** shows the **Subject type** and the **Unresolved subject key**.
3. Choose **Link existing** to attach the assertions to an identity of the same type. Search, review candidates (an **Identifier match** badge marks exact identifier matches) and their **Supporting assertions**.
4. Or choose **Create new** and enter the **Canonical display name**.
5. Record the **Decision rationale** and confirm.

## Merge two identities

1. Open the profile of one identity and select **Merge**.
2. Choose the other identity. The survivor keeps the canonical identity.
3. Select **Preview merge**. The preview lists **Assertions move**, **Identifiers redirect**, **Conflicts move** and the conflicts the merge opens on the survivor.
4. Select **Merge identities**.

Links to the retired identity show "You followed a link to a merged identity" and lead to the survivor.

## Split an identity

1. Open the profile and select **Split**.
2. Choose the assertions that belong to a new identity.
3. Select **Preview split**. The preview lists what moves and the open conflicts that end up across two identities and are dismissed.
4. Select **Split identity**.

## Revert a merge or split

In the profile **Identity** section, open the decision and select revert. The preview loads when the sheet opens and states exactly what returns: **Assertions return**, **Identifiers return**, **Conflicts restored**. Confirm to revert. A revert is itself a recorded decision.

## Decide a conflict

On Home, open the conflict under **Needs you**, open its profile, and pick the decision in **Conflicts**:

| Decision | Use it when |
| --- | --- |
| **Resolve conflict** | One assertion is right. Choose it; the others stay as evidence |
| **Accept ambiguity** | The evidence does not settle it. Every competing assertion is kept |
| **Dismiss** (**Dismiss conflict**) | The assertions do not contradict |

Use **Reopen conflict** on a closed conflict when new evidence or a changed condition warrants another review. Enter the reason. The conflict returns to **Needs you** and **Activity** retains both the closure and reopening decisions. Reopening preserves the current field resolution until a reviewer records a new decision. If the close decision changed while the form was open, refresh the profile before deciding again.

Accept ambiguity and dismiss are also available for several records at once. See [Read the Home view](../overview/home.md).

## Troubleshooting

| Code | Cause and fix |
| --- | --- |
| `AI_PROPOSAL_PREVIEW_REQUIRED`, `PREVIEW_INPUT_CHANGED` | The identities changed since the preview. Preview again before you confirm. |
| `CONFLICT_NOT_OPEN` | Someone decided the conflict already. Refresh the profile. |
| **Requires permission to inspect intelligence provenance.** | Splitting reads source evidence. Ask for `forecast:provenance.read`. |

## Related

* [Review an intelligence profile](intelligence-profile.md)
* [Read the Home view](../overview/home.md)
