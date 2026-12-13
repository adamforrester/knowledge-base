---
okf_version: "0.1"
type: component-brief
title: Rating
description: The star rating, studied as the two components the field ships under one name — an input that sets a score and a display that reports an average. A single-agent brief from the blocks-and-tiers first wave. It splits the input (`Rating`, a native radio group of whole stars, a slider past seven choices) from the display (`RatingDisplay`, one image with a complete name, the number and the count beside it), refuses half-star input, clears an optional rating with an explicit button, never shows five empty stars for "no ratings", draws the stars in the neutral foreground colour by default, carries filled-versus-empty by shape and 3:1 contrast rather than hue, and draws star glyphs from the icon set per glyph.
tags: [components, form, commerce]
category: Commerce
status: stable
aliases: [rate, star-rating, rating-group, rating-display, review-stars, stars]
last-audited: 2026-12-08
timestamp: 2026-12-13
---

# Rating

> A row of stars does two unrelated jobs. On a review form it is an input: one person sets a score. On a product card it is a report: the average of everyone's scores, which means nothing without the number of people behind it. The general-purpose kits ship one component and flip it between the two with a `readOnly` flag, which quietly changes its role from a radio group to an image. The commerce surfaces, where most ratings are seen, ship only the report. We split them: **an input and a display, `Rating` and `RatingDisplay`, with different semantics, props and precision** (§13). We take positions on the input's ARIA (native radios, whole stars, a slider past seven choices, an explicit Clear on an optional rating), on what the display must say ("4.6 out of 5 stars, 1,284 reviews", never "4.6 Stars"), on what an unrated product shows (nothing, not five empty stars), on colour (the neutral foreground by default, which a brand may remap) and on contrast (shape and luminance carry filled versus empty, never hue alone).

---

## 1. Framing

A Rating is a fixed scale of identical symbols, usually five stars, that either **captures one person's score** or **displays an aggregate score**. The two are the same picture and different components:

- **The input** owns a value the user sets. It is a single-select choice among a handful of ordered options, which is a radio group (see radio) with a specialised presentation. The APG ships it as an example of the Radio Group pattern, not as a pattern of its own: "an example of a rating input that demonstrates the Radio Group Pattern" (WAI-ARIA APG, radio rating example, updated 12 Aug 2025).
- **The display** owns no value and no interaction. It reports an average that is usually fractional (4.6), usually paired with a count (1,284), and it sits in product cards, buy boxes and hero proof regions. It is an image with a name, like any meaningful graphic.

**Who ships it is part of the finding.** Checked by package contents and docs on 2026-12-08: the product systems mostly don't — `@shopify/polaris` 13.9.5 and Polaris's web components (App Home v2.0), `@primer/react` 38.48.0, `@carbon/react` 1.122.1, `@react-spectrum/s2` 1.9.0 and React Aria Components 1.23.0 carry none. The general-purpose React kits do, as one component covering both jobs: MUI `Rating` (9.6.0), Ant Design `Rate` (6.7.3), Ark UI and Chakra `RatingGroup` (Ark 5.40.1, Chakra 3.38.0), Base Web `StarRating` (18.2.0). Spectrum ships a CSS-only Rating (`@spectrum-css/rating` 6.2.0) and Atlassian a labs package (`@atlaskit/rating` 4.2.5, tagged `platform-labs`, with no page on atlassian.design). **Fluent 2 alone splits the two**, as `Rating` and `RatingDisplay` sharing one `RatingItem` (`@fluentui/react-rating` 9.4.9). The marketing and commerce surfaces ship **display only**: Carbon for IBM.com's `c4d-star-rating` (2.65.0), and Shopify's Dawn (16.2.0) and Horizon (4.5.0) themes (`_research/_inbound/2026-12-08-component-rating/claude-scan.md`, §0).

That pattern is the blocks-and-tiers signal again. Rating appears in three of the commerce and marketing block families — the hero's proof region, the product detail buy box ("title / price / rating") and the reviews section ("summary (average, distribution)") — and the run names it as a first-wave brief the catalogue lacked (`_research/_inbound/2026-11-18-blocks-and-tiers/claude.md`, §C). Most of those placements are the display. (See 36-composition-tiers-and-sections.)

What a Rating **isn't**: a **Slider** for continuous or long scales (see slider), though the slider is the right input past seven choices (§6); a **Toggle Button** star that favourites an item ("star this repo" is a pressed state, not a score — see toggle-button); a **satisfaction survey** of labelled options (a radio group with words, see radio); or the **ratings distribution summary**, the bar chart of how many people gave each score, which belongs to the reviews section and composes progress bars and filters, not stars (§5).

## 2. Anatomy and parts

**Input**

- **Group label** — the question ("Rate this product", "How was your stay?"). Visible, and the radio group's accessible name.
- **Items** — one per point on the scale, each a native radio with a text label ("1 star" … "5 stars"), visually hidden, under a star glyph that is `aria-hidden`. Ark names the parts `Root`, `Label`, `Control`, `Item`, `HiddenInput`; Fluent names the item `RatingItem` with `selectedIcon`, `unselectedIcon` and its radio inputs as slots (`@fluentui/react-rating` 9.4.9 `index.d.ts`, source read in review, 2026-12-08).
- **Value text** — optional, visible: the word or number for the current choice ("4 — Good"). Ant's `tooltips` and Atlassian's per-star Tooltip do this on hover only; we put it in the layout, where touch and keyboard users see it too.
- **Clear** — a "Clear rating" button, present on an optional rating and absent on a required one (§3).
- **Helper and error text** — from the form field substrate (see text-field).

**Display**

