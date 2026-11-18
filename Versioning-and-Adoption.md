Pattern 10. Depend on a pinned release, and remember that installing is not following.

---

## The rule

**A consumer selects a version, loads the relevant rules, and checks whether actual behavior
follows them.**

- Publish a versioned artifact of concepts, patterns and templates.
- Consumers **pin a reviewed version** and define when the relevant instructions load and when
  required capabilities are checked.
- Link to the released patterns instead of copying them.

## The problem it solves

Copied descriptions drift. And installing a dependency alone does not make an agent load it or
follow it.

## Four things that are easy to mix up

| Stage | What it means | What it does **not** prove |
|-------|---------------|----------------------------|
| **Artifact available** | The package exists and can be installed | That any agent reads it |
| **Instructions loaded** | The consumer's agents load the relevant rules at defined points | That they behave accordingly |
| **Behavior observed** | Actual runs follow the rules | That the whole project has adopted it |
| **Adopted** | The consumer has decided and applied the version | - |

A package build does not activate agents or verify a runtime.

## Public protocol, private extensions

Consumer-specific operating guides extend the protocol in their own controlled distribution. They
must not silently change public meanings, and restricted content never goes into the public
artifact.

## How a release is made

```sh
npm test            # validate the documents
npm pack --dry-run  # inspect what goes in
npm pack            # build the archive
```

- `package.json` is private, so nothing is published to the npm registry by accident. `npm pack`
  still produces an installable archive.
- The release owner reviews the exact revision, checks the archive contents and records its
  SHA-256 digest. A GitHub Release distributes the archive with its notes.
- Preparing the artifact, publishing the release and adopting it in a consumer are three separate steps.

> [!WARNING]
> Until `1.0`, minor versions may break compatibility. Pin an exact reviewed release, such as
> [v0.1.0](https://github.com/ufleming/cadence-patterns/releases/tag/v0.1.0). Links to `main`
> (including the ones in this wiki) are for discovery, not version pins.

---

← [Clean Descriptions](Clean-Descriptions) · **Step 14 of 16** · Next → **[The Catalog](The-Catalog)**

---

### Page metadata

| Field | Value |
|-------|-------|
| **Walks you past** | [patterns/10-versioned-protocol.md](https://github.com/ufleming/cadence-patterns/blob/main/patterns/10-versioned-protocol.md) · [docs/releases.md](https://github.com/ufleming/cadence-patterns/blob/main/docs/releases.md) · [manifest.json](https://github.com/ufleming/cadence-patterns/blob/main/manifest.json) |
| **Discuss** | [Versioned protocol artifact](https://github.com/ufleming/cadence-patterns/issues/26) |
| **Status** | draft |
| **Last reviewed** | 2026-11-18 |
