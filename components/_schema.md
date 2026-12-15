---
okf_version: "0.1"
type: schema
title: Component Brief §15 Schema
description: The locked shape for the agent-consumable schema embedded as section 15 of every component brief. Formalised after the first six briefs (Button, Text Field, Textarea, Divider, Icon, Select) once the free-form shape had stabilised through real use. Keys and ordering are locked; values stay free-form prose. The practice's opinionated default `.ai.json` projection of a component brief.
tags: [components, schema]
schema-version: 1.1.5
timestamp: 2026-12-15
---

# Component Brief §15 Schema

Every component brief ends with a §15 *agent-consumable schema* — a fenced YAML block that is the structured projection of the brief's prose (§§1–13). For the first six briefs that block was free-form, so the shape could stabilise through real use (the catalogue's stated plan; see `index.md`). It has now stabilised, and this file locks it.

**What "locked" means here:** the **top-level keys, their ordering, and the ALWAYS/SCALES rule** are fixed; **values stay free-form prose**. The schema is not strictly typed — a key's value can be a string, a list, a map, or nested prose, whichever carries the meaning. The discipline is structural consistency, not a rigid type system. (This is the "keys locked, values prose" decision, ADR-0001; a future tightening to typed values is possible but deliberately deferred until the catalogue is larger.)

Because values are free-form, a **downstream implementation may reconcile a brief's recommended vocabulary without touching the locked keys** — the keys are the contract, the vocabulary is a value. This is the brief-upstream / engagement-data-downstream relationship (see 30) at the schema level: the brief records the field's terms; an implementation may settle on its own, and the reconciliation is recorded where it is authoritative — in the implementation. The worked example is Button: its `intent` / `appearance` vocabulary is reconciled by the Prism3 engine (`filled/outline/text` + `primary/neutral/destructive/accent`), noted in `button` §3 and specified in `Prism3/docs/20-interactive-color-system`. The `§15` keys are unchanged; only the values differ downstream (ADR-0002).

**Schema version: 1.1.5.** The schema carries one version, in this file's `schema-version` field; briefs do not declare it. The bump rule is one test: **a change that makes an existing conforming brief non-conforming, or removes a name a consumer may read, is MAJOR; a change that adds or rearranges without doing either is MINOR; and a clarification that changes no shape is a PATCH if it states a rule a consumer relies on, otherwise no bump** (ADR-0004; ADR-0002; DSDS bumps nothing for docs-only edits, `_source-text/ext-onori-dsds.txt`). Applied to each kind of shape change (ADR-0004): **removing or renaming a key is MAJOR, and adding a SCALES key is MINOR. Adding a key as ALWAYS, or promoting one from SCALES to ALWAYS, is MAJOR, because a brief that omitted it stops conforming; demoting a key from ALWAYS to SCALES is MINOR, because every brief that carried it still conforms. Reordering existing keys is MINOR: no name goes, and consumers read keys by name, not position (ADR-0003). Conformance is judged on which keys a brief carries and how it names them; key order is an authoring rule (ADR-0001), so a brief in the earlier order stays conforming and is reordered when next revised. A named sub-field this file lists under a key (`slots.allowed`, `min` / `max`, `accessibility.wcag-criteria`) counts as a name: adding one is MINOR, removing or renaming one is MAJOR.** What a key or sub-field holds stays prose and moves no version (ADR-0001). This paragraph is the one full statement of the classification; `decisions/index.md` and 03-component-library restate the test and point here, and `patterns/_schema.md` and `sections/_schema.md` apply it to their own keys (ADR-0005). Every change to the shape lands with an architectural decision record in the same PR, and that PR raises the version here, so consumers "see exactly what's changed and opt in when ready" (Curtis, *Component Contracts and Schemas*, Jul 2026, `_source-text/ext-curtis-contracts-and-schemas.txt`). The records and the reasoning behind each bump to date are in the vault-level `decisions/` log, which the pattern and section schemas share; each record names the schema it changes (See `decisions/index.md`). The version describes the schema, not any one brief: a brief adopts new keys when it is next revised, so a brief written before a MINOR bump still conforms to the shape it was written against.

**A MAJOR migrates the vault in one PR, and the MCP server serves the version.** A MAJOR change lands in the same PR as every affected brief brought into conformance, so the vault is never half-migrated; its decision record lists the briefs the PR touched (ADR-0006), and the PR adds a vault-check rule for the new shape wherever it can be checked mechanically, or the record says why it cannot (ADR-0010). A MINOR is not retrofitted that way, because a brief that has not adopted it still conforms. The vault's planned MCP server returns this file's `schema-version` with every brief it serves, and the pattern and section schemas' versions with theirs, and serves the decision log as the changelog; version pinning is not yet decided (ADR-0007). These two rules, like the classification above, are stated here once, and the pattern and section schemas point here for them.

The §15 block stays **complete and self-contained in every brief** — this file defines the shared shape they all conform to; it does not replace the per-brief block. A reader (human or agent) gets the full schema from any single brief.

---

## Canonical key order

The keys mirror the prose spine, so the schema reads as a clean projection of it. **ALWAYS** keys appear in every brief; **SCALES** keys appear only when the component has something substantive to encode there (a non-interactive primitive has no `motion`; a flat control has no `anatomy`).

