Every term on the route, in one place. Each row says where the walk explains it.

---

## The cast

| Term | Meaning | Explained at |
|------|---------|--------------|
| **Skill** | One job with a defined input and output. Runs only through its parent Assistant. Does not own the caller's selection or orchestration. | [Step 3](Skills-and-Assistants) |
| **Assistant** | An agent role that owns Skills and/or sub-assistants, like a team lead owns a team. Describes only itself and links what it owns. | [Step 3](Skills-and-Assistants) |
| **Owner Assistant** | The Assistant at the top of a branch. The one address a caller uses for that branch. | [Step 5](Single-Entry-Through-the-Owner) |
| **Immediate parent** | The Assistant directly above a Skill. The only one that fills that Skill's card. | [Step 5](Single-Entry-Through-the-Owner) |
| **Flow** | A recurring process. Holds the schedule and selection rules, never Skill logic, never waits for a callback. | [Step 4](Who-Asks-for-Work) |
| **Entry point** | The agent a human talks to. Turns one-off requests into delegated work. | [Step 4](Who-Asks-for-Work) |
| **Gardener** | A human-facing entry point that uses the same protocol. The only authority that can mark Emergency. | [Step 4](Who-Asks-for-Work) |
| **Caller** | Whoever asks for work: a Flow, an entry point, or an Assistant mid-plan. | [Step 4](Who-Asks-for-Work) |

## Moving work

| Term | Meaning | Explained at |
|------|---------|--------------|
| **Card** | A filled template. How work moves between agents. | [Step 7](Cards) |
| **Request card** | The initiating card that carries intent and context down the ownership chain. | [Card Templates](Card-Templates) |
| **Skill card** | The input card a Skill publishes and its immediate parent fills. | [Card Templates](Card-Templates) |
| **Attached inputs** | Links, paths and addresses on the card, rather than descriptions of them. | [Step 7](Cards) |
| **Related cards** | Explicit references to earlier requests, results and decisions. Related requests stay separate. | [Step 7](Cards) |
| **Result destination** | Where the actual outcome is saved. Saving it is not the same as waking anyone. | [Step 8](Callbacks) |
| **Callback ticket** | A self-contained continuation: context, the Skill to run on arrival, a link to the original request. | [Step 8](Callbacks) |
| **Predeclared continuation** | The caller decides its next step before delegating; the executor only fills the actual result. | [Step 8](Callbacks) |
| **Progress subscription** | An explicit request for progress updates. Off by default. | [Step 8](Callbacks) |

## Queues

| Term | Meaning | Explained at |
|------|---------|--------------|
| **Queue** | Each execution context's incoming and outgoing card queues. | [Step 9](Queues) |
| **Incoming worker** | Retains new requests, correlates them with history and assembles context while the executor is busy. | [Step 9](Queues) |
| **Outgoing worker** | Sends requests, results and requested callbacks. | [Step 9](Queues) |
| **Emergency** | A Gardener-marked card that takes the next execution slot. It does not interrupt active work. | [Emergency Lane](Emergency-Lane) |

## Handoffs and distribution

| Term | Meaning | Explained at |
|------|---------|--------------|
| **Nested request** | A request a Skill's executing Assistant makes to another branch, with its own scope, destination and callback decision. | [Step 10](Nested-Delegation) |
| **Next consumer** | The participant that will use a result next, when it is known. | [Step 12](Help-the-Next-Assistant) |
| **Exemplar** | The one polished example of an element type that every other element links to. | [Step 13](Clean-Descriptions) |
| **Artifact** | The versioned package of concepts, patterns and templates a consumer pins. | [Step 14](Versioning-and-Adoption) |
| **Consumer** | A project that depends on a pinned protocol version and adds its own operating guides. | [Step 14](Versioning-and-Adoption) |
| **Work type / Pattern group** | The two fields that classify catalog issues: what an issue is, and what subject it covers. | [Step 15](The-Catalog) |

---

Part of **[The Model](The-Model)** (step 2) · route continues → **[Skills and Assistants](Skills-and-Assistants)**

---

### Page metadata

| Field | Value |
|-------|-------|
| **Walks you past** | [README: vocabulary](https://github.com/ufleming/cadence-patterns/blob/main/README.md#vocabulary) · [`concepts/`](https://github.com/ufleming/cadence-patterns/tree/main/concepts) |
| **Last reviewed** | 2026-11-18 |
