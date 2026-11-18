How the protocol itself is organized: its levels, its issues and how they are classified.

---

## Five levels

| Level | Content | Location |
|-------|---------|----------|
| **Concept** | Skill, Assistant, Flow, Gardener, card, callback, queue | [`concepts/`](https://github.com/ufleming/cadence-patterns/tree/main/concepts) |
| **Pattern** | Problem, rule, responsibilities, abstract example | [`patterns/`](https://github.com/ufleming/cadence-patterns/tree/main/patterns) |
| **Contract** | Reusable, human-readable card templates | [`templates/`](https://github.com/ufleming/cadence-patterns/tree/main/templates) |
| **Worked example** | One request through the whole interaction | [`docs/request-lifecycle.md`](https://github.com/ufleming/cadence-patterns/blob/main/docs/request-lifecycle.md) |
| **Distribution** | Version, inventory, validation, artifact | `manifest.json`, `package.json`, [`docs/releases.md`](https://github.com/ufleming/cadence-patterns/blob/main/docs/releases.md) |

Public descriptions do not depend on a particular host, tracker, model, account or deployment.

## The issue tree

Every element has an issue in the [repository's tracker](https://github.com/ufleming/cadence-patterns/issues).

```mermaid
flowchart TD
  P["<b>Protocol</b><br>the root"] --> C["<b>Concept</b><br>vocabulary"]
  P --> R["<b>Release</b><br>a versioned delivery"]
  C --> PT["<b>Pattern</b><br>under its principal concept"]
  C --> CT["<b>Contract</b><br>under the concept it serves"]
```

These describe protocol elements, not deployed agents. Reuse existing issues; use
cross-references for any other relationship.

## Two fields to classify an issue

**Work type** says what the issue *is*:

| Work type | Use for |
|-----------|---------|
| Protocol | The root definition of the whole protocol |
| Concept | Vocabulary and one element's responsibility |
| Pattern | A reusable rule with problem, rationale and example |
| Contract | A reusable request, input or return schema |
| Release | Delivering a versioned artifact |
| Adoption | Applying a reviewed version in a consumer |
| Chore | Configuration, legal or historical housekeeping |

**Pattern group** says which *subject* it mainly covers: Ownership & routing · Skill invocation ·
Cards & continuations · Queues & priority · Documentation & structure · Lifecycle & readiness ·
Versioning & adoption.

| Issue purpose | Work type | Pattern group |
|---------------|-----------|---------------|
| Define a callback ticket | Concept | Cards & continuations |
| Explain the callback continuation rule | Pattern | Cards & continuations |
| Define the callback template | Contract | Cards & continuations |
| Explain Emergency queue ordering | Pattern | Queues & priority |
| Publish a document archive | Release | Versioning & adoption |

> [!NOTE]
> Classify by the issue's **primary** purpose and pick **one** group; link for anything else.
> Work type is a project field, separate from GitHub's native Issue Type. Status tracks progress;
> neither field replaces it.

---

← [Versioning and Adoption](Versioning-and-Adoption) · **Step 15 of 16** · Next → **[Open Questions](Open-Questions)**

---

### Page metadata

| Field | Value |
|-------|-------|
| **Walks you past** | [docs/STRUCTURE-PLAN.md](https://github.com/ufleming/cadence-patterns/blob/main/docs/STRUCTURE-PLAN.md) · [docs/classification.md](https://github.com/ufleming/cadence-patterns/blob/main/docs/classification.md) |
| **Discuss** | [Cadence Patterns (root issue)](https://github.com/ufleming/cadence-patterns/issues/1) |
| **Status** | classification is unreleased (on `main`) |
| **Last reviewed** | 2026-11-18 |
