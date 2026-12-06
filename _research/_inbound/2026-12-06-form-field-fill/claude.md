# Field-fill field scan for knowledge-base #38 (default text-input fill and boundary contrast)

**Single-agent scan for adamforrester/knowledge-base#38, run 2026-12-06. RAW: not reviewed, not a `_source-text/` capture.**
All URLs accessed 2026-12-06. Hex values come from the published token packages or component source, fetched through unpkg at the version shown. Contrast ratios are WCAG 2.x relative-luminance ratios that I computed from those hex values with a local script. They are not quoted from the systems' docs unless marked "(doc states)". "Page" means the system's default light page/background token unless noted. Where a doc page rendered only as a JS shell and I could not read it, that is marked **unverifiable**.

Key to "default appearance":
- **filled** = a tinted container distinct from the page.
- **outlined-opaque** = a full border around a fill that is the page/surface colour (white or near-white). It looks transparent on the default page but is not transparent on a tinted ground.
- **outlined-transparent** = a full border with alpha-0 fill (prism3's choice).
- **underline** = bottom line only.

---

## Vault baseline (components/text-field.md)

- Line 101: "The practice default is a single bordered (outline) style at three sizes; filled and underline are theming choices, not API variants." The §15 schema (line 320) has `style: [outline]  # default; filled/underline are theming, not API`.
- Line 130: Carbon "enforces a 3:1 non-text contrast for the field boundary itself" (marked external). Line 90: focus ring ≥3:1 (1.4.11, 2.4.13).
- **Not stated anywhere:** whether "outline" means a page-coloured fill or a transparent fill. There is also nothing about worst-case-ground contrast for the border, hover-wash vs solid hover, or a disabled fill policy. Issue #38's gap is real: the vault picks "outline" but never says what is inside it or which ground the 3:1 is measured against.

---

## Per-system findings

### 1. Material 3 (Google)
- **Default:** two types, filled and outlined. The material-web docs list both as peers with no default (https://material-web.dev/components/text-field/). **Jetpack Compose does make filled the default:** "`TextField` is the Material Design implementation… Default styling is filled; `OutlinedTextField` is the outlined styling version" (https://developer.android.com/develop/ui/compose/text/user-input). The m3.material.io guidelines/overview pages rendered as JS shells: **unverifiable** for any "recommended" wording there.
- **Filled** (`@material/web` 2.5.0, tokens v0_192, `_md-comp-filled-text-field.scss`, https://unpkg.com/@material/web/tokens/versions/v0_192/_md-comp-filled-text-field.scss):
  - Container `surface-container-highest` = neutral90 #e6e0e9 on `surface` neutral98 #fef7ff, **1.23:1** (the fill alone fails 3:1).
  - Active indicator (1px bottom line) `on-surface-variant` = #49454f: **8.88:1** vs surface, 7.21:1 vs container. **The boundary contrast comes from the indicator line, not the fill.**
  - Hover: state layer `on-surface` at `hover-state-layer-opacity` 0.08, which is a translucent wash. Indicator goes to `on-surface`.
  - Disabled: container `on-surface` at opacity 0.04, indicator `on-surface` at 0.38. Both are alpha.
- **Outlined** (`_md-comp-outlined-text-field.scss`): the outlined token set has no `container-color` token, so the field is effectively **transparent**.
  - `outline-color` = `outline` = neutral-variant50 #79747e, 1px: **4.55:1** vs white, **4.33:1** vs #fef7ff. Dark theme: `outline` neutral-variant60 #938f99 vs surface #141218, 5.87:1.
  - Hover: outline → `on-surface`, 1px. Focus: `primary`, 2px. Disabled: `on-surface` at opacity 0.12.
- **Underline:** M3 has none. MDC-iOS calls the underline style "the 'Classic' 2014 Material Design text field… should be considered deprecated. It tested poorly in Material Research's user testing." It also says: "Google's UX research has determined that Outlined and Filled (aka 'text box') styles perform the best by a large margin." (https://chromium.googlesource.com/external/github.com/material-components/material-components-ios/+/v69.0.0/components/TextFields/README.md)

### 2. IBM Carbon
- **Default: filled.** `$field` with a 1px bottom border `$border-strong`, no other border (`@carbon/styles` 1.121.0, `scss/components/text-input/_text-input.scss`: `border: none; background-color: $field; border-block-end: 1px solid $border-strong`).
- **Layer alternation:** "A field is considered a layer on top of the background it is placed on." The pairs are `$field-01` on `$background`, `$field-02` on `$layer-01`, `$field-03` on `$layer-02`, and "`$field-03` pairs with `$border-strong-03`" (https://carbondesignsystem.com/elements/color/usage/).
- **Tokens** (`@carbon/themes` 11.87.0, white theme):
  - field-01 #f4f4f4 on background #ffffff, **1.10:1**.
  - border-strong-01 #8d8d8d: **3.32:1** vs white, **3.02:1** vs field-01. Doc states: "$border-strong-01: Medium contrast border; Border-bottom paired with $field-01; **3:1 AA non-text contrast**" (https://carbondesignsystem.com/elements/color/tokens/).
  - g10 theme: field-01 #ffffff on #f4f4f4.
  - g100: border-strong-01 #6f6f6f vs field-01 #262626, 3.01:1; vs background #161616, 3.60:1.
  - **Carbon measures the 3:1 against the field it bounds, and only just clears it.**
- **Hover:** solid `$field-hover-01` #e8e8e8. The style page lists no text-input hover (https://carbondesignsystem.com/components/text-input/style/).
- **Disabled:** fill stays `$field`, bottom border goes transparent, text `$text-disabled` (style page).
- **Alternatives:** the `--light` modifier (`$field-02`) is marked "V11: Possibly deprecate". There is also a fluid variant.
- **Forthcoming:** behind the `enable-v12-release` flag, the field gets a full 1px border and radius. That border is a gradient, `$border-subtle` (gray-20) on the sides and top with `$border-strong` (gray-50) as the bottom 4px, over `$field` (same scss file). In other words, a **weak full outline plus a strong bottom edge**, the same pattern as Fluent.

### 3. Fluent 2 (Microsoft, React v9)
- **Default: outline.** `appearance = overrides.inputDefaultAppearance ?? 'outline'` in `@fluentui/react-input` 9.8.10 `useInput.js`. The prop doc says `@default 'outline'`.
- **Appearances:** `'outline' | 'underline' | 'filled-darker' | 'filled-lighter'`. `filled-darker-shadow` and `filled-lighter-shadow` are deprecated.
- **Outline** (`useInputStyles.styles.js`; `@fluentui/tokens` light, https://unpkg.com/@fluentui/tokens/lib/alias/lightColor.js):
  - Background `colorNeutralBackground1` = white, so this is **outlined-opaque**.
  - `border: 1px solid colorNeutralStroke1` = grey82 #d1d1d1, **1.53:1** vs white.
  - `border-bottom-color: colorNeutralStrokeAccessible` = grey38 #616161, **6.19:1** vs white.
  - **3:1 is met by the bottom edge only.** The other three sides are sub-3:1 by design.
  - Hover: stroke → `colorNeutralStroke1Hover` grey78 #c7c7c7, bottom → `colorNeutralStrokeAccessibleHover` grey34 #575757. Solid border shift, no fill change.
  - Disabled: background `colorTransparentBackground`, border `colorNeutralStrokeDisabled` grey88 #e0e0e0. **Disabled is transparent.**
- **Underline:** background transparent, radius 0, bottom border only.
- **Filled-darker / filled-lighter:** background `colorNeutralBackground3` grey96 #f5f5f5 (1.09:1 vs white) or `colorNeutralBackground1` white, with **all borders `colorTransparentStroke`** at rest. These have no 3:1 boundary.
- **Fluent's caveat** (Appearance story, https://raw.githubusercontent.com/microsoft/fluentui/master/packages/react-components/react-input/stories/src/Input/InputAppearance.stories.tsx): "The colors adjacent to the input should have a sufficient contrast. For `filled-lighter` and `filled-darker` inputs without another identifying visual cue, provide a descriptive placeholder with at least 4.5:1 contrast against the input background." Fluent hands the filled-variant boundary problem to the placement context.

### 4. Atlassian Design System
- **Default: `standard`** (outlined-opaque). `appearance = 'standard'` in `@atlaskit/textfield` 11.0.1 `text-field.js`. Type: `'subtle' | 'standard' | 'none'`.
- **Standard** (`@atlaskit/tokens` 20.15.0, atlassian-light):
  - Background `color.background.input` = #FFFFFF.
  - Border `color.border.input` = Neutral500 **#8C8F97**: **3.24:1** vs white, 3.05:1 vs the hover fill. Token description: "Use for borders of form UI elements, such as text fields, checkboxes, and radio buttons." The description does not state a ratio.
  - Hover: solid `color.background.input.hovered` #F8F8F8, border unchanged.
  - Disabled: background and border both `color.background.disabled` (#0515240f fallback, alpha), text `color.text.disabled`.
- **Subtle:** transparent background and transparent border at rest. On hover it gains `border.input` plus `background.input.hovered`. **It has no resting boundary.**
- **None:** the prop doc says "None prevents all field styling. Take care when using the none appearance as this doesn't include accessible interactions."

### 5. Shopify Polaris (React 13.9.5, tokens 9.4.2)
- **Default:** `variant` defaults to `'inherit'` (bordered). The alternative is `'borderless'` (`border: none`).
- **Backdrop** (`build/esm/styles.css`):
  - `background-color: --p-color-input-bg-surface` = #fdfdfd (near-white, outlined-opaque).
  - `border: 0.0165rem solid --p-color-input-border` = **#8a8a8a**: **3.45:1** vs white, **3.06:1** vs the page `--p-color-bg` #f1f1f1. The compiled CSS also has `border-top-color: #898f94` (3.27:1).
  - **This is the closest any system comes to failing on its own default page ground.**
- **Hover:** border → `input-border-hover` #616161, fill → `input-bg-surface-hover` #fafafa (solid).
- **Disabled:** `border: none; background-color: --p-color-bg-surface-disabled` = rgba(0,0,0,0.05) (alpha).
- No published boundary-contrast statement found.

### 6. GitHub Primer (React 38.48.0, primitives 11.10.0)
- **Default:** outlined-opaque. `TextInputBaseWrapper`: `background-color: var(--bgColor-default, #fff); border: 1px solid var(--control-borderColor-rest, #d1d9e0)`.
- **Border contrast:** `--control-borderColor-rest` → `--borderColor-default` = **#d1d9e0, 1.43:1 vs white**. **The default border does not meet 3:1.**
  - The `light-high-contrast` theme raises it to #454c54.
  - No Primer statement found that the input relies on another 1.4.11 cue (https://primer.style/product/components/text-input/accessibility/ covers only validation colours).
- **Alternative:** `contrast` prop → `--control-bgColor-contrast` / `--bgColor-inset` #f6f8fa, a filled look. Its border is still #d1d9e0 (1.34:1 vs that fill).
- **Disabled:** bg `control-bgColor-disabled` #eff2f5, border `#818b981a` (alpha).
- Primer CSS `.form-control`: same pattern, plus `box-shadow: var(--shadow-inset)`.

### 7. Adobe Spectrum 2 (`@react-spectrum/s2` 1.9.0)
- **Default:** outlined-opaque. `Field.tsx` `fieldGroupStyles`:
  - `borderWidth: 2`, `borderColor: baseColor('gray-300')`, `backgroundColor: 'gray-25'`.
  - forced-colors: `ButtonBorder` / `Field`.
- **Values** (S2 imports `@adobe/spectrum-tokens/dist/json/variables.json`, per `s2/style/tokens.ts`; hex from `@adobe/spectrum-tokens` 15.9.1 `src/color-palette.json`, light):
  - gray-25 = #ffffff.
  - gray-300 = #dadada, **1.40:1 vs white**. **The 2px default border does not meet 3:1.**
- **Hover:** `baseColor` bumps one palette stop (`nextColorStop`), so gray-400 #c6c6c6 (1.71:1). Focus-within → gray-900. Disabled → `disabled` token.
- No `isQuiet` on the S2 TextField. Spectrum 1 had a quiet (underline) variant; that history is not re-verified here.
- No S2 boundary-contrast rationale found: **unverified** how Spectrum 2 claims 1.4.11 for the resting field.

### 8. GOV.UK Design System (govuk-frontend 6.6.0)
- **Default:** outlined. `.govuk-input{… border: 2px solid; border-color: var(--govuk-input-border-colour, #0b0c0c)}`, **19.59:1** vs white.
  - No background declared, so it renders the UA default field colour (white in a light scheme): outlined-opaque in practice.
  - Focus: 3px yellow outline plus an inset 2px black shadow (a thicker black border).
- **Disabled:** `opacity: .5; background-color: transparent`. **Disabled is transparent.**
- **No alternative appearances.**
- The "We've made the GOV.UK Design System more accessible" post (2019-07-29, https://designnotes.blog.gov.uk/2019/07/29/weve-made-the-gov-uk-design-system-more-accessible/) covers the focus-border thickening for WCAG 2.1 non-text contrast. It does not cover resting borders.
- The text-input page (https://design-system.service.gov.uk/components/text-input/) has research notes on prefixes and suffixes ("some users have been observed clicking on prefixes"). It has no research on boundaries.

### 9. USWDS (3.14.0)
- **Default:** outlined. `.usa-input{border-width:1px; border-color:#565c65; border-style:solid; …}` (base-dark), **6.74:1** vs white.
  - No background declared, so the UA default field colour applies (outlined-opaque in practice).
- **Disabled:** solid `background-color: #c9c9c9`, `color: #454545`. Forced colours: `border: 2px solid GrayText`.
- **No alternative appearances.**

### 10. AWS Cloudscape (design-tokens 3.0.120, visual refresh)
- **Default:** outlined-opaque.
  - `color-background-input-default` light #ffffff, dark #161d26. That equals `color-background-layout-main`.
  - `color-border-input-default` light **#8c8c94, 3.34:1** vs white; dark #656871, 3.05:1 vs #161d26. Description: "The default border color of form inputs."
- **Disabled:** solid `color-background-input-disabled` #ebebf0 (dark #1b232d).
- **Contexts:** top-navigation sets input bg #161d26 in both modes. That is a context re-skin rather than a transparent field.
- **No alternative appearances.**

### 11. Apple HIG / platforms (web n/a)
- The HIG Text fields page (JSON at https://developer.apple.com/tutorials/data/design/human-interface-guidelines/text-fields.json) gives **no guidance on border or fill**.
- **UIKit:** "The default value for this property is [`none`]. If the value is set to the [`roundedRect`] style, the custom background image … is ignored" (https://developer.apple.com/documentation/uikit/uitextfield/borderstyle-swift.property). **The default iOS text field has no drawn boundary at all.** It relies on placement (table/list cells, forms) and the caret.
- **SwiftUI:** `.automatic` is "the recommended style based on the current platform and the text field's context". `.roundedBorder` is opt-in.
- This is the clearest real-world use of the W3C "other visual way to identify the control" route.

### 12. shadcn/ui (new-york-v4 registry, https://ui.shadcn.com/r/styles/new-york-v4/input.json)
- **Default: outlined-transparent.** `border border-input bg-transparent … shadow-xs … disabled:opacity-50 … dark:bg-input/30`.
- **Border contrast:** `--input` (neutral, https://ui.shadcn.com/r/colors/neutral.json) light oklch(0.922 0 0) ≈ #e5e5e5, **1.26:1 vs white**. **It does not meet 3:1.** Dark `--input` is oklch(1 0 0 / 15%).
- **The only system in the set whose default fill is truly transparent (prism3's choice), and it fails the boundary contrast prism3 requires.**
- Disabled: opacity 0.5 (alpha).

### 13. Radix Themes (3.3.0)
- **Default: `surface`** (`text-field.props.js`: `variant … values: ["classic","surface","soft"], default: "surface"`).
- **Surface** (`styles.css`):
  - `background-color: var(--color-surface)` = rgba(255,255,255,0.85) in light, a **translucent** white.
  - `box-shadow: inset 0 0 0 1px var(--gray-a7)`. #00000031 over white ≈ #cecece, **1.57:1**. **It does not meet 3:1.**
  - Disabled/read-only: `gray-a2` overlay plus `gray-a6` border (alpha).
- **Classic:** same surface fill with `box-shadow: var(--shadow-1)`.
- **Soft:** `background-color: var(--accent-a3)`, border width 0 (filled, alpha tint, no border).

---

## Tally (13 systems)

Default appearance:

| Default | Count | Systems |
|---|---|---|
| **Outlined-opaque** (border plus page-coloured/white fill) | **9** | Fluent 2, Atlassian, Polaris, Primer, Spectrum 2, GOV.UK*, USWDS*, Cloudscape, Radix (85% white) |
| **Filled** | **2** | Material 3 (Compose default; the web docs take no side), Carbon |
| **Outlined-transparent** | **1** | shadcn/ui |
| **Underline** | **0** | (Fluent offers it as an option; Material deprecated it after research) |
| **No boundary** | **1** | Apple UIKit (`borderStyle = .none`) |

\* GOV.UK and USWDS declare no background and inherit the UA field colour.

Of the systems with non-default variants: Material outlined is transparent; Fluent underline is transparent; Atlassian subtle and Fluent filled have no resting border.

How each system meets 1.4.11 for the resting boundary (light theme, vs white or the default page):

- **Full border ≥3:1 (5):**
  - GOV.UK 19.6
  - USWDS 6.7
  - Polaris 3.45, but only 3.06 on its own #f1f1f1 page
  - Cloudscape 3.34
  - Atlassian 3.24
  - Material *outlined* 4.3–4.6 could be added, but it is not the default.
- **A strong bottom edge carries the 3:1 while the fill or other sides stay below it (3):**
  - Material filled: indicator 8.9, fill 1.23
  - Carbon: bottom 3.32 vs page and 3.02 vs field, fill 1.10; Carbon states 3:1 as a token contract
  - Fluent outline: bottom 6.2, sides 1.53
- **Default boundary <3:1 with no stated alternative cue (4):**
  - Primer 1.43
  - Spectrum 2 1.40
  - shadcn 1.26
  - Radix 1.57
- **No boundary by design (1):** Apple UIKit.

The W3C Understanding doc for 1.4.11 (https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) explicitly permits these routes:
- "does not require that controls have a visual boundary indicating the hit area."
- A boundary "is only required when there is no other visual way to identify the presence of the control."
- "Text inputs that have no border and are differentiated only by a background color must have a 3:1 contrast ratio."
- Adjacent colour for a white-interior bordered input "would be the white external background."
- Disabled controls are exempt.

Hover: 3 systems use a translucent wash (Material state layer 0.08, Radix alpha overlays, Atlassian subtle). The rest use a solid shift: Carbon #e8e8e8, Polaris #fafafa plus a darker border, Atlassian standard #f8f8f8, Fluent border-only, Spectrum one palette stop.

Disabled: alpha or transparent is common:
- Material 4%, Polaris 5% black, Atlassian alpha, Radix gray-a2, shadcn and GOV.UK opacity 0.5, Fluent and GOV.UK transparent background.

Solid disabled fills: USWDS #c9c9c9, Cloudscape #ebebf0, Primer #eff2f5, Carbon (keeps `$field`).

---

## Usability evidence (primary only)

1. **Google Material research, Nov 2016 – Feb 2017.** This is the only field-specific primary study found.
   - Sources: the Google Design article (https://medium.com/google-design/the-evolution-of-material-designs-text-fields-603688b3fe03) returned **HTTP 403** to fetch. Its content here comes from search-result summaries only: two studies, ~158 + 400 participants, enclosed/box fields favoured over line-style. **Treat the numbers as unverified until captured.**
   - The verified primary statement is MDC-iOS: outlined and filled "perform the best by a large margin"; underline "tested poorly in Material Research's user testing" (link above).
   - **Implication:** an enclosed shape (filled or outlined) beats underline. The study is not evidence for filled over outlined, and it did not test transparent vs page-coloured fill.
   - A known critique (Adam Silver, Smashing Magazine, 2021) says only float-label variants were tested. That is secondary, not used.
2. **NN/g, "Flat UI Elements Attract Less Attention and Cause Uncertainty"** (Kate Moran, 2017-09-03, https://www.nngroup.com/articles/flat-ui-less-attention-cause-uncertainty/).
   - Eyetracking, n = 71. Weak-signifier pages took ~22% longer, with ~25% more fixations.
   - **The tested elements were buttons, links, tabs and sliders, not form fields.** This is adjacent evidence only: weak boundaries cost time.
3. **NN/g form guidance** (Whitenton, 2016, https://www.nngroup.com/articles/web-form-design/) says nothing on field borders or fill. No NN/g field-boundary study was found.
4. **GOV.UK** publishes no boundary or fill research. Its stance is implicit in the 2px near-black border, plus the 2019 focus-contrast change.

---

## What this implies for prism3's transparent default (raw read for the owner)

- **The transparent fill is a minority as a literal default** (1 of 13: shadcn). Material outlined is the other example, and it is not the default.
  - **But it is visually the majority.** 9 of 13 ship a border around a fill equal to the page colour. On the default page that is indistinguishable from transparent. The difference appears only on tinted, inverse or brand grounds, which is exactly where prism3's rationale applies: no off-register white box.
  - Cloudscape's top-navigation context and Carbon's layer alternation show what systems with opaque fills do instead. They re-skin the field per ground; prism3's transparent approach avoids that bookkeeping.
- **The border-as-boundary contract is the right one, and the field's own data shows why "worst-case ground" matters.**
  - Systems that meet 3:1 with a mid-grey border sit at 3.2–3.5:1 against white: Atlassian 3.24, Cloudscape 3.34, Polaris 3.45. They drift to ~3.0 on their own off-white grounds (Polaris 3.06 on #f1f1f1; Carbon 3.02 vs field). One step darker and they fail.
  - None of them publishes a worst-case-ground rule. Carbon comes closest, with per-layer field/border token pairs.
  - prism3's "≥3:1 against the darkest permissible ground" is **stricter than every system surveyed**. That is defensible, not an outlier, given W3C defines the adjacent colour as the external background.
- **Four well-known systems (Primer, Spectrum 2, shadcn, Radix) ship sub-3:1 resting borders** with no stated alternative cue.
  - "Everyone uses a light border" is not evidence the light border passes.
  - shadcn, the only transparent-default system, is among them. prism3's pairing of transparent fill with a guaranteed 3:1 border is the combination nobody else in the set ships.
- **Alternative already sanctioned by the field:** a weak outline plus a strong bottom edge (Fluent, Carbon v12, Material filled). It meets 3:1 on one edge while keeping a light look. Worth naming to the owner as the known alternative if a full ≥3:1 border reads too heavy on some brands.
- **Hover as an alpha wash** has precedent in Material's state layer (0.08) and Radix.
- **Solid, exempt disabled fill** is the minority choice: USWDS, Cloudscape, Primer. Most use alpha or opacity. It is permitted either way (1.4.11 exempts disabled controls).
- **Vault gap confirmed:** components/text-field.md says "outline" but never states the fill (page colour vs transparent) or the ground the 3:1 is measured against. Those are the two things #38 needs a POV on. The Carbon line at 130 is the only boundary-contrast claim, and it is marked external.

## Open items / unverifiable

- m3.material.io guideline wording (JS shell) and the Google Design Medium article (403). Both need a manual `_source-text/` capture before anyone quotes the study numbers.
- Spectrum 2 and Primer: no published rationale for sub-3:1 resting borders found.
- Apple HIG has no fill/border guidance. iOS facts come from the UIKit/SwiftUI API docs only.
- GOV.UK and USWDS resting fill is inferred (no `background` declared, so the UA default applies), not declared.
