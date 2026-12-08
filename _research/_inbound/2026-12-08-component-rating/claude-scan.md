# Rating component: field scan (raw)

**A single-agent scan for knowledge-base issue #67, run 2026-12-08. Raw output, not reviewed.** Claude only; there is no `external-agent.md` and no second agent has checked any claim here. Every source below was accessed on 2026-12-08. Where a claim is my reading of shipped source rather than a documented statement, it says **source reading**. Where a claim could not be read from a primary source, it says **UNVERIFIED**. Nothing was tested with a screen reader or in forced-colours mode; announcements described here are what the markup implies, not what a screen reader was heard to say.

Method: npm `latest` versions from the npm registry; package contents listed with the jsDelivr data API (`data.jsdelivr.com/v1/package/npm/<pkg>@<ver>/flat`) and read from `cdn.jsdelivr.net`. Shopify theme source read from `raw.githubusercontent.com` on `main`. Documentation pages read with a fetch tool. Contrast ratios computed with the WCAG 2.x relative-luminance formula against `#FFFFFF`, from the hex values in shipped source.

Background: the blocks-and-tiers run (`_research/_inbound/2026-11-18-blocks-and-tiers/claude.md` §C) lists Rating in the Hero *proof* region, the Product detail buy box (*title / price / rating*) and the Reviews section (*summary (average, distribution)*), and names it as a first-wave component brief the catalogue lacks.

---

## 0. Who ships what (2026-12-08)

