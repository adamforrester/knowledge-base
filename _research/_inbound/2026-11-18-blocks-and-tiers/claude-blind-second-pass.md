# Blind second pass — blocks and tiers

Run 2026-12-06 by an independent Claude agent that did not see the first pass (`claude.md`) or any issue summarizing it. Same brief, verbatim (`prompt.md`). Raw output, unedited after the run.

---

**Provenance note.** The only repo file read was `_research/_inbound/2026-11-18-blocks-and-tiers/prompt.md`. The prompt names no context files, so none were read. Everything below comes from the open web, accessed 2026-12-06. "Unverified" means I could not reach a primary source for the claim, and nothing has been filled in by inference. A few facts come from search-engine snippets of a primary page I could not fetch directly; those are marked "(snippet)".

---

## 0. Headline positions

1. **The five-tier model is right about contracts and wrong if published as a catalog taxonomy.** None of the ten major systems checked shows a navigation split between "atomic" and "composed" components. Button group, card, date picker and carousel sit flat beside button wherever they ship. The tier 1/tier 2 line is real, but it is a *contract* line (does the unit declare slots and allowed fillers?), not a *catalog* line. Keep it in the schema. Don't show it in the IA.
2. **"Pattern" means two incompatible things in the field, and tier 3 picks one of them.** Product systems (GOV.UK, Carbon, Cloudscape, Primer) use "pattern" for a task-level solution: guidance, sequence, copy. CMS and page-builder tools (WordPress block patterns, Contentful Studio patterns) use it for a *saved composition of blocks*, which is the engine's tier 4 or a preset of it. The engine's tier 3 matches the product-system meaning. Write that sense into the definition and expect CMS-native people to misread it.
3. **"Block" is the most overloaded word in the space, so it is the wrong name for tier 4.** A Shopify block is a unit *inside* a section. A WordPress block is any unit, down to a paragraph. A shadcn `registry:block` is any multi-file composition, up to a full dashboard page. An AEM Edge Delivery block is a section-scale component. Call tier 4 **section**, with "block" as a documented alias, and map each vendor's term explicitly.
4. **Shopify's section ⊃ block model is the closest shipped analogue to tier 4 ⊃ tiers 1–2.** It is also the most fully specified section contract in the field: regions, allowed fillers, limits, presets, placement rules. Use it as the reference implementation for the section contract, not WordPress or AEM.
5. **Layout variation: a setting when the regions are the same, a separate section when the regions or content model differ.** Every vendor that expresses variation as a setting (Shopify `select`/`radio`, EDS parenthesised options, WordPress block styles) does it for arrangement-only change. Every vendor that ships a separate unit does it when the content model changes (Carbon for IBM.com's Lead space vs Lead space search, WordPress's advice to make a new block when editing logic differs).
6. **Marketing blocks belong in the system as a governed tier-4 catalog, separate from the product component library, and built only from tier 1–2 parts.** That matches Frost's "recipes" layer and Carbon for IBM.com's separate system. Don't put them in the core component library, and don't leave them as page-builder presets with no contract.

---

## 1. Figma's 2025 argument for blocks

### 1.1 The "blocks as the AI unit" claim

- **The exact quoted phrase ("larger, reusable blocks like headers, cards, or carousels") could not be verified.** Exact-phrase searches return nothing. Figma's *2025 AI report* page (figma.com/reports/ai-2025/) is a survey of 2,500 builders across seven countries. Its visible text has no passage on blocks. Figma's reports index lists a separate eBook, *How design systems power AI workflows* (figma.com/reports/design-systems-power-the-pace/). Its landing page says only that "the clearer and more complete a design system is, the more likely AI is to produce on-brand results". The eBook itself is gated and was not read. **Unverified: whether the quoted sentence is in that eBook, and its date.**
- **The same argument *is* verifiable in Figma's Help Center**, in the AI workflows collection article on preparing a design system for the Figma agent (help.figma.com/hc/en-us/articles/38978644498199, no date on page). It says "AI tools work best when they can reference complete, higher-order compositions". It names "reusable blocks like cards, headers, feature rows, and carousels". It says atomic components are "difficult for AI to compose into coherent layouts on their own", and it advises "Design sections so they can be combined with other sections in your system." Note the shift: the Help Center wording is *feature rows*, not the brief's wording, and it uses "blocks" and "sections" interchangeably.
- Related Figma framing, with no block-specific claims: *Design systems and AI: Why MCP servers are the unlock* (Ana Boyer, 2025-08-06, figma.com/blog/design-systems-ai-mcp/), and *5 shifts redefining design systems in the AI era* (Emma Webster, 2025-11-19, figma.com/blog/5-shifts-redefining-design-systems-in-the-ai-era/). The second is about patterns and components but has no tiering.

**What the Figma argument does and doesn't establish.** It is a claim about *generation reliability*: an agent composes better from pre-composed units. It is not a claim about where tier lines fall. Its examples mix tiers. Card and carousel are tier 2 in most product systems (§6). Header is tier 4, or a section group in Shopify terms. "Feature row" is tier 4. Read it as "ship tiers 2 and 4 with contracts, not only tier 1". Don't read it as "card is a block".

### 1.2 Figma native slots (2025–2026)

- **Timeline.** Open beta was announced on the Figma Forum on 2026-03-05 (forum.figma.com/product-updates-3/slots-is-rolling-out-in-open-beta-51584). The beta post names "Components with repeating elements, like task lists or tabs" as fits. The Plugin API changelog for 2026-06-10 is titled "Slots GA" and says "With our GA launch of slots, we've introduced new capabilities alongside stability improvements" (developers.figma.com/docs/plugins/updates/2026/06/10/update/). A secondary source gives 2026-05-28 as GA. **The exact GA date is unverified; 2026-06-10 is the earliest primary-source GA reference I reached.** Secondary sources say slots were first announced at Schema 2025 (unverified primary).
- **What a slot property declares**, per the Help Center (help.figma.com/hc/en-us/articles/38231200344599): a name and description, **minimum and maximum layer counts**, **preferred instances** with an "Only allow preferred instances" option, and default behavior such as showing empty slots. **Layer-count limits are guidance only**: going over them warns but doesn't block. Slot position, auto-layout flow and constraints can be changed only on the main component. "Component properties cannot be applied to layers from inside a slot." Removing a slot property resets instances and drops the content that was added. Code Connect handoff is supported, and "MCP support is coming soon" (as of fetch).
- **What it changes for tier 2.** Before slots, a composed component in Figma was either a variant explosion or a "slot utility" convention. Nathan Curtis notes that minItems/maxItems/preferred-instances began as a convention and "Figma later launched similar behavior natively as SLOT props" (*Design System Conventions in Figma*, 2026-09-14, medium.com/@nathanacurtis/design-system-conventions-in-figma-e82b28d33423). The engine's "slots plus allowed fillers" contract for tier 2 now has a native Figma carrier. **The caveat that matters: Figma *recommends* fillers and does not *enforce* them.** Curtis records the stricter rule as an `anyOf` list in spec data because "Figma can't enforce" it (*Figma Slots for Repeating Items*, via feed; article page itself returned 403). So the contract has to stay the source of truth, and the Figma slot is a lossy projection of it.
- **Repeating items.** Curtis's conventions (*Implementing Slots in a Figma Library*, 2026-03-02, and *Figma Slots for Repeating Items*, read via his Medium RSS feed, medium.com/feed/@nathanacurtis):
  - Default content of three items ("Generally, three items seems the reasonable convention for most item sets").
  - `minItems: 1` for item slots ("Unlike generic slots which can be empty, slots for repeating items generally require one or more items").
  - Occasional `maxItems`, e.g. an avatar group capped at four.
  - The single item type set as the preferred instance.
  - Padding belongs to the parent ("A component should not control the inset of its slot").
  - Slots should not be visually styled.
  - His named "group and repeating items" family: Checkbox Group, Tabs, Radio Buttons, Breadcrumbs, Action List, Avatar Group.
  - Governing heuristic: "Make the common configurable, make the uncommon composable."

