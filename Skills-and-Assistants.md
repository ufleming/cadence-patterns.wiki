Who does the job, and who owns whom.

---

## Skill: one job

**A Skill is one job with a defined input and output.**

| | |
|---|---|
| **Input** | A filled [card](Cards) with attached inputs |
| **Output** | A result, delivered where the card says |
| **Runs** | Only through its parent Assistant, never directly |
| **Does not own** | Choosing what to work on, or orchestrating other work |

Whoever asks for the work (a Flow, an entry point, another Assistant) brings the request. The
Skill's immediate parent turns that request into the card. The Skill itself just does its job.

## Assistant: the team lead

**An Assistant is an agent role that owns Skills and/or sub-assistants, like a team lead owns
a team.**

- Receives work as cards in its [queues](Queues).
- Narrows a request and delegates it down to the right sub-assistant or Skill.
- As the immediate parent of a Skill, fills that Skill's card and runs it.
- Describes only itself and links what it owns.

## How they fit: a tree

```mermaid
flowchart TD
  PO["<b>product-owner</b><br>owner Assistant"]
  RF["<b>refinement</b><br>sub-assistant"]
  OT["<b>...</b><br>other sub-assistants"]
  SK["<b>refinement Skill</b><br>refines items"]

  PO --> RF --> SK
  PO --> OT

  classDef o fill:#bc8cff,stroke:none,color:#1c2128
  classDef p fill:#1f6feb,stroke:none,color:#fff
  classDef s fill:#2da44e,stroke:none,color:#fff
  class PO o
  class RF,OT p
  class SK s
```

Every branch has an owner at the top and Skills at the leaves. That shape is what the next
stops rely on: callers talk to the top, cards are filled at the bottom.

## Two things to notice already

> [!NOTE]
> **A run is its own context.** An Assistant running a Skill can keep receiving queued requests
> while it is busy. Separate incoming and outgoing workers maintain the queues without rewriting
> the active work. You will see how at [Queues](Queues).

> [!NOTE]
> **A Skill may need another branch.** If its procedure needs another role's contribution, the
> executing Assistant prepares a separate request to that branch's owner. That does not turn the
> Skill into an independent agent. You will see how at [Nested Delegation](Nested-Delegation).

---

← [The Model](The-Model) · **Step 3 of 16** · Next → **[Who Asks for Work](Who-Asks-for-Work)**

---

### Page metadata

| Field | Value |
|-------|-------|
| **Walks you past** | [concepts/skill.md](https://github.com/ufleming/cadence-patterns/blob/main/concepts/skill.md) · [concepts/assistant.md](https://github.com/ufleming/cadence-patterns/blob/main/concepts/assistant.md) |
| **Discuss** | [Concept · Skill](https://github.com/ufleming/cadence-patterns/issues/13) · [Concept · Assistant](https://github.com/ufleming/cadence-patterns/issues/14) |
| **Last reviewed** | 2026-11-18 |
