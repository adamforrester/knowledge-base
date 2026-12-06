# Verification pass — 2026-11-18 blocks-and-tiers run

Issue #68. Checks the items the run (`claude.md`, "Open and unverified register") held as UNVERIFIED, against primary sources fetched on **2026-12-06**. The raw run is not edited; this file sits beside it and is the record of what changed. Every URL below was accessed on 2026-12-06 unless stated otherwise. Fetches were plain HTTP GETs (curl) with text extraction, plus a web search where a primary page could not be read; anything that rests on a search snippet says so.

Verdicts: **VERIFIED** (the primary says what the run says), **CORRECTED** (the primary says something different; the correct value is given), **UNVERIFIABLE** (no primary could be read today, and why), **DROP** (the claim should not be carried into a numbered file).

---

## Summary

| # | Item | Verdict | Changes the run's claim? |
|---|---|---|---|
| 1 | Tailwind Plus category counts and Application UI sub-lists | UNVERIFIABLE | No change possible; counts stay unusable |
| 2 | Shopify Horizon primary launch source | CORRECTED | Yes: a primary launch source exists (21 May 2025) |
| 3 | Figma slots GA date | VERIFIED (10 Jun 2026); 28 May DROP | Confirms the run; 28 May stays out |
| 4 | Carbon React `ButtonSet` | VERIFIED, with a correction to the button-group row | Yes: Carbon ships a button group in code, not only guidance |
| 5 | Carbon Tile as Carbon's card | CORRECTED | Yes: Carbon says it has no card; Tile is the foundation cards build on |
| 6 | Full Atlassian patterns list | CORRECTED | Yes: atlassian.design no longer has a Patterns section |
| 7 | Fluent 2 templates | DROP | No positive claim to keep; Fluent 2 publishes no templates tier |
| 8 | SLDS templates | UNVERIFIABLE for SLDS 2; none in SLDS 1 | Minor: blueprints are an SLDS 1 resource that SLDS 2 de-emphasizes |
| 9 | Ant ProComponents | VERIFIED | Lifts the "UNVERIFIED in detail" flag |
| 10 | Mall's rule of three | VERIFIED (from a capture the vault already holds) | Yes: it is not snippet-only; the primary is `_source-text/ext-90days.txt` |

---

## 1. Tailwind Plus category counts and Application UI sub-lists — UNVERIFIABLE

**Why.** Every Tailwind Plus URL tried serves the same login page to an unauthenticated client, including the catalogue root and the product page itself: `https://tailwindcss.com/plus`, `/plus/ui-blocks`, `/plus/ui-blocks/marketing`, `/plus/ui-blocks/ecommerce`, `/plus/ui-blocks/application-ui`, `/plus/ui-blocks/marketing/sections/heroes`, `/plus/ui-blocks/application-ui/application-shells/stacked`, and `https://tailwindui.com/components` (all HTTP 200, byte-identical, Inertia component `"Login"`). The page text is only: "Log in to your Tailwind Plus account". A second fetcher returned the same login page. We did not try to get round the login.

**What a search index says (not primary).** A web search on 2026-12-06 returned a snippet of the official Application UI page listing the headings Application Shells, Data Display, Forms, Feedback, Navigation and Page Examples, with no counts. Third-party catalogues give an Application UI total of 414 and describe Application Shells as Stacked, Sidebar and Multi-Column layouts; those are not Tailwind sources.

**Consequence.** The category *names* in the run remain snippet-derived and consistent with today's snippet. The ecommerce "Fourteen groups" count and any per-category counts have no primary source and should not be quoted as figures in a numbered file. Capturing them needs a logged-in session.

## 2. Shopify Horizon primary launch source — CORRECTED

The run says "Horizon's launch is documented only by third parties, so its framing is UNVERIFIED." That is wrong: Shopify documented the launch itself, in three places.

