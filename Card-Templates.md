The three contracts, section by section: who fills what, and when.

---

## Which template when

| Template | Used when | Filled by |
|----------|-----------|-----------|
| [Request card](https://github.com/ufleming/cadence-patterns/blob/main/templates/request-card.md) | A caller asks a branch owner for work | The caller |
| [Skill card](https://github.com/ufleming/cadence-patterns/blob/main/templates/skill-card.md) | The immediate parent is about to run a Skill | The immediate parent |
| [Callback ticket](https://github.com/ufleming/cadence-patterns/blob/main/templates/callback-ticket.md) | The caller needs the answer to continue | Declared by the caller; result filled by the executing side |

## Request card

| Section | What goes in |
|---------|--------------|
| **From / To** | The caller and the branch owner |
| **Requested work** | The intended operation and the declared Skill or capability |
| **Inputs and context** | Stable item and file references, permitted scope, constraints, decisions, launch context |
| **Related cards** | Earlier requests, results or decisions, and why they matter |
| **Next consumer, when known** | The next Assistant, Skill or Flow and its expected inputs, or "unknown" |
| **Result and return** | Result destination; completion callback (none, or recipient and predeclared continuation); progress updates (off by default); Emergency (ordinary by default, Gardener-marked only) |

## Skill card

| Section | What goes in |
|---------|--------------|
| **Requested by / Filled by** | The caller and the immediate parent |
| **Original request / Related cards** | Stable references back up the chain |
| **Task** | One sentence: what this run must produce |
| **Inputs** | Links, paths, addresses |
| **Context** | Only what the Skill needs |
| **Expected output** | Format and destination |
| **Help the next assistant** | Known next consumer; useful observations met during the task, with sources; remaining gaps |
| **Callback** | Needed yes/no; if yes, the attached callback ticket; progress updates; Emergency designation |

## Callback ticket

| Section | What goes in |
|---------|--------------|
| **Original request** | Link back |
| **Return to / Declared by** | The receiving Assistant, and the caller that declared it before delegating |
| **On arrival, run** | The Skill to run, through its owner, which validates the outcome and prepares that Skill's card |
| **With this context** | Everything needed to continue, so the caller does not have to remember anything |
| **Result of the delegated work** | Filled by the executing side: link to the output, summary |
| **Outcome and limitations** | What actually happened, including incomplete or failed work. Never a fabricated success or a new continuation |
| **Useful context for the next participant** | Observations met during the task, with sources; what was not collected |

> [!IMPORTANT]
> In every template, the "next participant" section is optional context. Nobody starts separate
> research just to fill it, and it is never evidence that the required work is complete.

---

Part of **[Cards](Cards)** (step 7) · route continues → **[Callbacks](Callbacks)**

---

### Page metadata

| Field | Value |
|-------|-------|
| **Walks you past** | [templates/request-card.md](https://github.com/ufleming/cadence-patterns/blob/main/templates/request-card.md) · [templates/skill-card.md](https://github.com/ufleming/cadence-patterns/blob/main/templates/skill-card.md) · [templates/callback-ticket.md](https://github.com/ufleming/cadence-patterns/blob/main/templates/callback-ticket.md) |
| **Discuss** | [Request card](https://github.com/ufleming/cadence-patterns/issues/22) · [Skill input card](https://github.com/ufleming/cadence-patterns/issues/23) · [Callback contract](https://github.com/ufleming/cadence-patterns/issues/24) |
| **Last reviewed** | 2026-11-18 |
