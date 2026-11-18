What Cadence Patterns is, who it is for, and how this walk works.

---

## What it is

**A small, versioned protocol for agent systems: work goes to the owner of a branch, travels
down the tree, and the executor receives a filled card.**

The patterns grew inside Cadence, an agent system for running projects. They do not depend
on GitHub, a message bus or a specific model. A folder of markdown files and any coding agent
(Claude Code, Codex, ...) is enough to apply them.

The protocol has three kinds of content, and the walk visits all of them:

| Kind | What it gives you | Where it lives |
|------|-------------------|----------------|
| **Concepts** | The vocabulary: Skill, Assistant, Flow, card, queue... | [`concepts/`](https://github.com/ufleming/cadence-patterns/tree/main/concepts) |
| **Patterns** | Reusable rules, each with a problem, a rule and an example | [`patterns/`](https://github.com/ufleming/cadence-patterns/tree/main/patterns) |
| **Contracts** | Card templates you fill to move work | [`templates/`](https://github.com/ufleming/cadence-patterns/tree/main/templates) |

## Who it is for

| You are... | Walk |
|------------|------|
| Designing a system of several agents | The whole route, in order |
| Writing a single Skill | Steps 2-3, then [Cards](Cards) and [Callbacks](Callbacks) |
| Running a recurring process (a daily refinement, a nightly check) | [Who Asks for Work](Who-Asks-for-Work), then [Callbacks](Callbacks) |
| Adopting the protocol in your own project | [Versioning and Adoption](Versioning-and-Adoption) after the core steps |
| Proposing a change | [The Catalog](The-Catalog) and [Open Questions](Open-Questions) |

## Status

> [!WARNING]
> The protocol is `0.x` and every pattern is a **draft**. Expect breaking changes between
> minor versions until `1.0`.

The latest release is [0.1.0](https://github.com/ufleming/cadence-patterns/releases/tag/v0.1.0)
(2026-11-18). `main` already holds newer, unreleased work: the guiding principle
[Help the Next Assistant](Help-the-Next-Assistant) and the catalog classification in
[The Catalog](The-Catalog).

## How the walk works

1. **Sixteen stops, in the order a request travels.** First the vocabulary, then the rules a
   request meets on its way down, then the whole story, then how the protocol stays healthy.
2. **Every stop ends with Next.** Follow the links and you see everything once.
3. **Detours come back.** A few stops offer a side page. Each side page ends with the way
   back to its stop and where the route continues.
4. **Every stop names its sources.** The "Walks you past" row at the bottom links the
   repository files behind the page.

## What you will have seen at the end

- Who may ask for work, and the single address they use.
- How a request becomes a filled card, and who fills it.
- When the caller gets a callback, and what is inside one.
- How busy agents queue work, and what Emergency does and does not mean.
- How the same rules apply inside a Skill that needs help from another branch.
- How to depend on a pinned version instead of copying the rules.

---

← [Home](Home) · **Step 1 of 16** · Next → **[The Model](The-Model)**

---

### Page metadata

| Field | Value |
|-------|-------|
| **Walks you past** | [README](https://github.com/ufleming/cadence-patterns/blob/main/README.md) · [CHANGELOG](https://github.com/ufleming/cadence-patterns/blob/main/CHANGELOG.md) |
| **Discuss** | [Cadence Patterns (root issue)](https://github.com/ufleming/cadence-patterns/issues/1) |
| **Last reviewed** | 2026-11-18 |