**Implication for tiering.** Slots blur the tier 1/2 line in Figma itself: any atomic component with a slot is technically "composed". That is one more reason the line belongs in the contract (does it declare a slot with allowed fillers?) and not in a folder.

---

## 2. Code-side block distributions

### 2.1 shadcn/ui blocks and the registry item model

- `registry-item.json` `type` values (ui.shadcn.com/docs/registry/registry-item-json):
  - `registry:block`: "Use for complex components with multiple files."
  - `registry:component`: "Use for simple components."
  - `registry:ui`: "UI components and single-file primitives."
  - `registry:page`: "page or file-based routes."
  - also `registry:base`, `lib`, `hook`, `file`, `style`, `theme`, `font`, `item`.
- Top-level fields: `name`, `title`, `description`, `type`, `author`, `dependencies`, `devDependencies`, `registryDependencies`, `files`, `cssVars`, `css`, `envVars`, `font`, `docs`, `categories`, `meta` (`tailwind` deprecated).
- For blocks, `name`, `description`, `type` and `files` are required (ui.shadcn.com/docs/registry/getting-started). Namespaced registries resolve `@acme/name` to a URL template.
- Official blocks page categories visible: Featured, Sidebar, Login, Signup, Dashboard (`dashboard-01`: sidebar, charts, data table). The full category list was truncated in fetch.

**Reading.** The shadcn tiering is about *file count and dependency shape*, not UI scale. `registry:block` covers a login form and a whole dashboard alike. There is no regions, allowed-fillers or layout-option field. The only composition signal is `registryDependencies`, which lists the components a block *uses*, not what it *permits*. It is a distribution format, not a section contract. A system can ship its tier-4 sections *through* a shadcn registry, but the section contract has to ride in `meta` or `docs`.

### 2.2 Tailwind Plus

- **Vendor state changed in 2026.** "Tailwind is joining Shopify" (tailwindcss.com/blog/tailwind-is-joining-shopify, 2026-09-09) says "we're closing sign ups for new customers" and "All existing customers will of course maintain their access to products like Tailwind Plus". As of 2026-12-06, every `/plus/ui-blocks/*` URL redirects to `/plus/login` (checked by direct request). **The catalog can no longer be inspected without a licence, so category counts are unverified.**
- The category structure below comes from a secondary catalog summary (tailkits.com/templates/tailwind-ui-components). The official URL slugs seen in search results corroborate it (e.g. `/plus/ui-blocks/ecommerce/components/category-previews`, `/plus/ui-blocks/ecommerce/page-examples/category-pages`).
  - **Marketing**
    - Page Sections: Hero, Feature, CTA, Bento Grid, Pricing, Header, Stats, Testimonial, Contact, Team, Logo Cloud, FAQ, Footer
    - Elements: Headers, Flyout Menus, Banners
    - Feedback: 404
    - Page Examples: Landing, Pricing, About
  - **Application UI**
    - Application Shells
    - Headings
    - Data Display
    - Lists
    - Forms
    - Feedback
    - Navigation
    - Overlays
    - Elements, including **Buttons, Button Groups**
    - Layout, including **Cards**
    - Page Examples
  - **Ecommerce**
    - Components: Product Overviews, Product Lists, Category Previews, Shopping Carts, Category Filters, Product Quickviews, Product Features, Store Navigation, Promo Sections, Checkout Forms, Reviews, Order Summaries, Order History, Incentives
    - Page Examples: Storefront, Product, Category, Cart, Checkout, Order Detail, Order History
  - Total "500+" (secondary).

**Reading.** Tailwind independently draws *three* tiers per surface: elements (tier 1–2), page sections (tier 4), page examples (tier 5). It names no pattern tier at all, and it files card and button group as Application UI *elements/layout*, not as sections. That is direct field support for the engine's split between tier 2 and tier 4.

### 2.3 Other libraries that name their own variants

- **shadcnblocks.com** (www.shadcnblocks.com/blocks, fetched 2026-12-06) lists more than 130 categories with counts. Examples: Hero 746, Feature 398, Gallery 148, Background Pattern 145, Blog 135, Pricing 98, Bento 59, Coverflow 59, CTA 57, Product Detail 53, Team 49, About 48, Application Shell 47, Contact 46, Footer 45, Product List 44, Logos 40, FAQ 38, Integration 35, Data Table 32, Dashboard 31, Product Card 28, Stats 26, Product Categories 25, Timeline 24, Navbar 21, Reviews 21, Sidebar 21, Shopping Cart 17, Login 8. Variants are opaque numbered IDs (`hero231`, `@shadcnblocks/hero245`).
- **Reading.** This is the purest counter-model. Every layout variant is a separate unit, with no layout setting and no shared contract. It shows what the market *ships* (hero and feature dominate by an order of magnitude). It is also the strongest argument *against* "variant = separate block" for a system: 746 heroes is a catalog, not a system.
- Flowbite Blocks returned 403 (unverified). Preline also has a public "Application UI blocks" section (preline.co/blocks/application-ui/, seen in search only).

---

## 3. Commerce theme and CMS section models

