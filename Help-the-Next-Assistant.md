Pattern 11, the guiding principle. Understand what the next participant needs, and keep the
useful facts you meet along the way.

---

> [!NOTE]
> This principle is on `main` and is not yet in a release. It lands after
> [0.1.0](https://github.com/ufleming/cadence-patterns/releases/tag/v0.1.0); see the
> [CHANGELOG](https://github.com/ufleming/cadence-patterns/blob/main/CHANGELOG.md).

## The principle

**A good result helps its next consumer continue with less rediscovery. It does not turn the
current task into the next participant's research.**

It works in three moves.

## 1. Know the next consumer, when you can

- At intake, read your own task and its required input and output.
- Also read the next participant's declared task or input contract, when the card supplies it
  or the declared Flow or continuation makes it reachable.
- The next consumer can be another Assistant, a Skill owner, or the participant a later Flow calls.

When the next consumer or its needs are unknown, **record that and do your task**. Do not invent
a successor, and do not scan unrelated workflows to guess one. Knowing the next consumer is
context for a better handoff; it never authorizes changing the route.

## 2. Keep what you encounter

- During your own work, keep the facts, references, decisions, constraints and observations that
  match those downstream needs.
- Say briefly why each matters, and separate confirmed information from assumptions.
- Pass only what the receiving participant is allowed to see.

Do **not** start a separate investigation just to fill this. If nothing useful comes up, say "not
collected". Your own required outputs and validation stay exactly as they were.

## 3. Pass it in the declared result

A small downstream-context section rides with the result or the handoff card:

- Known next consumer and its expected-input contract, when available.
- Useful observations, their sources, and why they matter.
- Remaining unknowns, or what was not collected.

The receiver validates those observations and resolves the gaps. A normal result can carry this
without a callback; a callback carries it when a continuation was requested. No extra
notifications are implied.

## Example

A Developer's card names QA as the next participant and links QA's expected inputs. While
implementing, the Developer runs into a reproducible edge case and an existing fixture. It passes
the reproduction, the fixture reference and the affected area with its result. It does not start
separate testing research to find more QA material, and it does not claim QA has passed.

## Review the handoff

| Passes | Fails |
|--------|-------|
| A useful fact met during the task, kept with its source | Unrequested research done "for the next one" |
| Genuine gaps stated as gaps | An invented successor or next task |
| An empty optional section, when nothing useful came up | A claim that downstream work (QA, review...) is done |

An unknown next consumer, an unreachable contract or an empty hint section does not block the
current task.

## Where you have already seen it

- On the [request card and Skill card](Card-Templates): the "next consumer" and "help the next
  assistant" sections.
- In the [callback ticket](Card-Templates#callback-ticket): "useful context for the next participant".
- In [Nested Delegation](Nested-Delegation): at every handoff.

---

← [One Request, End to End](One-Request-End-to-End) · **Step 12 of 16** · Next → **[Clean Descriptions](Clean-Descriptions)**

---

### Page metadata

| Field | Value |
|-------|-------|
| **Walks you past** | [patterns/11-help-the-next-assistant.md](https://github.com/ufleming/cadence-patterns/blob/main/patterns/11-help-the-next-assistant.md) · [README: guiding principle](https://github.com/ufleming/cadence-patterns/blob/main/README.md#guiding-principle) |
| **Discuss** | [Help the next assistant do its work](https://github.com/ufleming/cadence-patterns/issues/29) |
| **Status** | draft, unreleased |
| **Last reviewed** | 2026-11-18 |
