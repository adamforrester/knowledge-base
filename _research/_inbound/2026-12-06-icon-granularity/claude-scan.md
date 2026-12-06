# Icon component granularity: field scan (raw)

**A single-agent scan for knowledge-base issue #25, run 2026-12-06. Raw output, not reviewed.** It has not had a dual-agent pass. All URLs were accessed 2026-12-06. Where this file says "unverifiable", the source would not render or was access-gated. In those cases no shape or count is inferred.

Method: npm packages read through unpkg / jsDelivr file listings at the pinned versions below. Counts come from the shipped `.d.ts` / metadata files, using grep/JSON parsing. GitHub source was read via raw.githubusercontent.com. Figma Help Center articles were read via the Zendesk help-center JSON API (`help.figma.com/api/v2/help_center/en-us/articles/<id>.json`). Figma Community file pages returned HTTP 403 to a scripted fetch. The Figma MCP could not open the two public library file keys found in docs (Carbon `J5c0d85dSJn9JnBhSYYLmD`, Octicons `1ljgTFkT5NKNRfq5hw07JQ`): "Figma could not access the requested file". As a result, **no Figma library shape here was read from the Figma file itself**. Every Figma-shape claim rests on the system's own written docs or plugin source.

---

## 1. Per-system findings

### Material Symbols / Material Icons (Google) and MUI

- **Code (Google, first-party).** The primary web delivery is a variable font in which **the glyph is chosen by name**: a ligature text node, e.g. `<span class="material-symbols-outlined">home</span>`, or a codepoint as fallback. Google's "tree-shaking" equivalent is font subsetting via the `&icon_names=` query parameter. The page quotes a 295 KB payload for the default (all icons) against 1.7 KB for `icon_names=home,palette,settings`, and labels the default "Not recommended". The same page says both "over 2,500" and "3,800+" icons, so it is internally inconsistent. SVGs are available per glyph from the Material Symbols Library and from `github.com/google/material-design-icons`. Source: https://developers.google.com/fonts/docs/material_symbols
- **Code (community npm, not Google).** `material-symbols@0.50.0` (marella) ships fonts plus an `index.d.ts` that exports **`MaterialSymbol`, a union type of 3,946 icon-name string literals**. `@material-symbols/svg-400@0.50.0` (same author) ships per-glyph SVG files: 7,892 per style (outlined/rounded/sharp), which is 3,946 names × {plain, `-fill`}. https://unpkg.com/material-symbols@0.50.0/index.d.ts ; https://data.jsdelivr.com/v1/package/npm/@material-symbols/svg-400@0.50.0
- **Code (MUI).** `@mui/icons-material@9.6.0` has **10,750 per-glyph component exports**: about 2,140 base glyphs × 5 themes (Filled, Outlined, Rounded, Sharp, TwoTone appended to the name). The docs offer path imports (`@mui/icons-material/AccessAlarm`) or named imports. They state that "The safest for bundle size is Option 1" and point to the bundle-size guide for Option 2. MUI also ships a separate **name-selected** `<Icon>` (`@mui/material/Icon`), where the children are "the name of the icon font ligature" (`<Icon>star</Icon>`) over a font the consumer loads. https://unpkg.com/@mui/icons-material@9.6.0/index.d.ts ; https://raw.githubusercontent.com/mui/material-ui/master/docs/data/material/components/icons/icons.md ; https://unpkg.com/@mui/material@9.6.0/Icon/Icon.d.ts
- **Figma.** Unverifiable. m3.material.io rendered to an empty shell (61 chars of text), and no Google Figma library page was readable.
- **Rename/removal.** Not checked.

### Primer / Octicons (GitHub)

