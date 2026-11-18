Everything on the route so far, as one story.

---

## The whole journey

A request reaches a Skill through its owning Assistant. The result has a destination; a callback
is an optional continuation for a specific caller.

```mermaid
flowchart TD
    F[Flow selects items and context] --> R[Branch owner receives request]
    G[Gardener receives human intent] --> R
    R --> O[Immediate owner fills Skill card]
    O --> S[Owner executes Skill]
    S --> D[Request work from another branch]
    D --> X[Receiving owner prepares and executes Skill]
    X --> A[Save actual result]
    A --> C[Return requested callback]
    C --> S
    S --> Z[Save overall result]
    Z --> N[Notify original caller as requested]
```

| In the story | You met it at |
|--------------|---------------|
| Flow selects items; Gardener receives intent | [Who Asks for Work](Who-Asks-for-Work) |
| Branch owner receives the request | [Single Entry Through the Owner](Single-Entry-Through-the-Owner) |
| Selection is already done | [Skill Does Only Its Job](Skill-Does-Only-Its-Job) |
| Immediate owner fills the Skill card | [Cards](Cards) |
| Request work from another branch | [Nested Delegation](Nested-Delegation) |
| Save the result, return the requested callback | [Callbacks](Callbacks) |
| Work waits while the owner is busy | [Queues](Queues) |

## Story 1: scheduled refinement

1. A Flow selects at most five items with its filter and order. (Five is this example's limit,
   not a protocol limit.)
2. It sends the items, the requested Skill and the recurring-launch context to the branch owner,
   with **no outer callback**.
3. The request travels to the Skill's immediate owner, which fills its input card.
4. During execution the Assistant may ask another role for a contribution. It decides the
   callback for **that** nested call.
5. The overall result is saved where the Flow's next run will look. No outer callback does not
   remove the nested continuation.

## Story 2: publishing, then review

1. A Developer asks a Publisher for a draft PR with given content and attachments.
2. Before delegating, the Developer **declares the continuation**: return the saved PR reference
   and the publication outcome, so its draft-review Skill can run.
3. The Publisher's owner fills its Skill card and runs the work.
4. The Publisher fills the **actual** result into the prepared callback. It does not invent the
   Developer's next step.
5. The Developer validates the result, prepares the input for its review Skill through its owner,
   and admits the PR to review only according to that check's actual outcome.

## Story 3: requests arriving while busy

1. The incoming worker keeps each new request separate and links earlier cards and decisions.
2. It assembles attributed context while the executor is busy, without rewriting the active card.
3. A later request about the same item waits for its own turn and keeps its own return destination.
4. Completion-only callers hear nothing until completion. A Gardener-marked Emergency takes the
   next slot without interrupting the active work.

## One thing running through all three

At every handoff the sender reads what the next participant expects and passes along useful
facts it met, with sources and honest gaps. That is the next stop.

---

← [Nested Delegation](Nested-Delegation) · **Step 11 of 16** · Next → **[Help the Next Assistant](Help-the-Next-Assistant)**

---

### Page metadata

| Field | Value |
|-------|-------|
| **Walks you past** | [docs/request-lifecycle.md](https://github.com/ufleming/cadence-patterns/blob/main/docs/request-lifecycle.md) |
| **Discuss** | [Cadence Patterns (root issue)](https://github.com/ufleming/cadence-patterns/issues/1) |
| **Last reviewed** | 2026-11-18 |