1. **`identity`** — ALWAYS. `id`, `name`, `aliases` (list), `category`, `status`. (≈ §10 naming + frontmatter status.)
2. **`description`** — ALWAYS. One-paragraph "what it is / what it isn't / the boundaries it holds." (≈ §1 framing.)
3. **`anatomy`** — SCALES. Structural/geometric model where it carries weight (e.g. Icon's grid/stroke/optical metrics). (≈ §2.)
4. **`api`** — ALWAYS. The prop surface. May open with `inherits:` (the substrate it stands on — see below), `delivery`/`data-model`, then `props:` (each: `name`, `type`, `default`, `required`, `deprecated?`, `description`). (≈ §3.)
5. **`slots`** — SCALES. Added December 2026 for composed components (See 36-composition-tiers-and-sections). One entry per named slot: `name`; `allowed` (an allow-list of catalogue ids — the slot's permitted fillers, failing closed); `min` / `max` (the count — repeating-item slots default to `min: 1`); `repeat` (whether it holds repeating items); and a `default-content` note. **Default content is an example, not part of the contract** — no consumer may depend on it (Curtis, *Component Examples as Data*, May 2026, `_source-text/ext-curtis-component-examples-as-data.txt`). Record the Figma projection where it differs: since slots went GA on 10 Jun 2026, Figma carries preferred instances and min/max layer counts natively, but they warn rather than block, so the contract stays the source of truth (`_source-text/ext-figma-slots-ga-changelog.txt`). Omit for components with no slot that accepts other catalogue components; a plain text or icon content prop is `api`, not a slot. (≈ §2 + §3.)
6. **`subcomponents`** — SCALES. The named parts a composed component ships as their own exports or documented children (`Card.Header`, `Tabs.Tab`, a date picker's field and calendar), each marked **configuration** (set through the parent's props) or **composable** (placed by the consumer), with the constraints the parent imposes on them — quantities, pairings, ordering. Name the subcomponent; if it is briefed in its own right, reference its slug rather than re-deriving it. (≈ §2.)
7. **`states`** — ALWAYS. `runtime:` (list); may carry `inherits:` and a component-specific list; `[]` for non-interactive primitives. (≈ §4.)
8. **`variants`** — ALWAYS. `size` plus the component's intentional axes. (≈ §4.)
9. **`accessibility`** — ALWAYS. `wcag-criteria` (list), `aria-attributes`, `keyboard-model`, `focus-behavior`; may carry `inherits:`. (≈ §6.)
10. **`content`** — ALWAYS. `label-pattern`, `error-pattern`, `empty-pattern`, plus component-specific patterns. (≈ §7.)
11. **`motion`** — SCALES. `enter`/`exit`, `reduce-motion`, platform notes. Omit for static primitives. (≈ §8.)
12. **`i18n`** — SCALES. `rtl`, locale concerns; may carry `inherits:`. (≈ §9.)
13. **`implementation`** — SCALES. Delivery, framework gotchas, the headless-vs-opinionated substrate. (≈ §11.)
14. **`composition`** — ALWAYS. `composes-with`, `alternative-to`, `supersedes`, `superseded-by` (each a list, or `null`). (≈ §12.)
15. **`notes`** — ALWAYS. `contested:` (list — the live decisions); optional `unverified:` (claims lacking `_source-text/` backing), `evolution`, `trap`, `emerging`, `inherited`. (≈ §13.)

---

## Two locked conventions

- **`inherits:`** — a first-class field on `api`, `states`, `accessibility`, and `i18n`. When a component stands on a shared substrate (the form family on `text-field`), it **names the substrate and does not re-derive it**. The schema records the *delta*, not a copy. This emerged in Textarea and Select and is load-bearing for the form category; it is now part of the locked shape. Example: `api: { inherits: text-field, props: [ ...only the new props... ] }`.
- **`notes.unverified:`** — the standing home for claims surfaced in research but lacking `_source-text/` backing (external-pass version numbers, vendor-roadmap claims, performance figures). Flagging is mandatory; a brief never silently launders an unverified claim into an asserted default.

---

## Conformance

All six launch briefs conform to this shape (retrofitted at formalisation). New briefs adopt it from the start. When a genuinely new key proves necessary across multiple components, add it here first (with an ALWAYS/SCALES designation and a spine mapping), then use it — the schema is itself versioned discipline, not an ad-hoc accretion. **`slots` and `subcomponents` were added this way in December 2026** (ADR-0003, the 1.1.0 bump), both SCALES, from the blocks-and-tiers promotion: the composed tier (button group, card, date picker, carousel, tabs, avatar group) needed a place to state a slot's allowed fillers and count, which `api` and `composition` could not hold without prose. Existing briefs are not retrofitted in one pass; a brief adopts the keys when it is next revised, and new composed-component briefs carry them from the start. The tier definitions and the slot clause's grounding are in 36-composition-tiers-and-sections. Curtis's *Subcomponents* (2022) is the field source for the configuration-versus-composable split, read from snippets only and so unverified.

A note on strictness: should the catalogue later need machine-validation, this file is where a typed schema (enums, required flags, controlled vocabularies) would be specified. That tightening is deferred deliberately — the current value is a consistent, readable shape across the catalogue, not a validator.