- **Code.** `@primer/octicons-react@19.43.0` has **409 per-glyph component exports** (`AlertIcon`, …). That matches the 409 entries in `@primer/octicons@19.43.0/build/data.json`. Each glyph carries natural heights (e.g. 16 and 24) inside the one component, selected by `size`. The plain `@primer/octicons` package is **name-keyed** (`octicons[name].toSVG()`), a data object rather than a typed component. A newer package, `@primer/octicons-react-symbols@0.9.0`, offers per-glyph `XSymbol` / `XIconReference` pairs that render `<svg><use/>` against shared symbol definitions registered through `<OcticonSymbols symbols={[...]}>`. That is per-glyph and sprite-backed at the same time. **`@primer/react@38.48.0`'s generic `<Octicon icon={X}>` wrapper is `@deprecated`: "Use the icon component directly from `@primer/octicons-react` instead."** https://unpkg.com/@primer/octicons-react@19.43.0/dist/icons/index.d.ts ; https://unpkg.com/@primer/react@38.48.0/dist/Octicon/Octicon.d.ts ; https://unpkg.com/@primer/octicons-react-symbols@0.9.0/README.md
- **Figma (verified from written process docs, not from the file).** The library uses **individual components, one per glyph per natural size**. Per `docs/add-octicon-checklist.md`: "Convert the icons into components"; "Place each component in the matching category frame on its size page". Per CONTRIBUTING: "The Figma 16px component uses the bare name, while other natural sizes add one numeric suffix, such as `alert-24`." Keywords are added to each icon component with an `icon: ` search prefix, so search is part of the design. The library file is linked as `figma.com/file/1ljgTFkT5NKNRfq5hw07JQ/Octicons`, but I could not open it, so the glyph count in Figma is unverified. https://raw.githubusercontent.com/primer/octicons/main/docs/add-octicon-checklist.md ; https://raw.githubusercontent.com/primer/octicons/main/CONTRIBUTING.md
- **Rename/removal.** Old names become compatibility aliases in `icon-metadata.json`. The build generates the legacy records and SVG copies. "Deprecation is separate from aliasing": `play` is a supported alias of `triangle-circle`, while `bookmark-filled` and `repo-deleted` are deprecated aliases. On the Figma side: **"Rename the existing Figma components in place so their node identities remain stable. Do not create replacement components with new node identities for a naming-only change."** Protected geometry fingerprints stop a rename from silently changing a glyph. https://raw.githubusercontent.com/primer/octicons/main/icon-metadata.json

### Polaris (Shopify)

- **Code.** `@shopify/polaris-icons@9.3.1` has **534 per-glyph exports** (`PlusIcon`, …), typed `React.FunctionComponent<SVGProps>`, with `sideEffects: ["*.svg"]`. The recommended consumption is **a wrapper that takes the glyph component as a prop**: `<Icon source={PlusIcon} />` from `@shopify/polaris@13.9.5`, where `source: IconSource`. The wrapper is not name-selected: the glyph is still imported per component. https://unpkg.com/@shopify/polaris-icons@9.3.1/dist/index.d.ts ; https://unpkg.com/@shopify/polaris-icons@9.3.1/README.md ; https://unpkg.com/@shopify/polaris@13.9.5/build/ts/src/components/Icon/Icon.d.ts
- **Figma.** Unverifiable. polaris-react.shopify.com pages render as one SPA shell, and I found no docs source in the repo.
- **Rename/removal.** v8.0.0 was a mass rename. It dropped the `Major`/`Minor` suffixes for `Icon`, merged sizes ("Removed Major and Minor icon sizing"), and renamed many glyphs (e.g. `AccessibilityMajor` became `EyeCheckMarkIcon`). It ships a **codemod** (`npx @shopify/polaris-migrator icons-v8-update-names <path>`) instead of aliases. An earlier changelog section reads: "The following deprecated icon names have been removed." https://raw.githubusercontent.com/Shopify/polaris/main/polaris-icons/CHANGELOG.md

### Carbon (IBM)

- **Code.** `@carbon/icons-react@11.93.0` uses **per-glyph `forwardRef` components** (`CarbonIconType`), generated into buckets and marked `/*#__PURE__*/`, with a `size` prop (default 16). It also exports a base `Icon`. `@carbon/icons@11.93.0/metadata.json` lists **2,788 icons**. Most (2,713) have a single size; the rest have 2 to 4. https://unpkg.com/@carbon/icons-react@11.93.0/lib/index.d.ts ; https://unpkg.com/@carbon/icons@11.93.0/metadata.json
- **Figma.** The icons sit in a separate library, the "IBM® UI Icon Library" (`figma.com/design/J5c0d85dSJn9JnBhSYYLmD/...`), turned on alongside the main kit. **Shape unverifiable**: the docs don't describe it and the file could not be opened. https://carbondesignsystem.com/elements/icons/usage/ ; https://carbondesignsystem.com/designing/kits/figma/
- **Rename/removal.** 24 of 2,788 metadata entries carry `deprecated: true` plus a `reason`. They still ship. In React, a deprecated glyph logs a dev-only `console.warn` once, e.g. "...the Ai component will be removed in the next major version of @carbon/icons-react." So the pattern is warn now, remove at the next major. https://unpkg.com/@carbon/icons-react@11.93.0/es/generated/bucket-0.js

