---
okf_version: "0.1"
type: component-brief
title: Swatch / Variant Picker
description: The control a shopper uses to choose a product's colour, size or other option, shown as swatches, buttons or a dropdown. A single-agent brief and the third first-wave commerce component, after Rating and Price. Every commerce platform ships one and most put a radio group under it; the general kits that ship a "swatch picker" ship a colour-value picker for design tools, which is a different job. It is one `VariantPicker` that renders each product option as a radio group of swatches or buttons, or as a select, plus a display-only `Swatch` chip; the product card's swatch row is a list of links built from `Swatch`, not a picker mode. It names each swatch by the merchant's colour name, never a hex or a generated name; shows selection with a two-tone ring at 3:1 against both the page and the chip, on every chip colour, plus the selected name in text, never by colour alone; draws circle chips on a 44px target and gives every swatch a boundary that reaches 3:1; and never selects on hover. Sold-out values stay selectable, non-existent combinations are disabled and nothing is hidden; the option the imagery shows is preselected and size starts unset.
tags: [components, form, commerce]
category: Commerce
status: stable
aliases: [variant-picker, variant-selector, swatch-group, swatch-picker, option-picker, product-options, color-swatches, size-selector]
last-audited: 2026-12-12
timestamp: 2026-12-13
---

# Swatch / Variant Picker

> On a product page the shopper chooses a colour and a size before anything else happens, and the control they use decides whether they ever learn their size exists in the colour they want. The field ships it under two unrelated names. Commerce platforms ship a **variant picker**: one product option at a time, rendered as swatches, buttons or a dropdown, usually over native radios. Product kits ship a **swatch picker**: a grid of colours for choosing a colour value in an editor. They share a picture and almost nothing else. Ours is the commerce one: a `VariantPicker`, with a display-only `Swatch` (§13). Within it we take positions on what a swatch is called to assistive technology (the merchant's colour name), how selection shows (an indicator at 3:1 against the page and the chip, with the selected name in text), what makes a white swatch visible on a white page (a 3:1 boundary), and what the picker does with combinations that do not exist or are sold out (sold out stays selectable, non-existent is disabled, nothing is hidden).

---

## 1. Framing

A variant picker lets a shopper choose one value for each of a product's **options** (Colour, Size, Material) so that the combination resolves to one purchasable **variant**. Each option is a single choice among a handful of mutually exclusive, visible values, which is a radio group (see radio) with a specialised presentation: colour chips or pattern crops (**swatches**), text buttons or "pills" (sizes), or a collapsed select when the list is long (see select). It is a tier 1 component in 36's model: it owns a value per option and the rule that ties options together, and composes no catalogue component through a slot (See 36-composition-tiers-and-sections).

**Who ships it is part of the finding.** Checked by package contents and source on 2026-12-12 (`_research/_inbound/2026-12-12-component-swatch-picker/claude-scan.md`, §0):

- **Every commerce platform ships a variant picker.** Shopify's Dawn (16.2.0) and Horizon (4.5.0) themes, Hydrogen (`getProductOptions` and the variant-form guidance shipped in `@shopify/hydrogen` 2026.10.4), Salesforce PWA Kit (`SwatchGroup`, 11.0.0), Adobe Commerce PWA Studio Venia (`ProductOptions`, 11.7.4) and BigCommerce Catalyst (`SwatchRadioGroup`, `ButtonRadioGroup`, `CardRadioGroup`, 1.17.0). Four of the six put a radio group under it: Dawn and Horizon native radios, Catalyst Radix radios, Salesforce ARIA radios. Venia uses stateless buttons; Hydrogen's current guidance uses links.
- **The general kits ship a colour-value picker, not a variant picker.** Fluent 2's `SwatchPicker` (`@fluentui/react-swatch-picker` 9.6.4), React Aria's and Spectrum 2's `ColorSwatchPicker` (React Aria Components 1.23.0, `@react-spectrum/s2` 1.9.0), Mantine's `ColorPicker` swatches (9.9.1) and Ark's and Chakra's colour-picker swatch triggers. They pick a colour *value* for a document, keyed by hex. Polaris (13.9.5), MUI (9.6.0), Carbon (1.122.1), Carbon for IBM.com (2.65.0) and Primer (38.49.0) ship neither.

It is the carousel and Price finding again (see carousel §1, price §1): built where commerce is, absent from product systems. The blocks-and-tiers run puts "variant selection" in the product detail buy box between "title / price / rating" and "quantity + add to cart", and lists "Radio/Swatch" and Select among the components the buy box composes (`_research/_inbound/2026-11-18-blocks-and-tiers/claude.md`, §C).

**Ours (§13):** one **`VariantPicker`** that renders each option as a radio group of swatches or buttons, or as a select. A **`Swatch`** is a separate, display-only chip that the picker, a select trigger, a filter and a product card can all draw. The product card's swatch row is a list of links built from `Swatch`, not a mode of the picker. The alternative, which Salesforce and Fluent ship, is a standalone `SwatchGroup` of `Swatch` controls for colour only, with sizes left to other components.

What it **isn't**: a **colour picker** for choosing an arbitrary colour (a design-tool control; React Aria's `ColorSwatchPicker` is a `listbox` of colours keyed by hex, which is right for that job and wrong for this one); a **filter** on a listing page (a colour facet is a checkbox group, many-of-many, and links to results — see checkbox); a **quantity** input (see text-field); or a **Segmented Control** that switches a view now (see segmented-control). An option with only one value is information, not a choice, and is shown as text (§4).

## 2. Anatomy and parts