- **Shopify Changelog**, 21 May 2025 — https://changelog.shopify.com/posts/horizon-10-new-free-themes-by-shopify: "Horizon: 10 new free themes by Shopify." / "Introducing Horizon, a new collection of free themes designed to enhance your Shopify store." / "Horizon themes are built with theme blocks offering unparalleled flexibility and customization options."
- **Shopify Editions, Summer '25** — https://www.shopify.com/editions/summer2025 (undated page): "Horizon is our new design foundation, harnessing the power of theme blocks for total flexibility." The page lists the Horizon presets (Ritual, Fabric, Tinker, Dwell, Pitch, Vessel and others).
- **Shopify News**, 23 May 2025 — https://www.shopify.com/news/summer-25-edition-design: "Built using Theme Blocks, Horizon gives merchants more flexibility."

**Correct value.** Horizon launched on **21 May 2025** with the Summer '25 Edition, as a theme foundation shipped as a collection of ten free themes, built on theme blocks. The run's framing (Shopify moving composition from purpose-named sections into theme blocks) is supported by Shopify's own wording. The repository counts in the run (`Shopify/horizon`) were not re-checked today: `https://github.com/Shopify/horizon` returned HTTP 403 to an unauthenticated fetch.

## 3. Figma slots GA date — VERIFIED 10 June 2026; 28 May DROP