### Spectrum (Adobe)

- **Code, Spectrum 1 / React Spectrum v3.** `@spectrum-icons/workflow@4.3.2` has **893 per-glyph default-export modules**, imported as `@spectrum-icons/workflow/Search`. The `exports` map is `./*`. There is also an `index.d.ts` barrel (`export * as Add from './Add'`). https://unpkg.com/@spectrum-icons/workflow@4.3.2/Search.d.ts
- **Code, Spectrum 2.** `@react-spectrum/s2@1.9.0` has **417 per-glyph modules** under `@react-spectrum/s2/icons/*` (`import Edit from "@react-spectrum/s2/icons/Edit"`), styled via an `iconStyle` macro. https://raw.githubusercontent.com/adobe/react-spectrum/main/packages/dev/s2-docs/pages/s2/icons.mdx ; https://data.jsdelivr.com/v1/package/npm/@react-spectrum/s2@1.9.0
- **Figma.** Unverifiable. spectrum.adobe.com and s2.spectrum.adobe.com render as an SPA shell.
- **Rename/removal.** Not checked.

### Atlassian (`@atlaskit/icon`)

- **Code.** `@atlaskit/icon@38.3.0` has **376 per-glyph default exports** at `@atlaskit/icon/core/<name>` (e.g. `core/search` exports `SearchIcon`), each with JSDoc usage guidance (category, "Single purpose - Reserved for searching objects."). **34.0.0 removed the generic default export**: "Removed the default export (Icon), `./base`, `./svg` entry-points... Creating custom icons using icon base component or SVG component are no longer supported." The changelog also records a "barrel-removal (de-barrel) migration", with explicit entry points for tree-shaking. https://unpkg.com/@atlaskit/icon@38.3.0/core/search.js ; https://unpkg.com/@atlaskit/icon@38.3.0/CHANGELOG.md
- **Figma.** The docs say: "Figma library of Atlassian icons (Atlassian employees only)". The usage page adds that icon usage descriptions are found "in the icon explorer or in Figma". **Shape unverifiable** because the library is gated. https://atlassian.design/foundations/iconography ; https://atlassian.design/components/icon/usage
- **Rename/removal.** The `@atlaskit/icon/deprecated-map` entry point holds 10 entries, each with a replacement message (e.g. "The icon "close" is deprecated in favour of "cross""). It feeds the ESLint `no-deprecated-imports` rule, and codemods ship in the package. The legacy `@atlaskit/icon/glyph` set **has been removed** (33.0.x) after the migration was "fully completed". The `migration-map` and the `no-legacy-icons` ESLint rule were removed in 33.1.0. **This makes `components/icon.md` §10 stale**: it describes `/glyph` as a version-pinned deprecated entry point, but that entry point is gone.

### Fluent (Microsoft)

- **Code.** `@fluentui/react-icons@2.0.347` uses **per-glyph-per-style(-per-size) exports**. There are 6,188 size-less exports (`AccessTimeFilled`, `AccessTimeRegular`, `…Color`) and 21,831 sized exports (`AccessTime24Filled`), 28,019 in total. Stripping the style suffix from the size-less names gives about 2,899 base names; that figure is derived, not published. The README says: "Because each icon is its own element, you only need to import what you need." `bundleIcon(Filled, Regular)` composes a two-state component. An optional icon-font implementation is selected through the `fluentIconFont` export condition, and a subsetting webpack plugin is available. https://unpkg.com/@fluentui/react-icons@2.0.347/README.md
- **Figma.** Unverifiable (no doc found).
- **Rename/removal.** Not found in the README.

### Lucide