Per option (the picker repeats this for each of the product's options):

- **Option label** — the option's name, and beside it the **selected value's name in text**: "Colour: Midnight Navy". Dawn, Horizon (for swatches), Salesforce ("Color: Navy") and Venia ("Selected Color:") all show it. A swatch alone does not tell a shopper whether "the dark one" is navy or black, and Baymard found shoppers unsure whether a subtle ring on H&M's size buttons meant selected at all (Reeves, *Always Use "Buttons" for Size Selection*, Baymard, 9 Feb 2021). The label is also the group's accessible name (§6).
- **Values** — one per option value, each a native radio, visually hidden, under its presentation:
  - **Swatch** — a colour chip, or an image crop for patterns and multicolour values. Shopify's swatch data carries either a `color` or an `image` per option value ("Color and image for visual representation", Liquid `swatch` object, shopify.dev); Catalyst's option type is `{type: 'color'} | {type: 'image'}`. Horizon can show the variant's own photo instead (`show_variant_image`, default off).
  - **Button** — the value's text in a bordered box, for sizes and other text values.
- **Availability mark** — on a value whose combination is sold out or does not exist: a diagonal strike across the swatch or button, plus text in the value's accessible name (§6). What the value then does is set in §4.
- **Select presentation** — for a long list: a native select whose options carry the value name and its availability ("Blue — sold out"), with the selected swatch drawn beside the closed control, as Dawn and Horizon do.
- **Error text** — "Choose a size" when the shopper tries to add to cart without one, from the form substrate (see text-field, form).

What the picker **does not own**: the price that changes with the variant (see price), the image gallery that follows the colour (see image, carousel), the add-to-cart button and its "Sold out" state (see button), stock messaging such as "Only 2 left" (see inline-message), or the size guide link (see link). The buy box arranges them; the picker emits the selection.

## 3. Properties / API

The shapes the field ships, read on 2026-12-12:

- **Shopify** models each option value with `selected`, `available` and `variant` (Liquid `product_option_value`), and Hydrogen adds `exists` and `isDifferentProduct` (`getProductOptions`, `@shopify/hydrogen-react` 2026.4.6). Presentation is a merchant setting per block — Dawn `picker_type` `button` (default) or `dropdown`, `swatch_shape` `circle` (default), `square` or `none` — and an option renders as swatches when its values carry swatch data.
- **Salesforce** `SwatchGroup`: `label`, `displayName` (the selected value's name), `value`, `handleChange`, `ariaLabel`; `Swatch`: `value`, `name`, `href`, `disabled`, `variant: square | circle`.
- **Catalyst**: an `options` array of `{value, label, disabled?}`, with `color` or `image` for swatches; the store's option display type chooses swatch, button, radio, card or select.
- **Fluent** `SwatchPicker`: `selectedValue`, `onSelectionChange`, `layout: row | grid`, `size`, `shape`, `spacing`; children `ColorSwatch`, `ImageSwatch`, `EmptySwatch`.

**Our shape (§13):**

- **`options`** — the product's options, each `{ name, values[] }`; each value `{ id, name, swatch?, exists, available, selected }`. The names are the merchant's ("Midnight Navy"), localised by the catalogue. `exists` and `available` come from the commerce engine and are never computed in the view (§11).
- **`presentation`** — per option: `swatch | button | select`. Default `swatch` when every value of the option has swatch data, else `button`; `select` is the author's choice for long lists (§5). Mirrors the platform settings rather than inventing a third rule.
- **`onSelect(optionName, valueId)`** — fires on commit (click, tap, Space, arrow key on a native radio), never on hover (§6).
- **Shape and size are not props.** Swatches are circles, and a brand changes the shape token, not a prop; every value has a 44 by 44 CSS px target, with the visible chip allowed to be smaller inside it (§4, §13).
- **Unavailable values are behaviour, not a prop.** A sold-out value (the combination exists but is out of stock) stays focusable and selectable with "sold out" in its name; a non-existent combination is natively disabled; nothing is hidden (§4, §13).
- **Default selection is behaviour, not a prop.** The picker preselects the value the visible imagery shows (usually the colour; which option drives imagery is catalogue data) and leaves fit-critical options such as size unset, for Add to cart to ask for (§4, §13).
- **`name`**, **`required`**, form integration — from the form substrate, as radio inherits them (see radio §3).

**Not props:** colour names (data, not presentation — Venia's own comment is that a swatch's "color is data, not presentation"), availability (engine data), what an unavailable value does and what starts selected (behaviour), swatch shape (a token), and the selected variant's price (Price's).

## 4. States and variants

**Per value, runtime:** rest, hover, focus-visible, checked, and the two availability states the field separates:

- **sold out** — the combination exists but cannot be bought now. Hydrogen's guidance: "**NEVER disable option values where `exists` is `true` but `available` is `false`.** ... The control must remain interactive so the buyer can see what the variant would be." Dawn, Horizon and Salesforce keep these selectable too.
- **non-existent** — the combination is not in the product's matrix (no "Red / XS" was ever made). Hydrogen: "**ALWAYS disable and visually de-emphasize option values where `exists` is `false`.**" Venia disables every unavailable value natively, without telling the two apart; Catalyst's component supports native `disabled`, but whether the storefront wires it to stock is unverified; Dawn and Horizon do not tell them apart either and keep both selectable.

**What an unavailable value does.** Three behaviours ship:

1. **Selectable with a message** (Dawn, Horizon, Salesforce; Hydrogen for sold out). The shopper can pick it, see its photos, and the add-to-cart button changes to "Sold out" or "Unavailable"; a back-in-stock request can attach there. Nothing is hidden from keyboard or screen-reader users.
2. **Disabled** (Venia for all unavailable values; Hydrogen for non-existent; Catalyst's component supports native `disabled`, but whether the storefront wires it to stock is unverified). Fast to scan and matches what Baymard's apparel testing asks for in what the shopper sees: "Disabling color swatches for a corresponding size that is selected contributes to a more coherent size-selection experience", and "many users now expect such size-color interdependency" (Olah, *New Apparel & Accessories UX Research*, Baymard, 30 Oct 2024). A native `disabled` radio leaves the tab order, so a keyboard or screen-reader user may never learn the colour exists.
3. **Hidden** — dropping unavailable values from the list. Hydrogen forbids it ("**NEVER hide option values based on the current selection.**"), and it makes the list change shape under the shopper's hand.

Ours combines the first two and refuses the third (§13): sold out stays selectable with a visible strike and "sold out" in the name, so the shopper can view it and subscribe to a back-in-stock alert; non-existent is natively disabled with the same strike; nothing is hidden. That keeps Baymard's visible interdependency, keeps sold-out colours reachable for anyone who wants to see them or ask for a restock, and disables only what cannot be bought by anyone. The status is always named in text.

**Availability model.** Which values count as unavailable depends on how the engine reads the selection. Shopify names two: "top-down", where an option value is available "if any part of the subtree is purchasable", and "adjacent", where it is available if that exact combination is (*Support high-variant products*, shopify.dev). Hydrogen's guidance gives a third name, **symmetric**, and in our reading adjacent extended to unset options: "Selecting a later option can make earlier option values unavailable." Baymard's finding that shoppers fix size first and then look for a colour ("rarely will consider alternative sizes", Olah, 2024) favours a model that marks colours unavailable once a size is chosen, which adjacent and symmetric give in any option order, and top-down only when size precedes colour. The picker renders whatever the engine says; which model the engine uses is an engagement setting, and no research we found compares them (See 09-gaps-and-open-questions §1.48).

**Per option:** unset (no value chosen), set, and invalid ("Choose a size" after a failed add to cart). **Single-value option:** not a control. Horizon renders it as text ("Material: Cotton"); Hydrogen hides the whole picker when no option has more than one value. We do both.

**Default selection.** Shopify preselects the first available variant (`selected_or_first_available_variant`), so a colour and a size are chosen on arrival; Hydrogen's guidance also supports none, with the button reading "Select options". Radio's default is to start empty (see radio §3). Baymard saw "a default color was already selected for the item so that participants simply proceeded to choose their size" (Olah, 2024). Ours (§13): preselect the option the visible imagery shows (usually colour), and leave fit-critical options (size) unset, so nobody adds the wrong size by not noticing it was chosen for them; Add to cart asks for them ("Select a size", §7).

**Variants:** `presentation` (swatch, button, select). **Shape is a token, not a variant:** circle chips (Dawn's default; Salesforce and Catalyst ship circle and square), which a brand may change through the shape token. Swatch size in the field: Dawn 44px, Salesforce 44px, Venia 48px, Catalyst about 38px with its padding, Horizon 30px, Fluent 20–32px. **Every swatch has a 44 by 44 CSS px target**, above 2.5.8's 24px floor and matching the commerce themes that size for touch; the visible chip may be smaller inside it (§13). No tone axis.

## 5. Usage guidance

- **Use** on a product detail page or quick view for every option with two or more values; On a product card in a listing, the colours are a list of links built from `Swatch`, not the picker (below).
- **Swatches for colour and pattern, buttons for size, select for long lists.** Baymard: "Hiding sizes within a menu makes it harder to tell what sizes are in stock", and "71% of current desktop benchmark sites appropriately use size "buttons", up from 63% in 2017" (Reeves, 2021). Keep values exposed while they fit in about two rows; switch to the select presentation when they do not, or when the values are long phrases. The select loses the at-a-glance availability, so its options carry the availability in text.
- **Image swatch or colour chip.** A flat chip for a solid colour; an image crop for patterns, prints, materials and multicolour values, where a single hex misrepresents the product. Whether to use the variant's own photo (Horizon's option) is a merchandising call; we found no research comparing the three (§15 `notes.unverified`).
- **On product cards.** Show every swatch, not a few and "+N". Baymard: "57% of sites fail to make all swatches available in the product list", users overlook "+7", and a horizontally scrolling row "performed best for most participants in testing" (Scott, *Make All Color Swatches Available in Mobile List Items*, Baymard, 8 Aug 2023). Never show a swatch for a single-colour product: on H&M "each item has a color swatch even though there is only one color available — this can be misinterpreted" (Crowley, *Combine Variations of Products into One List Item*, Baymard, 7 Sep 2021). Each card swatch is a link to the product page in that colour, built from `Swatch`; the card's swatch row is not a mode of the picker, and it does not select in the card (§13).
- **Don't use**
  - for choosing an arbitrary colour in an editor → a colour picker (Fluent `SwatchPicker`, React Aria `ColorSwatchPicker`);
  - for filtering a listing by colour → a checkbox group of colour facets (see checkbox);
  - for a choice that changes a view immediately → **Segmented Control** (see segmented-control);
  - for an add-on with a price, such as gift wrap → a checkbox (see checkbox);
  - for a "favourite this colour" action → **Toggle Button** (see toggle-button).

## 6. Accessibility

**Each option is a native radio group.** Stands on Radio's default (see radio §6): `role="radiogroup"` with `aria-labelledby` pointing at the visible option label, which holds the option name and the selected value's name; one native `<input type="radio">` per value, visually hidden, its `label` holding the swatch. A `fieldset` with a `legend` holding the same text, which Dawn and Horizon ship, is the acceptable native alternative. Native radios give one Tab stop per option, arrow keys that move and select, and form submission. Catalyst gets the same semantics from Radix.

The other shapes in the field, and why they are not the default:

- **Stateless buttons** (Venia, Mantine, Zag/Ark, the Hydrogen starter). No `aria-pressed`, no `aria-checked`: the selected state exists only in pixels, or, in Venia, as the word "Selected" inside the label, read as part of the name.
- **Links with `aria-current`** (Hydrogen's 2026.10 guidance). Each value is a GET link to its option URL, so selection works without JavaScript, and the selected one carries `aria-current` because "`aria-pressed` is not a valid state on a link". It is a coherent pattern for a URL-routed headless storefront, and the one serious alternative to radios; we record it as contested (§15 `notes.contested`). Its cost is that a set of links is not announced as one choice with a position ("2 of 5"), and arrow keys do not move through it.
- **`role="radio"` on a link** (Salesforce, when a swatch has an `href`). A link with a radio role is neither.
- **A `listbox`** (React Aria `ColorSwatchPicker`). Right for choosing colour values in a tool; for a product option it drops the native form behaviour radios give and adds a widget model a shopper has no reason to expect.

**Name each swatch by the merchant's colour name.** The radio's label is "Midnight Navy", the name the catalogue gives the value, not the hex and not a generated description. Mantine names its swatch buttons with the colour string (`aria-label={color}`), Zag "select #ff0000 as the color", and React Aria generates a name from the colour value (`color.getColorName(locale)`) when none is given. A generated name describes the chip, not the product: "dark grayish blue" is not "Slate", and the shopper searching reviews for "Slate" needs the merchant's word. Dawn puts the name in visually hidden text inside the label; Horizon in `aria-label` on the radio; both work. Do not rely on `title` (Dawn sets it as well) for the name: its tooltip never appears on touch or keyboard focus.

**Selected state: a 3:1 indicator plus the name in text, never colour alone (1.4.1, 1.4.11).** The mark on the selected swatch is "visual information necessary to indicate state", so it must reach 3:1 (Understanding SC 1.4.11, WCAG 2.2). **The floor:** a selected indicator at 3:1 against both the page and the chip, on every chip colour, including black on a dark page and white on a light one, plus the selected value's name in text. **We meet it with a two-tone ring** (§13): an outer ring in the text colour, separated from the chip by an inner gap in the page colour. Fluent draws two inset rings (`colorBrandStroke1` and `colorStrokeFocus1`); Dawn draws a 1px foreground outline at a 0.2rem offset. A single-colour check drawn *on* the swatch fails on some colour: Venia's white check on a yellow swatch is 1.07:1, and Mantine's black-or-white flip at luminance 0.5 gives white on a mid grey at 1.96:1 (computed; the luminance where black and white tie is about 0.18). An outlined check, light edged in dark, can meet 3:1 on every chip. The selected name in the option label is the second signal and the one Baymard's participant needed ("This just has a ring around. I don't know if that means it is selected?", Reeves, 2021). Make the selected ring visibly different from the hover ring: Dawn's hover outline (2px at 40%) is thicker than its selected outline (1px).

**Light swatches need a boundary (1.4.11).** A white swatch on a white page is 1.00:1, ivory 1.01:1, beige 1.11:1. The swatch has no text or icon, so its edge is the only visual that shows a control is there, and the Understanding document requires a boundary with "sufficient non-text contrast" exactly "when there is no other visual way to identify the presence of the control". The chip's own colour cannot be changed to pass — it represents the product, which the Understanding document treats as essential ("If you cannot represent the graphic in any other way, it is essential"). So the boundary does the work. Shipped boundaries are faint: Dawn's 15% foreground border is 1.38:1, Catalyst's 10% about 1.25:1, Salesforce's `gray.200` 1.23:1 (computed). **Our reading and practice floor: every swatch carries a boundary or separator ring that reaches 3:1 against every ground the picker may sit on**, the darkest one included, on all swatches rather than only light ones, so the set looks consistent. The floor binds; how the boundary is drawn is not fixed beyond it (§13). It is the text-field boundary rule applied to a chip (see text-field §4; See 31-color-systems).

**Unavailable values.** The strike is the visual signal and must itself reach 3:1 on the swatch it crosses, which a single-colour line cannot do on every chip; draw it two-tone (a light line edged in dark, or the reverse). Dawn's foreground line inside a 40%-opacity swatch is 2.61:1 on a white chip. Text carries the meaning: the value's name includes it ("Midnight Navy, sold out"), as Horizon ("- Sold out" in `aria-label`), Dawn (hidden "Variant sold out or unavailable") and Hydrogen (`sr-only` " (Sold out)") do. Two traps:

- **`aria-disabled` on a selectable radio** (Horizon). It tells assistive technology the radio is unavailable while it stays selectable; a listener hears "dimmed" and may not try it. Put availability in the name, not in a state the control contradicts. (Source reading; not tested with a screen reader.)
- **Dimming as the only signal.** The Hydrogen starter shows sold out only as `opacity: 0.3`, and 1.4.11's "inactive components" exception does not cover a control that is still operable. 31 takes the harder line on disabled styling generally (See 31-color-systems, *The disabled-state contrast exemption*).

**Never select on hover.** Salesforce's `Swatch` selects on `onMouseEnter` at desktop widths, so moving the pointer across a row of swatches changes the product, the price and the URL. Hover may *preview* — Horizon's product cards swap the card image on `pointerenter` and restore it on `pointerleave`; Catalyst exposes `onOptionMouseEnter` — but only a click, tap or key commits.

**When the selection changes,** the picker keeps focus on the value the shopper chose, including after a re-render or a cross-product navigation. Dawn re-focuses the clicked input after replacing the section ("`// set focus to last clicked option value`"); Hydrogen's guidance warns that otherwise "focus drops to `<body>`, and keyboard and screen-reader users lose their place and never hear the new selection." The new price and availability are announced once, politely, by the buy box (see price §6), not by the picker. Dawn has none (searched).

**Selection follows focus within a product; the fetch is debounced.** Radio's rule is that a radio selection should never trigger navigation or expensive work, and that where it must, selection is decoupled from focus as a documented exception (see radio §6). Here each arrow step re-fetches the section, replaces the URL and, on a combined listing, navigates to another product. Our default: keep native selection-follows-focus among values of one product, and debounce the section fetch and the URL replacement so arrowing across a row costs one fetch, not one per step. For values that navigate to another product (combined listings), radio's opt-out applies: arrows move focus without selecting, and Space or a click commits. The debounce is untested (§15 `notes.unverified`).

**Target size (2.5.8).** 24 by 24 CSS px minimum, or the spacing exception; Fluent's 20px small swatch needs the spacing. Ours is a 44px target (§4). Baymard asks for "large hit areas and generous spacing between swatches" on mobile cards (Scott, 2023).

**Forced colours.** Swatch colours are content, so the chip keeps its colour (`forced-color-adjust: none`, as Dawn sets on the label and React Aria on its swatch), while the boundary, the selected ring and the strike use system colours so they survive. Dawn underlines the checked pill in forced colours; a swatch needs its ring.

**WCAG SCs:** 1.1.1 (the swatch's name), 1.3.1 (group, label, availability in the name), 1.4.1 (selection and availability not by colour alone), 1.4.11 (ring, boundary, strike), 2.1.1, 2.4.3 (focus kept on re-render), 2.4.7, 2.5.8, 3.3.1 / 3.3.2 (the option label; "Choose a size"), 4.1.2.

## 7. Content guidelines

- **Option label: the option's name and the selected value.** "Colour: Midnight Navy", "Size: 10". The name in the label is the visible proof of selection (§6).
- **Value names come from the catalogue**, in the merchant's words, translated by the catalogue. The component does not rename "Midnight Navy" to "Blue".
- **Availability text:** "sold out" when the combination exists and is out of stock, "unavailable" when it does not exist — two words for two states, as Dawn's and Horizon's locale files already carry ("Sold out", "Unavailable"). In a select option: "Midnight Navy — sold out".
- **Error:** "Choose a size", naming the option, at the group (see radio §7). Not "Please select a variant": "variant" is the platform's word, not the shopper's.
- **The add-to-cart button follows the selection:** "Add to cart", "Sold out", or "Select a size" — Hydrogen's guidance gives the same three ("Select options", "Unavailable" or "Sold out"). That text belongs to the button, driven by the picker's state.
- **On cards,** the swatch row is a list of links with no visible label, so the list carries a visually hidden one ("Colours") and each swatch link its colour name. Horizon's card `fieldset` has no `legend` at all.

## 8. Motion and transition

The ring appears without delay on select; a short fade is acceptable, a delay is not. Horizon slides a filled pill from the previous button to the new one — a clear state change and the one piece of motion worth keeping, instant under `prefers-reduced-motion: reduce` (See 18-motion-foundations). The image gallery's change on a new colour is the gallery's motion (see carousel). The focus ring is never animated.

## 9. Internationalization

- **Names are data, translated upstream.** Colour names and option names come from the catalogue per locale (Shopify's and Salesforce's catalogues translate them). The label template ("{option}: {value}") is one translated string with placeholders, never concatenated.
- **Colour names are cultural and approximate.** Basic colour terms differ by language, and merchants' names ("Sand", "Oat") translate loosely or not at all. That is a further argument against generated names (§6), which impose one language's colour categories. (See 13-internationalization-and-rtl, *Color and cultural meaning*.)
- **RTL.** The row flows from the inline start, and native radios follow the document direction for arrow keys (per-browser behaviour not checked here). The strike is decorative; Horizon mirrors its diagonal in RTL "`/* ... drawn in physical coordinates; mirror both in RTL */`", which is optional.
- **Text expansion** hits the option label and size buttons ("Extra Large", German "Übergröße"); let the label wrap and the buttons grow, not truncate.
- **Size systems** (US 10, EU 44, UK 9) are data and a merchandising call; the picker renders the labels it is given.

## 10. Naming

The field: `product-variant-picker` and `<variant-selects>` (Dawn), `variant-picker` block and `<variant-picker>` (Horizon), `getProductOptions` and the product form store, `createProductFormStore` (Hydrogen), `SwatchGroup` / `Swatch` (Salesforce), `ProductOptions` / `Option` / `SwatchList` / `TileList` (Venia), `SwatchRadioGroup` / `ButtonRadioGroup` (Catalyst), and, for the colour-value job, `SwatchPicker` (Fluent) and `ColorSwatchPicker` (Spectrum). **`VariantPicker`** for the control and **`Swatch`** for the display-only chip (§13). Not `SwatchPicker`: half its values are not swatches, and the name collides with the colour-value control. The brief's slug keeps "swatch picker" because that is what people search for. Aliases to map: `variant-selector`, `swatch-group`, `option-picker`, `product-options`, `color-swatches`, `size-selector`.

## 11. Implementation notes

- **Native radios under the swatches.** A visually hidden `<input type="radio">` per value, the swatch inside its `<label>`. You inherit the keyboard model, form submission and the single-checked invariant. Horizon's alternative — the input at `opacity: 0` stretched over the label — keeps the hit area on the real input and also works.
- **Availability comes from the engine, never from the view.** Shopify's `available` and Hydrogen's `exists` / `available` are computed against the current selection by the platform; Shopify limits `product.variants` to "a maximum of 250 variants", and its own guide warns that code which iterates every variant breaks past that (*Support high-variant products*, shopify.dev). Venia flattens an `outOfStockVariants` array in the component. Don't.
- **URL as state.** Replace, don't push, the history entry on selection, and don't reset scroll: Dawn and Horizon `history.replaceState` with `?variant=`; Hydrogen navigates with `replace`. A shared or reloaded URL restores the selection. Debounce the section fetch and the URL replacement, since a native radio selects on every arrow step (§6; untested).
- **Re-render without losing focus.** Section re-rendering (Dawn, Horizon, Shopify's guide) replaces the picker's DOM; restore focus to the activated value by its stable id afterwards. In a React tree, keep the element type stable across a cross-product switch so it reconciles in place (Hydrogen's guidance).
- **Combined listings.** A value may belong to a different product (Shopify `product_url`, Hydrogen `isDifferentProduct`). Selecting it navigates to that product; render it with the same element as its siblings so focus survives (Hydrogen). Here selection is decoupled from focus (§6, radio §6's opt-out), which needs arrow-key handling in script because a native radio selects on arrow; it is the one place the picker leaves native radio behaviour.
- **Swatch assets.** Image swatches are small crops (Dawn requests 50px wide, Horizon 80px; double for dense displays) with the merchant's focal point. Colour swatches take the colour as data into a CSS custom property (Dawn `--swatch--background`, Venia `--venia-swatch-bg`), not into a class.
- **The swatch is decorative inside the radio's label.** Its name is the label text; don't give the chip its own `role="img"` and name inside a named radio, or the name is read twice. React Aria's `ColorSwatch` (`role="img"`, `aria-roledescription` "color swatch") is right where the swatch stands alone, as a display.
- **Figma:** one `VariantPicker` with a presentation variant and a boolean per availability state; `Swatch` is its own component with colour and image modes, its shape bound to the shape token, and a boundary that cannot be switched off. The hidden availability text and the selected-name label belong in the component description.

## 12. Related and alternative components

- **Specialises:** Radio group (each option is a radio group of mutually exclusive, visible values — see radio).
- **Composes with:** Select (the collapsed presentation — see select), Image (image swatches — see image), the form substrate (label, error — see text-field, form).
- **Hosted by:** the product detail buy box and quick view. Card hosts `Swatch` alone, as a list of links to the product in each colour, not the picker (see card). The buy box places the picker beside Price (see price), Rating (see rating) and the add-to-cart Button (see button).
- **Alternative to:** Segmented Control (an immediate view switch rather than a product option — see segmented-control), a checkbox group (colour facets in a filter — see checkbox), Toggle Button (favouriting — see toggle-button), a colour picker (an arbitrary colour value).
- **Supersedes:** swatch rows built from unlabelled `div`s; options rendered as stateless buttons; a sold-out state carried by opacity alone.
- **Superseded by:** Select presentation when the values outgrow two rows.

(Tier 1 in 36's model: it owns a value per option and composes Select and Image as presentations, not through a slot. The product detail buy box and the listing card are the commerce regions that host it; See 36-composition-tiers-and-sections and the blocks-and-tiers run, §C.)

## 13. Field POV evolution

1. **Availability became platform data.** Shopify's `product_option_value` (with `available`, `variant` and `product_url`) and the high-variant guide moved availability out of themes that iterated every variant and into the platform; Hydrogen's option values add `exists`, separating "not made" from "sold out".
2. **Shopify's guidance split from its own starter.** The Hydrogen starter renders values as buttons with no state, "so that SEO bots do not index these as duplicated links", and dims sold-out values with opacity. The 2026.10 variant-form guidance shipped in `@shopify/hydrogen` renders them as GET links with `aria-current`, an `sr-only` "(Sold out)", and native `disabled` only for non-existent combinations. The guidance is the newer position.
3. **Baymard moved from "buttons for sizes" to size–colour interdependency.** The 2021 finding was about exposing sizes; the 2024 apparel study asks that unavailable colours be marked once a size is chosen, on the listing and the product page alike.
4. **Swatch pickers arrived in product kits, for a different job.** Fluent 2's `SwatchPicker` and Spectrum 2's `ColorSwatchPicker` are recent additions, built for choosing colour values; they are not a sign that product systems took on commerce.

**Decided** (owner decision, 2026-12-13, on the four design calls the evidence informed but did not settle):

- **Identity and naming: one `VariantPicker` plus a display-only `Swatch`.** The picker renders each option as a radio group of swatches or buttons, or as a select (after Dawn, Horizon and Catalyst's display-type switch). `Swatch` is a non-interactive chip that the picker, a select trigger, a filter and a card all draw. **The product card's swatch row is not a picker mode:** it is a list of links to the product in each colour, built from `Swatch`. *Considered and rejected:* a standalone colour-only `SwatchGroup` / `Swatch` (Salesforce, Fluent), which leaves sizes to other components; `SwatchPicker` as the name, which collides with the colour-value control; and in-card selection as a mode of the picker (Horizon's cards).
- **Unavailable combinations: sold-out values stay selectable, so the shopper can view them and subscribe to a back-in-stock alert; non-existent combinations are disabled; nothing is hidden.** The status is always named in text. *Considered and rejected:* disabling sold-out values (Venia), which takes them out of the tab order so a keyboard or screen-reader user may never learn the colour exists; and hiding non-existent values, which Hydrogen's guidance forbids ("**NEVER hide option values based on the current selection.**") and which makes the list change shape under the shopper's hand.
- **Default selection: preselect the option the visible imagery shows (usually colour); fit-critical options such as size start unset, and Add to cart asks for them.** It is behaviour, not a prop. *Considered and rejected:* preselecting the first available variant (Shopify's `selected_or_first_available_variant`), which chooses a size for the shopper; and preselecting nothing (Hydrogen's option, radio's default), which leaves the imagery showing a colour the picker does not.
- **Visual treatment: circle chips on a 44 by 44 CSS px target** (the chip may be smaller inside it), **and a two-tone selected ring** — an inner gap in the page colour and an outer ring in the text colour. Brands can change the shape token. The floors are unchanged: a selected indicator at 3:1 against both the page and the chip on every chip colour, the selected name in text, a boundary at 3:1 against every ground the picker may sit on, and selection not by colour alone. *Considered and rejected:* a single-colour check on the chip (Venia's white check on yellow at 1.07:1, Mantine's flip at 1.96:1 on a mid grey); square as the default shape; and a swatch size scale. The decision does not fix how the 3:1 boundary is drawn; the floor governs it.

**Also decided:** catalogue placement is Commerce (owner decision, 2026-12-12, #158). The brief had filed the picker under Form, because each option is a form control, like Rating.

## 14. Sources cited

Single-agent raw scan; every source below was read on **2026-12-12** unless marked unverified. The raw scan, with verbatim quotes, file paths and the contrast computations, is `_research/_inbound/2026-12-12-component-swatch-picker/claude-scan.md`.

- Shopify Dawn 16.2.0 — https://raw.githubusercontent.com/Shopify/dawn/main/snippets/product-variant-picker.liquid ; `snippets/product-variant-options.liquid` ; `snippets/swatch-input.liquid` ; `snippets/swatch.liquid` ; `assets/component-swatch-input.css` ; `assets/component-swatch.css` ; `assets/component-product-variant-picker.css` ; `assets/product-info.js` ; `assets/global.js` ; `sections/main-product.liquid` ; `locales/en.default.json`
- Shopify Horizon 4.5.0 — https://raw.githubusercontent.com/Shopify/horizon/main/snippets/variant-main-picker.liquid ; `blocks/variant-picker.liquid` ; `snippets/swatch.liquid` ; `snippets/variant-swatches.liquid` ; `snippets/strikethrough-variant.liquid` ; `snippets/variant-picker-styles.liquid` ; `assets/variant-picker.js` ; `config/settings_schema.json` ; `locales/en.default.json`
- Shopify Liquid reference, `product_option_value` and `swatch` — https://shopify.dev/docs/api/liquid/objects/product_option_value ; https://shopify.dev/docs/api/liquid/objects/swatch ; *Support high-variant products* — https://shopify.dev/docs/storefronts/themes/product-merchandising/variants/support-high-variant-products
- Shopify Hydrogen: `@shopify/hydrogen-react` 2026.4.6 `dist/types/getProductOptions.d.ts`; `@shopify/hydrogen` 2026.10.4 `skills/hydrogen-variant-form/SKILL.md` and `references/react.md`; `@shopify/create-hydrogen` 5.1.1 `dist/assets/hydrogen/starter/app/components/ProductForm.tsx` (npm, via jsDelivr)
- Salesforce PWA Kit, `@salesforce/retail-react-app` 11.0.0: `app/components/swatch-group/index.jsx`, `swatch.jsx`, `app/theme/components/project/swatch-group.js`, `app/components/product-view/index.jsx`, `app/hooks/use-variation-attributes.js`
- Adobe Commerce PWA Studio, `@magento/venia-ui` 11.7.4: `lib/components/ProductOptions/{option,swatch,swatchList,tile,getOptionType}.js`, `swatch.module.css`
- BigCommerce Catalyst `core` 1.17.0 — https://raw.githubusercontent.com/bigcommerce/catalyst/canary/core/vibes/soul/form/swatch-radio-group/index.tsx ; `button-radio-group/index.tsx` ; `card-radio-group/index.tsx` ; `core/data-transformers/product-options-transformer.ts`
- Fluent 2, `@fluentui/react-swatch-picker` 9.6.4: `lib/components/SwatchPicker/useSwatchPicker.js`, `ColorSwatch/useColorSwatch.js`, `ColorSwatch/useColorSwatchStyles.styles.raw.js`
- React Aria Components 1.23.0 `dist/private/ColorSwatchPicker.mjs`; `react-aria` 3.54.0 `dist/private/color/useColorSwatch.mjs`; Spectrum 2 `@react-spectrum/s2` 1.9.0 `dist/private/ColorSwatchPicker.mjs`
- Mantine `@mantine/core` 9.9.1 `esm/components/ColorPicker/Swatches/Swatches.mjs`, `ColorSwatch/ColorSwatch.mjs`; `@zag-js/color-picker` 1.49.2 `dist/color-picker.connect.mjs`; Ark UI 5.40.3 and Chakra UI 3.38.0 package contents
- Absences by package contents: `@shopify/polaris` 13.9.5, `@mui/material` 9.6.0, `@carbon/react` 1.122.1, `@carbon/ibmdotcom-web-components` 2.65.0, `@primer/react` 38.49.0
- W3C WCAG 2.2 Understanding SC 1.4.11 Non-text Contrast — https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html ; Understanding SC 2.5.8 Target Size (Minimum) — https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
- W3C WAI-ARIA APG, Radio Group pattern — https://www.w3.org/WAI/ARIA/apg/patterns/radio/
- Baymard Institute: Kathryn Reeves, *Always Use "Buttons" for Size Selection (28% of Desktop Sites Don't)* (9 Feb 2021) — https://baymard.com/blog/use-buttons-for-size-selection ; Iva Olah, *New Apparel & Accessories UX Research: 3 High-Level Takeaways* (30 Oct 2024) — https://baymard.com/blog/apparel-ecommerce-ux-research-launch ; Mark Crowley, *Combine Variations of Products into One List Item (12% Don't)* (7 Sep 2021) — https://baymard.com/blog/combine-variations-one-list-item ; Edward Scott, *Make All Color Swatches Available in Mobile List Items for Visually Driven Product Types (57% Don't)* (8 Aug 2023) — https://baymard.com/blog/mobile-interactive-color-swatches
- Blocks-and-tiers run, §A and §C — `_research/_inbound/2026-11-18-blocks-and-tiers/claude.md`
- **Unverified:** Material 3's position (not read); Spectrum's ColorSwatchPicker docs page (site shell only; read from source); Baymard's 2026 relabelling of the mobile-swatches figure as "73% Don't" (search-result text); any Baymard finding on image swatches versus colour chips; Catalyst's handling of out-of-stock values outside the transformer read; every screen-reader announcement described above.

## 15. Agent-consumable schema

```yaml
identity:
  id: swatch-picker
  name: VariantPicker   # owner decision 2026-12-13 (§13)
  aliases: [variant-picker, variant-selector, swatch-group, swatch-picker, option-picker, product-options, color-swatches, size-selector]
  category: commerce
  status: stable
description: >
  The control for choosing a product's options (colour, size, material) so the
  selection resolves to one variant: one VariantPicker that renders each option
  as a native radio group of swatches or buttons, or as a select, plus a
  display-only Swatch chip (owner decision 2026-12-13, §13). The product card's
  swatch row is a list of links built from Swatch, not a picker mode. Each
  swatch is named by the merchant's colour name (never a hex or a generated
  name); selection shows by a two-tone ring at 3:1 against both the page and
  the chip on every chip colour, plus the selected name in the option label,
  never by colour alone; chips are circles on a 44px target; every swatch has a
  boundary at 3:1 against every ground the picker may sit on; nothing selects
  on hover. Sold out stays selectable with "sold out" in its name, non-existent
  is natively disabled, nothing is hidden. The option the imagery shows is
  preselected; size starts unset. Not a colour-value picker, not a filter
  facet, not a segmented view switch. Tier 1.
anatomy:
  parts:   # per option; all generated from data, none placed by the consumer
    - "option label — option name + selected value name in text ('Colour: Midnight Navy'); the group's accessible name"
    - "values — one visually hidden native radio per option value, its label holding the presentation"
    - "swatch — colour chip or image crop; non-interactive; 3:1 boundary"
    - "button — value text in a bordered box (sizes)"
    - "availability mark — two-tone diagonal strike plus text in the value's name"
    - "select presentation — native select; options carry value name and availability text; selected swatch beside the closed control"
    - "error text — 'Choose a size', from the form substrate"
api:
  inherits: radio   # each option: group, keyboard, form integration
  data-model: "options[] of {name, values[]}; value {id, name, swatch?: {color | image}, exists, available, selected}; names localised by the catalogue; exists/available from the commerce engine"
  props:
    - {name: options, type: "Option[]", default: null, required: true, description: "the product's options with engine-computed exists/available per value"}
    - {name: presentation, type: "per option: enum [swatch, button, select]", default: "swatch when every value has swatch data, else button", required: false, description: "select for lists beyond about two rows or long value names"}
    - {name: onSelect, type: "(optionName: string, valueId: string) => void", default: null, required: false, description: "fires on commit (click, tap, Space, arrow on a native radio); never on hover"}
    - {name: name, type: string, default: generated, required: false, description: "form substrate; one radio name per option"}
    - {name: required, type: boolean, default: true, required: false, description: "an unset option blocks add to cart with 'Choose a {option}'"}
    - {name: onPreview, type: "(optionName, valueId | null) => void", default: null, required: false, description: "pointer hover preview (e.g. the gallery image); never commits"}
  not-props: ["colour names (catalogue data)", "availability (engine data)", "unavailable-value behaviour (sold out selectable, non-existent disabled, nothing hidden)", "default selection (the option the imagery shows; size unset)", "swatch shape (a token, circle by default)", "swatch size (one 44x44 CSS px target)", "price (Price's)"]
subcomponents:
  - {name: VariantPicker.Option, kind: configuration, constraints: "one per product option with two or more values, generated from options; a single-value option renders as text, not a control"}
  - {name: Swatch, kind: configuration, constraints: "generated per value inside the picker; also exported standalone as a display-only chip (select trigger, filters, and the product card's swatch row, a list of links); decorative inside a named radio label; colour or image; 3:1 boundary cannot be switched off"}
states:
  inherits: radio
  runtime: [rest, hover, focus-visible, checked, sold-out, non-existent]
  option: [unset, set, invalid]
  notes:
    sold-out: "exists, not available: selectable, strike + 'sold out' in name, so the shopper can view it and subscribe to back-in-stock"
    non-existent: "no such combination: native disabled + strike"
    hidden: "never — values never disappear based on the current selection (Hydrogen guidance)"
    default-selection: "preselect the option the visible imagery shows (usually colour); fit-critical options (size) start unset and Add to cart asks for them"
    single-value: "rendered as text ('Material: Cotton'); whole picker hidden when no option has two or more values"
    availability-model: "top-down, adjacent (Shopify) or symmetric (Hydrogen; in our reading adjacent extended to unset options) — engine setting; the picker renders what it is given"
variants:
  presentation: [swatch, button, select]
  shape: "a token, not a variant: circle by default; a brand may change the shape token"
  size: "one 44x44 CSS px target; the chip may be smaller inside it"
  tone: "none"
accessibility:
  inherits: radio
  wcag-criteria: ["1.1.1", "1.3.1", "1.4.1", "1.4.11", "2.1.1", "2.4.3", "2.4.7", "2.5.8", "3.3.1", "3.3.2", "4.1.2"]
  aria-attributes: >
    per option: role=radiogroup + aria-labelledby the visible option label
    (option name + selected value name; radio §6 default), or fieldset + legend
    holding that text (Dawn, Horizon; the acceptable native alternative); one
    native input[type=radio]
    per value, visually hidden, labelled by the merchant's value name;
    availability in the name ('Midnight Navy, sold out'); swatch decorative
    inside the label (no role=img, no second name); no aria-disabled on a
    selectable value; native disabled only for non-existent combinations.
  keyboard-model: "radio model per option: one Tab stop, arrow keys move and select among values of one product (native follows-focus; section fetch and URL replace debounced, untested), Space selects; values that navigate to another product (combined listings) decouple selection from focus per radio §6's opt-out: arrows move, Space or click commits; arrow direction under RTL untested; disabled non-existent values skipped"
  focus-behavior: "focus stays on the activated value across re-render and cross-product navigation; focus ring distinct from the selected ring"
  naming: "merchant colour name, never hex (Mantine, Zag) or a generated colour name (React Aria getColorName); not title alone"
  selected-indicator: "FLOOR: a selected indicator >= 3:1 against both the page and the chip, on every chip colour, plus the selected name in the option label. Drawn as a two-tone ring: an inner gap in the page colour + an outer ring in the text colour (owner decision 2026-12-13, §13). Never a single-colour check (Venia white check on yellow 1.07:1; a luminance-0.5 black/white flip gives 1.96:1 near the threshold); an outlined check can meet 3:1"
  boundary: "every swatch >= 3:1 boundary or separator against every ground the picker may sit on, the darkest included (text-field §4) (white on white 1.00:1; Dawn 15% border 1.38:1; Catalyst ~1.25:1; Salesforce gray.200 1.23:1) — the chip colour is essential and cannot change"
  unavailable-mark: "two-tone strike reaching 3:1 on any chip (Dawn's line at 40% opacity is 2.61:1 on white) + text in the name; opacity alone is not a signal"
  hover: "never commits (Salesforce selects on mouseenter at desktop widths — trap); preview only"
  announcements: "the buy box announces the new price/availability once, politely (price §6); the picker does not"
  forced-colors: "chip keeps its colour (forced-color-adjust: none on the chip only); boundary, ring and strike use system colours"
  target-size: "44x44 CSS px target; 24px floor or the spacing exception (Fluent's 20px small swatch needs spacing)"
content:
  label-pattern: "'{Option}: {Selected value}' — one translated template; on cards a visually hidden 'Colours' label"
  value-pattern: "the catalogue's value name, localised upstream; never renamed by the component"
  availability-pattern: "'sold out' (exists, out of stock) vs 'unavailable' (does not exist); select option 'Midnight Navy — sold out'"
  error-pattern: "'Choose a size' — names the option, at the group; never 'select a variant'"
  empty-pattern: "single-value option shown as text; no picker when nothing has two or more values; never a lone swatch on a single-colour card"
  cta-pattern: "add-to-cart text follows the selection: 'Add to cart' / 'Sold out' / 'Select a size' (the button's text, driven by picker state)"
motion:
  select: "ring appears immediately; Horizon-style sliding pill acceptable; instant under reduced motion"
  focus: "focus ring never animated"
  gallery: "image change on colour is the gallery's motion, not the picker's"
i18n:
  names: "option and value names are catalogue data per locale; label template translated whole"
  colour-terms: "colour names are cultural and approximate; another reason not to generate them"
  rtl: "row flows from inline start; native radios follow document direction; strike decorative (Horizon mirrors it)"
  expansion: "option label wraps; size buttons grow, never truncate"
  size-systems: "US/EU/UK size labels are data"
implementation:
  - "native radios under the swatches (Dawn visually hidden; Horizon opacity 0 over the label); Radix radios (Catalyst) are an acceptable ARIA equivalent"
  - "links with aria-current (Hydrogen 2026.10 guidance) are the serious alternative for URL-routed headless builds needing no-JS selection — contested, not the default"
  - "availability from the engine, never computed by iterating variants (Shopify caps product.variants at 250)"
  - "history.replaceState / router replace on selection, no scroll reset; the URL restores the selection"
  - "restore focus to the activated value by stable id after section re-render; keep element type stable across combined-listing switches"
  - "colour into a CSS custom property, image swatches as small focal-point crops"
  - "Figma: presentation variant + availability booleans; Swatch component with colour/image modes and a fixed boundary; hidden availability text documented in the description"
composition:
  composes-with: [radio, select, image, text-field, form]
  hosted-by: [card]   # Swatch only, as a list of links; the picker is not a card mode
  sits-beside: [price, rating, button]
  alternative-to: [segmented-control, checkbox, toggle-button]
  supersedes: ["unlabelled div swatch rows", "stateless button swatches", "sold-out state by opacity alone"]
  superseded-by: ["select presentation, when values outgrow two rows"]
notes:
  inherited: "radio substrate per option (group, keyboard, form); boundary rule from text-field §4 and 31; buy-box announcement from price §6; tier placement from 36-composition-tiers-and-sections and the blocks-and-tiers run §C"
  contested:
    - "identity: one VariantPicker rendering swatch/button/select + a non-interactive Swatch (Dawn, Horizon, Catalyst display types) vs a colour-only SwatchGroup/Swatch (Salesforce, Fluent) — decided: one VariantPicker plus a display-only Swatch; the card's swatch row is a list of links built from Swatch, not a picker mode (owner decision, 2026-12-13)"
    - "unavailable combinations: selectable with a message (Dawn, Horizon, Salesforce; Hydrogen for sold out) vs disabled (Venia; Hydrogen for non-existent; Baymard's visible 'disabling'; Catalyst's component supports native disabled, stock wiring unverified) vs hidden (forbidden by Hydrogen) — decided: sold out selectable, non-existent disabled, nothing hidden; status named in text (owner decision, 2026-12-13)"
    - "default selection: first available (Shopify) vs none (Hydrogen option; radio default) vs the imagery's option preselected, size unset — decided: preselect the option the visible imagery shows, size unset; behaviour, not a prop (owner decision, 2026-12-13)"
    - "item semantics: native radios (practice; Dawn, Horizon, Catalyst via Radix, Salesforce via ARIA) vs links with aria-current (Hydrogen 2026.10 guidance) vs stateless buttons (Venia, Hydrogen starter, Mantine, Zag) vs listbox (React Aria ColorSwatchPicker, for colour values)"
    - "swatch name: merchant name (practice; Dawn, Horizon, Salesforce, Catalyst) vs colour string (Mantine, Zag) vs generated colour name (React Aria default)"
    - "selected indicator: the floor (>= 3:1 against both page and chip on every chip colour, plus the selected name in text) vs how it is drawn: two-tone ring (Fluent, Dawn's offset outline) vs single-colour check on the chip (Venia, Mantine; fails on some chip) vs outlined check vs fill (Salesforce square) — decided: a two-tone ring, inner gap in the page colour, outer ring in the text colour (owner decision, 2026-12-13)"
    - "unavailable signal to AT: text in the name (practice; Dawn, Horizon, Hydrogen) vs aria-disabled on a selectable radio (Horizon) vs native disabled (Venia; Catalyst's component supports it, stock wiring unverified)"
    - "visual treatment: swatch shape, size and how the 3:1 boundary and ring are drawn — decided: circle chips (brands can change the shape token), a 44px target, a two-tone selected ring; floors unchanged; how the boundary is drawn is not fixed beyond its 3:1 floor (owner decision, 2026-12-13)"
    - "catalogue placement: Form (first default, as Rating) vs a new Commerce heading — decided: Commerce (owner decision, 2026-12-12, #158)"
  unverified:
    - "every screen-reader announcement in §6 — read from markup, not heard; in particular how aria-disabled on a selectable native radio is announced"
    - "native radio arrow-key behaviour with disabled siblings and under dir=rtl, per browser — not tested"
    - "the boundary requirement for swatches is our reading of Understanding 1.4.11's boundary and essential-graphics text; the page does not mention swatches"
    - "image swatch vs colour chip vs variant photo — no comparative research found"
    - "which availability model (top-down, adjacent, symmetric) shoppers understand best — no research found (09 §1.48)"
    - "Baymard's mobile-swatches figure may have been revised to '73% Don't' in 2026 (search-result text only)"
    - "Material 3's position (not read)"
    - "Catalyst's component supports native disabled; whether the storefront wires it to stock is unverified — the transformer read sets no disabled from inventory (scan §5)"
    - "debouncing the section fetch and URL replacement under native follows-focus (§6, §11) — not tested in a browser or with a screen reader"
  trap: "selection on hover (Salesforce desktop); aria-disabled on a radio that stays selectable (Horizon); a white swatch with a 1.4:1 border on a white page; a single-colour check mark drawn on the chip; hex as the accessible name"
  evolution: "availability moved into platform data (Shopify product_option_value, Hydrogen exists/available); Hydrogen guidance moved from stateless buttons to GET links with aria-current; Baymard moved from 'buttons for sizes' (2021) to size–colour interdependency (2024); product kits added colour-value swatch pickers, a different job"
```

---

*Provenance: single-agent raw scan, `_research/_inbound/2026-12-12-component-swatch-picker/claude-scan.md` (12 December 2026; Claude only — no `external-agent.md`, so no second agent has checked any claim here), issue #67. Path B: straight from the raw scan to this brief, no synthesis file. The scan read primary sources only — theme source on GitHub default branches, published npm packages at the versions named (via jsDelivr), shopify.dev reference pages, the W3C Understanding documents and APG, and Baymard's public articles — each on 2026-12-12. Contrast ratios were computed from shipped values, not read. Nothing was tested in a browser, with a screen reader, in forced colours or in RTL; the accessibility claims about announcements are source readings and are listed in `notes.unverified`. The tier placement and the buy box that hosts the picker come from 36 and the blocks-and-tiers run. Practice positions, argued from the sources rather than read off any one of them: native radios per option; the merchant's colour name as each swatch's name; selection by an indicator at 3:1 against the page and the chip plus the selected name in text; a 3:1 boundary on every swatch (our reading of 1.4.11); availability as text in the name, never `aria-disabled` on a selectable value; no selection on hover; focus kept on the activated value; the buy box, not the picker, announces the result. The four design calls first held for the owner are decided in §13 (owner decision, 2026-12-13): component identity and naming (the card's swatch row is a list of links built from `Swatch`), the unavailable-combination behaviour, the default selection, and the visual treatment (circle chips, a 44px target, a two-tone selected ring). None is held. Catalogue placement, first held with them, is decided: Commerce (owner decision, 2026-12-12, #158). Conformant to `components/_schema.md`; it uses `subcomponents` and has no `slots`, because no part accepts another catalogue component as a filler — Select and Image are presentations the picker renders, not fillers a consumer places. `VariantPicker.Option` is generated per product option and `Swatch` per value, both configuration. A dual-agent second pass, and a screen-reader test of sold-out naming and `aria-disabled` across NVDA, JAWS and VoiceOver, are worth running before an engagement relies on the unavailable-value behaviour.*
