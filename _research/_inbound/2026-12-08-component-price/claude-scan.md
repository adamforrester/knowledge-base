# Price — Claude raw field scan (single-agent)

**Run type: single-agent raw scan, Claude only, 8 December 2026.** There is no `external-agent.md` and no `prompt.md` beyond the brief's own standard spine (`_research/_component-prompt-template.md`); the scan was run straight against primary sources to feed `components/price.md`. Every system claim below was read on 2026-12-08 from a published npm package (type declarations or built source, version pinned), a theme or app source file on a default branch, a standards document, or a research page, unless it is marked **UNVERIFIED**. Where a page could not be read, that is said. Quotes are verbatim from the fetched text. Formatting outputs in §5 were computed locally (Node 22.23.5, ICU 78.3, CLDR 48.0), not read from a page.

Issue: adamforrester/knowledge-base#67. The 2026-11-18 blocks-and-tiers run (`_research/_inbound/2026-11-18-blocks-and-tiers/claude.md` §C) lists Price among the components the first-wave commerce blocks compose (product detail buy box, cart) and names it as an unbriefed first-wave component.

GitHub's API was not reachable from this session for `Shopify/hydrogen`; Hydrogen was read from the published npm packages instead. Raw files on `raw.githubusercontent.com` were reachable and were used for Dawn, Horizon and Catalyst.

---

## 0. Evidence table

| System | Ships as | Input data | Formats where | Sale / compare-at markup | Hidden text for AT | Range / "from" | Unit price | Tax note |
|---|---|---|---|---|---|---|---|---|
| Shopify Hydrogen (`@shopify/hydrogen-react` 2026.4.6) | `Money` (one amount) + `ProductPrice` (picks an amount from a Product) | `MoneyV2` `{amount: string, currencyCode}` | Inside, `Intl.NumberFormat` with locale from `ShopifyProvider` | `ProductPrice priceType="compareAt"` returns `null` unless compare-at > price; no markup of its own | None | `valueType: min | max` (no "from" wording) | `measurement` prop, separator default `"/"` | None |
| Hydrogen starter template (`@shopify/create-hydrogen` 5.1.1) | app `ProductPrice` | `price`, `compareAtPrice` (`MoneyV2`) | via `Money` | Current price first, then `<s><Money/></s>`; CSS `opacity: 0.5` on the `s` | None; wrapper `role="group" aria-label="Price"` | `ProductItem` renders `minVariantPrice` bare | — | — |
| Shopify Dawn (theme 16.2.0, `snippets/price.liquid`) | Liquid snippet | money in minor units ("1999 minor currency units") | Server, Liquid `money` / `money_with_currency` filter | Compare-at in `<s>` **before** the sale price; "Sale" badge text | `visually-hidden` "Regular price" / "Sale price" / "Unit price" prefixes | "From {{ price }}" when `price_varies`; volume pricing "{{ minimum }} - {{ maximum }}" | `unit-price` snippet, `<small>`; locale has `accessibility.unit_price_separator: "per"` | (in other snippets; not read) |
| Shopify Horizon (theme 4.5.0, `snippets/price.liquid`, `blocks/price.liquid`) | `price` theme block → `<product-price>` custom element | minor units via Liquid | Server, Liquid | Compare-at is a `span.compare-at-price` with CSS `line-through` (no `<s>`); `show_sale_price_first` block setting, default `true` | `visually-hidden` "Regular price" / "Sale price" / "Price range" / "Unit price"; every amount wrapped in `<bdi>` | min–max on product cards and for volume pricing | `<small class="unit-price">` | "Taxes included." / "Duties and taxes included." from `cart.taxes_included`; optional installments |
| Salesforce PWA Kit (`@salesforce/retail-react-app` 11.0.0) | `DisplayPrice` → `CurrentPrice` + `ListPrice` | JS numbers (`currentPrice`, `listPrice`, `quantity`) | Inside, `react-intl` `formatNumber` | Current price (`<b>`) first, then list price in `<s>`, `color="gray.700"` | `aria-label` on the `b` / `s` **and** a `VisuallyHidden aria-live="polite"` copy with the product name | "From {currentPrice}" (`isRange`) | `pricePerUnit` in propTypes, not rendered | — |
| BigCommerce Catalyst (`core` 1.16.0, `vibes/soul/primitives/price-label`) | `PriceLabel` | **Preformatted strings**, `{inc, ex}` per amount | Outside the component | Union type `plain | range | sale`; previous price `line-through opacity-50`, then current | `sr-only` sentence + `aria-hidden` visual copy | `range` with sr-only "Price from {minValue} to {maxValue}." | — | `mode: INC | EX | BOTH`, `<abbr title>` "(Inc. Tax)" |
| Adobe Commerce / AEM CIF (`@adobe/aem-core-cif-react-components` 2.20.0) | `Price` | `value: number`, `currencyCode` | Inside, `react-intl` | — | — | — | — | — |
| Adobe Commerce PWA Studio Venia (`@magento/venia-ui` 11.7.4) | `Price` | `value: number`, `currencyCode` | Inside, `Intl.NumberFormat.formatToParts`; one `<span>` per part with a class per part type | — | — | — | — | — |
| commercetools UI Kit (`@commercetools-uikit/money-input` 20.6.8) | Input only (`MoneyInput`, `MoneyField`) | `{currencyCode, centAmount, fractionDigits}` + `highPrecision` | — | — | — | — | — | — |
| Shopify Polaris (App Home web components, api_version v2.0) | No display component. `s-money-field` (input) and `s-number` (tabular numerals, **no formatting**) | — | App | — | — | — | — | — |
| Carbon for IBM.com (`@carbon/ibmdotcom-web-components` 2.65.0) | `pricing-table` (plan comparison); no price primitive | slot text | Author | — | — | — | — | — |
| Product systems: `@carbon/react` 1.122.1, `@react-spectrum/s2` 1.9.0, `@primer/react` 38.48.0, `@mui/material` 9.6.0, `@fluentui/react-components` 9.75.3, `@bigcommerce/big-design` 5.1.0 | No file named price, money or currency in the package | — | — | — | — | — | — | — |

