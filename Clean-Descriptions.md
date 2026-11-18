Patterns 5, 6 and 7. How the elements of an agent system are described and kept in step.

---

You have seen how work moves. These three patterns are about the **descriptions** of the
elements themselves: what each one says, in what order, and when they are ready.

## Pattern 5. Every element describes only itself

**A Skill describes its logic, a Flow its schedule and selection, an Assistant itself and what it
owns. They link to each other instead of repeating each other.**

| Element | Describes | Links to |
|---------|-----------|----------|
| Skill | Its job, diagram, input/output, its card | Nothing it does not own |
| Flow | Schedule, selection, the card it sends | Its owner Assistant |
| Assistant | Itself, its role | The Skills and sub-assistants it owns |

**Why:** when descriptions overlap, one change has to be made in several places, and sooner or
later they disagree.

## Pattern 6. Exemplars and top-down descriptions

**Every element links to an exemplar of its kind, and every description reads from a
one-sentence idea down to the details.**

- Keep one polished exemplar per element type; every other element links to it. An agent
  migrating an old element finds the newest layout through that link.
- Order every description the same way:

```mermaid
flowchart LR
  A["Idea in one<br>plain sentence"] --> B["Who passes<br>what to whom"] --> C[Diagram] --> D[Deeper details] --> E["Links and<br>metadata"] --> F["Agent-only material,<br>collapsed, at the end"]
```

- Comments written by agents follow the same order.

> [!TIP]
> This wiki follows pattern 6 too: every stop opens with its idea in one sentence, then the rule,
> then the detail, then links and metadata.

## Pattern 7. Linked elements move through stages together

**A Flow, the Skills it launches and the Assistants that own them pass each stage as one batch.**

- An element is ready only when everything that takes part in it is ready.
- In collaborative steps (e.g. refinement) every participant leaves a comment, even "nothing to
  add". The summarizing agent checks that nobody is missing.

---

← [Help the Next Assistant](Help-the-Next-Assistant) · **Step 13 of 16** · Next → **[Versioning and Adoption](Versioning-and-Adoption)**

---

### Page metadata

| Field | Value |
|-------|-------|
| **Walks you past** | [patterns/05-describes-only-itself.md](https://github.com/ufleming/cadence-patterns/blob/main/patterns/05-describes-only-itself.md) · [patterns/06-exemplars-and-top-down.md](https://github.com/ufleming/cadence-patterns/blob/main/patterns/06-exemplars-and-top-down.md) · [patterns/07-move-together.md](https://github.com/ufleming/cadence-patterns/blob/main/patterns/07-move-together.md) |
| **Discuss** | [Pattern 5](https://github.com/ufleming/cadence-patterns/issues/6) · [Pattern 6](https://github.com/ufleming/cadence-patterns/issues/7) · [Pattern 7](https://github.com/ufleming/cadence-patterns/issues/8) |
| **Status** | draft |
| **Last reviewed** | 2026-11-18 |