- **Code.** `lucide-react@1.88.0` has **2,181 per-glyph components** (counted by `@component @name` doc blocks), each also exported with an `Icon` suffix. **It is the one system checked that also ships a union-typed name API**: `lucide-react/dynamic` exports `DynamicIcon` with `name: IconName`, where `IconName = keyof typeof dynamicIconImports`, plus `iconNames`. It sits in a separate entry point and lazy-loads each icon module. The docs are explicit: **"It is possible to use one generic icon component to load icons. But it is not recommended, since it is importing all icons during the build... For static use cases, it is recommended to import the icons directly."** They list these caveats: build time, one module per icon (more network requests), flashing on load, and SSR availability. The stated use case is icon names stored in a CMS or database. https://unpkg.com/lucide-react@1.88.0/dynamic.d.ts ; https://raw.githubusercontent.com/lucide-icons/lucide/main/docs/guide/react/advanced/dynamic-icon-component.md
- **Figma.** Delivered as a **Figma plugin**, not a published library. https://raw.githubusercontent.com/lucide-icons/lucide/main/docs/guide/installation.md (plugin `figma.com/community/plugin/939567362549682242`). I did not verify whether the plugin inserts components or plain vectors.
- **Rename/removal.** Renamed glyphs stay exported under their old names as aliases (e.g. `PersonWheelchairMobility as Accessibility`). Retired glyphs carry `@deprecated Removed because the depicted concept became obsolete...` (22 `@deprecated` tags in the `.d.ts`).

### Heroicons (Tailwind Labs)

- **Code.** `@heroicons/react@2.2.0` uses **per-glyph exports per size/style entry point**: `24/outline` 324, `24/solid` 324, `20/solid` 324, `16/solid` 316. The README says: "each icon can be imported individually as a React component." https://unpkg.com/@heroicons/react@2.2.0/README.md
- **Figma.** heroicons.com links a Figma Community file (`figma.com/community/file/1143911270904274171`). It returned 403, so the shape is **unverifiable**.
- **Rename/removal.** v2.0.0 was a "Completely new icon set". The old v1 import paths (`@heroicons/react/outline`) are kept as a Proxy that **throws a guided error at import**: "You're trying to import `@heroicons/react/outline/X` from Heroicons v1 but have installed Heroicons v2..." https://unpkg.com/@heroicons/react@2.2.0/outline/index.js ; https://raw.githubusercontent.com/tailwindlabs/heroicons/master/CHANGELOG.md

### Phosphor

- **Code.** `@phosphor-icons/react@2.1.10` has **about 1,512 per-glyph components**: 1,515 exports, less the `IconContext`, `IconBase` and `SSR` namespace. The **style is a prop, not part of the name**: `weight?: "thin" | "light" | "regular" | "bold" | "fill" | "duotone"`. The README says Phosphor "supports tree-shaking". It also warns that some bundlers "may eagerly transpile all 9,000+ modules" from the root import, and recommends deep imports (`/dist/csr/BellSimple`). https://unpkg.com/@phosphor-icons/react@2.1.10/README.md
- **Figma.** Delivered as a **Figma plugin**. The plugin source calls `figma.createNodeFromSvg(svg)` and names the frame, so it inserts **plain frames, not library components**. https://raw.githubusercontent.com/phosphor-icons/figma/master/src/plugin/plugin.ts
- **Rename/removal.** The un-suffixed names are kept as `@deprecated` aliases (`/** @deprecated Use AcornIcon */ export declare const Acorn`). https://unpkg.com/@phosphor-icons/react@2.1.10/dist/csr/Acorn.d.ts

### GOV.UK

Not applicable. `govuk-frontend@6.6.0` ships no icon component: its 43 components include no icon. The guidance is "Avoid using icons in most cases". Icons are reserved for case-working systems, ideally with visible text labels. https://design-system.service.gov.uk/styles/images/

---

## 2. Tallies

**Code: primary glyph-selection shape (12 code surfaces across the 11 systems; GOV.UK excluded)**