- **Stars** — the scale, `aria-hidden` inside the image. Filled, partly filled, or empty per point.
- **Value** — the average as text ("4.6").
- **Count** — how many ratings or reviews ("1,284 reviews"), often a link to the reviews section.
- **Compact form** — one filled star, the value and the count. Fluent's `compact` ("Renders a single filled star, with the value written next to it") and Horizon's `single` style both ship it; it is the form that fits a dense product grid.

## 3. Properties / API

**Two components.** The input is `Rating`; the display is `RatingDisplay`, Fluent's names (§13). The evidence for the split is that almost nothing is shared beyond the glyphs:

| | Rating (input) | RatingDisplay |
|---|---|---|
| Role | `radiogroup` of radios | `img` |
| Value | whole number, user-set | any decimal, data-set |
| Precision | whole stars (below) | rounded to the half star for the glyphs; the text keeps one decimal |
| Own props | `label` (required), `disabled`, `name`, `required` from the form substrate; `onChange`, `defaultValue`, `itemLabel` | `count`, `countLabel`, `href`, `compact` |
| Focus | one Tab stop, arrows inside | none (the count link, if any, is its own Tab stop) |

The one-component kits pay for merging them. MUI's `readOnly` changes the role from radios to `img` and drops focus ("The read only rating is not focusable", MUI Rating docs, 9.6.0). Ark's `readOnly` keeps the radio group and adds `aria-readonly`, so a product card's average is announced as an unchangeable form control (Zag `rating-group.connect.mjs` 1.49.1, source reading). Ant expresses read-only as `disabled` ("If read only, unable to interact", Ant Design `Rate`, 6.7.3), which tells assistive tech the control is unavailable rather than informational. A read-only input is a display; we name it as one, and ship it as its own component (§13).

**Shared:** `value`, `max` (default 5; Fluent: "Must be a whole number greater than 1"; Carbon for IBM.com clamps at 10), `size`, and the two glyph props `icon` and `emptyIcon` (§11).

**Input props:**

