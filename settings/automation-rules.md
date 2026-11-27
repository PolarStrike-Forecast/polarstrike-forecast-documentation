---
description: "Create automation rules that tag, score, mark or publish matching indicators as they arrive, and simulate them first."
tags: [Forecast, Automation, Indicators]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Automate indicator curation

Automation rules apply curation to indicators as they arrive from sources, imports or manual entry. A rule has conditions and actions; matching rules run in priority order. Rules shape the indicator record only. Open **Administration** > **Settings** and select **Automation rules**.

## Before you begin

* A role with `forecast:manage` to create, edit and delete rules. `forecast:read` runs simulations. See [Permissions](../reference/permissions.md).
* `forecast:publish` to decide automation proposals in the Work Queue.
* A Forecast clearance at or above any TLP a rule sets. See [Assign clearances](clearances.md).

## Create a rule

1. Select **New rule**.
2. Enter the **Rule name** (up to 160 characters) and **Priority (lower runs first)**.
3. Set the conditions under "When an indicator":
   * **Is one of these types**: IP, Domain, URL, File hash, Email.
   * **Confidence at least**: 0 to 100.
   * **Carries any of these tags**.
   * Value contains a substring (up to 500 characters).
4. Set the actions: add output tags, set confidence (blank keeps it), set severity, set TLP, and choose publication: **No, stage for review** or **Yes, publish immediately (trusted only)**.
5. Save.

Rules list **Status** (**Enabled**, **Disabled**) and **Publishing** (**Auto-publish**, **Curate only**). Select a rule to see its **Conditions**, **Actions** and **Execution** (priority, matches, created, updated).

The Console saves the rule as this request body (`POST /api/v1/forecast/automation-rules`):

{% code title="Rule that tags and publishes high-confidence IP indicators" %}
```json
{
  "name": "Feodo Tracker C2 auto-publish",
  "priority": 10,
  "conditions": { "indicator_type": ["ip"], "min_confidence": 75 },
  "actions": { "add_tags": ["botnet-c2"], "set_severity": "high", "publish": true }
}
```
{% endcode %}

## Simulate before enabling

1. Select **Simulate**.
2. Enter a sample indicator: **Type**, **Value**, **Confidence** and **Tags**. Use a documentation address such as `203.0.113.45` for a test.
3. Select **Run simulation**. **Simulation result** shows which rules matched and what each changed, or **No rules matched**.

The `forecast.automation` policy requires simulation by default (`simulation_required`).

## Review a CACAO playbook

