---
okf_version: "0.1"
type: schema
title: Section Brief Schema
description: The shape for a section brief — the sections-layer counterpart to the component catalogue's locked §15 schema and the patterns layer's flexible spine. A section is a page region keyed to page role, authorable from a CMS or theme editor's "add section" picker, built from composed and atomic components, owning no behaviour beyond layout. Its contract is placement, regions with an allow-list of fillers and min/max counts, a layout-option enum, responsive behaviour and reading order per option, section-level settings, a content-model mapping with an author-editable versus system-fixed line, a landmark and heading clause, presets recorded outside the compatibility surface, a stated nesting depth, and verification hooks. Keys locked, values prose, with the checkable clauses leaning structured. Grounded in both passes of the 2026-11-18 blocks-and-tiers run and in 36-composition-tiers-and-sections.
tags: [sections, schema]
schema-version: 1.0.0
timestamp: 2026-12-13
---

# Section Brief Schema

The component catalogue (`components/`) studies *things* with props; the patterns layer (`patterns/`) studies goal-keyed *resolutions* of a user task. A **section** is neither. It is a page region keyed to **page role** — a hero, a feature band, a product grid, an FAQ — that an author picks from a CMS or theme editor and fills with components. It has no props of its own in the component sense and no user goal in the pattern sense. What it has is a **contract**: which regions it holds, what may fill each one and how many, which layout options it permits, how it reflows, what the author edits versus what the system fixes, and what it contributes to the page's landmark structure. This file locks that contract's shape, the way `components/_schema.md` locked the §15 block.

