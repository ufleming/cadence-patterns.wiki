The whole protocol in one picture, before we walk through its parts.

---

## The picture

```mermaid
flowchart TD
  C["<b>Caller</b><br>recurring Flow · human entry point · agent mid-plan"]
  O["<b>Owner Assistant of the branch</b><br>single entry point"]
  P["<b>Immediate parent sub-assistant</b><br>fills the Skill card (+ callback template)"]
  S["<b>Skill</b><br>does one job, IN → OUT"]

  C -- "request + context<br>(callback: needed or not)" --> O
  O -- "narrows to concrete items,<br>delegates down" --> P
  P -- "filled card" --> S
  S -. "callback ticket<br>(only if requested)" .-> C

  classDef c fill:#8957e5,stroke:none,color:#fff
  classDef o fill:#bc8cff,stroke:none,color:#1c2128
  classDef p fill:#1f6feb,stroke:none,color:#fff
  classDef s fill:#2da44e,stroke:none,color:#fff
  class C c
  class O o
  class P p
  class S s
```

Read it top to bottom:

1. A **caller** wants some work done. It knows only the **owner** of the branch that does it.
2. The owner, and every level below it, **narrows** the request until it is concrete.
3. The Skill's **immediate parent** turns the request into a filled **card** and runs the Skill.
4. The **Skill** does one job. If the caller asked for one, a **callback ticket** goes back so
   the caller can resume.

Everything else on this route is a closer look at one of these arrows.

## The vocabulary

| Term | In one line | You meet it at |
|------|-------------|----------------|
| **Skill** | One job with a defined input and output | [Step 3](Skills-and-Assistants) |
| **Assistant** | An agent role that owns Skills and sub-assistants, like a team lead | [Step 3](Skills-and-Assistants) |
| **Flow** | A recurring process with a schedule and selection rules | [Step 4](Who-Asks-for-Work) |
| **Entry point** | The agent a human talks to | [Step 4](Who-Asks-for-Work) |
| **Card** | The filled template a Skill expects; the only way work reaches it | [Step 7](Cards) |
| **Callback ticket** | A self-contained continuation: context plus the Skill to run to resume | [Step 8](Callbacks) |
| **Queue** | Each Assistant's incoming and outgoing card queues, with an emergency lane | [Step 9](Queues) |

> [!TIP]
> **Detour:** the [Glossary](Glossary) has every term on the route, including the smaller ones
> (immediate parent, result destination, next consumer...). It brings you back here.

## The principle underneath

One sentence guides every handoff in the protocol: **help the next assistant do its work.**
Know what the next participant expects, and keep the useful facts you meet along the way. You
will see it on the cards, in callbacks and in nested requests; it gets its own stop at
[step 12](Help-the-Next-Assistant), once you have seen enough handoffs to judge it.

---

← [Start Here](Start-Here) · **Step 2 of 16** · Next → **[Skills and Assistants](Skills-and-Assistants)**

---

### Page metadata

| Field | Value |
|-------|-------|
| **Walks you past** | [README: the model and vocabulary](https://github.com/ufleming/cadence-patterns/blob/main/README.md#the-model-in-one-picture) |
| **Discuss** | [Cadence Patterns (root issue)](https://github.com/ufleming/cadence-patterns/issues/1) |
| **Last reviewed** | 2026-11-18 |
