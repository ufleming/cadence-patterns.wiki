What Emergency means in this protocol, and what it deliberately does not mean.

---

## In one sentence

**Only the Gardener can mark a card Emergency, and an Emergency card takes the next execution
slot. It does not interrupt or cancel the work already running.**

## Who can mark it

| Participant | Can mark Emergency? |
|-------------|---------------------|
| [Gardener](Who-Asks-for-Work#gardener) | Yes, the only authority |
| Queue workers | No |
| Skills | No |
| Other Assistants | No. They can carry a Gardener's designation, not create one |

On every card template, Emergency reads "ordinary by default; Gardener-marked only".

## What it changes

- The card goes **next**, ahead of ordinary queued work.
- The incoming worker can still **assemble its context** while it waits.

## What it does not change

- The **active** card keeps running. Nothing is interrupted or cancelled implicitly.
- The active card is **not rewritten** with the Emergency instructions.
- Callers that asked only for completion are **not woken** because something jumped the queue.

```mermaid
flowchart LR
  A["Active card<br>(keeps running)"] --> E["<b>Emergency card</b><br>next slot"] --> N1[Ordinary card] --> N2[Ordinary card]
  classDef e fill:#cf222e,stroke:none,color:#fff
  class E e
```

## Still open

Fairness under sustained Emergency traffic, cancellation and timeouts are not decided yet. They
are on the list at [Open Questions](Open-Questions).

---

Part of **[Queues](Queues)** (step 9) · route continues → **[Nested Delegation](Nested-Delegation)**

---

### Page metadata

| Field | Value |
|-------|-------|
| **Walks you past** | [concepts/queue.md: Emergency and quiet waiting](https://github.com/ufleming/cadence-patterns/blob/main/concepts/queue.md#emergency-and-quiet-waiting) · [concepts/gardener.md](https://github.com/ufleming/cadence-patterns/blob/main/concepts/gardener.md) |
| **Discuss** | [Concept · Queues](https://github.com/ufleming/cadence-patterns/issues/19) · [Gardener](https://github.com/ufleming/cadence-patterns/issues/21) |
| **Last reviewed** | 2026-11-18 |