- **Primary, verified.** Figma Plugin API changelog, "Updates for 2026-06-10", dated "June 10, 2026" — https://developers.figma.com/docs/plugins/updates/2026/06/10/update/: "## Slots GA" / "Slots were supported within the Plugin API throughout the public beta. With our GA launch of slots, we've introduced new capabilities alongside stability improvements in both Figma Design and the Plugin API." Captured in full as `_source-text/ext-figma-slots-ga-changelog.txt`.
- **28 May 2026.** A web search attributes "generally available since May 28, 2026" to a Design Systems Collective article (https://www.designsystemscollective.com/figma-finally-has-native-slots-here-is-the-intelligence-layer-built-on-top-of-them-5b674591ec56). That page returned HTTP 403, so even the third-party sentence could not be read. No Figma source gives 28 May.
- **Figma's own release notes and What's New page.** A search snippet shows an entry reading "Slots are generally available. Learn more in the help center." The entry's date could not be read: both pages render older entries client-side, and the server-rendered pages only reach back to 18 November 2026.
- **Beta date, corroborated.** Figma Blog, *How to Supercharge your Design System with Slots*, `datePublished` 2026-03-05 — https://www.figma.com/blog/supercharge-your-design-system-with-slots/: "We introduced slots at Schema 2025 and it's now available in open beta."

**Verdict.** Keep 10 Jun 2026 as the GA date, citing the changelog. Drop 28 May. A note of caution: the changelog entry is the Plugin API's record of GA; if Figma's release notes ever show an earlier date for the editor, that would be the editor launch and this the API record.

**Found along the way (affects the run's slot contract).** GA added native cardinality. The same changelog lists `SlotSettings` with "stretchChildOnInsert, displayEmptyByDefault, minChildren, maxChildren, and allowPreferredValuesOnly", and `slotNode.limitViolations` with kinds "'BELOW_MIN', 'ABOVE_MAX', and 'HAS_NON_PREFERRED'". The Help Center (https://help.figma.com/hc/en-us/articles/38231200344599, undated, "All plans") says: "You can set preferred instances to guide designers on what assets are recommended for use within the slot, and set minimum or maximum number of layers that can be added to a slot." The run's §B `slots` key (name, allowed fillers, **cardinality**, default content) therefore has a native Figma projection for cardinality too, not only for allowed fillers. The run's two Help Center quotes ("flexible areas placed inside main components"; "Create a curated list of components for your team to choose from") are verified verbatim.

## 4. Carbon React `ButtonSet` — VERIFIED, with a correction

- **Code.** `@carbon/react` exports it: `packages/react/src/index.ts` on `main` contains `export * from './components/ButtonSet';` (https://raw.githubusercontent.com/carbon-design-system/carbon/main/packages/react/src/index.ts). `ButtonSet.tsx` (https://raw.githubusercontent.com/carbon-design-system/carbon/main/packages/react/src/components/ButtonSet/ButtonSet.tsx) declares `fluid` ("button set resize to the size of the container up to a maximum dependent on the number of buttons") and `stacked` ("Specify the button arrangement of the set (vertically stacked or horizontal)"), and **sorts its children by button kind** (`ghost: 1`, `'danger--ghost': 2`, `tertiary: 3`, `danger: 5`, `primary: 6`, others 4).
- **Guidance.** Carbon Button usage page (https://carbondesignsystem.com/components/button/usage/) calls it a "button group": "Button groups should be used when there are either two or three actions that a user needs to consider. Any more than three actions should be grouped meaningfully using menu buttons".

**Correction to the run's button-group row (§7 table).** The run lists Carbon only as "Layout guidance on Carbon's Button page." Carbon also ships a button group in code, `ButtonSet`, and that component **owns ordering** (it re-sorts children by kind) and stacking. That strengthens the run's own point that ordering is what makes a button group more than a Stack. Carbon names it two ways: "button group" in guidance, `ButtonSet` in code.

## 5. Carbon Tile as Carbon's card — CORRECTED

Carbon Tile usage page, "Last updated Sep 30, 2026" — https://carbondesignsystem.com/components/tile/usage/: "Tiles are simple and foundational. Cards can be very complex. Cards are built upon the tile foundation and have various patterns of information hierarchy, multiple actions, overflow menus, selectable features, etc. Carbon does not have a card pattern, but we link out to several card patterns within our pattern asset library (PAL) ecosystem". It links to card patterns in Carbon for IBM Products, IBM Sustainability Software Design and Carbon for IBM.com. Captured as `_source-text/ext-carbon-tile-usage.txt`.

**Correct value.** Tile is **not** Carbon's card. Core Carbon has no card; Tile is the foundation cards are built on, and the cards live in Carbon's extension libraries. The run's card row is already consistent with this (it credits Card to Carbon for IBM.com, not core Carbon). Promotion can add core Carbon to the "no Card" list, with Tile as the shell.

## 6. Full Atlassian patterns list — CORRECTED

atlassian.design no longer has a Patterns section. On 2026-12-06:

- `https://atlassian.design/patterns` returns `<script>window.location.href="/rovo-ui"</script>`, a redirect to the Rovo UI overview.
- `https://atlassian.design/patterns/messages` redirects to `https://atlassian.design/foundations/content/designing-messages`.
- `https://atlassian.design/patterns/first-impressions` redirects to `https://atlassian.design/components/onboarding/usage`.
- `https://atlassian.design/patterns/forms` returns HTTP 404.
- The site's top-level navigation (read from `/rovo-ui`) is "Get started", "Foundations", "Components", "Rovo UI". `https://atlassian.design/llms.txt` has no patterns section.

**Correct value.** As of 2026-12-06 Atlassian publishes **no patterns tier**. Former pattern pages have moved into Foundations (content guidance) or Components. There is no full list left to capture. The run's §6 row "patterns (First impressions, Forms, Messages; secondary)" should become "no patterns tier as of Dec 2026; former patterns folded into foundations and components". Two other rows lean on it. §8 (empty/error page) lists Atlassian among systems that treat empty state as a pattern; that needs re-checking against Atlassian's current Empty state component before promotion. §6 reading 2 (Atlassian names no section tier) still holds.

## 7. Fluent 2 templates — DROP

The site's sitemap (https://fluent2.microsoft.design/sitemap-0.xml, 131 URLs) has no templates or patterns section. Apart from component pages, it holds foundations (color, layout, typography, motion, elevation, shapes, iconography, material), content design and content engineering, accessibility, Copilot/AI guidance pages (copilot-errors, entry-points, onboarding, wait-ux, handoffs) and get-started pages. The only URL containing "pattern" is `/content-engineering/define-task-behavior-patterns/`, an AI prompt-design page. The home page's sections are Design, Develop, Components (Web, iOS, Android, Windows), Newsworthy and Resources.

**Verdict.** The run made no positive claim about Fluent 2 templates. There is nothing to carry forward: Fluent 2 publishes **no templates tier** and no patterns tier. If promotion needs Fluent at all, it belongs with Spectrum S2 as a system with nothing above the component.

## 8. SLDS templates — UNVERIFIABLE for SLDS 2; none in SLDS 1

- **SLDS 2** (https://www.lightningdesignsystem.com/) renders client-side on zeroheight: the server returns only the title "Lightning Design System 2", and its `sitemap.xml` lists zeroheight's own marketing pages. A second fetcher saw the same. Whether SLDS 2 has a templates section cannot be read.
- **SLDS 1** (https://v1.lightningdesignsystem.com/) is server-rendered. Its navigation links cover Getting started, Guidelines, Components, Utilities, Design tokens, Icons, Kinetics, Accessibility, Platforms, Tools and Resources. None is a templates section.
- **Trailhead**, *Explore SLDS Resources* (https://trailhead.salesforce.com/content/learn/modules/lightning-design-system-basics/explore-slds-resources), verified verbatim for the run's quote: "Design guidelines in SLDS 1 are what we call patterns in SLDS 2." The same unit also says: "Component blueprints are static, framework-independent, accessible HTML and CSS for UI elements such as checkboxes, page headers, and dynamic menus." and "SLDS 2 emphasizes out-of-the-box base Lightning components instead of blueprints for custom implementations."

**Minor correction to the run's §6 SLDS 2 row.** Blueprints are an SLDS 1 resource that SLDS 2 de-emphasizes in favor of base Lightning components. Do not present them as SLDS 2's code tier. Templates: none found; do not claim either way for SLDS 2.

## 9. Ant ProComponents — VERIFIED

- **npm.** `@ant-design/pro-components`, latest 2.8.10, published 2025-07-17 (registry metadata, https://registry.npmjs.org/@ant-design/pro-components). It is an umbrella package depending on `@ant-design/pro-card`, `pro-form`, `pro-list`, `pro-field`, `pro-table`, `pro-utils`, `pro-layout`, `pro-provider`, `pro-skeleton` and `pro-descriptions`.
- **README** (https://raw.githubusercontent.com/ant-design/pro-components/master/README.md): "Designed for Enterprise-Level Application, Use Ant Design like a Pro!" and "**Extensive Component Suite**: ProComponents boasts a comprehensive array of UI elements—ranging from tables and forms to charts and tree views." and "Beyond basic UI elements, ProComponents is equipped with sophisticated data handling and business logic capabilities".
- The documentation site (https://procomponents.ant.design/en-US) is a 2 KB client-side shell and could not be read.

**Verdict.** "ProComponents are code" is confirmed. The detail: ProComponents are a separate npm package of higher-order React components above antd. They include a page layout (`ProLayout`) and data-bound tables, forms, lists and descriptions, so they ship code at the composed-component and page-layout scales.

## 10. Mall's rule of three — VERIFIED, from a capture the vault already holds

The run says the attribution "stands from search snippets only". It does not: the vault already holds the primary. `_source-text/ext-90days.txt` is Dan Mall, *Design System in 90 Days*, 2nd edition ("Copyright © 2023 Design System University."). In Activity #26, "Identify 3 Initial Components to Pilot" (Day 32, pp. 69–70):

- "Using the component list you generated in Activity #14: Conduct Pilot Team Product Walkthroughs, highlight the components that appear three or more times."
- "This also becomes the initial guideline for which components go into the design system: if three or more teams need this component right now, it goes in the design system."
- Extra Credit: "“Once is happenstance, twice is coincidence, three times a pattern.” (Adapted from Ian Fleming’s Goldfinger.)"

Activity #34 (Abstract Component Through Hot Potato, cont.) applies the same threshold to component internals: "Whatever is common—meaning three or more teams need it to be like this—is the list of things we need to support by default."

**Correction of wording only.** The book does not use the phrase "rule of three"; that is the vault's label (`03`, tension 4 and line 38). The quotation `03` gives, "If three or more teams need this component right now, it goes in the design system", matches the book apart from the capital letter. `03`'s citation "(Mall, 2023, Activity #26)" is correct.

---

## Checks on the newly captured sources

Capturing the six primary-source groups the issue lists turned up the following against the run's text. None reverses a finding; three sharpen one.

- **Shopify** (`_source-text/ext-shopify-theme-architecture.txt`). Verified: `limit` 1 or 2; "There's a limit of 50 blocks per section"; JSON templates and section groups "can render up to 25 sections"; section-group types `header`, `footer`, `aside`, `custom.<name>`; limits page 1,250 blocks per template or section group, nesting "8 levels, excluding the section level", 300 theme-block files; "Sections can either define blocks locally or opt-in to supporting theme blocks, but they can't support both simultaneously"; static blocks "Cannot be removed or duplicated" and "Don't count toward the `max_blocks` limit". The run's schema-key list omits `name`, `tag` and `class`, which is harmless. Presets are confirmed as the layout-variation mechanism: "a "Testimonials" section might include presets for a single testimonial, a carousel, and a grid layout."
- **Shopify partner post** (`_source-text/ext-shopify-theme-blocks-partner-2024.txt`, Aloka Penmetcha, 31 Jan 2024). Quote verified. The post also announced nesting "up to 8 levels deep" at developer preview.
- **AEM EDS** (`_source-text/ext-aem-eds-block-collection-and-markup.txt`). The >50% rule is verified, and the source calls it a rule of thumb: "As a rule-of-thumb, to be included in the block collection a block must be used on more than half of all AEM projects." Boilerplate membership needs "the vast majority of all AEM projects". In the collection, Breadcrumbs is labelled "Block Add-on" and Modal "Autoblock", not plain blocks. The page now separates **widgets** from blocks ("a self-contained, application-like piece of functionality ... that's a widget, not a block"). The markup page adds "Blocks should never be nested as it makes things very hard to use for authors." Block options in parentheses are verified.
- **WordPress** (`_source-text/ext-wordpress-registering-patterns.txt`; `_source-text/ext-wordpress-synced-pattern-overrides.txt`). The header keys also include Description, which the run omits. The default categories also include "query (use posts instead)"; audio and video were "added in WordPress 6.4". The overrides quote is verified (Nick Diego, 18 June 2024; WordPress 6.6). Overridable blocks at 6.6 were Image, Heading, Paragraph and Button only.
- **Frost** (`_source-text/ext-frost-design-system-ecosystem.txt`; `_source-text/ext-frost-design-system-recipes.txt`). All four quotes are verified. The product/promo card line and the website-header line are both from the 2023 ecosystem post. **A nuance the run should carry.** The 2024 recipes post keeps the complexity axis as a correlate: "recipes tend to be more complex components — "organisms" in atomic design-speak. Keep in mind this is more an observation than a hard rule." So "Frost replaced the complexity axis himself" overstates it. He made reuse scope the defining axis and kept complexity as a tendency.
- **Polaris App Home** (`_source-text/ext-polaris-app-home-patterns.txt`). Both quotes are verified. Templates are Homepage, Index, Details and Settings. Compositions are Account connection, App card, Callout card, Footer help, Index table, Interstitial nav, Media card, Metrics card, Resource list and Setup guide.
- **Curtis** (`_source-text/ext-curtis-slots-in-design-systems.txt`, `_source-text/ext-curtis-configuration-collapse.txt`, `_source-text/ext-curtis-implementing-slots-figma-library.txt`, `_source-text/ext-curtis-component-examples-as-data.txt`). Captured in full; dates match the run's references (7 Nov 2025, 27 Feb 2026, 2 Mar 2026, 26 May 2026). *Slots in Design Systems* lists the slot properties name, description, default value, "Preferred or permitted children by both type and quantity" and layout, which supports the run's `slots` key shape.

## Not covered by this pass

The run's register also lists Curtis's *Subcomponents* and *Components Versus Patterns* posts (snippets only) and Frost's "labels have never been the point" (quoted secondhand from the Qt blog). Issue #68 did not ask for them, so they remain UNVERIFIED.