| Platform | Unit name(s) | What the schema declares | How layout variation is expressed |
|---|---|---|---|
| **Shopify OS 2.0** | Section ⊃ block (section-defined, theme, app, static); section groups; JSON templates | Section `{% schema %}`: `name`, `tag` (`article`/`aside`/`div`/`footer`/`header`/`section`), `class`, `limit` (1 or 2), `settings`, `blocks` (type, name, limit, settings), `max_blocks`, `presets`, `default`, `locales`, `enabled_on`/`disabled_on` (templates, groups) | **Setting**: `select`, `radio`, `text_alignment`, `color_scheme` inputs. Separate section when the structure differs. Presets give pre-filled starting points. |
| **Contentful** | Content type plus reference fields (classic); in Studio/Experiences: components (Basics, Structure, Design system), **patterns** | Content type: up to 50 fields; Reference field `linkType`. Studio component definition: `id`, `name`, `category`, `variables` (type, defaultValue, `group` content/style, `validations: in`) | **Setting**: a `variant` variable with `in` validation becomes a select in the design sidebar. Structure components (container, section, column) handle layout. |
| **Sanity** | Document plus array of object types (the "page builder") | Array `of` member types; `insertMenu` (views list/grid, `previewImageUrl`, groups); `min`/`max` validation | Typically a field on the object type. The insert menu groups types (docs example: intro / storytelling / upsell) |
| **Storyblok** | Block: content type / nestable / universal | Fields; Blocks field with `restrict_components`, `restrict_type` (folders/tags/names), `component_whitelist`, `component_group_whitelist`, `minimum`, `maximum` | Field-level (an option field on the block) or separate nestable block. Neither is prescribed by the docs. |
| **AEM Core Components** | Components: page authoring (Title, Text, Image, Teaser, Experience Fragment…), container (Container, Carousel, Tabs, Accordion), template, form | Component dialog plus template policies (snippet) | **Style System**: author-selectable CSS classes per policy (snippet) |
| **AEM Edge Delivery** | Section (separated by `---`), block (table whose first row names it), default content, autoblock | Block table rows/columns; `Section Metadata` block (author-chosen keys, `Style` becomes classes) | **Setting-as-class**: `Columns (dark, wide)` produces `columns dark wide` |
| **WordPress** | Block; block pattern (synced / not-synced); template part (areas header/footer/uncategorized); template | Pattern header: Title, Slug, Categories, Description, Keywords, Viewport Width, Block Types, Post Types, Template Types, Inserter. Template parts in `theme.json` (`area`, `name`, `title`) | Block **styles** (CSS class only) vs block **variations** (initial attributes / innerBlocks). New block "when editing logic differs" (inferred from the Embed example in docs) |
| **Salesforce B2C Page Designer** | Page type, component type (layout components carry regions) | Meta JSON: `region_definitions` (empty for leaf components), `component_type_inclusions`/`exclusions`, `max_components`, attribute definitions (snippet) | Attributes on the component type, or separate layout component types (snippet) |