**Finding in one line:** Price lives on the commerce-platform side of the field (Shopify, Salesforce, Adobe Commerce, BigCommerce). No product system ships it. The platforms split on whether the component formats (Hydrogen, Salesforce, CIF, Venia) or receives strings (Dawn, Horizon, Catalyst), and every one that marks up a sale writes its own hidden labels, in three different ways.

---

## 1. Shopify Hydrogen

**`Money`** (`dist/types/Money.d.ts`, `dist/browser-prod/Money.mjs`, 2026.4.6):

- "The `Money` component renders a string of the Storefront API's MoneyV2 object … according to the `locale` in the `ShopifyProvider` component."
- Props: `as` ("The default is `div`"), `data` (MoneyV2), `withoutCurrency` ("Whether to remove the currency symbol from the output"), `withoutTrailingZeros` ("Whether to remove trailing zeros (fractional money) from the output"), `measurement` ("A UnitPriceMeasurement object"), `measurementSeparator` ("Defaults to `'/'`").
- Doc example: `<Money data={{amount: '100.00', currencyCode: 'USD'}} measurement={{referenceUnit: 'G'}} measurementSeparator=" per " />` "outputs: $100.00 per G".
- Throws if `data` lacks `amount` or `currencyCode`: "<Money/> needs a valid 'data' prop that has 'amount' and 'currencyCode'".
- Renders the formatted string as plain text inside the wrapper; no ARIA, no `data` element.

**`useMoney`** (`dist/browser-prod/useMoney.mjs`):

