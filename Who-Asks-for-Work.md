The three kinds of callers, and what each one brings.

---

## Three callers, one protocol

Work can start in three places. They follow the same rules; they differ only in what they
bring and whether they need an answer back.

| Caller | What it is | What it brings | Needs a callback? |
|--------|------------|----------------|-------------------|
| **Flow** | A recurring process, e.g. refining the backlog every day | A ready selection made by its own filter and priority rules | No. Results land where its next run will look |
| **Entry point** | The agent a human talks to | Possibly a vague request ("everything ready for refinement, highest priority first") | Optional. It may ask the human |
| **Assistant mid-plan** | An agent partway through its own work | Concrete items | Usually yes. It cannot continue without the answer |

## Flow

**A Flow is a recurring process.**

- Holds the schedule and the rules for picking work: filters, priority order, how many items per run.
- Sends the selected items to the owner Assistant of the branch that does the work.
- Never contains Skill logic and never waits for a callback.
- Passes launch context with the inputs, such as whether the run was scheduled or manual.
- Its own lack of a callback does **not** remove callbacks that participants inside the operation need.

## Entry point

**The entry point is the agent a human talks to.** It turns one-off requests into delegated work.

- Clarifies a vague request itself, or passes it to the owner Assistant, which can resolve it too.
- Decides whether a callback is needed, and may ask the human whether to be notified on completion or on updates.

## Gardener

**A Gardener is a human-facing entry point that uses the same card and ownership rules as every
other caller.**

- Receives human intent, resolves enough context to route it, and asks the right branch owner.
- Does not bypass a Skill's owner.
- Carries the human's completion and progress-notification preferences.
- Is the **only** authority that can mark a request Emergency. Queue workers and Skills cannot
  promote ordinary work themselves. (Detour at [step 9](Queues).)

The concept defines only the Gardener's role in the protocol. Its wider responsibilities in a
given project are outside the public description.

## Why it matters on the route

Because all three callers use the same entry, you never write a special path from "the daily
job" or "the human" to a particular Skill. That is the next stop.

---

← [Skills and Assistants](Skills-and-Assistants) · **Step 4 of 16** · Next → **[Single Entry Through the Owner](Single-Entry-Through-the-Owner)**

---

### Page metadata

| Field | Value |
|-------|-------|
| **Walks you past** | [concepts/flow.md](https://github.com/ufleming/cadence-patterns/blob/main/concepts/flow.md) · [concepts/entry-point.md](https://github.com/ufleming/cadence-patterns/blob/main/concepts/entry-point.md) · [concepts/gardener.md](https://github.com/ufleming/cadence-patterns/blob/main/concepts/gardener.md) |
| **Discuss** | [Concept · Flow](https://github.com/ufleming/cadence-patterns/issues/15) · [Concept · Entry point](https://github.com/ufleming/cadence-patterns/issues/16) · [Gardener](https://github.com/ufleming/cadence-patterns/issues/21) |
| **Last reviewed** | 2026-11-18 |