Sources: Shopify section schema (shopify.dev/docs/storefronts/themes/architecture/sections/section-schema); theme blocks (…/blocks/theme-blocks); blocks overview (…/architecture/blocks): "A theme can contain at most 300 theme blocks"; section blocks are one level deep; static blocks can be hidden but not deleted. Section groups (…/architecture/section-groups): types `header`, `footer`, `aside`, `custom.<name>`; "Section groups can render up to 25 sections, and each section can have up to 50 blocks"; "In most themes, you should use section groups for only the header and footer". JSON templates (…/templates/json-templates): 25 sections, 50 blocks per section, 1,000 templates per theme. Input settings (…/settings/input-settings). Horizon (Summer '25 Edition): Shopify calls it "our new design foundation, harnessing the power of theme blocks" (shopify.com/editions/summer2025); AI-generated theme blocks (secondary only). Contentful Studio (contentful.com/help/studio/experiences/; contentful.com/developers/docs/experiences/register-custom-components.md; data model contentful.com/developers/docs/concepts/data-model/). The Experiences SDK is labelled alpha on one SDK page (snippet). Contentful's restriction of references to content types was not confirmed on the page fetched (unverified). Sanity (sanity.io/docs/studio/array-type). Storyblok (storyblok.com/docs/concepts/blocks; …/the-component-schema-field-object). AEM EDS (aem.live/developer/block-collection; aem.live/developer/markup-sections-blocks). AEM Core Components: categories and Style System from Adobe-hosted deck/video via search snippets (experienceleague.adobe.com/docs/events/assets/aem-core-components.pdf); Accordion, Button, Container added in 2.5.0, Experience Fragment in 2.6.0 (versions page, snippet). WordPress (developer.wordpress.org/themes/patterns/introduction-to-patterns/, …/registering-patterns/, …/templates/template-parts/, block-editor/reference-guides/block-api/block-variations/). Salesforce: developer docs returned 403; field names come from Trailhead and doc snippets in search results only. **The semantics of `max_components` are contested between sources (snippet), so unverified.**

**Cross-platform synthesis.**

- **Every platform with a section-scale unit declares the same five things.** In Shopify's vocabulary they are:
  1. **regions** (blocks / `region_definitions` / array `of` / Blocks field)
  2. **allowed fillers** (block types / inclusions-exclusions / whitelist / `of`)
  3. **cardinality** (`max_blocks`, `limit`, `min`/`max`, `minimum`/`maximum`, `max_components`)
  4. **presets** (presets / patterns / `previewImageUrl` / EDS starter content)
  5. **placement rules** (`enabled_on`, section groups, Template Types / Post Types, page-type regions)

  That is strong field evidence for the engine's section contract, and it says what the contract is missing (§5).
- **Two platforms put enforcement in the schema and two put it in convention.** Shopify, Storyblok, Sanity and Salesforce enforce allowed fillers and counts. Figma only warns. AEM EDS enforces nothing: a block is whatever the table contains, and the JS decorates it. A portable section contract has to be stricter than its weakest carrier and must not rely on Figma or EDS to hold the line.
- **Nesting depth is the real divergence.** Shopify section blocks: one level. Theme blocks: nested, with no stated maximum on the page fetched. WordPress: unbounded. Storyblok: unbounded nestables. A section contract should state its maximum depth explicitly. The engine's tier model implies two levels (section → composed → atomic), and that should be written down, not left implicit.

---

## 4. Atomic Design and its critiques

- **Frost's five stages** (atomicdesign.bradfrost.com/chapter-2/, © 2016):
  - Atoms are "the foundational building blocks".
  - Molecules are "relatively simple groups of UI elements functioning together as a unit".
  - Organisms are "relatively complex UI components composed of groups of molecules and/or atoms and/or other organisms", forming distinct sections such as a header.
  - Templates are "page-level objects that place components into a layout and articulate the design's underlying content structure".
  - Pages are "specific instances of templates … with real representative content".
  - "atomic design is not a linear process."
- **What Frost later said.**
  - Atomic design "is not rigid dogma". Tokens are "subatomic particles". He resists formally revising the methodology to absorb new concepts (*Extending Atomic Design*, 2019-07-10, bradfrost.com/blog/post/extending-atomic-design).
  - Earlier, he defended the vocabulary because "Atoms, molecules, and organisms does have a built-in hierarchy", whereas "modules" and "components" "don't carry any sense of hierarchy" (link post on *Where Atomic Design Fell Short*, 2015-03-05).
  - The 2025 claim that Frost "confirmed that atoms, molecules, and organisms are just a mental model" comes from a Qt blog post. It is secondary and unverified as a direct quote.
- **The molecule/organism ambiguity.** Frost's operational test, on Alla Kholmatova's post (2015-11-30): a component is a molecule "if you break a component down and get basic tags", and an organism "if you break the component down and get smaller components." That test is about *decomposition*, not *role*. It is why card, search form and carousel land differently team to team. Note that organisms explicitly include page *sections* ("header"), so Frost's organism straddles the engine's tier 2 and tier 4. **This is the single biggest source of the field's disagreement, and the engine's model resolves it by splitting organism into composed component (own frame and behavior) and section (page region with layout options).** I think that split is correct.
- **Frost's ecosystem "recipes" layer** (*The Design System Ecosystem*, 2023-09-21, bradfrost.com/blog/post/the-design-system-ecosystem/): recipes are product-specific compositions of core-system ingredients. They live in their own Figma libraries, repos and Storybooks, alongside optional "smart components" (business-logic wrappers). This is the closest Frost comes to a tier-4 home: *outside* the core library, consuming it.
- **GOV.UK styles / components / patterns** (design-system.service.gov.uk):
  - Components: "reusable, accessible components for forms, navigation, panels, tables and more".
  - Patterns: "best practice design solutions for specific user-focused tasks and page types", grouped as "Ask users for…", "Help users to…", and "Pages".
  - Page-level patterns include confirmation, question, interruption, page-not-found and service-unavailable pages.

  GOV.UK therefore folds the template tier *into* patterns. It has no section tier at all: a service has no marketing regions.
- **Dan Mall's element/component/pattern taxonomy: unverified.** I could not reach a primary Mall source that defines a three-level element/component/pattern hierarchy. What I could verify of Mall's adjacent thinking is the **content vs display pattern** split ("Embracing the difference in pattern types is the key to making a modular design system infinitely more scalable"), via Frost's 2016-01-04 link post (bradfrost.com/blog/link/content-and-display-patterns). Mall's own page 404'd. A podcast summary has Mall treating a button as a component and an ordering flow as a pattern (secondary). **That content/display split matters for tier 4 in a CMS context.** A section is a *display* pattern, and the CMS content model is the *content* pattern. The section contract has to map one to the other, not merge them.

---

## 5. Contracts, schemas and slots

### 5.1 Curtis (2026)

- *Component Contracts and Schemas* (2026-07-28, nathanacurtis.substack.com/p/component-contracts-and-schemas; Medium mirror medium.com/@nathanacurtis/component-contracts-and-schemas-f7c7a6651273):
  - "A description informs. A contract arbitrates."
  - "A schema models what a contract *can* say."
  - "A rotted contract is worse than no contract at all."
  - Proposed qualities: well-typed, normalized, independent, verifiable, deterministic, efficient, evolvable (per feed summary).
  - ADRs as the governance mechanism.
  - Schema content in the examples: typed props (enum, image), variants binding configurations to elements and styles, token bindings, glyphs, states, subcomponents via naming convention.
- *Component Examples as Data* (2026-05-26): default slot content is an *example*, not part of the configurable contract.
- *What Component Specs Leave Behind* (2026-08-27): round-trip testing exposes what a contract "drops, distorts, or invents". The goal is lossless transformation.
- *Spec-Driven UI Component Development* (2026-08-14) and *Design System Conventions in Figma* (2026-09-14): subcomponents are recorded by a "{C} / {S}" naming convention that Figma does not enforce, so linters are needed.
- *Subcomponents* (2022-07-20, medium.com/eightshapes-llc/subcomponents-753ce9f6600a): configuration vs composable subcomponents. A CardActions example limits "quantities, pairings, variants, ordering and spacing" of buttons and links (snippet).

**Curtis's contract work stops at the component.** I found nothing from him in 2026 defining a pattern or section contract. Extending it upward is the practitioner's own move, not a field position.

### 5.2 What a contract can hold at a tier with no pixel anatomy

Curtis's schema is anchored in *elements* (root, label, icon) with style bindings. A pattern has no elements. A section has regions but delegates every pixel to its fillers except layout and spacing. So the portable content shifts:

- **Moves out of the contract:** element style bindings, states, glyphs.
- **Stays in:** identity, typed options, slot/region declarations with allowed fillers and cardinality, examples-as-data, and verification hooks.
- **Moves in:** ordering rules, placement rules, content-model mapping, responsive behavior per layout option, and copy rules.

### 5.3 What a pattern contract holds (Question B, part 1)

From GOV.UK, Carbon ("best-practice solutions for user goals that combine components, templates, flows, and sequences", carbondesignsystem.com/patterns/overview/), Cloudscape ("reusable combinations of components that solve common user problems", cloudscape.design/patterns/) and Primer (UI patterns vs Scenario patterns, primer.style/product/components/):

1. **Task statement and scope.** The user goal, plus when to use and when not to. GOV.UK's "Ask users for…" and "Help users to…" are the canonical grammar.
2. **Component references, not anatomy.** Which tier 1–2 components participate, by ID, each with a role in the pattern (e.g. "error summary at top, error message per field").
3. **Order / sequence rules.** Step order, the position of components relative to each other, and branch points. Cloudscape's create patterns (multipage vs single page) are sequence variants, not layout variants.
4. **Copy rules.** Required strings, microcopy templates, error message formulas. This is where a pattern is most portable to a CMS: copy is data.
5. **Decision rules between alternatives.** Carbon notes patterns offer "several ways to meet a user need". The contract has to carry the selection criteria (Cloudscape's three delete patterns).
6. **Evidence and accessibility notes.** Research basis and assistive-tech behavior across the whole flow.
7. **Examples as data.** Valid compositions that can be checked against component contracts. This is the one *verifiable* part.
8. **Status and ownership.** Status here means experimental vs stable.

What a pattern contract **cannot** hold: props, tokens, pixel layout. Carbon says outright that because patterns can be implemented in many ways, it provides example code for only some. **Falsifiable claim:** if a pattern contract can be verified by machine beyond "the examples validate against component contracts and the declared order holds", it is really a section or a composed component and has been put in the wrong tier.

### 5.4 What a section contract holds (Question B, part 2)

This is the union of what Shopify, Storyblok, Sanity, Salesforce, WordPress and EDS declare, plus what none of them carry but a cross-surface system needs:

1. **Identity and placement.** ID, name, category, landmark/tag (Shopify `tag`: header/footer/section/aside), allowed page types or templates (`enabled_on`/`disabled_on`, WordPress Template Types), allowed area or group (Shopify section groups, WordPress template-part areas), and a per-page limit (Shopify `limit` 1–2).
2. **Regions.** Named regions, each with:
   - allowed fillers as an explicit `anyOf` of component IDs. Prefer an allow-list: Storyblok and Salesforce support both lists, and an allow-list fails closed.
   - min/max cardinality
   - static or dynamic (Shopify static blocks: hideable, not deletable)
   - optional or required
   - a repeat flag for item regions (Curtis: default three items, `minItems: 1`)
3. **Layout options as a typed enum**, each option defined by which regions it arranges and how. Express it as a setting, as Shopify `select`/`radio`, EDS class options and WordPress block styles do.
4. **Responsive behavior per layout option.** What each option collapses to at each breakpoint, and the region reading order when stacked (this has to be in the contract, because the CSS can reorder the visual sequence while the DOM keeps the old one, an accessibility trap). None of the platforms checked declare this in schema. It is the biggest gap in the field.
5. **Section-level settings.** Color scheme or surface, width (contained / full-bleed), vertical spacing step, heading level. Shopify `color_scheme` is the precedent.
6. **Content-model mapping.** For each region, the CMS field type it binds to (Shopify input types, Contentful variable types, Sanity object fields, Storyblok Blocks field). This is Mall's content-pattern half.
7. **Presets.** Named starting configurations: Shopify presets, WordPress not-synced patterns, Sanity preview images. In Curtis's terms a preset is an *example* and is not part of the configurable contract. Keep presets out of the compatibility surface.
8. **Nesting depth.** State the maximum (Shopify section blocks are one level).
9. **Verification hooks.** Region/filler validation, cardinality, contrast of fillers against the section's surface.

**Portability across code, Figma and CMS.** Each carrier keeps part of the contract:

- **Figma** carries regions as slots, with min/max and preferred instances, but **does not enforce them**.
- **Code** (shadcn) carries none of it natively.
- **CMS schemas** carry regions, fillers, cardinality and presets, but not responsive behavior.

So the contract must live upstream of all three, and each carrier is a projection with known losses, which is Curtis's "lossless" goal applied one tier up.

---

## 6. How major systems name and ship the upper tiers

| System | Upper-tier names | Button group | Card | Date picker | Carousel |
|---|---|---|---|---|---|
| **Material 3** | Components grouped by purpose: action, communication, containment, navigation, selection, text input | Component (action); `ButtonGroup` in Compose | Component (containment); Card / ElevatedCard / OutlinedCard | Component (selection); `DatePicker` | Component (containment) |
| **Polaris** (web components) | Components only on the reference page; Polaris React deprecated | `Button group` (Actions) | **None.** `Section` and `Box` instead | `Date picker` and `Date field` (Forms) | None |
| **Atlassian** | Components by category, plus Primitives; no patterns section on the components page | Not listed | Not listed (Tile exists) | `Date time picker` | Not listed |
| **Carbon** (core) | Components, Patterns (Common actions, Dialogs, Empty states, Filtering, Forms, Global header, Login…) | Not listed (Menu buttons only) | `Tile` | `Date picker` | Not listed |
| **Carbon for IBM.com** | One "Components" list, but the content is section-scale: Lead space (+ block, + search), Content block, Content group, Card group, CTA block & section, Feature section, Callout with media… | `c4d-button-group` | Cards, plus **Card group** | n/a | **Carousel** |
| **GOV.UK** | Styles, Components, Patterns (incl. Pages) | No component; `govuk-button-group` class inside Button ("Use a button group when two or more buttons are placed together") | None | **Date input** only, plus the "Ask users for dates" pattern | None |
| **Fluent 2** (web) | Components only on the page fetched | None; **Toolbar** is closest | `Card` (React only) | **Not on the Fluent 2 page** | `Carousel` (React only) |
| **Spectrum** (S2 / design data) | Components; "patterns" mentioned on the home page, no section found | `ButtonGroup`, `ActionButtonGroup` | `Card` plus Asset / User / Product / Collection cards; slots CardPreview / Content / Footer | `DatePicker` = DateField + Calendar popover | Not in design data |
| **Cloudscape** | Components, **Patterns** (General; Resource management: create / delete / edit / view / details), **Demos** | `Button group` | `Cards` (a *collection* component), plus `Item card`, `Action card` | `Date picker`, `Date range picker`, `Date input` | None |
| **Primer** | Components, **UI patterns**, **Scenario patterns** | `ButtonGroup` | `Card` (Layout) | Internal component only | None |
| **Lightning (SLDS v1)** | "Component blueprints" | Button Groups | Cards | Datepickers | Carousel |

Sources (all accessed 2026-12-06):

- **Material 3:** developer.android.com/design/ui/mobile/guides/components/material-overview, which lists five purpose categories in prose while adding communication as a sixth heading; Compose `material3` package summary. The m3.material.io pages render empty to fetch. The button-groups catalog entry was seen only in a search snippet.
- **Polaris:** shopify.dev/docs/api/app-home/polaris-web-components. The deprecation notice is in the Polaris React repo README (raw.githubusercontent.com/Shopify/polaris/HEAD/README.md, snippet), which gives a web components release of 2025-10-01. Unified Polaris was announced 2025-05-21 (shopify.dev/changelog, snippet).
- **Atlassian:** atlassian.design/components. atlassian.design/patterns returned no content, so whether Atlassian has a patterns tier is unverified.
- **Carbon:** carbondesignsystem.com/components/overview/components/ and /patterns/overview/.
- **Carbon for IBM.com:** ibm.com/standards/carbon/ (page last updated 2024-09-23); `@carbon/ibmdotcom-web-components` README v2.44.0 on jsDelivr. **Its current maintenance status is unverified.**
- **GOV.UK:** design-system.service.gov.uk/components/ and /components/button/.
- **Fluent 2:** fluent2.microsoft.design/components/web/react.
- **Spectrum:** opensource.adobe.com/spectrum-design-data/components, react-spectrum.adobe.com/Card, and the S2 docs via snippet. spectrum.adobe.com home showed no list.
- **Cloudscape:** cloudscape.design/components/ and /patterns/.
- **Primer:** primer.style/product/components/.
- **SLDS:** v1.lightningdesignsystem.com/components/overview/. The SLDS 2 page rendered empty, so the SLDS 2 state is unverified.

**What the table shows.**

- **Nobody ships a visible atomic/composed split.** Every system that ships a button group, card or date picker files it as a peer of button. Material even puts carousel and card in the same purpose category as dialog. Consensus.
- **Patterns, where they exist, mean task guidance** (Carbon, GOV.UK, Cloudscape, Primer). Cloudscape's pattern set includes **Hero header** and *Service dashboard*. That is the one product-system case where a section-scale unit lives under "patterns". It shows the tier-3/tier-4 line is soft in product contexts.
- **Templates/pages exist as their own tier only in Cloudscape (Demos), GOV.UK (Pages patterns) and Tailwind (Page examples).** Most systems leave tier 5 out entirely, which supports the engine's "composition only" definition: there's nothing to contract.
- **Section-scale catalogs live in *marketing-site* systems.** Carbon for IBM.com is a separate system from Carbon, for IBM.com. That is the strongest primary evidence for where marketing blocks belong: alongside the product system, consuming it, governed separately.

---

## Question A — tier definitions, disagreements, and where the four test components land

**Definitions I'd hold:**

1. **Atomic component.** One job, own anatomy, no slot that accepts other system components (a text or icon content slot is fine). Full component contract. *Field agreement: high.*
2. **Composed component.** Own frame *and own behavior* (keyboard model, state, focus management). Built from atomics through named slots with allowed fillers and cardinality. The test is *behavior that belongs to the whole*. A card that is only a styled container with slots is borderline. A date picker (field + popover + calendar grid with a shared value and focus model) is unambiguous. *Field agreement: high that these exist; zero that they are a separate catalog tier.*
3. **Pattern.** A task-level solution: references components, carries order, copy and decision rules, has few or no visuals, and has no single implementation. *Field agreement: high in product systems; conflicts with CMS usage, where "pattern" = saved composition.*
4. **Section.** A page region with named regions, allowed fillers, layout options and responsive behavior. It has no behavior of its own beyond layout. If it gains behavior (auto-advance, tabs), that behavior belongs to a composed component it contains. *Field agreement: universal in commerce/CMS/marketing; nearly absent in product systems.*
5. **Template/page.** An ordered list of sections in placement slots (header group, main, footer group). Composition only. *Field agreement: high (Shopify JSON templates, WordPress templates, Cloudscape demos).*

**Where the field disagrees:**

- **The word "pattern"** (task guidance vs saved composition), covered above.
- **The word "block"**, covered in §0.
- **Whether section-scale units belong in the design system at all.** Product systems say no, or put them in patterns (Cloudscape Hero header). Marketing systems say yes, and as a separate system (Carbon for IBM.com). Frost says yes, as recipes outside the core.
- **Collection vs item.** Cloudscape's `Cards` is a collection. EDS's `Cards` block is a collection. Spectrum's `Card` is an item. Carbon for IBM.com ships both Cards and Card group. The engine needs both, at different tiers.

**Placements:**

| Unit | Tier | Reasoning | Falsifier |
|---|---|---|---|
| **Button group** | **2 (composed)**, with a minimal contract | One repeating-item slot (button, link), plus layout and overflow behavior (Spectrum S2 switches to vertical when space runs short; Curtis lists button-like groups in the repeating-items family). GOV.UK shows the floor: it can be a mere layout class. | If the system's button group has no overflow, wrap or selection behavior, it is a layout utility (tier 1 primitive like Stack), not tier 2. |
| **Card** | **2** for the item; the **card grid / card group is 4** | The item has its own frame and often a whole-card hit target (Spectrum: "summarizes an object that a user can select or navigate to"). The repeating collection with heading and CTA is a page region (Carbon IBM.com Card group, EDS Cards). | If cards in the system never carry interaction and are only surfaces, card collapses to a tier-1 surface/container primitive (Polaris replaced card with Section/Box). |
| **Date picker** | **2**, paired with a **tier-3 pattern** | Unambiguous composed behavior (DateField + Calendar popover, Spectrum S2). GOV.UK shows that *when to use a picker vs separate inputs* is a pattern decision, not a component one. | None found. Every system with one ships it as a component. |
| **Carousel** | **2** for the carousel mechanism; the **"carousel section" is 4** | Carousel owns behavior (paging, focus, motion, pause), so it can't be a section under the "section has no behavior" rule. Material files it as a containment component. AEM Core Components files it as a container component. IBM.com distinguishes a "Card section carousel" from the Carousel component (production guidelines, via search snippet). | If a system's carousel is only ever used full-width with heading and CTA, and never nested, merging it into a section is defensible. Half the product systems (GOV.UK, Atlassian, Carbon core, Primer, Spectrum, Cloudscape, Polaris) don't ship one at all, which is itself a signal to keep it optional. |

---

## Question C — base block (section) catalog

Frequency is counted across five *section-scale* sources I could inspect:

- **T** = Tailwind Plus (secondary listing, catalog now gated)
- **S** = shadcnblocks (live)
- **E** = AEM Edge Delivery block collection (live)
- **I** = Carbon for IBM.com (live, last updated 2024)
- **C** = Cloudscape patterns (app only)

"5/5" means every applicable source names it. Shopify Dawn/Horizon section inventories were **not verified** and are not counted.

### Marketing surface

| Section | Regions | Common layout options (setting) | Composes | Frequency |
|---|---|---|---|---|
| **Header / masthead** | logo, primary nav, utility actions, search | sticky / static; centered / split logo | nav, menu, button, search field | T S E I (4/4) |
| **Footer** | link groups, legal, social, locale | columns count | link list, icon button, select | T S E I (4/4) |
| **Hero / lead space** | eyebrow, heading, body, actions, media | media right / left / background / none; height | heading, text, button group, image/video | T S E I (4/4). Variant explosion: S has 746 |
| **Feature section** | heading, intro, feature items (repeat) | grid columns 2/3/4; media-alternating rows | icon, heading, text, link | T S I (3/4) |
| **CTA section** | heading, body, actions | inline / stacked; with media | heading, text, button group | T S I (3/4) |
| **Testimonial / quote** | quote, attribution, avatar/logo | single / grid / carousel | blockquote, avatar, image | T S E I (4/4) |
| **Card group / card grid** | heading, intro, cards (repeat), footer action | columns; grid vs carousel | card, button | E I explicit (2/4); implied in T/S via feature, blog and product grids |
| **Logo cloud** | heading, logos (repeat) | grid / marquee | image | T S (2/4) |
| **Stats** | heading, stat items (repeat) | columns | metric text | T S (2/4) |
| **FAQ** | heading, Q&A items (repeat) | single / two-column | accordion | T S E (3/4) |
| **Pricing** | heading, plans (repeat), toggle, comparison | 2/3/4 tiers; with comparison table | card, segmented control, table, button | T S (2/4) |
| **Media / video section** | heading, media, caption | contained / full-bleed | video, image, embed | S E I (3/4) |
| **Content block (text + media split)** | heading, body, media, actions | media left / right | heading, rich text, image, button | I E (2/4) |
| **Tabs section** | heading, tab panels (repeat) | horizontal / vertical tabs | tabs, content | E I (2/4) |
| **Banner / announcement** | message, action, dismiss | inline / global | banner, link, icon button | T S I (3/4) |
| **Team, Contact, Newsletter, Bento, Blog list** | (as named) | (as named) | card, form fields, button | T S each (2/4) |

### Commerce surface

| Section | Regions | Layout options | Composes | Frequency |
|---|---|---|---|---|
| **Product overview (PDP main)** | gallery, title / price, variant pickers, quantity, add-to-cart, details | gallery left / right; thumbnails position | image gallery/carousel, radio/swatch group, number field, button, accordion | T S (2/2) |
| **Product list / grid** | heading, filters, sort, product cards (repeat), pagination | columns; filter sidebar / top | product card, select, checkbox group, pagination | T S |
| **Category previews / collection list** | heading, category tiles (repeat) | grid / carousel | card | T S |
| **Category filters** | facet groups, applied filters | sidebar / drawer / top bar | checkbox group, chip, drawer | T (S has search) |
| **Product quick view** | (as PDP, condensed) | modal / drawer | dialog + PDP parts | T S |
| **Shopping cart** | line items (repeat), summary, actions | page / drawer | list, number field, button | T S |
| **Checkout form** | contact, shipping, payment, summary | one-page / steps | form fields, radio group, summary list | T S |
| **Order summary / history** | line items, totals, status | — | table/list, badge | T S |
| **Reviews** | rating summary, review items (repeat) | — | rating, list, pagination | T S |
| **Incentives / trust strip** | items (repeat) | columns | icon, text | T S |
| **Promo section** | heading, media, CTA | split / full-bleed | (hero parts) | T S |
| **Store navigation** | (header specialised: cart, account, search) | mega menu / simple | menu, search, badge | T S |
| Shop the look, store locator, wishlist, product bundle | — | — | — | S only (1/2) |

### App surface

| Section | Regions | Layout options | Composes | Frequency |
|---|---|---|---|---|
| **App shell** | top nav, side nav, main, panels | sidebar / stacked / multi-column | navigation, drawer, header | T S + shadcn Sidebar; Cloudscape App layout component |
| **Page header** | breadcrumbs, title, description, actions | with / without tabs | breadcrumbs, heading, button group | T; Cloudscape Header; Primer PageHeader; Atlassian Page header |
| **Collection view** | header, filter, table or cards, pagination | table / cards / split | table, cards, property filter, pagination | T S; C (Table view, Card view, Split view) |
| **Details page** | header, key-value sections, related collections | single / tabs / hub | key-value pairs, container, tabs | T; C (3 variants) |
| **Create / edit form** | sections, actions | single page / multipage wizard | form field, wizard | T; C; Carbon Forms pattern |
| **Dashboard** | header, widgets (repeat) | static / configurable | chart, stat, board | S; shadcn `dashboard-01`; C |
| **Empty state** | illustration, message, action | — | illustration, heading, button | T; C; Carbon; Primer; Atlassian (component) |
| **Auth (login / signup / reset / 2FA)** | form, alt methods, legal | split with media / centered | text field, button | S; shadcn; Carbon Login pattern |
| **Settings** | section nav, setting groups | — | form, toggle | T S |

**Reading the catalog.**

- **The near-universal marketing core is header, footer, hero, testimonial, feature, CTA, FAQ, banner.** Each appears in at least three of the four sources. Consensus.
- **Commerce sections are consistent between T and S**, but I have only two sources. **Shopify's own theme sections (the most authoritative commerce source for this practitioner) were not verified in this run.** That is the first thing to add.
- **App "sections" are mostly called patterns** (Cloudscape) or layouts. In app surfaces, tier 3 and tier 4 converge, because the "region" is defined by the task (collection view, details page).

**What the catalog leaves out**, and what a contract will be asked for that no source schema carries:

- responsive region order
- data binding and source (CMS vs PIM vs live commerce API)
- personalization and experiment targeting
- analytics events per region
- SEO structured data (Product, FAQPage)
- localization and RTL mirroring per layout option
- motion and reduced-motion for carousel sections
- performance budgets (carousel and video lazy-loading)
- legal and regulated regions (price disclosures, cookie consent)

Also missing is per-section theming (surface or color scheme switching *within* a page). Shopify's `color_scheme` setting is the only schema-level precedent found.

---

## Decision frameworks (where the answer depends on context)

**Layout variant: setting or separate section?**

- **Setting** when all of these hold:
  - the region set is identical
  - the allowed fillers are identical
  - the content-model mapping is identical
  - only arrangement, alignment, column count or surface changes

  Precedents: Shopify `select`/`radio`/`text_alignment`, EDS `Columns (wide)`, WordPress block styles.
- **Separate section** when any of these hold:
  - a region is added or removed
  - a filler type changes (hero with media vs hero with search)
  - the CMS fields differ
  - behavior differs

  Precedents: Carbon for IBM.com Lead space vs Lead space search vs Lead space block, WordPress variations-vs-new-block guidance.
- **Falsifier.** If authors in a real CMS keep choosing the wrong option because one section has too many options, split it, whatever the rule says. Usability evidence beats taxonomy. The shadcnblocks extreme (every variant separate) and an "everything is a setting" mega-hero are both failure modes.

**Does a marketing block belong in the core system?**

- **In a separate tier-4 catalog consuming the core** when the client has a CMS-authored marketing site plus a product surface. This is the Carbon / Carbon for IBM.com split and Frost's recipes.
- **In the core** only when the brand is marketing-site-only (most commerce-theme engagements). Even there, keep sections in their own namespace, so that product teams adopting the core later aren't handed a hero.
- **Falsifier.** If tier-4 sections need component changes more often than the core releases, the separation is creating friction. Merge the governance, not the namespace.

---

## Unverified / could not reach

- The exact Figma phrase "larger, reusable blocks like headers, cards, or carousels", and its source document and date. The equivalent Help Center wording *is* verified.
- The Figma slots GA date (2026-06-10 changelog vs a secondary 2026-05-28), and the Schema 2025 announcement.
- Tailwind Plus category counts. The catalog has been gated behind login since the 2026-09-09 Shopify announcement, so the structure is secondary.
- Dan Mall's element/component/pattern taxonomy. No primary source found.
- Frost's direct statement that the labels are "just a mental model" (secondary only).
- Salesforce Page Designer meta-JSON details (developer docs returned 403; snippets only), including the semantics of `max_components`.
- AEM Core Components list and Style System (Adobe-hosted snippets only; component list page 404).
- Atlassian patterns tier; SLDS 2 component list; Fluent date picker status outside the Fluent 2 page; Carbon for IBM.com maintenance status.
- Contentful classic reference-field content-type validation (not on the fetched page).
- Shopify Dawn/Horizon section inventories, and the AI-generated theme blocks feature (secondary only).
- Flowbite Blocks (403); Curtis's *Figma Slots for Repeating Items* article page (403; content read via his RSS feed).

---

## References (primary; all accessed 2026-12-06)

**Figma**
- Figma, *2025 AI report* — https://www.figma.com/reports/ai-2025/
- Figma, *How design systems power AI workflows* (gated eBook) — https://www.figma.com/reports/design-systems-power-the-pace/
- Figma Help Center, AI workflows collection: best practices for Figma AI — https://help.figma.com/hc/en-us/articles/38978644498199
- Figma Help Center, Use slots to build flexible components — https://help.figma.com/hc/en-us/articles/38231200344599
- Figma Forum, Slots open beta (2026-03-05) — https://forum.figma.com/product-updates-3/slots-is-rolling-out-in-open-beta-51584
- Figma Plugin API, Updates 2026-06-10 (Slots GA) — https://developers.figma.com/docs/plugins/updates/2026/06/10/update/
- Figma blog, Ana Boyer, *Design systems and AI: Why MCP servers are the unlock* (2025-08-06) — https://www.figma.com/blog/design-systems-ai-mcp/
- Figma blog, Emma Webster, *5 shifts redefining design systems in the AI era* (2025-11-19) — https://www.figma.com/blog/5-shifts-redefining-design-systems-in-the-ai-era/

**Code-side distributions**
- shadcn/ui, registry-item.json — https://ui.shadcn.com/docs/registry/registry-item-json
- shadcn/ui, registry getting started — https://ui.shadcn.com/docs/registry/getting-started
- shadcn/ui, Blocks — https://ui.shadcn.com/blocks
- shadcnblocks — https://www.shadcnblocks.com/blocks
- Tailwind, *Tailwind UI is now Tailwind Plus* (2025-03-04) — https://tailwindcss.com/blog/tailwind-plus
- Tailwind, *Tailwind is joining Shopify* (2026-09-09) — https://tailwindcss.com/blog/tailwind-is-joining-shopify
- Tailkits Tailwind Plus listing (secondary) — https://tailkits.com/templates/tailwind-ui-components

**Shopify**
- Section schema — https://shopify.dev/docs/storefronts/themes/architecture/sections/section-schema
- Blocks overview — https://shopify.dev/docs/storefronts/themes/architecture/blocks
- Theme blocks — https://shopify.dev/docs/storefronts/themes/architecture/blocks/theme-blocks
- Section groups — https://shopify.dev/docs/storefronts/themes/architecture/section-groups
- JSON templates — https://shopify.dev/docs/storefronts/themes/architecture/templates/json-templates
- Input settings — https://shopify.dev/docs/storefronts/themes/architecture/settings/input-settings
- Summer '25 Edition / Horizon — https://www.shopify.com/editions/summer2025
- Polaris web components — https://shopify.dev/docs/api/app-home/polaris-web-components

**CMS platforms**
- Contentful Studio, Experiences — https://www.contentful.com/help/studio/experiences/
- Contentful, register custom components — https://contentful.com/developers/docs/experiences/register-custom-components.md
- Contentful, data model — https://www.contentful.com/developers/docs/concepts/data-model/
- Sanity, array type — https://www.sanity.io/docs/studio/array-type
- Storyblok, blocks — https://www.storyblok.com/docs/concepts/blocks
- Storyblok, component schema field object — https://www.storyblok.com/docs/api/management/components/the-component-schema-field-object
- AEM Edge Delivery, block collection — https://www.aem.live/developer/block-collection
- AEM Edge Delivery, markup, sections, blocks — https://www.aem.live/developer/markup-sections-blocks
- AEM Core Components deck (snippet) — https://experienceleague.adobe.com/docs/events/assets/aem-core-components.pdf
- WordPress, introduction to patterns — https://developer.wordpress.org/themes/patterns/introduction-to-patterns/
- WordPress, registering patterns — https://developer.wordpress.org/themes/patterns/registering-patterns/
- WordPress, template parts — https://developer.wordpress.org/themes/templates/template-parts/
- WordPress, block variations — https://developer.wordpress.org/block-editor/reference-guides/block-api/block-variations/
- Salesforce Trailhead, Page Designer JSON (snippet) — https://trailhead.salesforce.com/content/learn/modules/b2c-page-designer-developers/b2c-page-designer-explore-json-js

**Atomic Design and critiques**
- Brad Frost, *Atomic Design* ch. 2 — https://atomicdesign.bradfrost.com/chapter-2/
- Brad Frost, *Extending Atomic Design* (2019-07-10) — https://bradfrost.com/blog/post/extending-atomic-design
- Brad Frost, *The Design System Ecosystem* (2023-09-21) — https://bradfrost.com/blog/post/the-design-system-ecosystem/
- Brad Frost, link post on *Where Atomic Design Fell Short* (2015-03-05) — https://bradfrost.com/blog/link/where-atomic-design-fell-short/
- Brad Frost, link post on *Making sense of atomic design: molecules and organisms* (2015-11-30) — https://bradfrost.com/blog/link/making-sense-of-atomic-design-molecules-and-organisms/
- Brad Frost, link post on Dan Mall's *Content & Display Patterns* (2016-01-04) — https://bradfrost.com/blog/link/content-and-display-patterns

**Nathan Curtis**
- *Component Contracts and Schemas* (2026-07-28) — https://nathanacurtis.substack.com/p/component-contracts-and-schemas
- Medium feed, covering *Implementing Slots in a Figma Library* (2026-03-02), *Component Examples as Data* (2026-05-26), *Spec-Driven UI Component Development* (2026-08-14), *What Component Specs Leave Behind* (2026-08-27), *Design System Conventions in Figma* (2026-09-14), and *Figma Slots for Repeating Items* — https://medium.com/feed/@nathanacurtis
- *Subcomponents* (2022-07-20) — https://medium.com/eightshapes-llc/subcomponents-753ce9f6600a

**Major design systems**
- GOV.UK Design System — https://design-system.service.gov.uk/ ; /components/ ; /components/button/ ; /patterns/
- Material (Android overview) — https://developer.android.com/design/ui/mobile/guides/components/material-overview
- Compose Material 3 package summary — https://developer.android.com/reference/kotlin/androidx/compose/material3/package-summary
- Atlassian — https://atlassian.design/components
- Carbon — https://carbondesignsystem.com/components/overview/components/ ; https://carbondesignsystem.com/patterns/overview/
- Carbon for IBM.com — https://www.ibm.com/standards/carbon/ ; https://cdn.jsdelivr.net/npm/@carbon/ibmdotcom-web-components@2.44.0/README.md
- Fluent 2 — https://fluent2.microsoft.design/components/web/react
- Spectrum design data — https://opensource.adobe.com/spectrum-design-data/components
- React Spectrum, Card — https://react-spectrum.adobe.com/Card
- Cloudscape — https://cloudscape.design/components/ ; https://cloudscape.design/patterns/
- Primer — https://primer.style/product/components/
- SLDS v1 — https://v1.lightningdesignsystem.com/components/overview/