| System | Rating? | Evidence |
|---|---|---|
| W3C WAI-ARIA APG | Two **examples**, not a pattern: a rating built on the Radio Group pattern, and a rating built on the Slider pattern | https://www.w3.org/WAI/ARIA/apg/patterns/radio/examples/radio-rating/ and https://www.w3.org/WAI/ARIA/apg/patterns/slider/examples/slider-rating/ (both "Page last updated: 12 August 2025") |
| MUI (`@mui/material` 9.6.0) | Yes, `Rating` — input and read-only in one component | https://mui.com/material-ui/react-rating/ ; `Rating/Rating.js` on jsDelivr |
| Ant Design (`antd` 6.7.3) | Yes, `Rate`, over `@rc-component/rate` ~1.0.2 | https://ant.design/components/rate ; `es/rate/*`, `@rc-component/rate@1.0.2/es/{Rate,Star}.js` |
| Ark UI (`@ark-ui/react` 5.40.1) / Zag (`@zag-js/rating-group` 1.49.1) | Yes, `RatingGroup` | https://ark-ui.com/docs/components/rating-group ; `@zag-js/rating-group@1.49.1/dist/rating-group.connect.mjs`, `rating-group.machine.mjs` |
| Chakra UI (`@chakra-ui/react` 3.38.0) | Yes, `RatingGroup` (links to Ark's docs; Root prop "The unique identifier of the machine") | https://chakra-ui.com/docs/components/rating ; `dist/esm/components/rating-group/` |
| Fluent 2 (`@fluentui/react-rating` 9.4.9) | Yes — **two components**: `Rating` (input) and `RatingDisplay` (display), sharing `RatingItem` | `dist/index.d.ts`, `lib/components/{Rating,RatingDisplay,RatingItem}/*.js` |
| Base Web (`baseui` 18.2.0) | Yes, `StarRating` and `EmoticonRating` | `rating/star-rating.js`, `rating/emoticon-rating.js` |
| Atlassian (`@atlaskit/rating` 4.2.5, published 2026-11-10) | A package exists, tagged `platform-labs` in its `package.json` (`"website": {"tags": ["platform-labs"], "name": "Rating"}`); **no page on atlassian.design** (`/components/rating` returns 404) | `package.json`, `dist/es2019/components/{rating,rating-group,star}.js` |
| Adobe Spectrum CSS (`@spectrum-css/rating` 6.2.0) | Yes, CSS component (themes: spectrum, spectrum-two, express) | `stories/template.js`, `embed/S_Star_18_N@2x.svg`, `embed/S_StarOutline_18_N@2x.svg` |
| Adobe React Spectrum S2 (`@react-spectrum/s2` 1.9.0) / React Aria Components (1.23.0) | No — no rating file in either package | jsDelivr listings |
| Spectrum guidelines site | **UNVERIFIED** — https://spectrum.adobe.com/page/rating/ returned 404 | — |
| Carbon core (`@carbon/react` 1.122.1, `@carbon/web-components` 2.69.0) | No | jsDelivr listings |
| Carbon for IBM.com (`@carbon/ibmdotcom-web-components` 2.65.0) | Yes, `c4d-star-rating` — **display only** | `es/components/star-rating/star-rating.{d.ts,js}` |
| Shopify Polaris (`@shopify/polaris` 13.9.5; App Home web components v2.0) | No — not in the React package, not in the web-components index | jsDelivr listing; https://shopify.dev/docs/api/app-home/web-components.md |
| Primer (`@primer/react` 38.48.0) | No | jsDelivr listing |
| Material Web (`@material/web` 2.5.0) | No | jsDelivr listing. m3.material.io not read; Material 3's guideline position **UNVERIFIED** |
| Shopify Dawn 16.2.0 | Display only, in `snippets/card-product.liquid` (and product info) | https://raw.githubusercontent.com/Shopify/dawn/main/snippets/card-product.liquid ; `assets/component-rating.css` ; `locales/en.default.json` |
| Shopify Horizon 4.5.0 | Display only, `blocks/review.liquid` (styles: shaded, outline, single) | https://raw.githubusercontent.com/Shopify/horizon/main/blocks/review.liquid ; `locales/en.default.json` |

**Reading:** product systems mostly lack it (Polaris, Primer, Carbon core, Spectrum S2/RAC). It is in the general-purpose React kits (MUI, Ant, Ark/Chakra, Base Web, Fluent) and on the marketing/commerce surfaces (Carbon for IBM.com, Dawn, Horizon), and the commerce surfaces ship **display only**.

---

## 1. Input semantics

### APG radio rating (12 Aug 2025)
- "Following is an example of a rating input that demonstrates the Radio Group Pattern." "The rating is indicated by the number of stars selected by the user."
- `radiogroup` container with `aria-labelledby`; each star `role="radio"` with `aria-checked`; `aria-label` "identifies the number of stars associated with the radio button".
- Keyboard: Tab "Moves focus to the checked `radio` button"; Space checks; Down/Right "Moves focus to and checks the next `radio` button"; Up/Left the previous.
- "The state where a radio is not checked only occurs on page load." — i.e. no way back to "no rating" once set.
- Focus ring "has a width of 2 pixels and at least 2 pixels of spacing between it and the star borders"; in high contrast, "the color of the borders are synchronized with the color of the text content"; the SVG "needs to have the CSS `forced-color-adjust` property set to `auto`".
- "The code in this example is not intended for production environments."

### APG slider rating (12 Aug 2025)
- "a rating input that demonstrates the Slider Pattern", 0–10 satisfaction.
- `role="slider"`, `aria-valuenow`, `aria-valuetext` ("When the value is `0`, `1`, or `10`, provides the name of the value"), `aria-valuemin="0"` — "0 indicates a rating value has not yet been set", `aria-valuemax="10"`.
- Page Up/Down move two steps; Home/End to min/max.
- **The selection rule:** "For inputs with seven or fewer choices, another pattern that could be used is radio group"; "when there are more than seven choices, other patterns provide additional keyboard commands"; it "employs a slider because it enables users to choose from ten rating values."

### MUI Rating 9.6.0
- Docs: accessibility "relies on: A radio group with its fields visually hidden. It contains six radio buttons, one for each star, and another for 0 stars that is checked by default." "Be sure to provide a value for the `name` prop that is unique to the parent form." Labels with real text ("1 Star", "2 Stars"). "A visually distinct appearance for the rating icons."
- Keyboard: "Because the rating component uses radio buttons, keyboard interaction follows the native browser behavior."
- Read-only: it "has a role of "img", and an aria-label that describes the displayed rating." "The read only rating is not focusable."
- `precision` — "the minimum increment value change allowed"; `highlightSelectedOnly` "to restore the natural behavior" of a radio group (only the selected icon highlighted).
- Source: `defaultLabelText(value)` returns `` `${value || '0'} Star${value !== 1 ? 's' : ''}` `` — so a read-only 4.5 announces "4.5 Stars", **no "out of 5"** (source reading). `emptyLabelText` default `'Empty'`. `role: readOnly ? 'img' : null`.
- With `precision < 1`, each star renders `1/precision` radio inputs (precision 0.5 → 10 radios for 5 stars) (source reading).
- Colours: filled `#faaf00`; empty `palette.action.disabled` = `rgba(0, 0, 0, 0.26)` in the light palette (`styles/createPalette.js`). Computed on white: `#faaf00` 1.88:1; the empty colour composites to ≈`#bdbdbd`, 1.88:1; **filled vs empty ≈ 1.0:1** — the state is carried by glyph shape (`Star` vs `StarBorder`) and hue only.

### Ant Design Rate 6.7.3 / `@rc-component/rate` 1.0.2
- API: `allowClear` "Whether to allow clear when click again" (default `true`); `allowHalf` (default `false`); `character` (default `<StarFilled />`); `count` (default 5); `disabled` "If read only, unable to interact"; `keyboard` (default `true`, since 5.18.0); `tooltips` per character; `size`.
- No accessibility section on the page.
- Source reading (`Star.js`): each star is a `div role="radio"` with `aria-checked: value > index`, `aria-posinset`, `aria-setsize`, `tabIndex 0`, **no accessible name**; every star up to the value reports checked, so several radios are checked at once. The root is a `ul` with `tabIndex 0` and the arrow-key handler (`Rate.js`), with no `radiogroup` role. Arrow direction reverses when `direction === 'rtl'`.
- Read-only is expressed as `disabled`.
- Colours (`es/rate/style/index.js`): `starColor: token.yellow6` (`#FADB14`, seed), `starBg: token.colorFillContent`; `starHoverScale: 'scale(1.1)'`. `#FADB14` on white: 1.38:1.

### Ark UI RatingGroup 5.40.1 / Zag 1.49.1
- Anatomy: `Root`, `Label`, `Control`, `Item` (with `ItemContext`), `HiddenInput`. Props: `allowHalf` ("Whether to allow half stars"), `count` (default 5), `readOnly`, `disabled`, `translations`.
- Keyboard (docs): ArrowRight "Moves focus to the next star, increasing the rating value based on the allowHalf property"; ArrowLeft the reverse; Enter "Selects the focused star".
- Source reading (`rating-group.connect.mjs`): control `role="radiogroup"`, `aria-orientation="horizontal"`, `aria-labelledby`, `aria-invalid`, `aria-readonly`; each item `role="radio"`, **`aria-roledescription: "rating"`**, `aria-label` from `translations.ratingValueText` (default `` `${index} stars` ``), `aria-checked`, `aria-posinset`, `aria-setsize`. Keys resolved with `getEventKey(event, { dir })` (RTL-aware); ArrowUp maps to ARROW_LEFT, ArrowDown to ARROW_RIGHT; Home and End. With `allowHalf`, arrows step 0.5.
- Read-only uses the same radiogroup with `aria-readonly` — not an image.

### Chakra RatingGroup 3.38.0
- Props `count` (5), `size` (`md`), `colorPalette` (`gray`), `allowHalf`, `readOnly`; `HiddenInput` with `name`, `form`, `required`. Same Zag machine (source: `dist/esm/components/rating-group/`).

### Fluent 2 `@fluentui/react-rating` 9.4.9
- `Rating`: "a wrapper for one or more rating items that will be used to set a rating value." Props: `color` (`brand | marigold | neutral`, default `neutral`), `defaultValue`, `iconFilled`, `iconOutline`, `itemLabel` (default `` (rating) => `${rating}` ``), `max` (default 5, "Must be a whole number greater than 1"), `name`, `onChange`, `step` (`0.5 | 1`, default 1), `size` (default `extra-large`), `value`.
- `RatingDisplay`: "used to display a rating value as well as the label for the rating." Props: `color`, `compact` ("Renders a single filled star, with the value written next to it"), `count` ("The number of ratings represented by the rating value. This will be formatted with a thousands separator (if applicable) and displayed next to the value"), `icon` (default `StarFilled`), `max`, `size` (default `medium`), `value`. Slots `valueText`, `countText`.
- Source reading (`useRatingDisplay.js`): root `role: 'img'`; every `RatingItem` `aria-hidden`; `valueText` and `countText` are `aria-hidden` spans whose ids become the root's `aria-labelledby` when no `aria-label` is given. So the default name is the value and count numbers ("4.6 1,284"), **with no scale and no noun** unless the author passes `aria-label`. `count?.toLocaleString()`.
- Source reading (`useRating.js`, `useRatingItem.js`): input root `role: 'radiogroup'`; each item renders native `<input type="radio">` — a second radio for the half value when `step === 0.5`; display value rounded `Math.round(value * 2) / 2`.
- Colours (`useRatingItemStyles.styles.raw.js`): neutral `tokens.colorNeutralForeground1`; brand `colorBrandForeground1`; marigold `colorPaletteMarigoldBorderActive`; unselected filled appearance `colorNeutralBackground6`; `@media (forced-colors: active)` sets the unselected star to `Canvas` with a `CanvasText` stroke. Token hex values not resolved.

### Base Web StarRating 18.2.0
- Source reading: root `role="radiogroup"`; each star `role="radio"`, **`title: "rating"` as its only name** (every star named "rating"), `aria-checked: x <= value` (several checked at once), `aria-disabled: readOnly`, roving `tabIndex`; Up/Left decrease, Down/Right increase. Also ships `EmoticonRating`.

### Atlassian `@atlaskit/rating` 4.2.5 (labs)
- Source reading: native visually hidden `<input type="radio">` per star inside a `<label>` with a visually hidden text label and a Tooltip; an extra hidden "empty" radio labelled with the hard-coded English string **"Star Rating"** until the first selection; no `fieldset` or `radiogroup` wrapper. Checked star `transform: scale(1.2)` with an `@atlaskit/motion` transition.
- Glyphs: `@atlaskit/icon/core/star-starred` and `star-unstarred` — two per-glyph icons, same colour `var(--ds-icon-accent-yellow, #B38600)`. `#B38600` on white: 3.32:1.

### Spectrum CSS Rating 6.2.0
- Source reading (`stories/template.js`): **one native `<input type="range" min="0" max={max}>`** with `aria-label="Rating"` underneath the stars, i.e. the slider model, one tab stop; star icons `Star` and `StarOutline` from the workflow set (`spectrum-Rating-starActive` / `-starInactive`); classes `is-readOnly`, `is-disabled`, `is-focused`, `--emphasized`. No half-star state in the template.

---

## 2. Display semantics

### Carbon for IBM.com `c4d-star-rating` 2.65.0 (source reading)
- Props: `rating`, `star-count` (default 5, clamped to `maxStarCount` 10), `label` ("The text to display beside the rating"), `label-href` ("An optional href for the label"), `tooltip` ("Also used as an accessible label for the stars"), `disableTooltip` ("Disables the visible tooltip without removing accessibility text").
- Default accessible label: `` `${this.rating} out of ${this.starCount} stars` ``, set as `aria-label` on a **`<figure>`** wrapping the stars.
- Fill thresholds per star: `fill >= 0.75` → `star--filled`; `fill >= 0.25` → `star` + `star--half` layered; else `star`. Three Carbon icons: `star/16`, `star--half/16`, `star--filled/16`.

### Shopify Dawn 16.2.0 (source reading)
- `div.rating role="img"` with `aria-label` from `accessibility.star_reviews_info` = "{{ rating_value }} out of {{ rating_max }} stars"; the visible stars are a `::before` of `'★★★★★'` (font-family `Times`) with a `linear-gradient` background clipped to text: filled `rgb(var(--color-foreground))`, empty `rgba(var(--color-foreground), 0.15)`.
- Visible value text `4.6 / 5` is `aria-hidden` and `display: none` by default; count `(1284)` `aria-hidden` plus a visually hidden "{count} total reviews".
- Half-star rounding: decimal 0.3–0.7 → half; > 0.7 → full.
- `@media (forced-colors: active)`: `.rating { display: none }`, `.rating-text { display: block }` — stars hidden, the numeric text shown.
- Nothing renders when `metafields.reviews.rating` is blank.

### Shopify Horizon 4.5.0 (source reading)
- `blocks/review.liquid`: styles `shaded` / `outline` / `single` (one star plus the number); SVG `<symbol id="star">`, half star by `linearGradient id="half"` with a 50% stop; empty fill `rgb(var(--star-fill-color-rgb) / var(--opacity-20))` or transparent for outline.
- The label is `aria-label="{{ 'accessibility.rating' | t: rating: rating }}"` on `<div class="rating">` **with no role**; each star SVG `role="presentation"`. A name on a generic `div` is not supported by ARIA 1.2 (naming prohibited on `generic`), so the label is likely not exposed. Not tested.
- Locale: `"rating": "Rating of this product is {{ rating }} out of 5"` — **hard-coded "out of 5"** while the block reads `scale_max` from the metafield.
- Count rendered as "{{ rating_count }} reviews".
- Nothing renders when the rating is blank.

### Shopify data model
- Metafield type `rating`: "A rating measured on a specified scale." Example `{"value": "3.5", "scale_min": "1.0", "scale_max": "5.0"}`; "Validations are required for ratings and support `min` and `max`." (https://shopify.dev/docs/apps/build/custom-data/metafields/list-of-data-types). Themes read `product.metafields.reviews.rating` and `reviews.rating_count` (source, above); the page itself does not document the `reviews.*` namespace.

### Google structured data, review snippet
- AggregateRating: "At least one of ratingCount or reviewCount is required." `bestRating`: "If bestRating is omitted, 5 is assumed." `worstRating`: "If worstRating is omitted, 1 is assumed." Self-serving reviews of LocalBusiness/Organization are not eligible. (https://developers.google.com/search/docs/appearance/structured-data/review-snippet; no page date shown.)

---

## 3. Research: count and distribution

### Baymard, "Always Show the Number of User Ratings in List Items (5% Don't)" — Edward Scott, 29 Aug 2023, "Updated with new data in 2025"
- https://baymard.com/blog/user-perception-of-product-ratings
- Without the count, "a substantial number of participants distrusted the validity of user ratings averages."
- "from 25% of sites having this issue in 2015 to only 5% in 2022."
- "a 4.5-star average based on 5 reviews is quite different from a 4.5-star average based on 1,000 reviews."
- Survey, five rounds, "over 5,170 respondents in total": "nearly twice as many respondents favor a product with a 4.5-star average rating" with more ratings over a 5-star product with fewer.
- "users see safety in numbers."

### Baymard, ratings distribution summary — Edward Scott, published 8 Aug 2017, "Updated with new data in 2025"
- https://baymard.com/blog/user-ratings-distribution-summary
- "95% of users relied on reviews to learn more about products"; "the ratings distribution UI was the most utilized feature of the reviews section."
- "43% of the world's 60 top-grossing e-commerce sites" lack a distribution UI.
- An average-plus-count UI ("4.5-stars based on 242 ratings") "aren't enough and don't replace actual ratings distribution summaries."
- The summary should be graphical ("normally horizontal bar charts"), act as "'star' filters", be "exposed or expanded by default", use "or" radio-button logic, and be hidden with "only 5 or fewer reviews".
- **UNVERIFIED** (search-result text only, not read on a page): product-list benchmark figures of 14% omitting the count next to the average and 68% showing both; 64% of sites not weighting count in sort-by-rating.

---

## 4. Contrast — WCAG 2.2 Understanding 1.4.11 Non-text Contrast

https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html

- SC: "Parts of graphics required to understand the content, except when a particular presentation of graphics is essential".
- Star ratings are named directly: "Non-text information within controls that uses a change of hue alone to convey the value or state of an input, such as a 1-5 star indicator with a black outline for each star filled with either yellow (full) or white (empty) is likely to fail the Use of color criterion rather than this one."
- Figure 6 (pass): "using either a solid fill to indicate a checked-state that has contrast, or a thicker border as well as yellow fill."
- Figure 7 (fail): the yellow/white-fill stars fail 1.4.1; "The second example fails the Non-text contrast criterion due to the yellow ( #FFF000 ) to white contrast ratio of 1.2:1."
- Not required for understanding when "A graphic with text embedded or overlaid conveys the same information, such as labels and values on a chart" or "The information is available in another form"; the test procedure excludes "graphics which have visible text for the same information".

Computed on `#FFFFFF`: MUI `#faaf00` 1.88:1; MUI empty ≈`#bdbdbd` 1.88:1; Ant `#FADB14` 1.38:1; Atlassian `#B38600` 3.32:1.

---

## 5. Icons and half stars

| Source | Glyphs | Half-star method |
|---|---|---|
| Carbon for IBM.com | `star`, `star--half`, `star--filled` (three glyphs) | dedicated half glyph layered over the outline |
| Atlassian labs | `star-starred`, `star-unstarred` | none |
| Spectrum CSS | `Star`, `StarOutline` | none in the template |
| MUI | `Star`, `StarBorder` (default icons) | filled icon clipped by `width` percentage |
| Fluent | `StarFilled` (display default); `iconFilled` / `iconOutline` (input) | `lowerHalf` / `upperHalf` styles on two layered icons |
| Dawn | text `★` | gradient clipped to text |
| Horizon | one SVG `<symbol>` | `linearGradient` 50% stop |

Not checked: whether any of these mirrors the half star in RTL. A half glyph (Carbon) or a left-to-right gradient (Horizon, Dawn) fills the left half regardless of direction unless mirrored; that is a reading of the markup, **not tested**.

---

## 6. Open / unverified

- Spectrum's guideline page for Rating (404). React Spectrum v3 not checked.
- Material 3's position (m3.material.io not read). Android's platform `RatingBar` not read.
- Apple HIG has no rating control page that I located; not checked further.
- Native radio arrow-key direction under `dir="rtl"` in each browser — not checked.
- Screen-reader output for every pattern above — not tested.
- Baymard benchmark sub-figures listed in §3 as UNVERIFIED.
