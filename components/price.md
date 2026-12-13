---
okf_version: "0.1"
type: component-brief
title: Price
description: The display of what something costs — a current amount and, when they apply, a reference ("was") price, a savings figure, a range or "from" price, a unit price and a tax note. A single-agent brief and the second first-wave commerce component in the catalogue, after Rating. No product system ships it; every commerce platform does, and they split on whether the component formats money or receives it formatted. It holds that Price is a semantic structure rather than a formatter (amounts arrive formatted, per 13, from a shared `formatMoney` utility over Intl), that it never does arithmetic (savings and the reference price are data, because the reference is a legal object in the EU), and that a sale is carried by an `s` element and a short hidden label on every amount, with the current price first — never by colour alone (a sale-price colour role defaults to the text colour), never by `aria-label` on the amount, never by a duplicate copy hidden from sight.
tags: [components, data, commerce]
category: Commerce
status: stable
aliases: [money, product-price, display-price, price-label, currency]
last-audited: 2026-12-08
timestamp: 2026-12-13
---

# Price

> Price looks like the simplest thing on a product card: a number with a currency symbol. Read the shipped code and it is the opposite. The amount is the easy part, and `Intl.NumberFormat` already does it. The hard parts are what sits around the amount — which price is the old one, what kind of old price it is, whether "$29" means the price or the cheapest of several, what the struck-through figure sounds like to a screen reader — and every commerce platform we read solves them differently, most of them in a way that fails somebody. No product system ships a Price at all, so there is no field default to inherit. We take positions on what the component owns (the structure and its accessible labels, not the maths, and not the formatting), how a sale is marked up (`s` plus a hidden label per amount, current price first), and where the reference price's meaning comes from (the commerce engine, which knows what the law requires and the component does not).

---

## 1. Framing

A Price displays what a product, line item or offer costs: one **current amount**, and, when they apply, a **reference amount** (the compare-at or "was" price), a **savings** figure, a **range** or "from" qualifier, a **unit price** and a **tax note**. It is a tier 1 component in 36's model: one job and its own anatomy, with a content model but no behaviour of its own (See 36-composition-tiers-and-sections).