Open **Review CACAO playbooks** in the automation rules table’s settings page. **Import for review** accepts a UTF-8 CACAO 2.0 playbook JSON file up to 256 KiB with up to 128 workflow steps. Select a copy suitable for private storage, with credentials removed. The service retains the original bytes, the SHA-256 digest and the supplied version timestamp. Reimporting identical bytes returns the same revision. A change to the bytes, including a changed signature, creates a separate review record. [OASIS CACAO Security Playbooks 2.0](https://docs.oasis-open.org/cacao/security-playbooks/v2.0/security-playbooks-v2.0.html)

The list belongs to the uploader in the current realm. Importing requires `forecast:manage` and an assigned clearance. Reading and simulating require `forecast:read` and current clearance. Originals with CACAO markings require RED clearance on import and on every read. Marked revisions and revisions with signatures are eligible for private review only. The signature count records what the file supplied. Forecast does not verify the signer.

1. Choose an **Imported revision** to inspect its digest, workflow step IDs, types, completion links and handling. A step marked **Opaque** remains stored as supplied. Its commands and targets stay inert.
2. Import another revision with the same playbook ID to use **Compare this revision with**. **Load older revisions** includes earlier imports in the comparison selector. The comparison shows changed metadata fields, changed step IDs and changes in local curation eligibility. Metadata covers variables, target declarations, markings and signatures when present. Identical parsed content can have different original-byte digests.
3. Choose **Carries the input tag** or **No tags**, then **Simulate fixture**. Forecast shows the before and after tags and the step trace for a synthetic domain named `fixture.example`. A review-only workflow stops at its entry. The simulation reads no production indicators. Each fixture retains the first review time for that revision and local simulation profile.

### Stage the local review tag

The supported local profile begins with `start`, follows `action` and finishes with `end`. The first two link to the next through `on_completion`. The action contains the following manual instruction as its sole command.

```json
{"type": "manual", "command": "Mark an indicator for analyst review"}
```

Each step may include a name and description. The local profile requires a valid `created_by` identity and a `created` timestamp at or before `modified`. The playbook may also include descriptive and activity metadata. A branch, loop, external target, variable, signature, marking, additional command or workflow extension keeps the entire workflow in review. Forecast interprets the recognized manual instruction as a single native curation rule. An incoming indicator must carry the displayed `review-requested-<playbook UUID>` tag. The rule adds `needs-analyst-review`.

Run both fixtures, inspect their outcomes, then select **Create disabled curation rule**. In the rules table, find **Analyst review tag (revision ID)**, inspect the conditions and actions, and use **Enable** when approved for your realm. **Disable** stops future matches. Both actions use the existing `forecast:manage` rule controls. The normal automation budget and kill switch apply. New imports never edit an earlier draft. The receipt refers to the original rule even after a manager edits or deletes it.


## Local event policies

Open **Settings → Automation → Local event policies**. Choose **New policy**, name the policy and select a trigger and a local action. **Save draft revision** records the definition, its author, its digest and any destination. **Revise policy** creates another numbered revision. The active revision continues to handle new events until its replacement receives independent approval.

| Trigger | Available local actions |
| --- | --- |
| Sighting recorded | Notify the author in Forecast, enrich a sighted indicator locally, link requirement or investigation evidence, or propose a handoff. Local enrichment requires a sighting tied to an existing indicator. |
| Entity version created | Notify the author, link requirement or investigation evidence, or propose a handoff. |
| Feed-backed source run failed | Notify the author or propose a handoff. |
| Requirement match recorded | Notify the author, link requirement or investigation evidence, or propose a handoff. Analyst-created evidence links are excluded from this trigger. |

A requirement link needs a visible requirement and an essential element. An investigation citation needs a visible investigation that accepts evidence. Both actions cite an exact entity version as context through the native evidence command. The worker records the destination version when the event arrives. A destination change can withhold that run. Local enrichment adds structural attributes to the indicator. Notifications use the author's Forecast inbox.

Choose a **Synthetic event** and select **Simulate revision**. The result shows whether the trigger matched and which local action the revision would propose. The default realm policy requires a matching simulation before the author can select **Request independent approval**. A second person with the automation approval permission can open the revision directly from the Core approval request, inspect its digest and destination, provide a decision reason and choose **Approve revision** or **Decline revision**. A decision applies to the displayed digest. **Disable revision** requires a reason and stops future execution for the selected revision.

Open **Run history** to see visible events, processing outcomes, the pinned entity and destination version when applicable, and reasons for withheld work. **Refresh history** retrieves newly committed outcomes. A daily-budget hold defers the event to the next budget day. A transient processing failure schedules a retry. The realm automation kill switch and emergency stop pause processing. Each effect requires current source and destination access for the author and reviewer, the author's native action permission and the exact active approval.

**Propose a handoff for review** records a local proposal in run history. An independent reviewer can inspect its source event reference, enter a note and choose **Mark reviewed** or **Return proposal**. The proposal and decision remain in Forecast for a human to follow up.

## Automation proposals

When a rule asks to publish an indicator whose resulting confidence is below the `forecast.automation` `approval_threshold` (100 by default), Forecast holds the publication and creates an **Automation proposal** in the Work Queue **Approvals** tab. A user with `forecast:publish` selects **Accept** (publishes through the ordinary publish command, with every manual check) or **Reject** with a reason.

The policy also sets a `daily_action_budget` (1,000) and a `kill_switch` that stops all automated actions.

## Troubleshooting

| Code | Cause and fix |
| --- | --- |
| A rule with that name already exists | Choose another name. |
| `AUTOMATION_TLP_EXCEEDS_CLEARANCE` | The rule sets a TLP above your clearance. |
| `AUTOMATION_INDICATOR_TYPES_INVALID`, `AUTOMATION_MIN_CONFIDENCE_INVALID` | Check the condition values. |
| `AUTOMATION_PROPOSAL_NOT_PENDING` | Someone decided the proposal already. |
| `AUTOMATION_PROPOSAL_REASON_REQUIRED` | Rejecting a proposal needs a reason of 3 to 2,000 characters. |

## Related

* [Filter noise with warninglists](../collect/warninglists.md)
* [Resolve work in the Work Queue](../overview/work-queue.md)
* [Change Forecast policy](policy.md)