- Locale built from the shop: `languageIsoCode` + `countryIsoCode`.
- Default formatter: `{style: "currency", currency: money.currencyCode}`, so fraction digits come from ISO 4217 via Intl.
- Unsupported currency: falls back to `{style: "decimal", minimumFractionDigits: 2, maximumFractionDigits: 2}` and appends the code.
- **`withoutCurrencyFormatter` is `{minimumFractionDigits: 2, maximumFractionDigits: 2}` regardless of currency.** Source reading: `<Money withoutCurrency>` for JPY 1000 in `ja-JP` would print `1,000.00` (computed locally: `new Intl.NumberFormat("ja-JP",{minimumFractionDigits:2,maximumFractionDigits:2}).format(1000)` → `"1,000.00"`). Not tested in a running Hydrogen app.
- `withoutTrailingZeros` uses `maximumFractionDigits: 0` only when `amount % 1 === 0`, so `$640.42` stays and `$640.00` becomes `$640` (doc comment).
- Amount is `parseFloat(money.amount)` before formatting.

**`ProductPrice`** (`dist/types/ProductPrice.d.ts`):

- "renders a `Money` component with the product `priceRange`'s `maxVariantPrice` or `minVariantPrice`, for either the regular price or compare at price range."
- `priceType`: "`regular` (default) or `compareAt`"; `valueType`: "`min` (default), `max` or `unit`"; `variantId`.
- Source: for `compareAt`, `if (priceAsNumber >= compareAtPriceAsNumber) return null;` — the compare-at price only renders when it is higher than the price.

**Starter template** (`@shopify/create-hydrogen` 5.1.1, `dist/assets/hydrogen/starter/app/components/ProductPrice.tsx`):

```tsx
<div aria-label="Price" className="product-price" role="group">
  {compareAtPrice ? (
    <div className="product-price-on-sale">
      {price ? <Money data={price} /> : null}
      <s>
        <Money data={compareAtPrice} />
      </s>
    </div>
  ) : price ? (
    <Money data={price} />
  ) : (
    <span>&nbsp;</span>
  )}
</div>
```

- `app.css`: `.product-price-on-sale s { opacity: 0.5; }`.
- No visually hidden "was / now" text. The `<s>` is the only signal.
- `ProductItem.tsx` line 40 renders `<Money data={product.priceRange.minVariantPrice} />` with no "from" wording, so a product whose variants differ in price shows its lowest price as if it were the price.
- The empty state renders `&nbsp;` to hold the line.

## 2. Shopify Dawn and Horizon (theme source on `main`)

**Dawn 16.2.0** (`config/settings_schema.json` `theme_version`), `snippets/price.liquid`:

- Doc block: "Renders a product's regular or sale price." Params `product`, `placeholder` ("the placeholder amount of 1999 minor currency units"), `use_variant`, `show_badges`, `price_class`, `show_compare_at_price`.
- Formatting is server-side through Liquid filters: `price | money`, or `money_with_currency` when `settings.currency_code_enabled`.
- Varying prices: `'products.product.price.from_price_html' | t: price: money_price` → locale string `"From {{ price }}"`.
- Sale branch markup, in DOM order:
  ```liquid
  <span class="visually-hidden visually-hidden--inline">{{ 'products.product.price.regular_price' | t }}</span>
  <span><s class="price-item price-item--regular">{{ compare_at_price | money }}</s></span>
  <span class="visually-hidden visually-hidden--inline">{{ 'products.product.price.sale_price' | t }}</span>
  <span class="price-item price-item--sale price-item--last">{{ money_price }}</span>
  ```
- Locale strings (`locales/en.default.json`): `regular_price: "Regular price"`, `sale_price: "Sale price"`, `unit_price: "Unit price"`, `from_price_html: "From {{ price }}"`, `on_sale: "Sale"`, `sold_out: "Sold out"`, volume pricing `price_range: "{{ minimum }} - {{ maximum }}"`, `accessibility.unit_price_separator: "per"` (where that string is used was not read).
- `snippets/unit-price.liquid`: `<small class="unit-price caption">` with a visually hidden "Unit price" and `{{ price | unit_price_with_measurement: measurement }}`.
- Sale and sold-out badges are text badges rendered beside the price when `show_badges`.
- `assets/component-price.css`: `.price { color: rgb(var(--color-foreground)); }`; `.price--on-sale .price-item--regular { text-decoration: line-through; color: rgba(var(--color-foreground), 0.75); font-size: 1.3rem; }` against 1.6rem for the price; `.unit-price` at `rgba(var(--color-foreground), 0.7)`. No sale colour rule in the file: the sale price is foreground-coloured; the signal is the struck compare-at price and the "Sale" badge.
- Contrast, computed: foreground black at 75% on white renders as #404040, 10.4:1; at 50% (Hydrogen starter, Catalyst) as #808080, 3.95:1, below 4.5:1 for normal-size text.