| Shape | Systems |
|---|---|
| Per-glyph components / modules (primary) | Octicons, Polaris, Carbon, Spectrum v3, Spectrum S2, Atlaskit, Fluent, Lucide, Heroicons, Phosphor, MUI icons-material: **11** |
| Name-selected element (primary) | Material Symbols (Google font, ligature name): **1** |
| Union-typed `name` API shipped by the system | **Lucide only** (`DynamicIcon`, secondary entry point, documented as not recommended for static use). Community `material-symbols` exports a 3,946-member union *type* but no component. **No first-party design-system package checked ships one.** |
| Generic wrapper taking the glyph *component* as a prop | Polaris `<Icon source={X}>` (current, recommended); Primer `<Octicon icon={X}>` (**deprecated**); Atlaskit default `Icon` (**removed** in 34.0.0) |
| Name-selected secondary paths | MUI `<Icon>` (font ligature), `@primer/octicons` data object, Fluent font condition (still per-glyph components) |

Direction of travel: the two DS-owned generic wrappers that existed (Primer, Atlaskit) have been deprecated or removed in favor of direct per-glyph import. Polaris keeps its wrapper, but the wrapper takes an imported component, not a name.

**Figma: library shape**

| Shape | Systems |
|---|---|
| Individual component per glyph (verified from the system's written process) | **Primer** (per glyph *and* per natural size, with keyworded search) |
| No library: a plugin inserts assets | **Phosphor** (plain frames, verified in source), **Lucide** (plugin; insertion type unverified) |
| Library exists, shape unverifiable | Carbon (IBM UI Icon Library), Atlassian (employees only), Heroicons (Community 403) |
| No readable Figma info | Material, Polaris, Spectrum, Fluent |
| **One component set with a glyph/name variant** | **0 verified** |

---

## 3. Figma's own guidance (primary)

- **"Note: We don't recommend using variants to group different icons. If you have different sizes of the same icon, then you could combine these as variants instead."** Help Center, *Create and use variants*. https://help.figma.com/hc/en-us/articles/360056440594-Create-and-use-variants (article updated 2026-12-04)
- From the same article: **"Caution: When you add an instance with variants to a file, Figma will import every variant in that component set. Importing large component sets will impact Figma's speed and performance."**
- *Reduce memory usage in files*: "The number of components and variants can contribute to memory usage. You may still run into memory limits if you have only a few component sets, but they have thousands of variants." The suggested fix is component properties. https://help.figma.com/hc/en-us/articles/360040528173
- *Components collection: Nesting instances fundamentals* frames the choice by set size and flexibility. "Without instance swap: Limit icon choices to a predefined set where each icon is tied to specific use cases or meanings... create multiple card components, each with a different icon. **With instance swap: Provide flexibility to component consumers to choose icons based on context, or when working with a larger set of icons.** In this case, you'd create a base card component, and turn each icon into a component." https://help.figma.com/hc/en-us/articles/39723486706455
- *Explore component properties*, on preferred values: "your icon library contains over 100 icons, but only 8 of them should be used for this button... you add them as preferred instances." Preferred instances show by default, and search is available for the rest. https://help.figma.com/hc/en-us/articles/5579474826519-Explore-component-properties
- *The difference between slots, instance swaps, and variants*: an instance swap on an icon "indicates to designers that this icon can be swapped". "The primary function of variants is to manage varying states or types of an asset." https://help.figma.com/hc/en-us/articles/38741465279895
- *Swap components and instances*: the Instance menu lets you "quickly search, preview, and swap", with a search field and a grid/list view. https://help.figma.com/hc/en-us/articles/360039150413
- Figma Best Practices, *Creating and organizing Variants*: "You might be tempted to define a variant for every possible icon, but this quickly becomes unmanageable. It's better to use an instance of an icon and swap the nested instance." https://www.figma.com/best-practices/creating-and-organizing-variants/
- **On the "4,000 variants per set" ceiling quoted in #25: not found** in any Help Center article read, nor by web search. Treat it as unverified. The nearest Figma-sourced numbers are forum-level: (a) a user quoting what looks like an in-product notice, "Components with more than 1000 variants may experience performance issues. Try breaking out your variants into separate components", and (b) a Figma Community Support reply: "Figma needs to load all 2,560 variants in the background, not just the one you're using, in order to enable swapping"; "we recommend breaking down large component sets into smaller sets". https://forum.figma.com/t/optimize-performance-in-large-variant-sets/67057

## 4. Ergonomics evidence

**No controlled usability study or published research finding was found.** What exists is forum-grade practitioner testimony, which is not primary research:

- The thread *Icons as components vs icons as variants?* (Jun 2024): with a variant set, "the icon type property is just text, which isn't helpful for choosing an icon at all". A Power Member reply: "Icons in a single component set isn't good idea... no preview, no search. Also instance swap seems to give better experience overall... adding a single instance loads all variants into the memory." https://forum.figma.com/ask-the-community-7/icons-as-components-vs-icons-as-variants-15226
- The thread *Code Connect + Icon architecture* (Apr 2026): a variant set maps to one Code Connect connection, "However, selecting icons inside components becomes very difficult and impractical (huge dropdown)". The reply favors separate components with instance swap or slots. https://forum.figma.com/ask-the-community-7/code-connect-icon-architecture-52847

Read across Figma's own docs, the ergonomic asymmetry is in the UI itself. A variant property shows as a text dropdown ("Dropdowns with no icon denote variant states", https://help.figma.com/hc/en-us/articles/8883757553943). Instance swap gives search, a visual preview, a grid view and curated preferred instances. That much is primary. Whether designers *prefer* the swap at 40 glyphs is still unmeasured.

**Scaling.** The only Figma guidance keyed to set size is "when working with a larger set of icons" (use instance swap) and the 100-icon/8-preferred example. Neither gives a threshold. The cost side (every variant imported per instance) scales with set size, so it argues against a variant set more strongly as the set grows. Nothing found suggests the recommendation flips *toward* variants at small counts. The opposite, "limit icon choices to a predefined set", is solved by separate host components or preferred instances, not by an icon variant set.

## 5. Rename / removal: summary of models

| System | Model |
|---|---|
| Primer | Compatibility aliases in metadata; deprecation separate from aliasing; **Figma components renamed in place to keep node identity** |
| Lucide | Old names re-exported as aliases; removed concepts `@deprecated` with a reason |
| Phosphor | Old export names kept as `@deprecated` aliases |
| Carbon | `deprecated` + `reason` in metadata; dev-only runtime warning; removal at the next major |
| Atlassian | Deprecation map with replacements → ESLint rule + codemods; legacy set removed once migration completed |
| Polaris | Mass rename at a major, delivered by a codemod, no aliases |
| Heroicons | New major = new set; old paths throw a guided error |
| Figma platform | "Deleting a main component does not remove instances of that component from your files"; an instance can restore it (https://help.figma.com/hc/en-us/articles/360038663154). When moving a set, deleted variants must be restored first (https://help.figma.com/hc/en-us/articles/4404848314647). Every component has a unique id that maintains the instance link (same article). **What happens to an instance whose variant *value* is renamed or removed was not documented in anything read: open.** |

## 6. Against Prism3's split

Prism3 chose, in Figma, one component set with `name` as the variant axis; in code, per-glyph components plus a union-typed `name` API (the union as primary).

- **Code half.** Per-glyph matches the field (11 of 12 code surfaces). The union-typed name API is matched by exactly one system (Lucide), and there it is the *secondary* API, in its own entry point, with explicit "not recommended" caveats. **Prism3 inverts Lucide's priority.** No first-party DS package checked makes a name union its primary API. The two DS wrappers that existed moved away from generic selection.
- **Figma half.** **No system was verified as shipping one set with a glyph variant.** The one verified library (Primer) uses individual components. Figma's own Help Center says it does not recommend variants for different icons. It also states the cost that Prism3's measurement did not capture: every variant in the set is imported with each instance. Prism3 measured paste payload (write-time), whereas the Help Center caution is about consumer-file load (use-time).
- **Did any system split code and Figma the way Prism3 did?** None verified. The split that does appear is per-glyph in both, with the variant axis reserved for size (Primer's per-size naming, and Figma's "different sizes of the same icon... as variants").

## 7. Unverified / gaps

- Figma library shape for Material, Polaris, Carbon, Spectrum, Atlassian, Fluent and Heroicons: not readable (Community pages 403, SPA shells, employee-gated, or MCP access denied).
- The 4,000-variant ceiling has no source found.
- The Lucide plugin's insertion type (component vs vector).
- Figma behavior on variant-value rename or removal for existing instances.
- No designer-preference research found.
