---
description: "Tell Forecast who you are, what you run and what you fear, so that relevant intelligence ranks higher."
tags: [Forecast, Settings, Relevance]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Set the organizational context

The organizational context is what Forecast knows about you: your sectors, the technology you run, the threats you worry about, where you operate and what matters most. Forecast uses it to rank intelligence that concerns you above intelligence that does not.

## Describe your organization

<figure><picture><source srcset="../.gitbook/assets/forecast-org-context-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/forecast-org-context.webp" alt="Organizational context with your sectors, threat concerns, crown-jewel assets, technology stack and geographies, and Save context"></picture><figcaption><p>Organizational context</p></figcaption></figure>

Open **Settings** in the Forecast navigation, then **Settings**, then **Organizational context**. Type a value in a field and press Enter to add it; select a value to remove it.

1. **Sectors.** The industries you belong to.
2. **Threat concerns.** The threats you care most about, such as ransomware or credential phishing.
3. **Crown-jewel assets.** The systems whose compromise would hurt most.
4. **Technology stack.** The kinds of products and platforms you run.
5. **Geographies.** Where you operate.
6. **Save context** keeps your changes. **Discard changes** drops them.

Each field holds up to 100 values of up to 256 characters.

## Where the context counts

- The **Organizational relevance** signal of each intelligence profile. See [Review an intelligence profile](../intelligence/intelligence-profile.md#read-and-override-a-signal).
- The priority of indicators, where relevance weighs most unless the **Scoring** policy says otherwise. See [Change Forecast policy](policy.md).
- The order of the work that needs you on Home. See [Read the Home view](../overview/home.md).

## Who can do what

An administrator grants these in roles. The names are the ones listed under **Identity & Access**, **Permissions**. See [Permissions](../reference/permissions.md).

| To | You need |
| --- | --- |
| Read the context | `forecast:read` |
| Change it | `forecast:manage` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The fields cannot be changed | Your role cannot manage Forecast. | Ask for `forecast:manage`. |
| **Organizational context changed while you were editing** | Someone saved it after you started. | Discard your draft to load the latest values, then make your change again. |
| A value is refused | It is longer than 256 characters, or the field already holds 100 values. | Shorten it, or remove values you no longer need. |

## Next steps

- [Change Forecast policy](policy.md)
- [Define an intelligence requirement](../collect/requirements.md)
- [Intelligence, markings and clearances](../concepts/intelligence-model.md)
