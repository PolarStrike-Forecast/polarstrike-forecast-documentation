---
description: "Enable Forecast AI, ask questions about intelligence you are cleared to read, and review its proposals."
tags: [Forecast, AI, Ask Forecast]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Ask Forecast a question

Open **Ask Forecast** in the Forecast header to ask about intelligence you are cleared to read. Follow the citations to judge whether the evidence supports the answer. Proposed changes have a separate review step.

## Before you begin

* A role with `forecast:ai.use` (granted to `realm_owner`, `security_admin` and `security_analyst`). See [Permissions](../reference/permissions.md).
* A Forecast clearance. Without one there is no intelligence AI may read for you (`FORECAST_AI_CLEARANCE_UNASSIGNED`). See [Assign clearances](../settings/clearances.md).
* A configured LLM, from the Forecast or platform assistant runtime settings. See the [platform documentation](/docs/platform/README.md).
* The published `forecast.ai` policy with `enabled` on. It is off by default. See [Change Forecast policy](../settings/policy.md).

## Enable Forecast AI

The `forecast.ai` policy controls AI:

| Setting | Default | Effect |
| --- | --- | --- |
| `enabled` | off | AI is refused with `FORECAST_AI_DISABLED` while off |
| `allowed_tasks` | `summarize`, `compare`, `draft` | A task outside the list is refused with `FORECAST_AI_TASK_DISABLED` |
| `evidence_required` | on | AI is blocked unless evidence-backed output is required (`FORECAST_AI_EVIDENCE_POLICY_REQUIRED`) |
| `external_processing_allowed` | off | Providers outside the installation are refused (`FORECAST_AI_EXTERNAL_PROCESSING_DISABLED`) |
| `provider_refs` | empty | The provider allowlist (`FORECAST_AI_PROVIDER_NOT_APPROVED` outside it) |

Draft the change in **Settings** > **Policy**, then simulate, approve and publish it.

## Ask a question

1. Select **Ask Forecast**.
2. Type a question, for example "Which actors target the manufacturing sector?" Switch on page context to ask about the profile you are looking at (**This intelligence profile**).
3. Read the answer and open its cited evidence. **Gaps in the evidence** lists gaps identified during generation. A warning appears when the evidence contains instruction-like text.
4. Rate the answer, select **Flag as unsupported** on a claim, or **Report incorrect**.

Use **Stop generation** while your request is running. Earlier answers stay in the drawer. Select **New conversation** to start over.

To compare two completed answers, open **Compare evidence with another generation** and choose a **Comparison baseline**. Review the changed evidence and use **Show retained items** to see evidence present in both. The comparison requires retained manifests and current access to their evidence.

## Review proposals

In Ask Forecast, a report, an investigation or Extract, open **Proposals for your review** to inspect a proposed change.

| Proposal | What accepting does |
| --- | --- |
| Merge | Opens **Review AI merge proposal** with the cited evidence and the exact merge effect. Preview, rewrite the rationale in your own words, and select **Merge identities** (needs `forecast:intelligence.resolve`) |
| Report draft | Opens **Create report draft**. Uncited claims are left out. Select **Create draft** to start the report review workflow. |
| Existing report section | **Review draft** shows the current text and proposed paragraphs with their evidence. **Apply section** replaces that section and records a new report version. |
| Investigation structure | **Review draft** shows the proposed assessments and citations for the investigation. **Attach analytic structure** saves them to the reviewed workspace version. |
| Document entity or relationship | From **Extract**, review a passage of an authorized source document. **Review source claim** shows the quoted bytes and, for a relationship, the proposed endpoint identities. Confirm the evidence and identities before applying. |

Use **Dismiss** to record why you declined a proposal. **Draft report** in the drawer starts a report draft from the conversation. On Home, **Generate brief** produces the **Daily intelligence brief**.

## Audit a report claim

Open the report workspace and expand **Audit report claims**. Choose a judgment or passage, read its citations and record your reasoning. Use **Needs more evidence** for a gap or **Unsupported** when the sources do not substantiate the claim. Choose **Supported by reviewed evidence** only after you have read the relevant evidence. Select **Save my assessment**. The review belongs to the specific report version and cited source set.

## Troubleshooting

| Code | Cause and fix |
| --- | --- |
| `FORECAST_AI_NOT_CONFIGURED`, `ASSISTANT_NOT_CONFIGURED` | No LLM is configured. Set the Forecast or platform assistant runtime settings. |
| `FORECAST_AI_DISABLED` | Publish `forecast.ai` with `enabled` on. |
| `FORECAST_AI_PROVIDER_TLS_REQUIRED`, `FORECAST_AI_PROVIDER_URL_INVALID` | The provider must use a valid HTTPS endpoint. |
| `FORECAST_AI_PROVIDER_FAILED` | The provider call failed. The attempt is recorded; check the endpoint and model. |
| `AI_PROPOSAL_EXPIRED` | Ask again for a fresh proposal. |
| `AI_PROPOSAL_RATIONALE_REQUIRED` | Record a rationale of 8 to 2,000 characters. |

## Related

* [Change Forecast policy](../settings/policy.md)
* [Resolve identities and conflicts](identity-and-conflicts.md)
* [Write and release a report](../produce/finished-intelligence.md)
