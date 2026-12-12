---
okf_version: "0.1"
type: practice-area
title: Section Briefs
description: Field-truth studies of page sections — the authorable page regions keyed to page role (hero, feature band, product grid, FAQ) that commerce themes and CMSs call sections or blocks. The third layer beside components/ and patterns/: a section is built from components, owns no behaviour beyond layout, and carries a contract of regions, allowed fillers, layout options, responsive behaviour, content model and landmark structure. Upstream of an engagement's section library and the practice's POV on composition tiers (36).
tags: [index, sections]
timestamp: 2026-12-06
---

# Section Briefs

A catalogue of **section** briefs. Where `components/` studies individual things and `patterns/` studies goal-keyed resolutions of a user task, this layer studies the **page regions an author picks and fills** — the hero, the feature band, the product grid, the FAQ. Commercial libraries call these blocks; Shopify, AEM Edge Delivery and the headless CMSs each have their own word. We call the tier **section**, and record each vendor's term as an alias.

The layer was opened on the owner's decision of 2026-12-06 (issue #10), when the blocks-and-tiers run showed that sections are keyed to page role rather than goal, and carry a contract the pattern spine has no keys for.

---

## How this layer works

**Relationship to the other layers.** A section composes components by catalogue slug and never re-derives them. It owns **no behaviour beyond layout** — a section that needs slide-advance contains a Carousel, which belongs in `components/` (see `components/carousel.md`). Where a pattern is realised as a section, the pattern's `realised-by` names the section and the section's `relations.realises` names the pattern. The tier definitions, the borderline placements, the base catalogue and the reasoning for a separate layer are in 36-composition-tiers-and-sections.

**Brief shape.** Sections follow `_schema.md`: placement, regions with an allow-list of fillers and min/max counts, a layout-option enum, responsive behaviour and reading order per option, section-level settings, a content-model mapping with an author-editable versus system-fixed line, the landmark and heading clause, presets kept outside the compatibility surface, a stated nesting depth, and verification hooks.

**Research workflow.** The dual-agent flow, with the run at `_research/_inbound/YYYY-MM-DD-section-<slug>/`. Read section markup, not just family names.

**Promotion.** When a section lands: add it below with a one-line hook and status; add cross-references from the component briefs its regions allow and from any pattern it realises.

---

## The catalogue

No section briefs are shipped yet. The base catalogue in 36 orders the families to brief, commerce-weighted:

- **First wave:** hero, feature/columns, media with text, product grid, product detail (a template, with the buy box as a section), facets, category links, CTA band, FAQ; header and footer as template regions.
- **Second wave:** carousel band, testimonial, contact, blog list, recommendations, promo and incentives.
- **SaaS-genre, on demand:** pricing, stats, logo wall, bento, team.

The first brief should be the **hero**: every witness ships it, and it has the most layout options, so it stress-tests the schema hardest. Several first-wave sections depend on component briefs, all now written (issue #67): Carousel (`components/carousel.md`, which the carousel band, recommendations and category-links sections contain), Button group (`components/button-group.md`), and the buy box's Rating, Price and swatch / variant picker (`components/rating.md`, `components/price.md`, `components/swatch-picker.md`).