**Horizon 4.5.0**, `blocks/price.liquid` and `snippets/price.liquid`:

- The block renders a `<product-price>` custom element carrying `data-product-id` (the element is what the theme updates on variant change; the update script was not read).
- Block settings: `show_sale_price_first` (checkbox, `"default": true`), `show_installments` (Shop Pay terms, default false), a tax-info toggle.
- Tax note: `cart.duties_included and cart.taxes_included` → "Duties and taxes included."; `cart.taxes_included` → "Taxes included."; `cart.duties_included` → duties only.
- Snippet: currency code display is a separate setting for product pages (`currency_code_enabled_product_pages`) and product cards (`currency_code_enabled_product_cards`).
- On product cards the range is `price_min`–`price_max` across variants; on the product page only the selected variant's volume breaks.
- Every amount sits in `<bdi>`. Every amount carries a visually hidden prefix: `content.price_regular` "Regular price", `content.price_sale` "Sale price", `content.price_range` "Price range"; unit price `accessibility.unit_price` "Unit price".
- The compare-at price is **not** in `<s>`: `<span class="price-item__group price-item--regular compare-at-price">`, struck with CSS (`snippets/price-styles.liquid`): `text-decoration-line: line-through; text-decoration-thickness: 1.5px;` colour at `--opacity-subdued-text` (value not read).
- `.price, .compare-at-price, .unit-price { white-space: nowrap; }`.

## 3. Salesforce PWA Kit Retail React App 11.0.0

`app/components/display-price/`:

- `DisplayPrice` doc comment: for a set, "Show From X where X is the lowest of its children"; for a master, "show From X (cross) Y"; for a standard product "show exact price on PLP and PDP as X (cross) Y".
- `priceData` shape: `currentPrice` (number, required), `isOnSale` (bool, required), `listPrice`, `pricePerUnit`, `isASet`, `isMaster`, `isRange`, `maxPrice`, `tieredPrice`; plus `currency`, `quantity` (default 1), `labelForA11y`.
- The component multiplies: `price={currentPrice * quantity}`.
- `CurrentPrice` renders `as="b"` with `aria-label="current price {currentPrice}"`; `ListPrice` renders `as = 's'` with `aria-label="original price {listPrice}"`, `color="gray.700"`.
- Both also render `<VisuallyHidden aria-live="polite" aria-atomic={true}>{labelForA11y}…</VisuallyHidden>`, with the comment "For screen reader, we want to make sure the product name is announced before the price to avoid confusion".
- Messages: "From {currentPrice}", "current price {currentPrice}", "From current price {currentPrice}", "original price {listPrice}", "From original price {listPrice}".
- **Against ARIA 1.2**, `aria-label` is prohibited on both elements it is used on: HTML-AAM maps `b` to `generic` and `s` to `deletion` (HTML-AAM, W3C Working Draft 4 Dec 2026, §3.5.13 and §3.5.110), and WAI-ARIA 1.2 lists both under "Roles which cannot be named (Name prohibited)". Source reading; not tested with a screen reader. Separately, the visually hidden copy repeats the price, so a reader that does honour the label would hear it twice (inference, untested).

## 4. BigCommerce Catalyst, Adobe Commerce, commercetools, Polaris, Carbon for IBM.com

**Catalyst** (`core/package.json` 1.16.0; `core/vibes/soul/primitives/price-label/index.tsx` on `canary`):

