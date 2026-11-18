Pattern 1. Callers know one address per branch: its owner.

---

## The rule

**Whoever wants a Skill to run (a recurring Flow, a human entry point, another Assistant) sends
the request to the owner Assistant of that branch. The request travels down the tree; only the
Skill's immediate parent fills its card.**

1. A caller only knows the **owner Assistant** of the branch (e.g. backlog refinement → the
   product-owner agent).
2. The owner and every level below **narrow the request** until it is concrete: specific items
   plus context.
3. The **immediate parent** of the Skill turns that into a filled card and runs the Skill.
4. Nothing outside the branch touches the Skill or its card.

## The problem it solves

With several kinds of callers (scheduled processes, one-off human requests, agents mid-plan),
describing every path to every Skill explodes into special cases. A caller that reaches into a
Skill directly also has to know its card, its inputs and its neighbours.

```mermaid
flowchart LR
  subgraph Without["Without the rule"]
    F1[Flow] --> S1[Skill A]
    H1[Human] --> S1
    H1 --> S2[Skill B]
    A1[Agent] --> S2
    F1 --> S2
  end
  subgraph With["With the rule"]
    F2[Flow] --> O[Owner]
    H2[Human] --> O
    A2[Agent] --> O
    O --> S3[Skill A]
    O --> S4[Skill B]
  end
```

Every caller-to-Skill line on the left is a path someone has to describe and keep in sync. On
the right, callers know one address, and the owner side keeps the inside details.

## A minimal example, no Cadence needed

```
assistants/product-owner.md        # owner: lists its sub-assistants
assistants/refinement.md           # immediate parent of the skill
skills/refinement/SKILL.md         # the job
skills/refinement/card.md          # card template
```

A scheduled job asks `product-owner` to "refine these 5 issues". `product-owner` delegates to
`refinement`, which fills `card.md` and runs the Skill.

## What callers still differ in

What they **bring** ([step 4](Who-Asks-for-Work)): a ready selection, a vague human request, or
concrete items with a callback request. The entry is the same.

---

← [Who Asks for Work](Who-Asks-for-Work) · **Step 5 of 16** · Next → **[Skill Does Only Its Job](Skill-Does-Only-Its-Job)**

---

### Page metadata

| Field | Value |
|-------|-------|
| **Walks you past** | [patterns/01-single-entry-through-owner.md](https://github.com/ufleming/cadence-patterns/blob/main/patterns/01-single-entry-through-owner.md) |
| **Discuss** | [Pattern · Single entry through the owner](https://github.com/ufleming/cadence-patterns/issues/2) |
| **Status** | draft |
| **Last reviewed** | 2026-11-18 |