**Who ships it is itself the finding.** Checked by package contents on 2026-12-08, `@carbon/react` 1.122.1, `@react-spectrum/s2` 1.9.0, `@primer/react` 38.48.0, `@mui/material` 9.6.0, `@fluentui/react-components` 9.75.3 and BigCommerce's admin system `@bigcommerce/big-design` 5.1.0 carry no file named price, money or currency. Polaris's App Home web components (api_version v2.0) have a money *input* and a `Number` that "renders the value you give it without formatting, rounding, or localizing it". Carbon for IBM.com ships a `pricing-table` for plan comparison and no price primitive. Every commerce platform ships one: Shopify Hydrogen (`Money`, `ProductPrice`), Shopify's Dawn and Horizon themes (a `price` snippet and block), Salesforce's PWA Kit (`DisplayPrice`), Adobe Commerce (`Price` in AEM CIF and in PWA Studio's Venia) and BigCommerce Catalyst (`PriceLabel`). It is the carousel finding again (see carousel §1): absent from product systems, present on every commerce surface.

The platforms disagree on one structural question, and it decides the API:

- **Price formats.** Hydrogen, Salesforce, AEM CIF and Venia take an amount and a currency code and call `Intl.NumberFormat` (or `react-intl`) inside the component, with the locale from a provider.
- **Price receives strings.** Dawn and Horizon format on the server with Liquid's `money` filter; Catalyst's `PriceLabel` takes amounts as preformatted strings (`interface Money { inc: string; ex: string; }`).

**Ours is the second** (§3, §11, §13): Price is the semantic structure around amounts that arrive formatted. That is the contract 13 already states for currency display — "A `Currency` component takes the formatted currency string and styles it" (See 13-internationalization-and-rtl) — and the commerce evidence gives it a sharper reason than 13 had.

What a Price *isn't*: a money input (that is a field — Polaris `s-money-field`, commercetools `MoneyInput`; see text-field), a pricing table (plan comparison is a pattern — see `patterns/index.md`, "Comparison & pricing tables"), the order total and its breakdown (a cart or checkout summary composes several Prices with labels; it is not one), or a sale badge (see badge). An amount in running prose — "Free delivery over £50" — is Text, not Price.

## 2. Anatomy and parts

All parts but the first are optional, and all are set through the component's props rather than placed by the consumer (§15 `anatomy`):

- **Current amount** — what the customer pays now. Always present, unless the price is unavailable (§4).
- **Reference amount** — the compare-at price, struck through. It carries a **kind** (§3): a previous price, a lowest-recent price, a recommended retail price.
- **Savings** — "Save £5" or "25% off". Data from the engine, never computed by Price (§3).
- **Qualifier** — "From" before a minimum price, or the second end of a range.
- **Unit price** — "€6.40 / kg", on its own line below the amount.
- **Tax note** — "Taxes included." The one part that is often better placed by the host than by each Price (§5).
- **Hidden labels** — a short visually hidden prefix before each amount ("Regular price", "Sale price", "Unit price", "Price range"). Not decoration; the accessible meaning of the whole component lives in them (§6).

**What Price does not have** is a slot. Nothing it holds is another catalogue component. The sale and sold-out badges Dawn renders beside the price are placed by the host card or buy box, where Baymard wants them anyway — "close proximity to the product price in the 'Buy' section" (Reeves, *How to Display Price Discounts on the Product Page*, Baymard, 25 May 2022). Horizon's price block also renders Shop Pay instalment terms; instalment messaging is a separate, usually third-party, component.

## 3. Properties / API

The field's input shapes, read from shipped code on 2026-12-08:

- **Hydrogen** `Money`: `data` (a `MoneyV2`, `{amount: string, currencyCode}`), `withoutCurrency`, `withoutTrailingZeros`, `measurement` (unit price), `measurementSeparator` (default `"/"`), `as` (default `div`). `ProductPrice` adds `priceType: regular | compareAt` and `valueType: min | max | unit`, and returns nothing for a compare-at price that is not higher than the price.
- **Salesforce** `DisplayPrice`: `priceData` (`currentPrice`, `listPrice`, `isOnSale`, `isRange`, `isASet`, `isMaster`, `pricePerUnit`), `currency`, `quantity`, `labelForA11y`.
- **Catalyst** `PriceLabel`: a discriminated union — `string | {type: 'plain'} | {type: 'range', min, max} | {type: 'sale', previous, current}` — each with a tax `mode: INC | EX | BOTH`.
- **AEM CIF** and **Venia** `Price`: `value` (number) and `currencyCode`, and nothing else.

Catalyst's union is the shape to copy: it names the *case* (plain, range, sale) instead of inferring it from which props happen to be set. Ours extends it:

- **`amount`** — the current price, a formatted string. Required.
- **`reference`** — `{ amount, kind }`, optional. `kind` is `previous | lowest-recent | recommended`, and it chooses the label (§7).
- **`savings`** — a formatted string ("Save £5", "25% off"), optional.
- **`range`** — `{ min, max }` or `from`, optional; mutually exclusive with `reference` for a single amount.
- **`unit`** — `{ amount, measure }`, optional ("€6.40", "kg").
- **`taxNote`** — a string, optional.
- **`size`** — `sm | md | lg`, mapped to the type ramp (see text).
- **`tabular`** — boolean, default false; tabular numerals for prices that stack in columns (cart lines, order tables). Polaris makes the same split: its `Number` "applies tabular numerals automatically, which is what makes it different from text" (Polaris `Number`, shopify.dev; source read in the brief pass, 2026-12-08).
- **`value`** / **`currency`** — optional raw amount (decimal string) and ISO 4217 code, rendered into `<data value>` for anything machine-reading the DOM.

**Amounts arrive formatted** (§13). This is the load-bearing choice, and four of seven implementations do the opposite (Hydrogen, Salesforce, AEM CIF and Venia format inside; Dawn, Horizon and Catalyst receive strings), so it is argued rather than assumed (§11). The short version: the commerce engine already holds the store's money format, the market's currency-display setting and the tax mode; Dawn, Horizon and Catalyst all format before the component; and 13's boundary keeps locale knowledge out of the system. A shared `formatMoney(value, currency, locale, options)` utility wraps `Intl.NumberFormat`, so every surface formats the same way and the formatting rules in §9 live in one function and not in every component; Stat's `formatNumber` is its sibling (see stat).

**Price never does arithmetic.** Salesforce's `DisplayPrice` multiplies `currentPrice * quantity` in the view, on JavaScript floats (`0.1 + 0.2` is `0.30000000000000004`). Hydrogen parses its decimal string with `parseFloat` before formatting. Neither is wrong for display, but a component that multiplies will one day compare or round, and money is not a float. **Line totals, savings and percentages come from the commerce engine.** For the reference price and the percentage this is more than hygiene: the EU's highest court has held that an announced reduction "must be determined on the basis of the lowest price applied by the trader during a period not shorter than 30 days prior to the application of the price reduction" (CJEU, Case C-330/23 *Aldi Süd*, press release 152/24, 26 Sep 2024). A component handed "£40 was £50" cannot know whether £50 is the figure the law allows it to compare against. Only the engine can, so the engine supplies the reference, its kind and the savings.

## 4. States and variants

Price has **no interactive state**. It is not focusable and does nothing on hover. What it has are **data states**, which the case in §3 determines:

- **regular** — one amount.
- **sale** — current amount plus reference amount, optionally savings.
- **range** / **from** — a minimum, or a minimum and a maximum.
- **unavailable** — the price cannot be shown (variant combination does not exist). Hydrogen's starter renders a non-breaking space so the line keeps its height; Dawn hides the price with `visibility: hidden` (Dawn 16.2.0 `component-price.css`; source read in the brief pass, 2026-12-08). Ours: keep the line height, render nothing readable, and let the host say why (see inline-message). A product with no price shown is a problem in itself — "Most users won't understand why prices are not shown in list items" (Olah, *Product Listing UX*, Baymard, 30 May 2023).
- **loading** — reserve the final line height (see skeleton). A price that pops in moves the add-to-cart button.

**Variants:** `size`, `tabular`. **No tone axis.** A sale is a data state, not a colour variant (§6). The sale amount takes a **sale-price colour role** that defaults to the normal text colour, so a brand can opt into a sale colour at 4.5:1 or better without a component change (§13). The default matches the code we read — Dawn's sale price and Catalyst's `--price-light-sale-text` both default to the foreground colour, and Dawn signals the sale with the struck price and a "Sale" text badge.

## 5. Usage guidance

- **Use** wherever a product, variant, line item or offer shows its cost: product cards, the buy box, cart and order lines, recommendation rails, a sticky mobile buy bar.
- **Don't use**
  - for an amount inside a sentence → **Text**;
  - for an editable amount → a money field (see text-field);
  - for plan comparison → the comparison and pricing table pattern (see `patterns/index.md`);
  - for a cart or order total with its breakdown → a summary list in which each figure is a Price with its own label (see list).
- **Always show the price in listings.** Baymard's one public line on list pricing is "When prices are missing, users will be unable to efficiently scan list items to evaluate the suitability of products" (guideline #452, updated December 2026; the advice itself is Premium-only and was not read).
- **"From" or a range — never a bare minimum.** When variants differ in price, a single number reads as the price. Hydrogen's starter template does exactly this: its `ProductItem` renders `priceRange.minVariantPrice` with no qualifier. Dawn and Salesforce prefix "From"; Horizon cards and Catalyst show the range. **Our default is "From" on listing cards** (short, and the minimum is what draws the click) **and the full range where the spread is the information** — a volume-pricing table, a comparison. Baymard saw users infer variations from a "listed price range" at Williams Sonoma, and found it cumbersome across a long list (Olah, 2023).
- **Discounts: absolute and relative, close to the price, once.** Baymard: show both the amount and the percentage where there is room; where there is not, the "Rule of 100" — "25% off" rather than "$5 off" on a $20 item, absolute amounts above $100; and repeat an offer only in "identical or almost identical" wording (Reeves, 2022). A participant's "'Save 10%', but it's not clear if that is already factored into the price" is why savings sits *with* the amounts and not in a banner elsewhere.
- **Unit price for anything sold by quantity, weight or volume.** Most sites still omit it: "86% Don't", in the title of Olah's *Display "Price Per Unit" For Multiquantity Items* (Baymard, 18 Jul 2023). The total stays dominant; the unit price is quieter but findable; the unit is the one that matters for the product, used consistently across comparable products — CVS showing some medicines per tablet and others per ounce defeated comparison.
- **Tax note: once per surface, from the market setting.** Horizon renders "Taxes included." or "Duties and taxes included." from the cart's tax mode; Catalyst repeats "(Inc. Tax)" after every amount. A note per amount on a grid of 24 cards is noise; put it once near the first price in the buy box and once in the cart. B2B and markets that require both figures use Catalyst's `BOTH` shape — two labelled lines — and here the label belongs on each line. Hidden costs are the single largest reason Baymard's US shoppers abandon a checkout: "Extra costs too high (shipping, tax, fees)" at 40% (*Cart Abandonment Rate*, updated 28 Oct 2026). The tax note is where the price stops hiding them.

## 6. Accessibility

Price is static text, so most of the WCAG load is on its markup and its colours. Component-specific:

- **The struck price is `<s>`, not `<del>`, and not a styled span.** The HTML standard's own example of `s` is a price — "`<s>Recommended retail price: $3.99 per bottle</s>`" — and `s` is for "contents that are no longer accurate or no longer relevant", while `del` is for document edits (WHATWG HTML §4.5.5). Both map to the ARIA `deletion` role (HTML-AAM, W3C Working Draft, 4 Dec 2026). Horizon strikes its compare-at price with CSS `line-through` on a `span`, which leaves the strike invisible to every assistive technology; Dawn, Hydrogen's starter and Salesforce use `s`.
- **`<s>` alone is not enough, and the reason has changed.** The long-standing claim was that screen readers do not announce strikethrough at all. Roselli's 2025 retest (updated July 2026) found that most now say something: NVDA with Firefox says "deleted", JAWS with Chrome "deletion … end deletion", Orca and TalkBack "deletion"; Narrator says nothing; VoiceOver on iPadOS announces nothing in read-all, and VoiceOver on macOS before 26 dropped the text *preceding* the element in read-all (Apple bug #286267, fixed in macOS 26) (*Tweaking Text Level Styles, Reprised*). So support is partial, and where it exists it says "deletion" — which tells a listener that a figure is struck, not that it was the regular price, and not which of two figures they will pay. **Every amount in a sale gets a short visually hidden prefix: "Regular price" before the reference, "Sale price" before the current amount** — Dawn's and Horizon's pattern and wording. With `s` and the prefix together, and current first, JAWS should read "Sale price, £40, Regular price, deletion, £50, end deletion" (predicted from Roselli's results; untested): redundant, never ambiguous.
- **Not `aria-label` on the amount.** Salesforce puts `aria-label="original price …"` on the `s` and `aria-label="current price …"` on a `b`. WAI-ARIA 1.2 lists `deletion` and `generic` (what HTML-AAM maps `s` and `b` to) under "Roles which cannot be named (Name prohibited)". A prohibited name may be ignored or may be read; either way it is not a contract. Salesforce then renders a second, visually hidden copy of each price as well, so a screen reader hears each price twice whether or not it honours the label.
- **Not a hidden duplicate.** Catalyst renders an `sr-only` sentence ("Original price was {price}.") and marks the visible figure `aria-hidden`. It works for screen readers, but the visible and spoken texts are now two strings that can drift, and voice-control users say what they see. The prefix pattern keeps one copy of each amount in both trees.
- **No role, no name, no live region on the container.** Hydrogen's starter wraps every price in `role="group" aria-label="Price"`, which adds a named group to every card in a grid for no navigational gain. Salesforce puts `aria-live="polite"` on the hidden copy of every price, so each tile on a listing is a live region. When a variant choice changes the price in a buy box, **the buy box owns one polite announcement** of the new price (see toast for the live-region pattern); the Price inside it does not announce itself.
- **The struck price must meet 4.5:1.** It is information, not decoration. Hydrogen's starter sets the struck price at `opacity: 0.5` and Catalyst at `opacity-50`; 50% opacity gives at best 3.95:1 (pure black on white) and less for any lighter text colour, which fails 1.4.3 for normal text; Dawn's 75% on its default #121212 is 8.45:1. Dim it with a token that is checked for contrast, not with opacity on an unknown background (See 31-color-systems).
- **A sale is never carried by colour alone (1.4.1).** The strike, the hidden labels and the visible savings or "Sale" badge carry it; a brand that remaps the sale-price colour role to red adds to them, never replaces them, and holds that colour to 4.5:1.
- **Keep an amount on one line, let amounts wrap apart.** `Intl.NumberFormat` already puts a no-break space between symbol and digits where the locale has one (U+00A0 in `de-DE`, U+202F as the French group separator); Horizon adds `white-space: nowrap` to each amount. Do not nowrap the whole component, or a range with a reference price will overflow a 320px card (1.4.10).
- **WCAG SCs:** 1.3.1 (the old/new relationship is programmatic), 1.4.1, 1.4.3, 1.4.10, 1.3.2 (DOM order is reading order, §7).

