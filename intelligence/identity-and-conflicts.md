---
description: "Decide which records describe the same thing, merge and split identities, revert a decision, and decide claims that contradict each other."
tags: [Forecast, Identity resolution, Conflicts]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Resolve identities and conflicts

Sources name the same thing differently, and sometimes they disagree. Forecast keeps every claim and asks an analyst when it cannot decide alone. An identity decision says which records describe one real thing. A conflict decision says what to do with claims that contradict each other.

| You want to | Read |
| --- | --- |
| Decide a record Forecast could not match | [Resolve an unmatched record](#resolve-an-unmatched-record) |
| Join two identities that are the same | [Merge two identities](#merge-two-identities) |
| Separate an identity that holds two | [Split an identity](#split-an-identity) |
| Undo a merge or a split | [Revert a decision](#revert-a-decision) |
| Decide claims that contradict each other | [Decide a conflict](#decide-a-conflict) |

## Resolve an unmatched record

When a record could match several identities, Forecast does not guess. It holds the record as **Which record is it** in **Held for review** and in the work that needs you on Home. Open it to see the **Resolve intelligence identity** sheet.

1. **Unresolved subject** shows the type and the key of the record that did not match.
2. **Link existing** attaches it to an identity of the same type. Search, compare the candidates and their **Supporting assertions**, and pick one. **Link identity** keeps the decision.
3. **Create new** makes a new identity with the name you give. **Create identity** keeps the decision.

Write the **Decision rationale** before you confirm. Whether clear matches resolve on their own and only unclear ones wait for you is set in the **Intelligence** policy. See [Change Forecast policy](../settings/policy.md).

## Merge two identities

<figure><picture><source srcset="../.gitbook/assets/forecast-merge-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-merge.webp" alt="The Merge identities sheet with the identity to merge with, the surviving identity, what moves and Preview merge"></picture><figcaption><p>Merge identities</p></figcaption></figure>

Open the profile of one of them, select **More actions**, then **Merge**.

1. **Identity to merge with.** Search an active identity of the same type by name, alias or identifier, and pick it.
2. **Surviving identity.** The one that stays. The other is retired, and links to it lead to the survivor.
3. **What moves** stays empty until you preview. It then counts the **Assertions move**, **Identifiers redirect**, **Conflicts move** and **Conflicts open** on the survivor.
4. **Preview merge** fills in **What moves**.

After the preview, write the **Decision rationale**, why they are the same, and select **Merge identities** to confirm. Changing the identity or the survivor asks for a new preview.

## Split an identity

<figure><picture><source srcset="../.gitbook/assets/forecast-split-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-split.webp" alt="The Split identity sheet with the new identity name, the assertions to move and Preview split"></picture><figcaption><p>Split identity</p></figcaption></figure>

Open the profile, select **More actions**, then **Split**.

1. **New identity name.** The name the separated claims describe.
2. **Assertions to move.** Filter the list and tick the claims that move to the new identity. **Aliases to move** appears when the identity has aliases.
3. **Preview split** lists **Assertions move**, **Assertions stay**, **Identifiers move** and **Conflicts move**, and the open conflicts that end up across two identities and are dismissed.

After the preview, write the **Decision rationale**, why they describe something else, and select **Split identity** to confirm. Nothing is deleted, and the split can be reverted.

## Revert a decision

In the **Identity** section of the profile, **Identity decision history** lists every merge, split and revert with its **Decision**, **Rationale**, what **Moved**, when it was **Decided** and its **State**. Select **Revert** on a row. The preview says what returns before you confirm. A revert is a decision of its own, recorded like the others, and cannot itself be reverted.

## Decide a conflict

In the **Conflicts** section of the profile, each conflict lists the **Competing evidence**. Pick one decision and write the **Decision rationale**:

| Decision | Use it when |
| --- | --- |
| **Resolve conflict** | One claim is right. Choose it; the others stay as evidence. |
| **Accept ambiguity** | The sources legitimately disagree and no single value should be chosen. Every claim stays, and the profile does not change. |
| **Dismiss** | The claims do not contradict, for example because they cover different periods. **Dismiss conflict** confirms. |

**Reopen conflict** brings a closed conflict back for review when new evidence calls for it. Its earlier decisions and the current value stay until someone decides again. Conflicts also wait in **Held for review** as **Conflicting values**. See [Operate sources and runs](../collect/operate-sources.md#decide-held-records).

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Resolve a record, merge, revert and decide a conflict | `forecast:intelligence.resolve` |
| Split, or choose the claim that is right | `forecast:intelligence.resolve` and `forecast:provenance.read` |

You also need a clearance that covers the evidence. See [Assign clearances](../settings/clearances.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The decision is refused because the identities changed | Someone changed them after your preview. | Preview again, then confirm. |
| The conflict is already closed | Someone decided it while you were reading. | Reload the profile. |
| **Split** cannot be selected | Splitting reads the source evidence. | Ask for `forecast:provenance.read`. |
| **No same-type identity matched** | No identity of that type matches your search. | Search another name or alias, or choose **Create new**. |
| A decision needs a rationale | Each decision is recorded with its reason. | Write 8 to 2,000 characters. |
| **Revert** cannot be selected | The decision is a revert, or was already reverted. | Make a new merge or split instead. |

## Next steps

- [Review an intelligence profile](intelligence-profile.md)
- [Operate sources and runs](../collect/operate-sources.md)
- [Read the Home view](../overview/home.md)