- `export type Price = string | PricePlain | PriceRange | PriceSale;` with `type: 'plain' | 'range' | 'sale'`, each carrying `mode?: TaxMode` (`'INC' | 'EX' | 'BOTH'`, default `'EX'`).
- `interface Money { inc: string; ex: string; }` — amounts arrive as formatted strings.
- Sale: `<span className="sr-only">{t('originalPrice', …)}</span><span aria-hidden="true" className="font-normal line-through opacity-50">…</span>` then the same for current.
- Messages (`core/messages/en.json`): "Original price was {price}.", "Current price is {price}.", "Price from {minValue} to {maxValue}.", "(Inc. Tax)", "(Ex. Tax)", title tooltips "Including Tax" / "Excluding Tax".
- `BOTH` renders two lines, the second dimmed (`opacity-60`), each with `<abbr className="cursor-help …" title=…>`.
- CSS variables `--price-light-sale-text` default `hsl(var(--foreground))`: the sale price defaults to the foreground colour.

**AEM CIF React components 2.20.0** `Price`: `value` ("The numeric price"), `currencyCode`, `className`; renders `<span>` with `intl.formatNumber(value, {style: 'currency', currency: currencyCode})`.

**Venia UI 11.7.4** `Price`: "used anywhere a price needs to be displayed. Formatting of prices and currency symbol selection is handled entirely by the ECMAScript Internationalization API". Renders each `formatToParts` part as its own `<span>` with a `classes[part.type]` class (`currency`, `integer`, `decimal`, `fraction`). Whether split spans are read as one number by every screen reader is **UNVERIFIED** (not tested).

**commercetools UI Kit 20.6.8** (`money-input.d.ts`): `TMoneyValue = { currencyCode; centAmount: number; fractionDigits: number } & ({ type: 'highPrecision'; preciseAmount: number } | { type: 'centPrecision' })`. Input components only.

**Polaris** (shopify.dev App Home web components, api_version v2.0): catalogue lists 50 components, none a money display. `s-money-field` collects money. `s-number`: "displays inline numeric values with tabular numerals"; "It renders the value you give it without formatting, rounding, or localizing it"; "Apply currency symbols, decimal places, and thousands separators in your app so the figure matches the merchant's locale"; "Currency symbols and letters in the same string render with their normal widths."

**Carbon for IBM.com 2.65.0**: ships `pricing-table` (header cells with headline, caption, description, tag, CTA slots) and `star-rating`; no price primitive.

## 5. Formatting: `Intl.NumberFormat` and CLDR

MDN, `Intl.NumberFormat()` constructor (last modified 13 Nov 2026):

- `currency`: "There is no default value; if the `style` is `"currency"`, the `currency` property must be provided."
- `currencyDisplay`: `"code"`, `"symbol"` (default, "a localized currency symbol such as €"), `"narrowSymbol"` ("$100" rather than "US$100"), `"name"`.
- `minimumFractionDigits`: "the default for currency formatting is the number of minor unit digits provided by the ISO 4217 currency code list (2 if the list doesn't provide that information)".
- `trailingZeroDisplay`: `"stripIfInteger"`: "Remove the fraction digits *if* they are all zero."
- `currencySign: "accounting"` wraps negatives in parentheses in many locales.

Computed locally, `style: "currency"`, value 1234567.5 (Node 22.23.5, ICU 78.3, CLDR 48.0):

| Locale, currency | Output |
|---|---|
| en-US USD | `$1,234,567.50` |
| de-DE EUR | `1.234.567,50 €` (U+00A0 before €) |
| fr-FR EUR | `1 234 567,50 €` (U+202F group separator, U+00A0 before €) |
| en-IE EUR | `€1,234,567.50` |
| nl-NL EUR | `€ 1.234.567,50` |
| ja-JP JPY | `￥1,234,568` (0 fraction digits; rounded) |
| en-KW KWD | `KWD 1,234,567.500` (3 fraction digits) |
| de-CH CHF | `CHF 1'234'567.50` |
| en-IN INR | `₹12,34,567.50` (lakh grouping) |
| he-IL ILS | `‏1,234,567.50 ‏₪` (U+200F right-to-left marks) |
| ar-EG EGP | Arabic-Indic digits, U+200F marks, `ج.م.‏` after |
| en-CA USD | `US$1,234,567.50` |
| en-US CAD | `CA$1,234,567.50` |
| fr-CA CAD | `1 234 567,50 $` |

