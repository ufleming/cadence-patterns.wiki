Pattern 3. A callback tells the caller exactly how to resume.

---

## The rule

**A callback ticket tells the caller exactly how to resume: the context and the Skill to run
next. The caller may forget the task entirely while it waits.**

## The problem it solves

Agents lose context: sessions end, windows overflow, models change. An agent that waits for an
answer "in its head" loses the thread. A bare "done" message forces it to reconstruct what it
was doing.

## Who decides, and by which test

The **caller** decides, with one question: *does it need the answer to continue its own work?*

| Caller | Callback |
|--------|----------|
| Flow | No. Fire and forget; the result lives where the Flow will look next run |
| Assistant mid-plan | Yes. It cannot continue without the answer |
| Human entry point | Optional. It may ask the human whether to subscribe to completion or updates |

Decide **separately for every call**. A Flow that needs no callback does not switch off the
callbacks that nested participants need ([step 10](Nested-Delegation)).

## What a callback ticket holds

The caller **predeclares** the continuation before it delegates. The executing side fills in the
actual result and evidence; it does not invent the caller's next task.

- The context needed to resume.
- The Skill to run on arrival.
- A link to the original request.

On arrival, the caller validates the result and runs the continuation through its normal owner,
like any other work. State lives in the ticket, not in a remembered conversation.

## Three different things

| Operation | What it does | Default |
|-----------|--------------|---------|
| **Save the result** | Writes the comment or artifact to its destination | Always, where the card says |
| **Callback** | Wakes the caller with a ready continuation | Only if the caller asked |
| **Progress updates** | Reports along the way | Off. Needs an explicit subscription |

A completion-only caller is never sent `pending` messages.

## Example

A Developer asks a Publisher to create a draft PR, and predeclares its own draft-review
continuation. The Publisher returns the saved PR reference and the actual publication outcome.
The Developer reviews it through its Skill owner and admits it to review only if the check passes.

---

← [Cards](Cards) · **Step 8 of 16** · Next → **[Queues](Queues)**

---

### Page metadata

| Field | Value |
|-------|-------|
| **Walks you past** | [patterns/03-callback-as-continuation.md](https://github.com/ufleming/cadence-patterns/blob/main/patterns/03-callback-as-continuation.md) · [concepts/callback-ticket.md](https://github.com/ufleming/cadence-patterns/blob/main/concepts/callback-ticket.md) |
| **Discuss** | [Pattern · Callback is a continuation](https://github.com/ufleming/cadence-patterns/issues/4) · [Concept · Callback ticket](https://github.com/ufleming/cadence-patterns/issues/18) |
| **Status** | draft |
| **Last reviewed** | 2026-11-18 |