The owner decided the layer on 2026-12-06 (issue #10): a third layer beside `components/` and `patterns/`, the tier named **section**, with **block** as a per-vendor alias. The reasoning, the tier definitions and the base catalogue live in 36-composition-tiers-and-sections; this file is the shape a section brief conforms to.

**What "locked" means here** is what it means for components: the **top-level keys, their order and the ALWAYS/SCALES rule** are fixed, and values stay free-form prose — **except the checkable clauses** (`regions`, `layout_options`, `placement`, `nesting`), which lean structured, the way `decision_rules` and `requires` do in a pattern. Curtis's test is the reason: "A description informs. A contract arbitrates" (Curtis, *Component Contracts and Schemas*, Jul 2026, `_source-text/ext-curtis-contracts-and-schemas.txt`). "Region `actions` accepts 0–2 of {button, link}" can be linted; "the hero should feel premium" cannot, and does not belong in the contract.

---

## The section-vs-component and section-vs-pattern boundaries

A section is reached for when a page region recurs across pages or engagements, an author needs to place and fill it, and its variation is arrangement rather than behaviour.

- **Against a composed component: behaviour.** A section owns **no behaviour beyond layout**. If it needs slide-advance, disclosure, tabs or selection, a composed component is missing and the section contains it — a carousel band contains a Carousel; an FAQ section contains an Accordion. A unit that owns behaviour belongs in `components/`.
- **Against a pattern: goal versus page role.** A pattern resolves a user task and may be realised at any scale; a section is a region keyed to the page. When a pattern is realised as a section (a newsletter-signup pattern realised by an email-capture section), the pattern names the section in its `realised-by` key (See `patterns/_schema.md`) and the section names the pattern in `relations.realises`. Neither re-derives the other.
- **Against a template: one region versus the page.** A template orders page-region slots and fixes the page's landmark skeleton. Templates have no schema file yet; until one is needed they are briefed in prose against the thin contract in 36-composition-tiers-and-sections.
- **The authoring test.** A section would appear as an entry in a CMS or theme editor's "add section" picker. If no author would ever pick it, it is probably a layout primitive (`stack`, `grid`, `box`) or a composed component.

**The band and the block.** A section is contracted as one unit but has two named parts, borrowed from AEM Edge Delivery Services: the **band** (the full-bleed page stripe that owns surface, vertical rhythm and the landmark decision) and the **composition** inside it. Settings that belong to the band are marked as such, because the landmark rule attaches to the band, not to the fillers.

---

## Canonical key order

A section brief carries prose sections followed by an agent-consumable YAML block whose keys follow this order. **ALWAYS** keys appear in every brief; **SCALES** keys appear only when the section has something substantive to encode.

1. **`identity`** — ALWAYS. `id`, `name`, `aliases` (list — **every vendor term mapped explicitly**: Shopify section name, EDS block name, WordPress pattern or block, AEM component, Tailwind or shadcn family; "block" never appears unqualified), `family` (hero, feature, social proof, listing, … — the families in 36), `surface` (`marketing` | `commerce` | `app`), `status`.
2. **`description`** — ALWAYS. One paragraph: the page role the section serves, what it is not, and the boundary it holds (with the composed components it contains, and any pattern it realises).
3. **`placement`** — ALWAYS. Where the section may sit and how often: allowed templates or page types (Shopify `enabled_on` / `disabled_on`, WordPress Template Types, SFCC page types), allowed page-region slots or groups (main, header group, footer group, aside), `per-page-limit` (Shopify `limit`), and ordering constraints if any ("must precede the product grid").
4. **`regions`** — ALWAYS. The heart of the contract. A list; each region carries:
   - `name` — from one vocabulary across the catalogue: `eyebrow`, `headline`, `body`, `media`, `actions`, `proof`, `items`, `aside`, plus family-specific names where none fits;
   - `required` — true or false;
   - `allowed` — an **allow-list** (`anyOf`) of catalogue ids, by slug. Prefer an allow-list over a deny-list: it fails closed;
   - `min` / `max` — the count. Item regions default to `min: 1`;
   - `repeat` — whether the region is a repeating-items region;
   - `static` — whether the system places the filler and the author cannot remove it (Shopify static blocks).

   Default content is **not** part of a region's contract; it is an example (see `presets`).
5. **`layout_options`** — ALWAYS. A **typed enum per option** on this one contract — never a separate section per arrangement. Each option names its allowed values and which regions it arranges and how (arrangement, media side, media kind, content alignment, column count, action count), plus the **forbidden combinations**. **The rule for when an option is not enough:** if a variant adds or removes a region, changes a filler type or changes the CMS fields, it is a separate section; if only arrangement, alignment, count or surface change, it is an option. If authors keep picking the wrong option because there are too many, split the section whatever the rule says.
6. **`responsive`** — ALWAYS. **Per layout option**, against the brand's breakpoints (See 35-layout-grid-and-breakpoints): what each option collapses to (split → stacked), which regions may hide, and the **reading order of regions when stacked**. Reading order is a contract clause because CSS can reorder the visual sequence while the DOM keeps the old one; the DOM order is the stacked reading order, and an option whose visual order departs from it says so and justifies it. No platform schema declares this; the section contract does.
7. **`settings`** — ALWAYS. Section-level, author-facing settings that are not layout options: **surface** (light / dark / two-tone colour scheme — owned by the band; fillers inherit it through token mode, never through props), width (contained / full-bleed), vertical spacing step (a spacing token name, not a value), and any background media. Mark each setting `band` or `composition`.
8. **`content_model`** — ALWAYS. The mapping from each region and setting to the CMS field it binds to — field name, type, required, validation — and the **author-editable versus system-fixed line** for every field. This is what generates the authoring form in AEM (dialog versus policy), EDS and the Universal Editor, WordPress (synced-pattern overrides), Shopify (settings versus static blocks) and the headless CMSs. A brief that captures only layout is not portable to a CMS (See 10-cms-and-platform-integration).
9. **`accessibility`** — ALWAYS. The **landmark and heading clause**: whether the band renders a named region (`<section>` with `aria-labelledby` pointing at the headline region) or a generic container; where the accessible name comes from; the heading level the headline takes, expressed **relative to the section's position in the template**; the rendered tag (Shopify's `tag` is the precedent); and the rule that fillers are generic containers inside the one landmark — twelve benefit cards make one landmark, not twelve (See `components/section.md`). Also any cross-filler orchestration the section owns, which should be rare: most accessibility is inherited from the fillers.
10. **`presets`** — SCALES (expected on most). Named, curated starting configurations — a set of option values plus default fillers — that appear in the author's picker: Shopify presets, WordPress not-synced patterns, a code kit's numbered variants (`hero-07` is a preset of the hero contract, not a contract of its own). **Presets are recorded here and kept out of the compatibility surface**: no consumer may depend on one, and adding, changing or removing a preset is not a breaking change. Options are what the contract permits; presets are what the author picks.
11. **`nesting`** — ALWAYS. The maximum depth, stated: the practice default is **section → composed → atomic**, and **a section never contains another section**. Platforms diverge widely (Shopify theme blocks to 8 levels; EDS "blocks should never be nested"; WordPress and Storyblok unbounded), so the contract says its own number.
12. **`i18n`** — SCALES. Text-expansion budgets per region where the layout is tight, RTL mirroring per layout option (which options mirror, which do not), and locale-dependent region visibility. No platform schema carries these (See 13-internationalization-and-rtl).
13. **`personalisation`** — SCALES. Regions that are personalisable or experiment-targeted, and what may vary in them. Absent from every platform schema; present here when the engagement's CMS does it (See 26-adaptive-interfaces-foundations).
14. **`verification`** — ALWAYS. The hooks that make the contract arbitrate rather than describe: filler allow-list validation per region, `min`/`max` counts, forbidden option combinations, landmark count on a rendered page, heading-level sequence across a template, contrast of fillers against each surface setting, stacked reading order equals DOM order. Each hook names where it runs (CI on code, a CMS validation rule, a Figma lint). **A portable contract is stricter than its weakest carrier**: Figma slot limits and preferred instances warn but do not block, and EDS enforces nothing, so the lint is part of the contract.
15. **`projections`** — SCALES (expected on most). How the contract maps to each carrier and what each loses: Figma (slots with preferred instances and min/max — guidance, not enforcement), the CMS schema (regions, fillers, counts, presets — no responsive behaviour), code (a registry block carries none of it natively; the contract rides in its metadata). Record the losses, not just the mappings.
16. **`relations`** — ALWAYS. `composes` (the catalogue ids the section's regions allow — derived from `regions`, listed for retrieval), `realises` (patterns it realises), `alternative-to` (sibling sections), `hosted-by` (template slots), and the **boundary** this section holds.
17. **`notes`** — ALWAYS. `contested` (live decisions), `unverified` (claims without `_source-text/` backing — the same discipline as the catalogue), `empty-cells` (the option combinations the field never ships, which often carry more than the ones it does).

---

## The recommended prose spine

Section briefs are prose-led, like every brief. The prose sections mirror the keys, and a SCALES section is omitted rather than written empty:

1. **Frontmatter** — OKF YAML: `okf_version`, `type: section-brief`, `title`, `description`, `tags`, `family`, `surface`, `status`, `timestamp`.
2. **`# Title` H1 and a blockquote framing** — the page role, the boundary, what the section is not.
3. **Page role and context** — what the region does on a page, when it applies and when it doesn't, why the field varies.
4. **Regions and fillers** — the regions, their allow-lists and counts, typed references into `components/` (record the delta, never re-derive a component).
5. **Layout options** — the option enum and its forbidden combinations, and the options the field ships but we decline, with why.
6. **Responsive behaviour and reading order** — per option.
7. **Content model and authoring** — the field mapping and the editable-versus-fixed line, per target CMS where they differ.
8. **Landmarks, headings and accessibility** — the clause, plus any orchestration.
9. **Presets** — SCALES. The curated starting points.
10. **Anti-patterns** — ALWAYS. The recurring traps (the twelve-landmark band, the option that should have been a section, the section that grew behaviour).
11. **Reference instantiations** — SCALES. Which platforms ship this family and under what name — the "go look at this live" pointers.
12. **Sources cited** — ALWAYS, with version dates.
13. **Agent-consumable schema** — ALWAYS. The YAML block in the key order above.

---

## Conventions carried over

- **Composition over re-derivation.** A section names the components that fill its regions by catalogue slug and records only the delta; the component's anatomy, states and accessibility live in `components/<slug>.md`. Ids in `allowed` must be real slugs, or a `scope:` stub if the brief does not exist yet.
- **`notes.unverified`.** Claims without `_source-text/` backing are flagged, never laundered into a default. Vendor counts behind a login are the standing example.
- **Voice and cross-references.** Prose-led, opinionated, first-person plural; inline `(See NN-…)` references, no wikilinks — the vault convention.
- **Research workflow.** The same dual-agent flow as the catalogue and the patterns layer, with the run folder at `_research/_inbound/YYYY-MM-DD-section-<slug>/`. A section brief is the place to read markup, not names: the per-family axes and their empty cells are the evidence that justifies an option enum.
- **Promotion.** When a section brief lands, add it to `sections/index.md` and add cross-references from the component briefs its regions allow and from any pattern it realises.

---

## Conformance

No section briefs exist yet; this schema lands ahead of them, from the contract both passes of the 2026-11-18 run derived from the platforms (`_research/_inbound/2026-11-18-blocks-and-tiers/`). The first brief — a hero, the family every witness ships and the one with the most layout options — is the worked example that will exercise this shape and, where it must, refine it before it hardens. As with the catalogue, a new key proves itself across more than one section before it is added here.

**Schema version: 1.0.0.** The schema carries one version, in this file's `schema-version` field; section briefs do not declare it. 1.0.0 is the baseline, the shape as it has stood since the layer opened, first versioned on 2026-12-13 (ADR-0009). The version moves by the component schema's bump rule, one test: a change that makes an existing conforming brief non-conforming, or removes a name a consumer may read, is MAJOR; a change that adds or rearranges without doing either is MINOR; and a clarification that changes no shape is a PATCH if it states a rule a consumer relies on, otherwise no bump. `components/_schema.md`, *Schema version*, applies the test to each kind of shape change and states the rules for migrating a MAJOR and for serving the version, and is the one place they live; here the test reads on the canonical keys, the sub-fields this file names under them, and their ALWAYS/SCALES designations. Every change to this shape lands with a record carrying `schema: sections` in the shared `decisions/` log, in the same PR that raises the version here (See `decisions/index.md`). The first brief's refinements are versioned changes like any other.