- `en-US` USD 100 with `trailingZeroDisplay: "stripIfInteger"` → `$100`; 100.5 → `$100.50`.
- `formatRange(10, 20)`: en-US USD → `$10.00 – $20.00` (en dash); de-DE EUR → `10,00–20,00 €` (currency once).
- `en-US` with `currencySign: "accounting"`, −5 → `($5.00)`.
- Float arithmetic: `0.1 + 0.2` → `0.30000000000000004` (formats as `$0.30`, but any comparison or multiplication done on floats before formatting carries the error).

## 6. HTML and accessibility semantics

- WHATWG HTML, §4.5.5: "The `s` element represents contents that are no longer accurate or no longer relevant." Its example is a price: `<p><s>Recommended retail price: $3.99 per bottle</s></p>`. "The `s` element is not appropriate when indicating document edits; to mark a span of text as having been removed from a document, use the `del` element."
- WHATWG HTML: "The `data` element represents its contents, along with a machine-readable form of those contents in the `value` attribute."
- HTML-AAM (W3C Working Draft, 4 Dec 2026): `s` → `deletion` (§3.5.110), `del` → `deletion` (§3.5.30), `ins` → `insertion` (§3.5.81), `b` → `generic` (§3.5.13).
- WAI-ARIA 1.2: "Roles which cannot be named (Name prohibited)": caption, code, deletion, emphasis, generic, insertion, paragraph, presentation, strong, subscript, superscript.
- MDN `<del>` and `<s>` (both last modified 17 Oct 2026): implicit role `deletion`; neither page now carries an Accessibility section, so the older MDN claim that `del` "is not announced by most screen reading technology in its default configuration" could not be re-read (search-result text only — **UNVERIFIED as current MDN text**).
- Adrian Roselli, *Tweaking Text Level Styles, Reprised* (originally 5 Apr 2025, updated 15 Jul 2026), tested `<s>` and `<del>` (identical results) with Firefox 137, Chrome 135, Edge 135, Safari 18.4, NVDA 2024.4.2, JAWS 2024.2411.16, Narrator (Win11 24H2), VoiceOver macOS 15.4, Orca, TalkBack (Android 15.2), VoiceOver iPadOS 18.4:
  - NVDA/Firefox: "deleted" before the text, nothing after.
  - JAWS/Chrome: "deletion" and "end deletion".
  - Narrator/Edge: no announcement.
  - VoiceOver macOS: read-all skips; virtual cursor says "deletion".
  - Orca: "deletion start" / "deletion end". TalkBack: "deletion" after the node. VoiceOver iPadOS: nothing in read-all; "deletion" with the virtual cursor.
  - Reader comments: older VoiceOver (macOS 14.6.1, iOS 17.7) did not support `<s>`; JAWS added then removed `<del>` support.
  - Advice: "Use the HTML elements instead of ARIA because you get the user agent styles for free." "Do not make any changes for screen readers — do not use CSS generated content and do not use `aria-roledescription`."
  - Reading for Price: support is now partial rather than absent, and where it exists it says "deletion", which does not tell a listener which price is the old one or what kind of reference it is.
- schema.org `Offer` (development version): `price` — use `priceCurrency` "instead of including ambiguous symbols such as '$' in the value"; "Use '.' … rather than ',' to indicate a decimal point."

## 7. Research: Baymard

