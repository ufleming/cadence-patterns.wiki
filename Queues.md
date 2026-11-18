Pattern 8. Assistants never call each other directly; they exchange cards through queues.

---

## The rule

**Assistants put cards into each other's incoming queues, with a separate emergency lane.**

| | Normal | Emergency |
|---|---|---|
| **Incoming** | Work and callbacks addressed to the Assistant | Urgent cards handled before the normal queue |
| **Outgoing** | Cards the Assistant sends down or back | Urgent cards it sends |

- A delegated card goes out, and the Assistant carries on with its queue.
- A [callback ticket](Callbacks) comes back through the incoming queue, like any other card.
- The executor takes the next eligible card when it is free.

## The problem it solves

Direct calls block the caller and make every agent depend on the others being available right now.

## Two workers around the executor

```mermaid
flowchart LR
  IN["<b>Incoming worker</b><br>retains, correlates,<br>assembles context"] --> EX["<b>Executor</b><br>runs one card<br>at a time"] --> OUT["<b>Outgoing worker</b><br>sends requests, results,<br>requested callbacks"]
```

- The **incoming worker** keeps each new request, links it to earlier cards and decisions, and
  assembles attributed context while the executor is busy.
- The **outgoing worker** handles requests, results and requested callbacks.
- A run can give these jobs to separate workers in its own chat or equivalent context. No
  particular host is required.

## Related requests stay separate

A later request stays its own card, even when it concerns the active item or adds instructions.

- Enrich it with relevant history, but do not silently merge it or rewrite the active card.
- Finish the earlier request, then take the next eligible one.
- Each request keeps its own result destination and callback preference.

**Example.** A Flow requests refinement of five items. A Gardener then asks for more work on one
of them. The incoming worker links both cards, keeps the second queued, and hands over the
earlier result as context when it is available.

## Quiet waiting

Completion-only callers are not woken for `pending` or queue-position updates. Progress needs an
explicit subscription ([step 8](Callbacks)).

> [!TIP]
> **Detour:** [Emergency Lane](Emergency-Lane): who can mark Emergency, what it changes, and what
> it deliberately does not. It brings you back to the route.

## Limits

The queue pattern does not by itself provide duplicate-effect prevention, restart recovery, or
fairness under sustained Emergency load. Those stay explicit consumer responsibilities and are
listed as candidates at [Open Questions](Open-Questions).

---

← [Callbacks](Callbacks) · **Step 9 of 16** · Next → **[Nested Delegation](Nested-Delegation)**

---

### Page metadata

| Field | Value |
|-------|-------|
| **Walks you past** | [patterns/08-card-queues.md](https://github.com/ufleming/cadence-patterns/blob/main/patterns/08-card-queues.md) · [concepts/queue.md](https://github.com/ufleming/cadence-patterns/blob/main/concepts/queue.md) |
| **Discuss** | [Pattern · Card queues](https://github.com/ufleming/cadence-patterns/issues/12) · [Concept · Queues](https://github.com/ufleming/cadence-patterns/issues/19) |
| **Status** | draft |
| **Last reviewed** | 2026-11-18 |