## 7. Content guidelines

- **Order: current price first.** The field splits. Hydrogen's starter, Salesforce and Horizon (whose `show_sale_price_first` setting defaults to on) put the current price first; Dawn and Catalyst put the reference first. **Ours is current first** ("£40, was £50"), in the DOM and on screen, with no order prop (§13): it is the figure the customer pays, Baymard's discount advice is about making that figure findable, and with hidden labels on both a listener is never misled by either order. The visual reversal — showing the struck price first while the DOM keeps current first — is the trap: it splits reading order from visual order (1.3.2).
- **The label names the kind of reference price.** "Regular price" (Dawn, Horizon) fits a previous price and is hidden. A **lowest-recent** reference is labelled visibly — the ad in the *Aldi Süd* case carries "Lowest price in the last 30 days" — and so is a **recommended** retail price ("RRP £50"); there the label is part of what the shopper reads, not only what the screen reader says. In the EU, a percentage or promotional reduction measured against a `previous` price that is not the 30-day lowest is what the Court ruled against (CJEU, Case C-330/23 *Aldi Süd*, press release 152/24, 26 Sep 2024); a visible "Lowest price in the last 30 days" label beside it does not cure it. That label example comes from the advert at issue in the case, not from a pattern the Court endorsed. Which wording a market requires is a legal question we have not read the law for (§15 `notes.unverified`).
- **Hidden labels: short, noun-first, translated.** "Regular price", "Sale price", "Unit price", "Price range" — the Shopify set, which every Shopify theme already translates. Not sentences ("Original price was …"): a listener tabbing through a grid of cards hears them dozens of times.
- **"From" is one word before the amount** ("From £29"), translated as a whole string with a placeholder (Dawn's `"From {{ price }}"`), never concatenated, because word order changes by language.
- **Savings:** "Save £5" or "25% off" — the short forms Baymard's examples use. Never both a savings line and a badge saying the same thing in different words (Reeves, 2022).
- **Unit price:** the unit after a slash or "per" ("€6.40 / kg", "77.7¢ ea." in Baymard's examples). Hydrogen's `measurementSeparator` defaults to `/`; Dawn's locale file carries an accessibility string `unit_price_separator: "per"`.
- **Free:** an amount of zero renders as the formatted zero unless the content team supplies "Free" — Price does not decide that a zero is a promotion.
- **Error / empty:** Price has no error message of its own; the unavailable state (§4) is explained by the host.

## 8. Motion and transition

None. A price does not count up, flash or slide when it changes with a variant; it changes in place. The one transition is the buy box's — if the whole buy box cross-fades on variant change, the price goes with it, and under `prefers-reduced-motion: reduce` it changes instantly (See 18-motion-foundations).

## 9. Internationalization

The rules the formatting utility must follow — whether a platform's money filter or our `formatMoney` applies them. Outputs below were computed with Node 22.23.5 (ICU 78.3, CLDR 48.0), value 1,234,567.5:

- **Symbol position and spacing come from the locale, never from code.** `en-US` USD `$1,234,567.50`; `de-DE` EUR `1.234.567,50 €`; `nl-NL` EUR `€ 1.234.567,50`; `fr-CA` CAD `1 234 567,50 $`; `de-CH` CHF `CHF 1'234'567.50`; `en-IN` INR `₹12,34,567.50`, lakh grouping. Concatenating a symbol and a number gets every one of these wrong somewhere (See 13-internationalization-and-rtl).
- **Fraction digits come from the currency (ISO 4217), not a constant.** JPY has none (`￥1,234,568`); KWD has three (`KWD 1,234,567.500`). MDN: the currency default "is the number of minor unit digits provided by the ISO 4217 currency code list". Hydrogen's `withoutCurrency` formatter hard-codes two digits, so — reading the source — a yen amount without its symbol would print `1,000.00`. Never set fraction digits by hand for currency.
- **Trailing zeros: by surface, applied uniformly.** `trailingZeroDisplay: "stripIfInteger"` turns `$100.00` into `$100` and leaves `$100.50` alone; Hydrogen's `withoutTrailingZeros` does the same. GOV.UK's style is "£75.50 but not £75.00". **Commerce surfaces — prices, carts, checkout — always show the minor units**, because a listing mixing `£75` and `£74.50` misaligns and reads as two kinds of price; that is `formatMoney`'s default. Editorial and marketing copy may drop them for whole amounts ("from £75" in a campaign line). Never mix the two within one list, and strip only through the formatter, never by trimming strings (§13).
- **The symbol depends on the reader's locale, so ambiguity is real.** `en-CA` renders USD as `US$`, `en-US` renders CAD as `CA$`, and `en-AU` renders AUD as a bare `$` (Intl, ICU 78.3; source read in the brief pass, 2026-12-08). A store that sells in several dollar currencies shows the ISO code. Shopify's themes treat it as a setting — Dawn's `currency_code_enabled`, and in Horizon separately for product pages and product cards. Price takes whatever string it is given; the choice is the market configuration's.
- **Ranges through `formatRange`.** `$10.00 – $20.00` in `en-US` (with an en dash), `10,00–20,00 €` in `de-DE` (one currency sign). Hand-joining two formatted amounts with a hyphen — Dawn's `"{{ minimum }} - {{ maximum }}"` and Horizon's card range (`snippets/price.liquid`) — repeats the symbol where the locale would not, and may be read as "minus" (unverified).
- **Bidirectional text.** `he-IL` and `ar-EG` output carries U+200F right-to-left marks; `ar-EG` uses Arabic-Indic digits by default. Wrap each amount in `<bdi>` (Horizon does) so a price in an RTL label, or an LTR price in an RTL page, does not reorder its parts. Whether a market shows Arabic-Indic or Latin digits is that market's choice, made in the locale (`-u-nu-latn`), not in the component.
- **Text expansion** hits the labels, not the amounts: "From", "Taxes included", "Save" in German or Finnish. Allow the qualifier and tax note to wrap below the amount.

## 10. Naming

The field: `Money` and `ProductPrice` (Hydrogen), `DisplayPrice` with `CurrentPrice` and `ListPrice` (Salesforce), `Price` (AEM CIF, Venia), `PriceLabel` (Catalyst), the `price` block and `<product-price>` element (Horizon). 13 sketches a `Currency` component. **The component is `Price`** — the plainest name, the one two platforms already use, and the one the blocks-and-tiers run uses for the buy box region. **The utility is `formatMoney` and the data type `Money`** (`{ amount, currency }`), not a second component (§13). Aliases to map: `ProductPrice`, `DisplayPrice`, `PriceLabel`, `Currency`. The reference amount is "reference price" in our props, "compare-at price" in Shopify, "list price" in Salesforce, "previous" in Catalyst; we take neither "compare-at" (platform jargon) nor "original" (a legal claim the component cannot make).

## 11. Implementation notes

- **Why strings in, when four of seven implementations format inside.** Three reasons, in order of weight. First, the engine owns the inputs to formatting that matter commercially — the store's money format, per-market currency display, tax-inclusive or exclusive amounts (Catalyst passes both, `{inc, ex}`) — and Dawn, Horizon and Catalyst all format before the component for this reason. Second, it is 13's boundary, and moving formatting into the component would contradict a numbered file. Third, server-rendered pages that format on the server and hydrate on the client get one string, not two potentially different ICU outputs (our reasoning; not tested). The cost is real: the app must call the formatter, and must call `formatRange` for ranges. `formatMoney` carries both, so the cost is one import (§13).
- **If you do format inside** (a Hydrogen or Salesforce build that keeps the platform component), take the platform's hook rather than calling `Intl` per render, and check two things the source showed: Hydrogen's `withoutCurrency` forces two fraction digits, and Salesforce multiplies by quantity on floats.
- **Data type:** an amount is a decimal string (Shopify `MoneyV2.amount`) or an integer in minor units with its fraction digits (commercetools `centAmount` + `fractionDigits`; Dawn's prices are minor units — "1999 minor currency units"). Never a float in storage or transport.
- **`<data value>` for the machine-readable amount.** "The `data` element represents its contents, along with a machine-readable form of those contents in the `value` attribute" (WHATWG HTML). Search-engine structured data is the page's job, in JSON-LD on the product's `Offer` — schema.org asks for the ISO code in `priceCurrency` "instead of including ambiguous symbols such as '$'" and "'.' … rather than ','" as the decimal point — not something each Price emits.
- **Styled parts are a risk.** Venia renders each `formatToParts` part in its own `span` so a brand can raise the cents or shrink the symbol. Whether every screen reader reads split spans as one number is unverified; if a brand needs styled parts, test with VoiceOver on iOS before shipping, and keep the hidden label outside the split.
- **Compare-at that is not higher is not a sale.** Hydrogen's `ProductPrice` returns `null` for a compare-at price at or below the price. Guard for it in the engine mapping, so a data-entry mistake never renders "~~£40~~ £40".
- **Figma:** Price is a text-only component with a boolean per optional part (reference, savings, unit, tax note) and a variant for the data case; the hidden labels exist only in code and belong in the component description so designers know they are there.

## 12. Related and alternative components

- **Composes with:** Text (every part is text set in the ramp — see text). Price places no other catalogue component.
- **Hosted by:** the product card (a domain card; see card), Table and List for cart and order lines (see table, list), the carousel rail of recommendations (see carousel), the product detail buy box and the cart (the blocks-and-tiers run's buy box and cart regions; See 36-composition-tiers-and-sections).
- **Sits beside:** Badge ("Sale", "Sold out" — placed by the host; see badge), Inline Message (why a price is unavailable; see inline-message).
- **Alternative to:** Text, for an amount in prose; a money field, for an editable amount; Stat, for a money figure reported rather than charged — revenue on a dashboard, a figure in a stats strip (one `Stat` component — see stat §13).
- **Supersedes:** hand-built "was/now" markup per template; `{{ symbol }}{{ amount }}` string concatenation.
- **Superseded by:** nothing in the catalogue.

(Tier 1 in 36's model. The commerce families it fills — listing, product detail, cart — are in 36 and the blocks-and-tiers run; locale formatting is 13's; Rating and the swatch / variant picker sit beside it in the buy box — see rating and swatch-picker, whose selection drives which amount Price shows.)

## 13. Field POV evolution

1. **Product systems never took it on.** As of December 2026 no product system we checked ships a price display; Polaris's newest set ships a tabular `Number` that explicitly does not format. Price is a commerce-platform component, like carousel.
2. **The reference price became a legal object.** Since the EU's 2019 amendment to its price-indication rules and the *Aldi Süd* judgment (26 Sep 2024), the struck price in an EU storefront is a statement about the trader's lowest recent price, not a free design choice. Shopify's help centre tells merchants they "need to display the lowest price that you previously charged for a product within the last 30 days or more", and hides compare-at prices for EEA customers by default in Markets for stores whose primary market is outside the EEA. The component consequence is §3's: the kind of reference is data.
3. **Screen-reader support for strikethrough moved from none to partial.** Roselli's tests through 2025–26 show NVDA, JAWS, Orca and TalkBack announcing `s`/`del`; Narrator still does not; VoiceOver on iPadOS announces nothing in read-all, and VoiceOver on macOS before 26 dropped the text preceding the element in read-all (Apple bug #286267, fixed in macOS 26); and JAWS has added and removed support. The hidden-label pattern stays necessary, but the `s` element now earns its place too.
4. **Shopify's own themes diverged.** Dawn (16.2.0) strikes with `s`, puts the reference first and labels every amount. Horizon (4.5.0), its successor reference theme, keeps the labels but strikes with CSS on a `span`, puts the sale price first by default, wraps amounts in `<bdi>`, and puts the tax note in the price block. The labels survived the rewrite; the semantic strike did not.
5. **Typed price cases.** Catalyst's `plain | range | sale` union, with a tax mode on each, is the clearest statement yet that a price is a small content model, not a number. It is also the first to put both tax figures in the type.

**Decided** (owner decision, 2026-12-13, on the calls first held for the owner):

- **Formatting: the app formats; Price receives formatted strings.** 13's boundary stands unchanged. A shared `formatMoney` utility wraps `Intl.NumberFormat` (and `formatRange`), so every surface formats the same way; Stat shares the boundary through `formatNumber` (see stat). *Considered and rejected:* formatting inside the component (Hydrogen, Salesforce, AEM CIF, Venia — four of seven implementations), because the commerce engine holds the store's money format, the market's currency display and the tax mode, and because the source showed what in-component formatting gets wrong: Hydrogen's `withoutCurrency` forces two fraction digits, Salesforce multiplies by quantity on floats (§11).
- **Sale colour: a sale-price colour role that defaults to the normal text colour.** A brand opts into a sale colour, at 4.5:1 or better, by remapping the role, with no component change. Colour is never the only signal: the strike, the hidden labels and the savings or badge carry the sale (§6). *Considered and rejected as a default:* a distinguishing sale colour out of the box (Baymard's advice, the REI example — Reeves, 2022), which the Dawn and Catalyst defaults do not ship and which a brand can still choose through the role.
- **Order: current price first** ("£40, was £50"), visually and in reading order. No order prop. *Considered and rejected:* reference first (Dawn, Catalyst), and an order prop, whose only use would be the reference-first order or a visual reversal that splits reading order from visual order (1.3.2).
- **Trailing zeros: commerce surfaces always show minor units**; editorial and marketing copy may drop them for whole amounts; never mix within one list. This is `formatMoney`'s default. *Considered and rejected:* stripping per market everywhere (GOV.UK's "£75.50 but not £75.00", Hydrogen's `withoutTrailingZeros`), which misaligns a listing that mixes whole and fractional prices.
- **Naming: the component is `Price`, the utility `formatMoney`, the data type `Money`.** *Considered and rejected:* `Money` as a second display component (Hydrogen), `Currency` (13's sketch), `DisplayPrice` and `PriceLabel`, kept as search aliases.

## 14. Sources cited

Single-agent raw scan; every source below was read on **2026-12-08** unless marked unverified. The raw scan, with verbatim quotes, source paths and the locally computed formatting table, is `_research/_inbound/2026-12-08-component-price/claude-scan.md`.

- Shopify Hydrogen, `@shopify/hydrogen-react` 2026.4.6 (npm): `dist/types/Money.d.ts`, `useMoney.d.ts`, `ProductPrice.d.ts`, `dist/browser-prod/Money.mjs`, `useMoney.mjs`, `ProductPrice.mjs`; doc page https://shopify.dev/docs/api/hydrogen/latest/components/money (api_version 2026-10)
- Shopify Hydrogen starter template, `@shopify/create-hydrogen` 5.1.1 (npm): `dist/assets/hydrogen/starter/app/components/ProductPrice.tsx`, `ProductItem.tsx`, `styles/app.css`
- Shopify Dawn 16.2.0 — https://raw.githubusercontent.com/Shopify/dawn/main/snippets/price.liquid ; `snippets/unit-price.liquid` ; `assets/component-price.css` ; `locales/en.default.json`
- Shopify Horizon 4.5.0 — https://raw.githubusercontent.com/Shopify/horizon/main/blocks/price.liquid ; `snippets/price.liquid` ; `snippets/unit-price.liquid` ; `snippets/price-styles.liquid` ; `locales/en.default.json`
- Shopify Polaris, App Home web components (api_version v2.0) — https://shopify.dev/docs/api/app-home/polaris-web-components ; Number — https://shopify.dev/docs/api/app-home/latest/web-components/typography-and-content/number.md
- Shopify Help Center, *European Price Indication Directive* — https://help.shopify.com/en/manual/compliance/legal/pricing-indication-directive (secondary on the law)
- Salesforce PWA Kit, `@salesforce/retail-react-app` 11.0.0 (npm): `app/components/display-price/` (`index.jsx`, `current-price.jsx`, `list-price.jsx`, `messages.js`)
- BigCommerce Catalyst `core` 1.16.0 — https://raw.githubusercontent.com/bigcommerce/catalyst/canary/core/vibes/soul/primitives/price-label/index.tsx ; `core/messages/en.json`
- Adobe Commerce: `@adobe/aem-core-cif-react-components` 2.20.0 `components/Price/price.js` ; `@magento/venia-ui` 11.7.4 `lib/components/Price/price.js` (npm)
- commercetools UI Kit, `@commercetools-uikit/money-input` 20.6.8 (npm), `money-input.d.ts`
- Carbon for IBM.com, `@carbon/ibmdotcom-web-components` 2.65.0 (npm), `components/pricing-table`
- Package contents checked for absence: `@carbon/react` 1.122.1, `@react-spectrum/s2` 1.9.0, `@primer/react` 38.48.0, `@mui/material` 9.6.0, `@fluentui/react-components` 9.75.3, `@bigcommerce/big-design` 5.1.0
- WHATWG HTML, text-level semantics (`s`, `data`) — https://html.spec.whatwg.org/multipage/text-level-semantics.html
- W3C HTML-AAM 1.0 (Working Draft, 4 Dec 2026) — https://www.w3.org/TR/html-aam-1.0/
- W3C WAI-ARIA 1.2, "Roles which cannot be named (Name prohibited)" — https://www.w3.org/TR/wai-aria-1.2/
- MDN, `Intl.NumberFormat()` constructor (last modified 13 Nov 2026) — https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat/NumberFormat ; `<del>` and `<s>` (last modified 17 Oct 2026)
- Adrian Roselli, *Tweaking Text Level Styles, Reprised* (5 Apr 2025, updated 15 Jul 2026) — https://adrianroselli.com/2025/04/tweaking-text-level-styles-reprised.html
- Baymard Institute: Kathryn Reeves, *How to Display Price Discounts on the Product Page* (25 May 2022) — https://baymard.com/blog/product-page-price-discounts ; Iva Olah, *Display "Price Per Unit" For Multiquantity Items* (18 Jul 2023) — https://baymard.com/blog/price-per-unit ; Iva Olah, *Product Listing UX* (30 May 2023) — https://baymard.com/blog/product-listing-information ; guideline #452 (public summary only) — https://baymard.com/guidelines/452-price-clarity-in-product-lists-and-search-results ; *Cart Abandonment Rate* (updated 28 Oct 2026) — https://baymard.com/lists/cart-abandonment-rate
- Court of Justice of the EU, press release 152/24, Case C-330/23 *Aldi Süd* (26 Sep 2024) — https://curia.europa.eu/jcms/upload/docs/application/pdf/2024-09/cp240152en.pdf
- schema.org, `Offer` — https://schema.org/Offer
- GOV.UK, A to Z style guide, *Money* — https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/style-guides/a-to-z-style-guide/
- Blocks-and-tiers run, §C — `_research/_inbound/2026-11-18-blocks-and-tiers/claude.md`
- **Unverified:** the text of Directive 98/6/EC as amended by Directive (EU) 2019/2161 (Article 6a and the unit-price articles) — EUR-Lex returned an empty page to every fetch; Baymard guideline #452's advice (Premium); MDN's former statement that `del` is not announced by most screen readers (search-result text; no longer on the page).

## 15. Agent-consumable schema

```yaml
identity:
  id: price
  name: Price
  aliases: [money, product-price, display-price, price-label, currency]
  category: commerce
  status: stable
description: >
  The display of what something costs: one current amount and, when they
  apply, a reference (compare-at) amount with its KIND, a savings figure, a
  "from" qualifier or a range, a unit price and a tax note. Tier 1 (atomic,
  with a content model, no behaviour). A semantic structure, not a
  formatter: amounts arrive formatted (13's boundary; owner decision 2026-12-13); Price never does
  arithmetic (totals, savings and the reference price are engine data — in
  the EU the reference is a legal object). A sale is carried by an s element
  plus a short visually hidden label on every amount — never colour alone,
  never aria-label on the amount, never a hidden duplicate. Not a money
  input, not a pricing table, not a cart total, not a badge.
anatomy:
  parts:   # all set through the component's props; no slots
    - "amount — current price; hidden prefix 'Sale price' when a reference is present"
    - "reference — <s> + hidden prefix 'Regular price' (previous) or VISIBLE label for lowest-recent ('Lowest price in the last 30 days') and recommended ('RRP')"
    - "savings — visible text next to the amounts"
    - "qualifier — 'From' before a minimum; hidden prefix 'Price range' before a range"
    - "unit-price — own line below; hidden prefix 'Unit price'; '/' or 'per' visibly"
    - "tax-note — own line; from the market's tax mode"
api:
  inherits: null
  data-model: "amounts are formatted strings; the optional raw value is a decimal string (or minor-unit integer + fraction digits upstream) with an ISO 4217 code — never a float"
  props:
    - {name: amount, type: string, default: null, required: true, description: "current price, formatted (platform money filter or formatMoney)"}
    - {name: reference, type: "{amount: string, kind: enum [previous, lowest-recent, recommended]}", default: null, required: false, description: "compare-at price, rendered in <s>; kind chooses the label; supplied by the engine, never computed; omit when not higher than amount"}
    - {name: savings, type: string, default: null, required: false, description: "'Save £5' / '25% off', from the engine; absolute and relative where room allows (Baymard Rule of 100 otherwise)"}
    - {name: range, type: "{min: string, max: string} | {from: string}", default: null, required: false, description: "from = 'From £29' on listings; min/max via Intl formatRange where the spread is the information; never a bare minimum"}
    - {name: unit, type: "{amount: string, measure: string}", default: null, required: false, description: "unit price line, quieter than the total, unit consistent across comparable products"}
    - {name: taxNote, type: string, default: null, required: false, description: "'Taxes included.' — prefer once per surface (host) over per amount; per line only when both inc/ex figures show"}
    - {name: size, type: "enum [sm, md, lg]", default: md, required: false, description: "maps to the type ramp"}
    - {name: tabular, type: boolean, default: false, required: false, description: "tabular numerals for stacked columns (cart, order tables)"}
    - {name: value, type: string, default: null, required: false, description: "raw decimal amount for <data value>; machine-readable only"}
    - {name: currency, type: string, default: null, required: false, description: "ISO 4217 code accompanying value"}
  constraints:
    - "reference and range are mutually exclusive for a single amount"
    - "reference.amount must be higher than amount, else no sale is rendered"
    - "no prop multiplies, rounds, or derives a percentage"
states:
  runtime: []   # not focusable, no hover; static text
  data: [regular, sale, range, from, unavailable, loading]
  unavailable: "keep line height, render nothing readable, host explains (inline-message)"
  loading: "reserve final line height (skeleton)"
variants:
  size: [sm, md, lg]
  tabular: [false, true]
  tone: "NOT a variant — a sale is a data state; the sale amount takes a sale-price colour role that defaults to the text colour, which a brand may remap at >= 4.5:1"
accessibility:
  wcag-criteria: ["1.3.1", "1.3.2", "1.4.1", "1.4.3", "1.4.10"]
  aria-attributes: "none on the container (no role=group, no aria-label, no aria-live); never aria-label on s or b (deletion and generic are name-prohibited in ARIA 1.2)"
  keyboard-model: "none — not focusable"
  focus-behavior: "none; DOM order = visual order (current first)"
  strikethrough: "<s> (not <del>, not CSS line-through on a span) PLUS a visually hidden prefix on every amount ('Regular price' / 'Sale price'); s support is partial (NVDA, JAWS, Orca, TalkBack announce 'deletion'; Narrator announces nothing; VoiceOver iPadOS announces nothing in read-all; VoiceOver macOS before 26 dropped the text PRECEDING the element in read-all — Apple bug #286267, fixed in macOS 26)"
  no-duplicates: "one copy of each amount in both trees — no sr-only sentence with an aria-hidden visual copy"
  contrast: "struck and unit prices >= 4.5:1 via a checked token, never opacity (50% opacity gives at best 3.95:1 — pure black on white — and less for any lighter text colour; Dawn's 75% on its default #121212 is 8.45:1)"
  live-updates: "Price never announces itself; the buy box owns one polite announcement when a variant changes the price"
  reflow: "nowrap within an amount (Intl supplies no-break spaces), wrap between parts"
content:
  label-pattern: "hidden prefixes short and noun-first: 'Regular price', 'Sale price', 'Unit price', 'Price range'; visible label when the reference kind is lowest-recent or recommended"
  order: "current price first, then reference, then savings ('£40, was £50'), visually and in DOM order; no order prop"
  from-pattern: "'From {price}' as one translated string with a placeholder, never concatenated"
  savings-pattern: "'Save £5' / '25% off'; absolute and relative where room allows; one wording per offer"
  unit-pattern: "'€6.40 / kg'; the unit that matters for the product, consistent across comparable items"
  free: "a zero amount renders as the formatted zero unless content supplies 'Free'"
  error-pattern: "none of its own; the host explains an unavailable price"
  empty-pattern: "unavailable state keeps the line height; listings should always show a price"
motion:
  change: "none — the price changes in place; buy-box cross-fade, if any, becomes instant under reduce-motion"
i18n:
  formatting: "Intl.NumberFormat style=currency (or the platform money filter): symbol position, spacing, grouping and fraction digits from locale + ISO 4217 — never concatenated, never hand-set fraction digits"
  fraction-digits: "JPY 0, KWD 3, most 2 — from the currency"
  trailing-zeros: "commerce surfaces (prices, carts, checkout) always show minor units — formatMoney's default; editorial/marketing copy may strip whole amounts (stripIfInteger, through the formatter); never mix within one list"
  currency-display: "symbol by default; ISO code where a store sells several currencies sharing a symbol ($) — market configuration, not a Price prop"
  ranges: "Intl formatRange (en dash, collapsed currency where the locale does it)"
  bidi: "wrap each amount in <bdi>; Intl output carries U+200F marks in he/ar locales; digit system from the locale (-u-nu-latn), not the component"
  expansion: "labels ('From', 'Taxes included') wrap below the amount"
implementation:
  - "strings in (13's boundary; Dawn, Horizon, Catalyst), with a shared formatMoney utility over Intl so every surface formats the same way; formatting inside (Hydrogen, Salesforce, AEM CIF, Venia) rejected"
  - "never arithmetic in the view: Salesforce multiplies price*quantity on floats; line totals and savings come from the engine"
  - "Hydrogen withoutCurrency forces 2 fraction digits (JPY 1000 -> '1,000.00', source reading)"
  - "<data value> for the raw amount; JSON-LD Offer (priceCurrency code, '.' decimal) is the page's job"
  - "formatToParts span-splitting (Venia) is unverified with screen readers; test VoiceOver iOS before shipping styled parts"
  - "guard compare-at <= price in the engine mapping (Hydrogen ProductPrice returns null)"
  - "Figma: booleans per optional part, a variant for the data case; hidden labels documented in the description"
composition:
  composes-with: [text]
  hosted-by: [card, table, list, carousel]
  sits-beside: [badge, inline-message]
  alternative-to: [text, text-field]
  supersedes: ["per-template was/now markup", "symbol + amount string concatenation"]
  superseded-by: null
notes:
  inherited: "formatting boundary from 13-internationalization-and-rtl; tier placement and the buy-box/cart regions from 36-composition-tiers-and-sections and the blocks-and-tiers run"
  contested:
    - "formatting: strings in (Dawn, Horizon, Catalyst, 13) vs component formats (Hydrogen, Salesforce, AEM CIF, Venia) — decided: the app formats through a shared formatMoney utility; Price receives strings (owner decision, 2026-12-13)"
    - "order: current first (Hydrogen starter, Salesforce, Horizon default) vs reference first (Dawn, Catalyst) — decided: current first, visually and in reading order, no order prop (owner decision, 2026-12-13)"
    - "strike markup: <s> (practice; Dawn, Hydrogen starter, Salesforce) vs CSS line-through span (Horizon, Catalyst)"
    - "AT labelling: visible-adjacent hidden prefix (practice; Dawn, Horizon) vs sr-only sentence + aria-hidden copy (Catalyst) vs aria-label on s/b (Salesforce, name-prohibited) vs none (Hydrogen starter)"
    - "sale colour: none by default (Dawn, Catalyst defaults) vs a distinguishing colour (Baymard's advice, REI example — Baymard, Reeves 2022; source read in the brief pass, 2026-12-08) — decided: a sale-price colour role defaulting to the text colour, which a brand may remap at >= 4.5:1; colour never the only signal (owner decision, 2026-12-13)"
    - "range vs 'From': practice 'From' on listings, range where the spread is the information"
    - "trailing zeros: keep (commerce) vs strip (GOV.UK, Hydrogen option) — decided: commerce surfaces always show minor units, editorial copy may strip whole amounts, never mixed within one list; formatMoney's default (owner decision, 2026-12-13)"
    - "tax note: once per surface (practice; Horizon) vs per amount (Catalyst)"
    - "catalogue placement: Data (first default) vs a new Commerce heading — decided: Commerce (owner decision, 2026-12-12, #158)"
    - "naming: Price component / Money utility — decided: component Price, utility formatMoney, data type Money (owner decision, 2026-12-13)"
  unverified:
    - "EU Directive 98/6/EC Article 6a wording, member-state options and unit-price obligations — EUR-Lex unreadable; only the CJEU press release (C-330/23) and Shopify's help page were read; no legal claim here is advice"
    - "UK, US and other jurisdictions' price-display rules — not researched"
    - "whether screen readers read a hyphenated range ('$10 - $20') as 'minus'"
    - "whether formatToParts span-splitting is read as one number by every screen reader"
    - "Baymard guideline #452 advice (Premium-only)"
    - "SSR/client ICU differences producing different formatted strings — our reasoning, untested"
    - "Horizon's variant-change update script and its subdued-text opacity value — not read"
    - "VoiceOver on macOS before 26 drops the text preceding the s element in read-all, which is where the 'Regular price' prefix sits — so the prefix pattern is weakest there; not tested"
  trap: "a bare minVariantPrice on a listing (Hydrogen starter) reads as THE price; opacity-dimmed struck prices fail 1.4.3; CSS-only strikethrough is invisible to AT"
  evolution: "commerce-platform-only component; the reference price became a legal object in the EU (2019 amendment, Aldi Süd 2024); s/del support went from none to partial; Dawn -> Horizon kept the labels and dropped the s element; Catalyst typed the price cases with a tax mode"
```

---

*Provenance: single-agent raw scan, `_research/_inbound/2026-12-08-component-price/claude-scan.md` (8 December 2026), Path B — straight from the scan to this brief, no synthesis file. There is no external half and no screen-reader testing; every system claim was read from a primary source the same day (published npm packages at pinned versions, theme and app source on default branches, standards documents, Baymard's public articles, the CJEU press release), and what could not be read is listed in `notes.unverified` rather than asserted. GitHub's API was not reachable for `Shopify/hydrogen`, so Hydrogen was read from its npm builds. The EU directive's own text could not be fetched; the brief rests its one legal point on the Court's press release and labels the rest unverified. Filed under issue #67 from the blocks-and-tiers promotion, which named Price as a first-wave commerce component (See 36-composition-tiers-and-sections). The practice's own calls, marked as ours in the prose: Price receives formatted strings from a shared `formatMoney` utility (13's boundary held against four of seven implementations); Price does no arithmetic and takes the reference price's kind from the engine; `s` plus a hidden prefix on every amount; no container role, name or live region; "From" on listings. The five calls first held for the owner — formatting, sale colour, order, trailing zeros and naming — are decided in §13 (owner decision, 2026-12-13); none is held. A dual-agent pass, and a screen-reader test of the prefix pattern across NVDA, JAWS and VoiceOver, are worth running before an EU commerce engagement relies on it.*