- Kathryn Reeves, *How to Display Price Discounts on the Product Page: Avoid These 4 Pitfalls (18%+ Have One or More)*, Baymard, 25 May 2022 (https://baymard.com/blog/product-page-price-discounts):
  - price should be "highly visible"; "a large font size — close to the size of headers and product headlines"; "a distinguishing color," bold or a contrasting background;
  - "a strikethrough for the original price or larger bolded text for the sale price";
  - keep offer information in "close proximity to the product price in the 'Buy' section";
  - show each offer once; if repeated, "identical or almost identical in wording";
  - show both the absolute and the relative discount; if space allows only one, the "Rule of 100" — "25% off" rather than "$5 off" on a $20 item; absolute amounts above $100;
  - participant: "'Save 10%', but it's not clear if that is already factored into the price"; at Patagonia "67% of participants had trouble finding the price".
- Iva Olah, *Display "Price Per Unit" For Multiquantity Items (86% Don't)*, Baymard, 18 Jul 2023 (https://baymard.com/blog/price-per-unit): show price per unit "in addition to the total package price in list items"; the total stands out and the unit price is less prominent but easy to find; units that matter for the product ("€6.40 / kg", "77.7¢ ea."); participant wanted "$22.98 a pound"; CVS showed per tablet for some products and per ounce for others, which made them hard to compare.
- Iva Olah, *Product Listing UX: What Information to Display in Product Listings (50% Get It Wrong)*, Baymard, 30 May 2023 (https://baymard.com/blog/product-listing-information): "The price of each product is obviously essential to users"; "Most users won't understand why prices are not shown in list items"; Williams Sonoma users inferred variations from the "listed price range", cumbersome across long lists.
- Baymard guideline #452 *Price Clarity in Product Lists And Search Results* (https://baymard.com/guidelines/452-price-clarity-in-product-lists-and-search-results): public text only "When prices are missing, users will be unable to efficiently scan list items…"; the advice is Premium-only and was **not read**; page says updated December 2026.
- Baymard, *Cart Abandonment Rate* (https://baymard.com/lists/cart-abandonment-rate, updated 28 Oct 2026): "Extra costs too high (shipping, tax, fees)" 40%; "I couldn't see / calculate total order cost up-front" 12% (US online shoppers; survey year and sample not stated on the page).

## 8. Regulation (partial, mostly UNVERIFIED)

- **CJEU, Case C-330/23 Aldi Süd, press release No 152/24, 26 Sep 2024** (read as PDF from curia.europa.eu): "a price reduction which is announced by a trader in the form of a percentage, or in the form of a promotional statement intended to stress the advantageous price of an offer, must be determined on the basis of the lowest price applied by the trader during a period not shorter than 30 days prior to the application of the price reduction." Concerns Directive 98/6/EC as amended by Directive (EU) 2019/2161. The ad in the case labels the reference "Lowest price in the last 30 days" (English gloss in the release).
- **The directive text itself (Article 6a of 98/6/EC, and its unit-price articles) could not be read**: EUR-Lex returned an empty or challenge page to every fetch. Article wording, member-state options, the application date (28 May 2022, per secondary sources) and the unit-price obligation are **UNVERIFIED** here.
- Shopify Help Center, *European Price Indication Directive* (secondary, read 2026-12-08): "you need to display the lowest price that you previously charged for a product within the last 30 days or more"; merchants enter that price in the compare-at field themselves; for non-EEA-primary stores, compare-at prices for EEA customers are "hidden by default" in Markets; "This content doesn't contain, and isn't meant to provide, legal advice."
- UK, US state and other jurisdictions' price-display rules: **not researched**.

## 9. Content conventions

- GOV.UK A to Z style guide, *Money* (https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/style-guides/a-to-z-style-guide/; no updated date on page): "Use the £ symbol: £75"; "Do not use decimals unless pence are included: £75.50 but not £75.00"; "Write out pence in full"; "Currencies are lower case."

## 10. Not found, not read, not tested

- No system checked documents an accessible pattern for a **price range** read aloud; Catalyst's sr-only sentence is the only one, and whether a screen reader reads `$10 - $20` as "minus" is **UNVERIFIED**.
- No live-region guidance for a price that changes with variant selection, beyond Salesforce's per-price `aria-live`.
- Horizon's variant-change update script, and the value of `--opacity-subdued-text`, were not read.
- Hydrogen's GitHub source (`Shopify/hydrogen`) was not reachable; the npm build was read instead.
- Material 3, Apple HIG and Fluent have no price component to read; Apple Pay / Google Pay button pricing and installment messaging (Shop Pay, Klarna) were out of scope.
- Nothing was tested with a screen reader in this run.
