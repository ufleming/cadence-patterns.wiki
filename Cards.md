Pattern 2. Work reaches a Skill only as a filled card.

---

## The rule

**Every Skill publishes the card it expects. Before running it, the immediate parent takes the
template, fills it and attaches the inputs.**

- The card template lives **with the Skill** and is its requirement.
- The filler is always the **immediate parent** ([step 5](Single-Entry-Through-the-Owner)).
- Inputs are **attached, not described**: issue links, file paths, drive addresses.
- If the caller asked for a callback, the card carries a **callback template** ([step 8](Callbacks)).
- Everyone around the Skill knows its card; nobody invents a new shape for it.

## The problem it solves

Free-form prompts between agents drift. Each caller phrases the task differently, inputs get
lost, and the Skill has to guess what it was given.

## Two cards on the way down

```mermaid
flowchart LR
  C[Caller] -- "<b>request card</b><br>intent + context" --> O[Owner]
  O -- narrows --> P[Immediate parent]
  P -- "<b>Skill card</b><br>filled from the template" --> S[Skill]
```

| Card | Carries | Prepared by |
|------|---------|-------------|
| **Request card** | Intent, context, related cards, result destination, callback decision | The caller |
| **Skill card** | Task, attached inputs, needed context, expected output, callback | Only the Skill's immediate owner |

A request card never invokes a Skill directly. It travels down the ownership chain until the
immediate owner turns it into the Skill card.

## What is on a card

- The **task**, in one sentence.
- **Attached inputs**: links and paths.
- Only the **context** the Skill needs: constraints, rules, prior decisions.
- The **expected output**: format and destination.
- **Related cards**: explicit references to earlier requests, results and decisions. Related
  requests stay separate; they are not silently merged.
- Optionally a **callback** and, when known, the **next consumer** and its expected inputs
  (see [step 12](Help-the-Next-Assistant)).

> [!TIP]
> **Detour:** [Card Templates](Card-Templates) walks through all three templates (request card,
> Skill card, callback ticket) section by section. It brings you back to the route.

---

← [Skill Does Only Its Job](Skill-Does-Only-Its-Job) · **Step 7 of 16** · Next → **[Callbacks](Callbacks)**

---

### Page metadata

| Field | Value |
|-------|-------|
| **Walks you past** | [patterns/02-skill-card.md](https://github.com/ufleming/cadence-patterns/blob/main/patterns/02-skill-card.md) · [concepts/card.md](https://github.com/ufleming/cadence-patterns/blob/main/concepts/card.md) |
| **Discuss** | [Pattern · Work reaches a Skill only as a card](https://github.com/ufleming/cadence-patterns/issues/3) · [Concept · Card](https://github.com/ufleming/cadence-patterns/issues/17) |
| **Status** | draft |
| **Last reviewed** | 2026-11-18 |
