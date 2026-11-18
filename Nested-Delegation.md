Pattern 9. When a Skill needs another branch, it uses the same protocol.

---

## The rule

**Nested work is requested through the receiving Assistant, with its own scope, result
destination and callback decision.**

1. The Assistant executing a Skill prepares a request for the other branch.
2. The receiving branch routes it to the requested Skill's owner, which fills that Skill's card
   ([step 5](Single-Entry-Through-the-Owner), [step 7](Cards)).
3. The nested caller declares what result it needs and how to continue ([step 8](Callbacks)).
4. The result goes back to the **immediate** caller. That caller still completes its own work
   and reports to the original caller.

## The problem it solves

A procedure needs another role's contribution. Two shortcuts break it:

- **Bypassing the other role's owner** loses that branch's input boundary: someone outside fills
  a card they do not own.
- **Inheriting one callback flag for the whole call tree** loses the continuation boundary: the
  outer caller's "no callback" silently switches off a callback the inner step needs.

The outer request's notification preference does not override the nested relationship.

## Example

```mermaid
flowchart TD
  F["Flow: refine items<br>(no callback)"] --> R["Refinement Assistant<br>runs refinement"]
  R -- "nested request<br>(callback: yes)" --> D["Dev branch owner<br>fills Dev Skill card"]
  D -- "contribution saved on the item<br>+ callback" --> R
  R --> Q["Refinement continues to QA"]
  F ~~~ Q
```

A Flow starts refinement without a callback. The refinement Assistant needs a Dev contribution
before QA. The contribution is saved on the item, and refinement resumes through its declared
callback or another explicit observation mechanism. The Flow itself is not woken.

## At every handoff

Apply the guiding principle ([step 12](Help-the-Next-Assistant)): read the receiver's declared
input contract, keep useful observations you meet during your own task, and return them with
sources and honest gaps. No extra research for the receiver, and no inventing its next task.

---

← [Queues](Queues) · **Step 10 of 16** · Next → **[One Request, End to End](One-Request-End-to-End)**

---

### Page metadata

| Field | Value |
|-------|-------|
| **Walks you past** | [patterns/09-nested-delegation.md](https://github.com/ufleming/cadence-patterns/blob/main/patterns/09-nested-delegation.md) |
| **Discuss** | [Nested delegation](https://github.com/ufleming/cadence-patterns/issues/25) |
| **Status** | draft |
| **Last reviewed** | 2026-11-18 |
