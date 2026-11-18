<div align="center">

# Cadence Patterns

**A small, versioned protocol for agent systems.**

<a href="Start-Here"><img alt="Start the route" src="https://img.shields.io/badge/▶%20start%20the%20route-step%201-8957e5?style=for-the-badge"></a>

<img alt="16 steps" src="https://img.shields.io/badge/route-16%20steps-6e7681?style=flat-square">
<a href="https://github.com/ufleming/cadence-patterns/releases/tag/v0.1.0"><img alt="Protocol 0.1.0" src="https://img.shields.io/badge/protocol-0.1.0%20draft-1f6feb?style=flat-square"></a>
<a href="https://github.com/ufleming/cadence-patterns"><img alt="Source" src="https://img.shields.io/badge/source-cadence--patterns-2da44e?style=flat-square"></a>
<a href="https://github.com/ufleming/cadence-patterns/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/license-Apache%202.0-6e7681?style=flat-square"></a>
<img alt="Reviewed" src="https://img.shields.io/badge/reviewed-2026--11--18-6e7681?style=flat-square">

</div>

> [!NOTE]
> This wiki is a **walkway** through the [cadence-patterns](https://github.com/ufleming/cadence-patterns)
> repository. The repository is the source of truth; every stop links to the files it walks you past.

```mermaid
flowchart LR
  C["<b>Caller</b><br>Flow · human · agent"]
  O["<b>Owner</b><br>narrows, delegates"]
  P["<b>Immediate parent</b><br>fills the card"]
  S["<b>Skill</b><br>one job, IN → OUT"]
  Z[" "]

  C -- request --> O --> P -- card --> S
  S -. "callback (only if asked)" .-> C
  S ~~~ Z

  classDef c fill:#8957e5,stroke:none,color:#fff
  classDef o fill:#bc8cff,stroke:none,color:#1c2128
  classDef p fill:#1f6feb,stroke:none,color:#fff
  classDef s fill:#2da44e,stroke:none,color:#fff
  classDef ghost fill:none,stroke:none,color:#00000000
  class C c
  class O o
  class P p
  class S s
  class Z ghost
```

<div align="center"><sub>Work goes to the owner of a branch, travels down the tree, and the executor receives a filled card. The whole story is in <a href="One-Request-End-to-End">One Request, End to End</a>.</sub></div>

---

## The path

Sixteen stops, in the order a request actually travels. Walk it once and you have seen
everything. Every page ends with a link to the next stop, and every detour leads back to the route.

<div align="center">
<table>
<tr>
<td valign="top" width="50%">

&nbsp;&nbsp;<img alt="Get your bearings" src="https://img.shields.io/badge/steps%201--2-GET%20YOUR%20BEARINGS-8957e5?style=for-the-badge">

&nbsp;&nbsp;`1` **[Start Here](Start-Here)**<br>
&nbsp;&nbsp;<sub>What this is, who it is for, how the walk works</sub>

&nbsp;&nbsp;`2` **[The Model](The-Model)**<br>
&nbsp;&nbsp;<sub>The whole protocol in one picture</sub><br>
&nbsp;&nbsp;&nbsp;&nbsp;<sub>↳ detour: [Glossary](Glossary)</sub>

<br>

&nbsp;&nbsp;<img alt="Meet the cast" src="https://img.shields.io/badge/steps%203--4-MEET%20THE%20CAST-a371f7?style=for-the-badge">

&nbsp;&nbsp;`3` **[Skills and Assistants](Skills-and-Assistants)**<br>
&nbsp;&nbsp;<sub>Who does the job, and who owns whom</sub>

&nbsp;&nbsp;`4` **[Who Asks for Work](Who-Asks-for-Work)**<br>
&nbsp;&nbsp;<sub>Flows, entry points, the Gardener, agents mid-plan</sub>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

</td>
<td valign="top" width="50%">

&nbsp;&nbsp;<img alt="Follow the work" src="https://img.shields.io/badge/steps%205--10-FOLLOW%20THE%20WORK-1f6feb?style=for-the-badge">

&nbsp;&nbsp;`5` **[Single Entry Through the Owner](Single-Entry-Through-the-Owner)**<br>
&nbsp;&nbsp;<sub>Callers know one address: the branch owner</sub>

&nbsp;&nbsp;`6` **[Skill Does Only Its Job](Skill-Does-Only-Its-Job)**<br>
&nbsp;&nbsp;<sub>Selection belongs to the caller</sub>

&nbsp;&nbsp;`7` **[Cards](Cards)**<br>
&nbsp;&nbsp;<sub>The only way work reaches a Skill</sub><br>
&nbsp;&nbsp;&nbsp;&nbsp;<sub>↳ detour: [Card Templates](Card-Templates)</sub>

&nbsp;&nbsp;`8` **[Callbacks](Callbacks)**<br>
&nbsp;&nbsp;<sub>A continuation, not a notification</sub>

&nbsp;&nbsp;`9` **[Queues](Queues)**<br>
&nbsp;&nbsp;<sub>Cards in, cards out, nobody calls directly</sub><br>
&nbsp;&nbsp;&nbsp;&nbsp;<sub>↳ detour: [Emergency Lane](Emergency-Lane)</sub>

&nbsp;&nbsp;`10` **[Nested Delegation](Nested-Delegation)**<br>
&nbsp;&nbsp;<sub>The same protocol, inside a Skill</sub>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

</td>
</tr>
<tr>
<td valign="top" width="50%">

&nbsp;&nbsp;<img alt="See it whole" src="https://img.shields.io/badge/steps%2011--12-SEE%20IT%20WHOLE-2da44e?style=for-the-badge">

&nbsp;&nbsp;`11` **[One Request, End to End](One-Request-End-to-End)**<br>
&nbsp;&nbsp;<sub>Everything so far, as one story</sub>

&nbsp;&nbsp;`12` **[Help the Next Assistant](Help-the-Next-Assistant)**<br>
&nbsp;&nbsp;<sub>The guiding principle behind every handoff</sub>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

</td>
<td valign="top" width="50%">

&nbsp;&nbsp;<img alt="Keep it healthy" src="https://img.shields.io/badge/steps%2013--16-KEEP%20IT%20HEALTHY-6e7681?style=for-the-badge">

&nbsp;&nbsp;`13` **[Clean Descriptions](Clean-Descriptions)**<br>
&nbsp;&nbsp;<sub>Describe only yourself, top down, move together</sub>

&nbsp;&nbsp;`14` **[Versioning and Adoption](Versioning-and-Adoption)**<br>
&nbsp;&nbsp;<sub>Pin a release; installing is not following</sub>

&nbsp;&nbsp;`15` **[The Catalog](The-Catalog)**<br>
&nbsp;&nbsp;<sub>How the protocol itself is organized</sub>

&nbsp;&nbsp;`16` **[Open Questions](Open-Questions)**<br>
&nbsp;&nbsp;<sub>What is still undecided, and how to contribute</sub>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

</td>
</tr>
</table>
</div>

<div align="center">

**Know what you came for?**

<a href="Single-Entry-Through-the-Owner"><img alt="Designing a system" src="https://img.shields.io/badge/Designing%20a%20system-8957e5?style=flat-square"></a>
<a href="Cards"><img alt="Writing a Skill" src="https://img.shields.io/badge/Writing%20a%20Skill-1f6feb?style=flat-square"></a>
<a href="Callbacks"><img alt="Callbacks" src="https://img.shields.io/badge/Callbacks-1f6feb?style=flat-square"></a>
<a href="Versioning-and-Adoption"><img alt="Adopting it" src="https://img.shields.io/badge/Adopting%20it-2da44e?style=flat-square"></a>
<a href="Card-Templates"><img alt="Templates" src="https://img.shields.io/badge/Templates-6e7681?style=flat-square"></a>
<a href="Glossary"><img alt="Glossary" src="https://img.shields.io/badge/Glossary-6e7681?style=flat-square"></a>
<a href="Open-Questions"><img alt="Contributing" src="https://img.shields.io/badge/Contributing-6e7681?style=flat-square"></a>

</div>

---

## Why the owner is the center of the system

Every rule in this protocol follows from one idea: **a caller never reaches into a branch it
does not own.** It asks the branch owner, and the owner decides how the work travels down.

| Because work goes through the owner | It follows that |
|-------------------------------------|-----------------|
| A caller needs one address per branch | [Single entry through the owner](Single-Entry-Through-the-Owner): no special path per Skill |
| Only the owner side knows a Skill's input | [Cards](Cards): the immediate parent fills the card, nobody else invents its shape |
| The Skill is not the one choosing work | [Skill does only its job](Skill-Does-Only-Its-Job): selection stays with the caller |
| The caller may stop and forget | [Callbacks](Callbacks): the continuation is written down, not remembered |
| Owners are busy with other work | [Queues](Queues): cards wait their turn instead of blocking the caller |
| A Skill may need another branch | [Nested delegation](Nested-Delegation): it asks that branch's owner, same rules |

<div align="center">
<table>
<tr>
<td valign="top" width="50%">

<br>

**If it is not on the card, the next agent does not have it.**

Agents lose context: sessions end, windows overflow, models change. Whatever the next
participant needs to continue has to travel with the card or the callback ticket, not live
in someone's memory of the conversation.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

</td>
<td valign="top" width="50%">

<br>

**Help the next assistant do its work.**

The [guiding principle](Help-the-Next-Assistant): know what the next participant expects,
and keep the useful facts you meet along the way, with their sources and honest gaps. It
improves the handoff without turning your task into someone else's research.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

</td>
</tr>
</table>
</div>

---

## How to walk this wiki

- **The main line.** Sixteen numbered stops. Each one ends with
  `← previous · Step N of 16 · Next → next`. The sidebar shows the whole route on every page.
- **Detours.** Some stops offer a side page for a closer look. A detour always ends with the
  way back to the stop you left and where the route continues, so you never lose the line.
- **Shortcuts.** Came for one thing? Use the buttons above, then rejoin the route at the
  next stop.

---

## Keeping this wiki honest

> [!IMPORTANT]
> The repository is the source of truth. This wiki explains it in walking order and links to
> it. If a page and the repository disagree, the repository wins: fix the page.

The patterns are `0.x` drafts and can change between minor versions until `1.0`. Links here
point to `main` for discovery; consumers pin an exact release (see
[Versioning and Adoption](Versioning-and-Adoption)).

---

### Page metadata

| Field | Value |
|-------|-------|
| **Walks you past** | [README](https://github.com/ufleming/cadence-patterns/blob/main/README.md) |
| **Protocol version** | [0.1.0](https://github.com/ufleming/cadence-patterns/releases/tag/v0.1.0), plus unreleased changes on `main` |
| **Last reviewed** | 2026-11-18 |