- **No `step` — whole stars only.** MUI (`precision`), Ant (`allowHalf`), Ark/Chakra (`allowHalf`) and Fluent (`step: 0.5 | 1`) all offer half-star input. We don't offer it on the input. Half stars double the choices — MUI renders ten radios for five stars at precision 0.5, and Fluent a second radio per item — and the APG sets the line at seven: "For inputs with seven or fewer choices, another pattern that could be used is radio group", while "when there are more than seven choices, other patterns provide additional keyboard commands" (APG slider rating example, 12 Aug 2025). A ten-point scale is a slider, by the APG's own example. If a product genuinely needs 0.5 resolution, use the slider shape, not ten radios dressed as five stars.
- **`itemLabel(n)`** — the accessible name of each item. Default "1 star" / "N stars", pluralised by locale (§9). May carry meaning ("4 stars, Good").
- **Clearing is behaviour, not a prop.** An optional rating (not `required`) renders a visible "Clear rating" button that returns the value to none; a required one renders none. **Clicking the selected star again does nothing.** Ant ships it on by default (`allowClear`: "Whether to allow clear when click again", default `true`); it is invisible, unavailable to keyboard and touch users without discovery, and contradicts radio behaviour, where checking a checked radio does nothing. The APG accepts that "The state where a radio is not checked only occurs on page load"; MUI models "no rating" as a hidden checked radio labelled "Empty". Ours is the explicit button, which sits outside the radio group (§13).
- **`label`** (required: the question, visible, the group's accessible name), **`disabled`**, **`required`**, **`name`**, form integration — from the form substrate, as radio and slider inherit them (see radio §3); native radios submit with the form (MUI: "Be sure to provide a value for the `name` prop that is unique to the parent form").

**Display props:**

- **`count`** and **`countLabel`** — the number of ratings and what it counts. Fluent formats it ("formatted with a thousands separator"). `countLabel` exists because a rating and a review are different things: Google's AggregateRating takes `ratingCount` or `reviewCount` separately ("At least one of ratingCount or reviewCount is required", Google Search Central, review snippet, accessed 2026-12-08). Say what was counted.
- **`href`** — makes the count a link to the reviews. Carbon for IBM.com ships `label-href` ("An optional href for the label").
- **`compact`** — one star, value, count (§2).

## 4. States and variants

**Input runtime states:** rest, hover-preview (pointer only: the stars up to the pointer show filled without committing), focus-visible (on the focused item), checked, disabled, invalid, and **unset** (no radio checked — the initial state of an unanswered question). Read-only is not an input state; it is the display.

**Display states:** rated, and **unrated**. Unrated renders **nothing**, or a short "No reviews yet" where the layout needs the space held. It never renders five empty stars: an empty row reads as zero out of five, which is the worst possible score, not the absence of one. Dawn and Horizon both render nothing when the product's rating metafield is blank (scan, §2); Carbon for IBM.com clamps to `rating = 0` and draws empty stars, which is the failure (Carbon for IBM.com `c4d-star-rating`, source read in review, 2026-12-08).

**Variants:** `size`; `compact` (display). **Colour** is a token, not a variant: the stars draw in the **neutral foreground** (the text colour) by default, as Dawn does and as Fluent's `neutral` default does, and a brand may remap the star token (§6, §13). Fluent also offers `brand` and `marigold`; MUI, Ant and Atlassian default to a yellow.

## 5. Usage guidance

- **Use the input** when one person scores one thing on a short ordinal scale and the stars are a convention the audience already reads (product and service reviews).
- **Use the display** wherever an aggregate score informs a choice: product cards in a listing, the product detail buy box, a hero proof region.
- **Always show the count with the average.** Baymard's testing found that without it, "a substantial number of participants distrusted the validity of user ratings averages", and that "a 4.5-star average based on 5 reviews is quite different from a 4.5-star average based on 1,000 reviews"; and from its surveys: "In this latest survey, results indicate that, as in our 4 previous surveys (over 5,170 respondents in total), nearly twice as many respondents favor a product with a 4.5-star average rating from 57 users over a product with a 5-star average rating from just 4 users." (Baymard, Edward Scott, *Always Show the Number of User Ratings in List Items*, 29 Aug 2023, updated 2025). Count is not optional decoration; it is half the information.
- **Show the value as text too.** "4.6" beside the stars costs a few characters, survives forced-colours mode (Dawn hides the stars and shows the number there), carries the precision the half-star glyph rounds away, and takes the stars out of 1.4.11's scope (§6).
- **Don't use**
  - for a scale longer than seven points, or with half steps → **Slider**, the APG's own rating example for ten values (see slider);
  - for labelled opinions ("Very satisfied" … "Very dissatisfied") → **Radio group** with the words visible (see radio); stars carry no meaning a user can't infer, words do;
  - for favouriting or bookmarking → a **Toggle Button** with a star icon (see toggle-button);
  - for the breakdown of ratings by score → the reviews section's **distribution summary**. Baymard: an average plus a count ("4.5-stars based on 242 ratings") "aren't enough and don't replace actual ratings distribution summaries", which should be graphical, act as "'star' filters", and be hidden with "only 5 or fewer reviews" (Baymard, *Ratings Distribution Summary*, 8 Aug 2017, updated 2025). That is a section built from progress bars and filter controls (see progress), not a Rating variant.

## 6. Accessibility

**The input is a native radio group.** Stands on Radio (see radio §6): a `fieldset` and `legend`, or a `role="radiogroup"` labelled by the visible question, and one native `<input type="radio">` per whole star, visually hidden, with a text label. Keyboard is the radio model, and native inputs give it for free: "Because the rating component uses radio buttons, keyboard interaction follows the native browser behavior" (MUI Rating docs, 9.6.0). One Tab stop; Arrow keys move and check; Space checks the focused item. MUI, Fluent and Atlassian's labs package use native radios; the APG example uses ARIA radios on SVG.

Shipped ARIA implementations get this wrong often enough that native inputs are the default rather than a preference. Read in source on 2026-12-08 (scan, §1; source readings, not screen-reader tests):

- **Several radios checked at once.** Ant (`aria-checked: value > index`) and Base Web (`aria-checked: x <= value`) mark every star up to the value as checked. A radio group has one checked radio; this announces three "checked" radios for a three-star rating.
- **No names.** Ant's stars have no accessible name; Base Web names every star "rating" through `title`.
- **No group.** Ant's root is a `ul` with the key handler and no `radiogroup` role, and each star is its own Tab stop as well.
- **`aria-roledescription="rating"` on each radio** (Zag/Ark). It replaces "radio button" in the announcement, which removes the user's cue for how to operate it. Don't.

**Slider past seven choices.** The slider shape is a native `<input type="range">` or `role="slider"` with `aria-valuetext` ("4 stars", or the word), and "0 indicates a rating value has not yet been set" as the APG states for its 0–10 example. Spectrum CSS builds its Rating on a range input with `aria-label="Rating"`.

**The display is one image with a complete name.** `role="img"` on the container, every star `aria-hidden`, and an accessible name that states value, scale and count: **"4.6 out of 5 stars, 1,284 reviews"**. `img` makes its children presentational, so visible numbers inside it are read only through the name; keep the count *link* outside the image so it stays a focusable, named link. The shipped names show how easily the scale goes missing:

- MUI read-only: "4.5 Stars" (`defaultLabelText`) — no scale.
- Fluent `RatingDisplay`: the value and count spans' ids become `aria-labelledby`, so "4.6 1,284" — no scale and no noun, unless the author passes `aria-label`.
- Carbon for IBM.com: "4.6 out of 5 stars", but on a `<figure>`.
- Dawn: `role="img"`, "{rating} out of {max} stars", plus a visually hidden "{count} total reviews".
- Horizon: `aria-label` on a `div` with **no role**. ARIA 1.2 prohibits naming a generic element, so the label is likely never exposed; and its English string hard-codes "out of 5" while the block reads the scale from data (scan, §2).

**Contrast: shape and luminance, not hue.** WCAG's Understanding document for 1.4.11 uses star ratings as its example. A star row distinguished only by "yellow (full) or white (empty)" fill inside a black outline "is likely to fail the Use of color criterion"; pale yellow stars on white fail 1.4.11 at "1.2:1"; the passing examples use "a solid fill to indicate a checked-state that has contrast, or a thicker border as well as yellow fill" (Understanding SC 1.4.11, WCAG 2.2, accessed 2026-12-08). The field defaults fail this on white: MUI's filled `#faaf00` is 1.88:1 and its empty star (`rgba(0,0,0,0.26)`) also 1.88:1, so filled and empty are about 1:1 against each other and differ only in outline-versus-solid shape and hue; Ant's `#FADB14` is 1.38:1. Atlassian's `#B38600` reaches 3.32:1 (computed from shipped hex values; scan, §4). So:

- **Input:** the stars are the control's state indicator. The filled glyph reaches **3:1 against the background** through its fill or its outline — Figure 6 of the Understanding document passes "a thicker border as well as yellow fill", so the outline can supply the contrast — and the empty glyph's outline reaches 3:1 too. Filled differs from empty by **shape** (solid versus outline), never by fill colour alone.
- **Display:** when the value is visible as text, the stars are not "required for understanding" (the Understanding document's test excludes "graphics which have visible text for the same information"), so 1.4.11 does not bind them. We still hold the filled star to 3:1, by its fill or its outline (Figure 6), because the number is often small and the stars are what users scan; the empty star may be lighter.
- **Colour:** the default star colour is the neutral foreground, the text colour, so the filled star meets 3:1 on any ground the text itself is legible on, without an outline. A brand may remap the star token; a yellow star then needs a 3:1 outline (Figure 6) to pass on a light ground (§13).
- **Forced colours:** stars that use `currentColor` or system colours survive; Fluent maps the unselected star to `Canvas` with a `CanvasText` stroke, and the APG sets `forced-color-adjust: auto` on its SVG. A display that hides its stars in forced colours, as Dawn does, must show the number.

**Focus:** the APG's focus ring is "2 pixels and at least 2 pixels of spacing" from the star. With visually hidden radios the focus ring is drawn on the visible star of the focused item; test that it appears.

**Target size:** stars sit edge to edge, so each needs a 24 by 24 CSS px target (2.5.8) or spacing that provides it; the glyph itself is usually smaller.

**WCAG SCs:** 1.1.1 (display name), 1.3.1 (group and label), 1.4.1 (state not by hue), 1.4.11 (input state; display stars without text), 2.1.1, 2.4.7, 2.5.8, 3.3.2 (the question as label), 4.1.2.

## 7. Content guidelines

- **The input's label is the question**, not "Rating": "How would you rate this product?" Atlassian's labs package hard-codes the English label "Star Rating" on its hidden empty radio; that is both a non-question and untranslatable.
- **Item labels count stars, and may name them.** "1 star" … "5 stars" is the floor (MUI, Zag defaults). Words help when the scale has them ("1 star, Poor" … "5 stars, Excellent"); show the word for the current value as visible value text if you use it.
- **The display's name is a sentence a listener can use**: value, scale, count, noun. "4.6 out of 5 stars, 1,284 reviews". Visible text can be terse ("4.6 (1,284)") because the name carries the rest.
- **Name what was counted.** "Reviews" when each rating has text, "ratings" when it may not (§3).
- **Rounding.** The value text shows one decimal (4.6); the stars round to the nearest half (§11). Never round the text to the stars: "4.5" for a 4.6 average misreports.
- **Unrated:** nothing, or "No reviews yet" (§4). Not "0.0".
- **Few ratings:** show them honestly with the count; let the count speak. Baymard's threshold for hiding the *distribution* is five or fewer reviews; that rule does not hide the average.

## 8. Motion and transition

The display does not animate. The input may scale the checked star (Atlassian labs: `scale(1.2)` with an `@atlaskit/motion` transition; Ant: hover `scale(1.1)`) — a small press acknowledgement, optional, and off under `prefers-reduced-motion: reduce` (See 18-motion-foundations). The hover preview changes fill instantly; a transition on fill makes the preview lag the pointer.

## 9. Internationalization

- **Numbers by locale.** The value and the count go through `Intl.NumberFormat`: 4.6 and 1,284 in English, 4,6 and 1.284 in German. Fluent formats the count with `toLocaleString()`. The name string is a template with the formatted numbers in it, translated as a whole ("{value} out of {max} stars, {count} reviews"), never concatenated.
- **Plurals.** "1 star", "2 stars" — and languages with more plural forms — go through plural rules (`Intl.PluralRules` or the message format), not `value !== 1 ? 's' : ''`, which is MUI's default label logic.
- **Don't hard-code the scale.** Horizon's "out of 5" is the trap; the scale is data (`max`, Shopify's `scale_max`).
- **RTL.** The stars run from the inline start, so the first star is on the right in RTL, and the Arrow keys follow the visual direction: Zag resolves keys with the document direction and rc-rate reverses its arrows for `direction === 'rtl'` (source readings). The **partial star mirrors**: a half-filled star fills from the inline start, so its filled half is the right half in RTL. A dedicated half-star glyph (Carbon's `star--half`) or a left-to-right gradient (Dawn, Horizon) fills the left half regardless, unless mirrored; we have not tested any of them in RTL (scan, §5). The icon set's per-glyph `isMirroredInRTL` metadata covers a half glyph (see icon §9). (See 13-internationalization-and-rtl.)
- **The star itself is not universal.** It is the dominant convention in commerce, not the only one; some markets and categories use numbers out of ten or thumbs. The scale and the glyph are both props for that reason.

## 10. Naming

The field uses `Rating` (MUI, Fluent, Spectrum CSS, Atlassian labs), `Rate` (Ant), `RatingGroup` (Ark, Chakra), and `StarRating` (Base Web, Carbon for IBM.com). Fluent alone names the display apart: `RatingDisplay`. **`Rating` for the input and `RatingDisplay` for the display**, following Fluent's split and its names (§13). Not `StarRating`: the glyph is a prop, and a ten-point numeric scale or a thumbs scale is still a rating. Aliases to map in docs search: `rate`, `star-rating`, `rating-group`, `review-stars`, `stars`, and `rating-summary` for the display. The distribution chart is not a rating alias; it belongs to the reviews section.

## 11. Implementation notes

- **Native radios under the glyphs.** A visually hidden `<input type="radio">` per item, with the glyph in its `<label>`. You inherit the keyboard model, form submission, `required` and the single-checked invariant. If you must use ARIA radios, the APG example is the reference, and it says "The code in this example is not intended for production environments".
- **Glyphs come from the icon set, per glyph.** The input takes `icon` and `emptyIcon` as imported glyph components (`StarFilled`, `StarOutline`), as Fluent's `iconFilled` / `iconOutline`, MUI's `icon` / `emptyIcon` and Atlassian's `star-starred` / `star-unstarred` do. That is the per-glyph rule (see icon §3, owner decision of 2026-12-06): no name-keyed `icon="star"` string, and in Figma the glyph is an instance swap on the Rating's icon property, not a variant of the Rating component.
- **Partial stars by clipping, not a third glyph.** Draw the empty glyph, then the filled glyph clipped to the fill fraction on the inline axis. MUI clips by `width`; Fluent layers two icons with `lowerHalf` and `upperHalf` styles. A dedicated half glyph (Carbon for IBM.com's three-icon approach) adds a glyph to keep in step and must be mirrored for RTL. Clipping also allows exact fractions if a brand wants them; our default rounds to the nearest half star.
- **Half-star rounding.** Shipped thresholds differ: Fluent rounds to the nearest 0.5 (`Math.round(value * 2) / 2`); Carbon for IBM.com fills a star at 0.75 and halves it from 0.25, which is the same rule; Dawn and Horizon halve between 0.3 and 0.7 and fill above 0.7. We use the nearest half. The difference only shows at the boundaries, and the visible value text makes it harmless.
- **Display markup.** `<div role="img" aria-label="4.6 out of 5 stars, 1,284 reviews">` around `aria-hidden` stars and visible numerals; the count link, if any, outside. Fluent's `aria-labelledby` approach composes the name from visible spans and so inherits whatever they say; pass a complete label.
- **Structured data is the page's job.** AggregateRating JSON-LD (`ratingValue`, `ratingCount` or `reviewCount`; `bestRating` assumed 5 and `worstRating` 1 if omitted, Google Search Central, accessed 2026-12-08) belongs to the product template, emitted once per product, not to every RatingDisplay on a listing page. Self-serving ratings of a LocalBusiness or Organization are not eligible for the snippet.
- **Data model.** Shopify's `rating` metafield type is the shape to copy: `{"value": "3.5", "scale_min": "1.0", "scale_max": "5.0"}`, and "Validations are required for ratings and support `min` and `max`" (shopify.dev, metafield data types, accessed 2026-12-08). Pass `max` from data; never assume 5.
- **Hover preview is pointer-only and never commits.** On touch, a tap commits; there is no hover. Reset the preview on pointer leave and on blur (Base Web rating does both, in `onMouseLeave` and `onBlur`; source read in review, 2026-12-08).
- **Commerce themes are the real implementations.** Most ratings on agency work render from a reviews app or platform metafield inside a theme, not from a React kit. The practice contract (name, count, unrated, contrast) is what to hold those templates to.

## 12. Related and alternative components

- **Composes with:** Icon (the star glyphs, per glyph — see icon), Link (the count, to the reviews — see link), Button (the Clear on an optional rating — see button), the form substrate (label, helper, error — see text-field, form).
- **Hosted by:** Card (a product tile's rating line — see card), the product detail buy box, a hero's proof region, a Carousel of product cards (see carousel), the reviews section's summary.
- **Specialises:** Radio group (the input is a radio group of ordered, glyph-presented options — see radio).
- **Alternative to:** Slider (more than seven points or half steps — see slider), Radio group with words (labelled opinions — see radio), Toggle Button with a star icon (favouriting — see toggle-button), Badge (a categorical label such as "Bestseller" rather than a score — see badge).
- **Supersedes:** star rows built from five clickable `div`s; read-only ratings rendered as a disabled input.
- **Superseded by:** Slider, when the scale grows past seven points.

(Tier 1, atomic, in 36's model: it owns a value but composes no catalogue component through a slot — the glyphs are icon props. The reviews section, with its distribution summary, is a section that hosts it. See 36-composition-tiers-and-sections and the blocks-and-tiers run, §C.)

## 13. Field POV evolution

1. **From one component to two.** The general-purpose kits ship one Rating with a read-only flag (MUI, Ant, Base Web, Ark/Chakra). Fluent 2's v9 package splits input and display into `Rating` and `RatingDisplay`, with a `count` and a `compact` form on the display, which is the commerce shape.
2. **Native inputs over ARIA re-creations.** MUI, Fluent and Atlassian's labs package put native radios under the glyphs; Spectrum CSS puts a native range input under them. The ARIA re-creations (Ant, Base Web, Zag) are where the semantic defects in §6 live.
3. **The APG added rating examples, not a rating pattern.** It shows the same task twice, once on radio group and once on slider, and gives the seven-choice rule for choosing between them. That is the decision we adopt.
4. **Commerce moved the count into the component.** Baymard's list-item finding fell "from 25% of sites having this issue in 2015 to only 5% in 2022"; Fluent's `count` prop and both Shopify themes now render the count with the stars; Carbon for IBM.com leaves it to a free-text `label`.

**Decided** (owner decision, 2026-12-13, on the three design calls the evidence informed but did not settle):

- **Identity: two components, `Rating` (input) and `RatingDisplay` (display).** The split follows Fluent, and the names are Fluent's. *Considered and rejected:* one `Rating` with a display mode (MUI, Ant, Ark, Chakra, Base Web), because every one of those kits pays for the merge with the wrong role for the display (§3); and `StarRating` (Carbon for IBM.com, Base Web) or `RatingSummary` as the display's name, because the glyph is a prop and `RatingDisplay` already ships.
- **Star colour: the neutral foreground, the text colour, by default** (Fluent's `neutral` default, Dawn). It meets 3:1 on any ground the text is legible on, with no outline. A brand may remap the star token. *Considered and rejected as defaults:* the yellow convention (MUI `#faaf00` at 1.88:1, Ant `#FADB14` at 1.38:1 on white, §6) and the brand colour, neither of which holds 3:1 on every ground. Yellow remains open to a brand that supplies a 3:1 outline, which Understanding 1.4.11's Figure 6 passes ("a thicker border as well as yellow fill").
- **Clearing: an explicit "Clear rating" button on optional ratings only; clicking the selected star again does nothing.** *Considered and rejected:* no way back to unset (the APG example's behaviour), which strands a user who answered an optional question by mistake; a zero-star radio (MUI's hidden checked "Empty" radio), which models absence as a choice; and click-again-to-clear (Ant's default), which is invisible and contradicts radio behaviour (§3).

**Also decided:** catalogue placement is Commerce (owner decision, 2026-12-12, #158). The brief had filed Rating under Form, because the input is a form control, while noting that the display lives mostly on commerce surfaces.

## 14. Sources cited

Single-agent scan, `_research/_inbound/2026-12-08-component-rating/claude-scan.md` (Claude only, 8 December 2026, no external-agent half). Every source below was read on **2026-12-08**; package versions are the npm `latest` on that date. Claims marked as source readings were read from shipped code and not tested with a screen reader.

- **W3C WAI-ARIA APG** — Rating radio group example, https://www.w3.org/WAI/ARIA/apg/patterns/radio/examples/radio-rating/ ; Rating slider example, https://www.w3.org/WAI/ARIA/apg/patterns/slider/examples/slider-rating/ (both updated 12 Aug 2025).
- **WCAG 2.2** — Understanding SC 1.4.11 Non-text Contrast (star-rating figures 6 and 7), https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html .
- **MUI** `@mui/material` 9.6.0 — Rating docs, https://mui.com/material-ui/react-rating/ ; `Rating/Rating.js` and `styles/createPalette.js` via jsDelivr.
- **Ant Design** `antd` 6.7.3 — Rate, https://ant.design/components/rate ; `es/rate/style/index.js`; `@rc-component/rate` 1.0.2 `es/Rate.js`, `es/Star.js` via jsDelivr.
- **Ark UI** 5.40.1 — Rating Group, https://ark-ui.com/docs/components/rating-group ; `@zag-js/rating-group` 1.49.1 `dist/rating-group.connect.mjs`, `rating-group.machine.mjs`.
- **Chakra UI** 3.38.0 — Rating, https://chakra-ui.com/docs/components/rating .
- **Fluent 2** `@fluentui/react-rating` 9.4.9 — `dist/index.d.ts`; `lib/components/{Rating,RatingDisplay,RatingItem}/` via jsDelivr.
- **Base Web** `baseui` 18.2.0 — `rating/star-rating.js` via jsDelivr.
- **Atlassian** `@atlaskit/rating` 4.2.5 (labs; published 2026-11-10) — `package.json`, `dist/es2019/components/{rating,rating-group,star}.js` via jsDelivr; https://atlassian.design/components/rating returned 404.
- **Adobe Spectrum CSS** `@spectrum-css/rating` 6.2.0 — `stories/template.js` via jsDelivr.
- **Carbon for IBM.com** `@carbon/ibmdotcom-web-components` 2.65.0 — `es/components/star-rating/star-rating.{d.ts,js}` via jsDelivr.
- **Absences by package contents:** `@shopify/polaris` 13.9.5, `@primer/react` 38.48.0, `@carbon/react` 1.122.1, `@carbon/web-components` 2.69.0, `@react-spectrum/s2` 1.9.0, `react-aria-components` 1.23.0, `@material/web` 2.5.0; Polaris App Home web components index (v2.0), https://shopify.dev/docs/api/app-home/web-components.md .
- **Shopify Dawn** 16.2.0 — `snippets/card-product.liquid`, `assets/component-rating.css`, `locales/en.default.json`, https://github.com/Shopify/dawn (main).
- **Shopify Horizon** 4.5.0 — `blocks/review.liquid`, `locales/en.default.json`, https://github.com/Shopify/horizon (main).
- **Shopify** — metafield data types (`rating`), https://shopify.dev/docs/apps/build/custom-data/metafields/list-of-data-types .
- **Google Search Central** — Review snippet structured data, https://developers.google.com/search/docs/appearance/structured-data/review-snippet (no page date).
- **Baymard Institute** — Edward Scott, *Always Show the Number of User Ratings in List Items (5% Don't)* (29 Aug 2023, updated 2025), https://baymard.com/blog/user-perception-of-product-ratings ; Edward Scott, ratings distribution summary (8 Aug 2017, updated 2025), https://baymard.com/blog/user-ratings-distribution-summary .
- **Blocks-and-tiers run** — `_research/_inbound/2026-11-18-blocks-and-tiers/claude.md`, §A and §C.
- **Unverified:** Spectrum's Rating guidelines page (404 on 2026-12-08); Material 3's position (m3.material.io not read); Baymard's product-list benchmark sub-figures (search-result text only); native radio arrow direction under `dir="rtl"`; every screen-reader announcement described above.

## 15. Agent-consumable schema

```yaml
identity:
  id: rating
  name: Rating
  aliases: [rate, star-rating, rating-group, rating-display, review-stars, stars]
  category: commerce
  status: stable
description: >
  A fixed scale of identical symbols (default five stars), as two components
  (owner decision 2026-12-13, §13).
  Rating (input) captures one person's whole-number score as a native radio
  group; past seven choices or with half steps it becomes a slider.
  RatingDisplay reports an aggregate score as one role=img with a complete
  name (value, scale, count, noun), with the value and count visible as text.
  Not a slider for long scales, not a favourite toggle, not a labelled-opinion
  radio group, not the reviews distribution summary (a section). Tier 1.
api:
  inherits: radio   # the input only: group, keyboard, form integration
  components: [Rating, RatingDisplay]   # owner decision 2026-12-13 (§13)
  shared-props:
    - {name: value, type: number, default: null, required: false, description: "input: whole number 1..max or null (unset); display: any decimal 0..max"}
    - {name: max, type: integer, default: 5, required: false, description: "points on the scale; from data (Shopify scale_max), never assumed; input max 7 as radios"}
    - {name: size, type: "enum [small, medium, large]", default: medium, required: false, description: "glyph size; each input item keeps a 24x24 CSS px target"}
    - {name: icon, type: "glyph component", default: StarFilled, required: false, description: "filled glyph, imported per glyph from the icon set; no name string"}
    - {name: emptyIcon, type: "glyph component", default: StarOutline, required: false, description: "empty glyph; must differ from icon by SHAPE (outline vs solid)"}
  props:   # Rating (input)
    - {name: name, type: string, default: generated, required: false, description: "native radio name, unique in the form"}
    - {name: defaultValue, type: integer, default: null, required: false, description: "uncontrolled initial value; null = unset"}
    - {name: onChange, type: "(value: integer | null) => void", default: null, required: false, description: "fires on commit, never on hover preview"}
    - {name: label, type: string, default: null, required: true, description: "the question; visible; the group's accessible name"}
    - {name: itemLabel, type: "(n: integer) => string", default: "'N star(s)' via plural rules", required: false, description: "each item's accessible name; may add a word ('4 stars, Good')"}
    - {name: required, type: boolean, default: false, required: false, description: "form substrate; an optional rating (false) renders a visible 'Clear rating' button outside the group, a required one does not; never click-again-to-clear"}
    - {name: disabled, type: boolean, default: false, required: false, description: "unavailable; NOT a read-only display"}
  display-props:   # RatingDisplay
    - {name: count, type: integer, default: null, required: false, description: "number of ratings/reviews; formatted by locale; always shown with the average"}
    - {name: countLabel, type: "enum [reviews, ratings]", default: reviews, required: false, description: "name what was counted (Google ratingCount vs reviewCount)"}
    - {name: href, type: string, default: null, required: false, description: "makes the count a link to the reviews; the link sits outside the img"}
    - {name: compact, type: boolean, default: false, required: false, description: "one filled star + value + count (Fluent compact, Horizon single)"}
    - {name: aria-label, type: string, default: "'{value} out of {max} stars, {count} {countLabel}'", required: false, description: "override the generated name; must keep value, scale and count"}
subcomponents:
  - {name: Rating.Item, kind: configuration, constraints: "one per point, generated from max; a visually hidden native radio + aria-hidden glyph; not placed by the consumer"}
  - {name: Rating.Clear, kind: configuration, constraints: "rendered iff the rating is optional (not required); a Button outside the radio group", ref: button}
states:
  inherits: radio
  runtime: [rest, hover-preview, focus-visible, checked, unset, disabled, invalid]
  display: [rated, unrated]
  notes:
    hover-preview: "pointer only; fills to the pointer without committing; resets on pointer leave and blur"
    unrated: "renders nothing or 'No reviews yet'; NEVER five empty stars, NEVER '0.0'"
    read-only: "not an input state: use RatingDisplay"
variants:
  size: [small, medium, large]
  compact: [false, true]
  colour: "neutral foreground (text colour) by default, a token a brand may remap; floor is 3:1 filled star and shape-carried state; yellow only with a 3:1 outline"
accessibility:
  inherits: radio
  wcag-criteria: ["1.1.1", "1.3.1", "1.4.1", "1.4.11", "2.1.1", "2.4.7", "2.5.8", "3.3.2", "4.1.2"]
  aria-attributes: >
    input: fieldset+legend or role=radiogroup labelled by the question; one
    native input[type=radio] per whole star with a text label; glyphs
    aria-hidden; no aria-roledescription. slider shape: input[type=range] or
    role=slider with aria-valuetext. display: role=img with
    aria-label '{value} out of {max} stars, {count} reviews'; stars
    aria-hidden; count link outside the img.
  keyboard-model: "input: radio model — one Tab stop, Arrow keys move and check (following visual direction in RTL), Space checks; display: not focusable except the count link"
  focus-behavior: "focus ring drawn on the focused item's visible star, 2px with 2px offset (APG); hidden radios must still show visible focus"
  contrast: "input: filled glyph >= 3:1 vs background by its fill OR its outline (Understanding 1.4.11 fig 6: 'a thicker border as well as yellow fill'), empty outline >= 3:1, filled vs empty by shape not hue (figs 6-7); display: filled star (fill or outline) >= 3:1, exempt from 1.4.11 when the value is visible text; forced colours keep stars via currentColor/system colours or show the number"
  traps:
    - "several radios aria-checked at once (Ant, Base Web)"
    - "stars with no name or all named 'rating' (Ant, Base Web)"
    - "read-only as disabled (Ant) or as aria-readonly radiogroup (Ark) instead of an img"
    - "display name without the scale: '4.5 Stars' (MUI), '4.6 1,284' (Fluent default)"
    - "aria-label on a role-less div (Horizon) — not exposed"
content:
  label-pattern: "input: the question ('How would you rate this product?'), never 'Rating' or 'Star Rating'; items 'N star(s)', optionally with a word"
  value-pattern: "display: value text to one decimal beside the stars; stars round to the nearest half; never round the text to the stars"
  count-pattern: "always with the average; name what was counted (reviews vs ratings); locale-formatted"
  name-pattern: "'4.6 out of 5 stars, 1,284 reviews' — value, scale, count, noun"
  error-pattern: "form substrate: 'Choose a rating' when required and unset"
  empty-pattern: "unrated: nothing, or 'No reviews yet'; never empty stars or '0.0'"
motion:
  select: "optional scale on the checked star (Atlassian 1.2, Ant hover 1.1); none under reduced motion"
  hover-preview: "instant fill change; no transition"
  display: "none"
i18n:
  numbers: "Intl.NumberFormat for value and count (4,6 / 1.284 in de); the name is one translated template, not concatenation"
  plurals: "plural rules, not value !== 1 ? 's' : ''"
  scale: "never hard-code 'out of 5' (Horizon trap); max is data"
  rtl: "stars run from inline start; arrows follow visual direction; partial star fills from inline start (mirror); half glyphs need isMirroredInRTL"
  convention: "stars are a commerce convention, not universal; glyph and scale are props"
implementation:
  - "native radios under the glyphs; the APG ARIA example is 'not intended for production environments'"
  - "glyphs per glyph from the icon set (icon §3, owner decision 2026-12-06); Figma: instance swap on the icon property, not a glyph variant"
  - "partial stars by clipping the filled glyph over the empty glyph on the inline axis; nearest-half rounding (Fluent; Carbon for IBM.com 0.25/0.75 is the same rule; Dawn/Horizon 0.3/0.7)"
  - "AggregateRating JSON-LD belongs to the product template, once per product, not to each RatingDisplay"
  - "data shape after Shopify's rating metafield: value, scale_min, scale_max; validate min and max"
  - "hover preview pointer-only; tap commits on touch"
composition:
  composes-with: [icon, link, button, text-field, form]
  alternative-to: [slider, radio, toggle-button, badge]
  supersedes: ["five clickable divs as a rating", "read-only ratings rendered as a disabled input"]
  superseded-by: ["slider, past seven points or with half steps"]
notes:
  inherited: "radio substrate for the input (group, keyboard, form); per-glyph icon delivery from icon; tier placement from 36-composition-tiers-and-sections and the blocks-and-tiers run §C"
  contested:
    - "one component with a read-only mode (MUI, Ant, Ark, Chakra, Base Web) vs input and display split (Fluent) — decided: two components, Rating and RatingDisplay (owner decision, 2026-12-13)"
    - "half-star input (MUI precision, Ant/Ark allowHalf, Fluent step 0.5) vs whole stars and a slider past seven choices (practice; APG seven-choice rule)"
    - "input semantics: radio group (APG, MUI, Fluent, Atlassian, Ark, Ant, Base Web) vs range/slider (Spectrum CSS) — practice: radios up to seven, slider beyond"
    - "clearing: click-again (Ant default) vs hidden 'Empty' radio (MUI) vs no way back (APG) vs explicit Clear button — decided: an explicit Clear button on optional ratings only; clicking the selected star again does nothing (owner decision, 2026-12-13)"
    - "star colour: neutral (Fluent default, Dawn) vs yellow (MUI, Ant, Atlassian) vs brand — decided: neutral foreground by default, remappable by a brand token (owner decision, 2026-12-13); 3:1 floor (fill or outline, Understanding 1.4.11 fig 6) is not contested, and yellow stays possible for a brand that supplies a 3:1 outline"
    - "display name source: aria-label (MUI, Carbon for IBM.com, Dawn) vs aria-labelledby from visible spans (Fluent) — practice: a complete aria-label"
    - "half-star rounding thresholds: nearest 0.5 (Fluent, Carbon for IBM.com; practice) vs 0.3/0.7 (Dawn, Horizon)"
  unverified:
    - "every screen-reader announcement in §6 — read from markup, not heard"
    - "Horizon's aria-label on a role-less div being dropped — inferred from ARIA 1.2 naming rules, not tested"
    - "RTL behaviour of half-star glyphs and gradients in Carbon for IBM.com, Dawn and Horizon — not tested"
    - "native radio arrow-key direction under dir=rtl per browser — not checked"
    - "Spectrum's Rating guidelines (page 404 on 2026-12-08)"
    - "Material 3's position on rating (m3.material.io not read)"
    - "Baymard product-list benchmark sub-figures (14% omit count, 68% show both, 64% ignore count in sort) — search-result text only; not used in the prose"
    - "Fluent token hex values for neutral/marigold stars — not resolved, so no contrast computed"
  trap: "five empty stars for an unrated product — reads as the worst score, not the absence of one"
  evolution: "one component -> input/display split (Fluent); native inputs over ARIA re-creations; APG rating examples on radio and slider with the seven-choice rule; the count moved into the component"
```

---

*Provenance: single-agent field scan, `_research/_inbound/2026-12-08-component-rating/claude-scan.md` (8 December 2026; Claude only — no `external-agent.md`, so no second agent has checked any claim here), issue #67. Path B: straight from the raw scan to this brief, no synthesis file. The scan read primary sources only — documentation pages, published package source on jsDelivr at the versions named, Shopify theme source on GitHub, and the W3C, Google and Shopify reference pages — each on 2026-12-08. Many accessibility claims are source readings and are marked so; nothing was tested with a screen reader, in forced colours or in RTL, and those claims are in `notes.unverified`. Contrast ratios were computed from shipped hex values. The tier placement and the three block families that host Rating come from 36 and the blocks-and-tiers run (`_research/_inbound/2026-11-18-blocks-and-tiers/`). Practice positions, argued from the sources rather than read off any one of them: the input/display split as `Rating` and `RatingDisplay`; whole-star input with the APG seven-choice rule deciding radio versus slider; an explicit Clear on an optional rating and no click-again-to-clear; the neutral foreground as the default star colour; a complete display name with value, scale, count and noun; nothing for an unrated product; filled-versus-empty by shape with a 3:1 filled star; nearest-half rounding by clipping; glyphs per glyph from the icon set. The three design calls first held for the owner are decided in §13 (owner decision, 2026-12-13): the component identity and names, the star colour and the clear affordance. None is held. Catalogue placement, first held with them, is decided: Commerce (owner decision, 2026-12-12, #158). Conformant to `components/_schema.md`; it uses `subcomponents` and has no `slots`, because no part accepts another catalogue component as a filler. A tier-1 brief carries `subcomponents` here because `Rating.Item` is a named part the parent generates, one per point on the scale, and `Rating.Clear` a Button it renders, both configuration rather than composable. A dual-agent second pass is worth running before the half-star position hardens in an engagement.*
