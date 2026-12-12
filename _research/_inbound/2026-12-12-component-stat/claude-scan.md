# Stat — Claude raw field scan (single-agent)

**Run type: single-agent raw scan, Claude only, 12 December 2026.** There is no `external-agent.md` and no `prompt.md` beyond the standard component spine (`_research/_component-prompt-template.md`); the scan was run straight against primary sources to feed `components/stat.md`. Every system claim below was read on 2026-12-12 from a published npm package (built source or type declarations, version pinned, via jsDelivr), a docs page served as markdown by the system itself (Chakra `.mdx`, Mantine `llms/*.md`, Ant `.md`, shopify.dev `.md`, Primer Brand's packaged `docs/`), template source on a default branch (raw.githubusercontent.com), or a W3C/WHATWG document. Where a page could only be read through a fetch-and-extract tool, the entry says so. Nothing was tested in a browser or with a screen reader; announcement claims are source readings unless marked.

Issue: adamforrester/knowledge-base#67. The 2026-11-18 blocks-and-tiers run (`_research/_inbound/2026-11-18-blocks-and-tiers/claude.md` §C) lists a **Stats strip** marketing family ("headline, **stats** (value + label)", witnesses Tailwind Plus and Relume only, "Stat (unbriefed)") and a **Metric / stat cards** app family ("metric items (value, label, delta, sparkline)", five witnesses: Tailwind Stats, Relume Stat Cards, shadcn dashboard section cards, Polaris App Home Metrics card, Cloudscape Service dashboard). Its prune rule files stats under "SaaS-genre, on demand".

Method notes: contrast ratios computed locally (WCAG 2 relative luminance) from shipped hex values. The colour-vision simulation uses the Machado, Oliveira and Fernandes (2009) deuteranopia matrix at severity 1.0, applied in linear sRGB; the matrix coefficients were entered from memory, not read from the paper in this run, so the simulated figures are **indicative and unverified**. `Intl` outputs computed with Node v22.23.5 (ICU 78.3, CLDR 48.0).

---

## 0. Evidence table

| System | Ships as | Root / label / value elements | Trend part | Direction vs sentiment | Animation | Formatting |
|---|---|---|---|---|---|---|
| Chakra UI `@chakra-ui/react` 3.38.0 (`dist/esm/components/stat/stat.js`, `theme/recipes/stat.js`, docs `chakra-ui.com/docs/components/stat.mdx`) | `Stat.Root`, `Stat.Label`, `Stat.ValueText`, `Stat.ValueUnit`, `Stat.HelpText`, `Stat.UpIndicator`, `Stat.DownIndicator`, `StatGroup` | **`dl` / `dt` / `dd`**; HelpText and ValueUnit `span`; `StatGroup` a `div role="group"` | Indicator `span` with an arrow `svg` (no `aria-hidden`, no title in source); docs examples wrap it in a `Badge` with "12%" | Coupled: recipe colours `[data-type=up]` `fg.success`, `[data-type=down]` `fg.error` | none | none; docs compose `FormatNumber` inside `ValueText` |
| Mantine `@mantine/core` 9.9.1 (`esm/components/Stat/*`, `RollingNumber/*`, `styles.css`, docs `mantine.dev/llms/core-stat.md`) — **new in 9.9.0, released 4 Dec 2026** (9.8.0 has no `Stat`; npm `time`) | `Stat` (shorthand props) + `Stat.Label`, `Stat.Value`, `Stat.Diff`, `Stat.Icon`, `Stat.Countdown` | all `div` (Mantine `Box`); root `aria-busy` while `loading` | `Stat.Diff`: arrow `svg aria-hidden="true"`, delta in `<bdi dir="ltr">`, then `VisuallyHidden` " increase" / " decrease" / " no change" (`diffLabels` localises) | **Decoupled**: `positiveDirection: 'up' \| 'down' \| 'none'` sets `data-sentiment`; docs: "This only changes the color. The arrow and screen-reader label still indicate whether the value increased or decreased" | `animate` → `RollingNumber` (600ms default) | `NumberFormatter` with `thousandSeparator`/`decimalSeparator` strings, not `Intl`; non-numeric strings ("12k") rendered as is |
| Ant Design `antd` 6.7.3 (`es/statistic/*`, docs `ant.design/components/statistic.md`) | `Statistic`, `Statistic.Timer` (`type="countdown" \| "countup"`); `Statistic.Countdown` deprecated to Timer | all `div`/`span`; title in `div` | none built in; docs "In Card" demo puts `ArrowUpOutlined` in `prefix` and colours the whole content `#3f8600` / `#cf1322` | Coupled in the demo; no prop | docs "Animated number" demo uses `react-countup` as `formatter` | own formatter: `groupSeparator=','`, `decimalSeparator='.'` defaults, regex grouping by threes (no `Intl`, no lakh) |
| Primer Brand `@primer/react-brand` 0.83.0 (`esm/Statistic/Statistic.js`, packaged `docs/components/Statistic/index.md`) — GitHub's **marketing** system | `Statistic`, `Statistic.Heading`, `Statistic.Description`; `variant: default \| boxed`; `size`; `padding` | root `div`; `Statistic.Heading` renders `p` by default (`as` overridable); **Description is cloned inside the Heading** after a space, so value and description are one paragraph | none (the "+25%" is in the value) | n/a | `animate` prop via `useAnimation` (entrance animation) | none; strings |
| GOV.UK Publishing Components 72.2.0, *Big number* (`components.publishing.service.gov.uk/component-guide/big_number`; template `_big_number.html.erb` and `_big-number.scss` on `alphagov/govuk_publishing_components` main) | `big_number` partial: `number` (string or number), `label`, `href` | `div` > `span.value` + visually hidden `&nbsp;` + `span.label`; whole thing in one `a` when `href` | none | n/a | none | strings ("400+", "90%", "-20", "1M") |
| Tremor `@tremor/react` 3.18.7 (published 13 Jan 2025) | `Metric` (a `p`), `BadgeDelta`, `SparkLineChart`, `DeltaBar` | `p` | `BadgeDelta`: `span` + arrow `svg` (no `aria-hidden`/title) + text | **Decoupled**: `isIncreasePositive` (default true) swaps colour only; the arrow keeps the delta type | none | none |
| Tremor Blocks, KPI cards (`blocks.tremor.so/blocks/kpi-cards`, rendered HTML) | copy-paste blocks | **`dl` > `div` > `dt` + `dd`** (valid WHATWG grouping) | coloured signed text in the `dd` ("-12.5%", "+1.8%") | Coupled to sign: "Bounce rate 56.1% **+1.8%**" in `text-emerald-700` (green) | none | strings |
| shadcn/ui `dashboard-01` block, `section-cards.tsx` (registry `new-york-v4`) | Card composition | `CardDescription` (label, `div`), `CardTitle` (value, `div`, `tabular-nums`) | outline `Badge` with Tabler trend icon + "+12.5%"; footer text "Trending up this month" / "Down 20% this period" | Words, no colour | none | strings |
| Polaris App Home *Metrics card* composition (`shopify.dev/docs/api/app-home/patterns/compositions/metrics-card.md`, api_version v2.0) | composition of `s-heading`, `s-text`, `s-badge`, `s-clickable` | label is an **`s-heading`**; whole tile an `s-clickable` link | `s-badge tone="success" icon="arrow-up"` "12%" | Coupled to direction in the example: "Return Rate 3.2%" with `tone="critical" icon="arrow-down"` "0.8%" — a falling return rate shown as critical | none | strings |
| Cloudscape `@cloudscape-design/components` 3.0.1439 (`key-value-pairs/internal.js`, `box/interfaces.d.ts`) | `KeyValuePairs` (items `{label, value, info}`); `Box variant="awsui-value-large"` for a large number | **`dl` / `dt` / `dd`**; comment: a wrapping `div` "ruins a11y compatibility for dl -> dt/dd" | none | n/a | none | strings |
| Carbon Charts `@carbon/charts` 1.27.28 (`dist/interfaces/charts.d.ts`) | Gauge chart options | SVG chart | `gauge.deltaArrow.direction` | **Decoupled**: `deltaArrow.direction` and `status` (success/warning/danger) are separate options | — | `numberFormatter` |
| Carbon for IBM.com `@carbon/ibmdotcom-web-components` 2.65.0 | no stat; ships `countdown` (Intl `style: 'unit'`, forced `numberingSystem: 'latn'`), `logo-grid`, `quote` | — | — | — | — | — |
| Absent by package contents (no file matching stat/statistic/metric/kpi): `@carbon/react` 1.122.1, `@shopify/polaris` 13.9.5, `@primer/react` 38.49.0 (only `AriaStatus`), `@fluentui/react-components` 9.75.3 (type index), `@react-spectrum/s2` 1.9.0 (only `StatusLight`, `ChartTrend` icon), `@mui/material` 9.6.0, `@material/web` 2.5.0; npm 404 for `@atlaskit/stat`, `@atlaskit/statistic`; AEM Core WCM Components (main branch component list via jsDelivr `gh/`): no stat. ONS Design System component list: no big number (Card, Panel, Summary, Figure, Status tag only). | | | | | | |

**Finding in one line:** the field ships the same three parts (label, value, optional delta) under two genres that read in opposite orders. Dashboard kits (Chakra, Mantine, Ant, Tremor, Polaris, Cloudscape, shadcn) put the **label first** and treat the delta as status; the two marketing implementations (GOV.UK Big number, Primer Brand Statistic) put the **value first** and make value plus label **one sentence** ("119 Open consultations", "+25% increase in developer speed"). Only Mantine, Tremor and Carbon Charts separate *direction* (up/down) from *sentiment* (good/bad).

---

## 1. Chakra UI 3.38.0

- `StatRoot = withProvider("dl", "root")`, `StatLabel = withContext("dt", "label")`, `StatValueText = withContext("dd", "valueText")`; `StatHelpText` and `StatValueUnit` are `span`; `StatGroup` is `chakra.div` with `role: "group"`. (verified, source)
- Recipe: `valueText` `fontVariantNumeric: "proportional-nums"`; indicator `[data-type=up]` → `color: "fg.success"`, `[data-type=down]` → `color: "fg.error"`; sizes `sm/md/lg` map `valueText` to `xl/2xl/3xl`. (verified)
- `fg.success` light = `green.600` `#16a34a` → **3.30:1** on white; `fg.error` light = `red.500` `#ef4444` → **3.76:1** on white (computed). As an icon colour both clear 3:1 (1.4.11); neither reaches 4.5:1 for the "12%" text when the badge text takes the same colour. (computed; whether the docs' `Badge colorPalette="green"` text uses exactly these tokens was not read — unverified)
- `ArrowUpIcon` is a bare `chakra.svg` with paths; no `aria-hidden`, no `<title>` in source. (verified source; how AT treats it unverified)
- Docs examples (verified, `.mdx`): "Unique visitors / 192.1k" (an abbreviation with no expansion); indicator example renders `<Badge colorPalette="red"><Stat.DownIndicator />1.9%</Badge>` **as a direct child of `Stat.Root` (a `dl`)**; trend example wraps `Stat.ValueText` (a `dd`) and a `Badge` in an `HStack` `div` inside the `dl`, after a bare `dt`. Under the WHATWG `dl` content model ("Either: Zero or more groups each consisting of one or more dt elements followed by one or more dd elements … Or: One or more div elements") both examples are non-conforming. (our reading of the spec; not run through a validator)
- Docs: "Use the `FormatNumber` component within `Stat.ValueText` to format the value." Help text example: "+12% from last week", "since last month". (verified)

## 2. Mantine 9.9.1

- New component: `Stat.mjs` 404s at 9.8.0 and every earlier 9.x checked; present at 9.9.0 (npm `time`: 2026-12-04T09:19). (verified)
- Markup: `Stat.Label`, `Stat.Value`, `Stat.Diff`, `Stat.Icon` are all `Box` (a `div`); no `dl`, no heading. Root gets `aria-busy` while `loading`; the value is a `Skeleton` with `<span aria-hidden="true">0000</span>`; the diff is hidden while loading. (verified)
- `Stat.Diff` (verified source): `positiveDirection` default `"up"`; `sentiment = direction === positiveDirection ? "positive" : "negative"` (or `"neutral"` for zero or `"none"`); renders `<svg aria-hidden="true">` triangle, then the delta in `<bdi dir="ltr">`, then `<VisuallyHidden> increase</VisuallyHidden>` (labels `increase` / `decrease` / `no change`, overridable via `diffLabels`). Default formatter: `${rounded > 0 ? "+" : ""}${rounded}%` with one decimal — a hyphen-minus for negatives, not U+2212, and not `Intl`.
- Docs (verified, `llms/core-stat.md`): "By default, increases are green, decreases are red, and zero is dimmed. Set `positiveDirection="down"` when lower is better, or `"none"` to keep all changes dimmed. This only changes the color. The arrow and screen-reader label still indicate whether the value increased or decreased." Example: "Churn rate … `diff={-8.2} positiveDirection="down"`". "Values and deltas are never truncated."
- CSS (verified `styles.css`): label `white-space: nowrap; text-overflow: ellipsis` (labels **are** truncated); value `font-variant-numeric: tabular-nums`; diff colour light scheme `--mantine-color-green-light-color` = `green-9` `#2b8a3e` (**4.37:1** on white, computed — below 4.5:1 for the diff text, which is `sm`/600 weight, i.e. normal text) and `red-light-color` = `red-9` `#c92a2a` (5.46:1).
- `animate` → `RollingNumber` (default `animationDuration: 600`, `tabularNumbers: true`). `RollingNumber` root carries `role="img"` and `aria-label` = the final formatted value (or `role="status"` when `withLiveRegion`); every digit column and character is `aria-hidden`. Docs: "When `false`, the root uses `role="img"` so the current value is still accessible but updates are not announced." So assistive technology gets the final value, never intermediate digits. (verified source)
- **Reduced motion:** `RollingNumber`'s roll keyframe (`animation: … var(--rn-duration)`) and width/opacity transitions have no `prefers-reduced-motion` query in 9.9.1 `styles.css`; the global rule only touches `[data-respect-reduced-motion] [data-reduce-motion]`, an attribute `RollingNumber` does not set. (our reading of the stylesheet; not tested in a browser)
- `Stat.Countdown`: `StatValue` with `aria-live="off"`; ticks every 1000ms (≈33ms with a fractional token). (verified)

## 3. Ant Design 6.7.3

- `Statistic` renders `div.ant-statistic` > `div.header` > `div.title`, then a `Skeleton`-wrapped `div.content` with `span.prefix`, value `span` (int and decimal `span`s), `span.suffix`. No `dl`, no heading, no ARIA. (verified)
- Formatter: `groupSeparator = ','`, `decimalSeparator = '.'` defaults; grouping regex `/\B(?=(\d{3})+(?!\d))/g` (threes only — no lakh grouping); `precision` pads/truncates decimals (truncates, does not round: `decimal.padEnd(precision,'0').slice(0, precision)`). (verified source; the truncation reading is ours)
- Docs "In Card" demo (verified): "Active 11.28%" with `styles={{ content: { color: '#3f8600' } }}` and `prefix={<ArrowUpOutlined />}`; "Idle 9.3%" with `#cf1322` and `ArrowDownOutlined`. `#3f8600` = **4.54:1**, `#cf1322` = **5.57:1** on white (computed). Simulated deuteranopia (indicative): `#827419` vs `#847617`, **1.03:1** between them.
- `@ant-design/icons` `AntdIcon` sets `role: "img"` and `aria-label: icon.name`, so the arrow is exposed as "arrow-up" / "arrow-down" (verified source of `@ant-design/icons@6` `AntdIcon.js`; announcement untested).
- Docs "Animated number" demo: "Animated number with react-countup", `formatter={(value) => <CountUp end={value} separator="," />}`. (verified)
- `Statistic.Timer`: `UPDATE_INTERVAL = 1000 / 60` (re-renders about 60 times a second), no live region. `Statistic.Countdown` warns deprecated in favour of `Statistic.Timer type="countdown"`. (verified)

## 4. Count-up libraries

- **countup.js 2.10.1** (`dist/countUp.js`, verified): defaults `startVal: 0`, `duration: 2` (seconds), `separator: ','`, `decimal: '.'`; the constructor calls `this.printValue(this.startVal)` — **it overwrites the element's server-rendered value with 0** until the animation runs; each frame writes `textContent`/`innerHTML`; `enableScrollSpy` → `autoAnimate` on scroll into view. No `prefers-reduced-motion` or ARIA handling anywhere in the file. react-countup 6.5.3 wraps it (version from npm; source not read).
- **NumberFlow** (`number-flow` / `@number-flow/react` 0.6.2; docs `number-flow.barvian.me`, read via page HTML): `respectMotionPreference` "Default: true — Can be set to false to animate regardless of the user's reduced motion preference"; `format: Intl.NumberFormatOptions`, `locales`; the built code queries `matchMedia("(prefers-reduced-motion: reduce)")`. Its accessibility model (what AT reads mid-animation) was not read — unverified.

## 5. Primer Brand 0.83.0

- `Statistic.Heading` defaults `as = "p"`, `font = "hubot-sans"`, `size = "1000"` (large). When both children are present the root **clones the Heading with children `[value, " ", Description]`**, so "+25%" and "increase in developer speed" are one `p`. (verified source)
- Docs (packaged `docs/components/Statistic/index.md`): "Use the statistic component display concise numerical information"; front matter `a11yReviewed: false`. Every example is value-first: "+25% / increase in developer speed". (verified)
- `animate` prop passes through `useAnimation` (Primer Brand's entrance animations); whether those honour reduced motion was not read — unverified.

## 6. GOV.UK Publishing Components 72.2.0 — Big number

- Description (verified, component guide): "A big number, with a label if needed, for visualising quantitative values such as the number of government departments or historical prime ministers."
- Accessibility acceptance criteria (verified): "This component must: communicate number value and label (if present) in a single dictation when read with a screen reader; convey the meaning of the number shown."
- "Labels for numbers are given inline styling but stacked using pseudo elements with display block. This is to bypass an issue with NVDA where block level elements are dictated separately." (guide text, verified). The current SCSS (verified) does it differently: the value is `display: inline-block` and the label `display: block`, with the comment "Make the value an inline element, and the label a block level element to make them stack vertically but be announced as one element by JAWS and NVDA." The template adds `<span class="govuk-visually-hidden">&nbsp;</span>` between them, commented "add a virtual space here to handle screen readers printing dictations without a space between the number and the label".
- Values are strings so authors can pass "400+", "90%", "-20", "1M" ("1M is a shorter way of saying one million" is the example's own label) — the component provides no expansion of "1M". With `href`, the whole value and label are one link; "Numbers that are links are underlined unless a label is provided, in which case the label is given the underline." No trend, no animation. (verified)

## 7. Tremor

- `@tremor/react` 3.18.7 (latest; published 2025-01-13): `Metric` renders a `p` with `text-tremor-metric`; `BadgeDelta` props `deltaType` (increase, moderateIncrease, decrease, moderateDecrease, unchanged), `isIncreasePositive` (default `true`). `mapInputsToDeltaType` swaps the **colour** type when `isIncreasePositive` is false; the icon is chosen from `deltaType` and does not swap. Icons are bare `svg` (no `aria-hidden`, no title). (verified)
- Tremor Blocks KPI cards page (rendered HTML, verified): `<dl class="grid …"><div …><dt>Unique visitors</dt><dd><span>10,450</span><span class="text-red-700">-12.5%</span></dd></div>…`; "Bounce rate 56.1% +1.8%" with `text-emerald-700` and "Visit duration 5.2min +19.7%" emerald. A rising bounce rate is shown in the "good" colour; there is no comparison period and no direction word. (verified markup; the reading that bounce rate rising is bad is ours)

## 8. shadcn/ui dashboard-01

- `section-cards.tsx` (registry JSON `ui.shadcn.com/r/styles/new-york-v4/dashboard-01.json`, verified): four `Card`s; label in `CardDescription`, value in `CardTitle` with `tabular-nums`; `Badge variant="outline"` holding `<IconTrendingUp />` and "+12.5%"; footer "Trending up this month" with the icon again, and "Visitors for the last 6 months" under "Total Revenue". `CardTitle` and `CardDescription` are `div`s (`card.json`, verified). Trend is carried by sign and words, not colour. Whether Tabler icons render `aria-hidden` was not read — unverified.

## 9. Polaris App Home — Metrics card

- Verified (`metrics-card.md`): "The metrics card composition highlights important numbers, statistics, or trends so merchants can quickly understand their activity and performance." "Include trend indicators when historical comparison adds context." Example: each metric an `s-clickable` link containing `s-heading` (label) + `s-text` (value) + `s-badge` (trend): "Total Designs 156 [success, arrow-up] 12%", "Units Sold 2,847 [warning] 0%", "**Return Rate 3.2% [critical, arrow-down] 0.8%**". Tone follows direction, so a falling return rate (usually good) is shown as critical. (verified markup; the sentiment reading is ours)
- No Stat component in `@shopify/polaris` 13.9.5 (package contents). (verified)

## 10. Cloudscape

- `KeyValuePairs` renders `ColumnLayout` with `__tagOverride: "dl"`; each pair a `dt` (label `div` with an id, optional info link) and a `dd`. Source comment: "InternalKeyValuePairGroup is not wrapped by div tag, because it ruins a11y compatibility for dl -> dt/dd". Group items do use `div` wrappers inside a nested `dl`. (verified)
- `Box variant="awsui-value-large"` renders a `span` "styled using 'Display large light' typography" — Cloudscape's large-number treatment is a text style, not a component. (verified, `box/interfaces.d.ts`)
- The Key-value pairs docs page could not be read (truncated by the fetch tool). Dashboard guidance not read — unverified.

## 11. Carbon

- Core `@carbon/react` 1.122.1: no stat/KPI. Carbon Charts `@carbon/charts` 1.27.28 gauge: `deltaArrow: { direction, size, enabled }`, `status` (success/warning/danger) and `numberFormatter` are separate options — direction and status set independently. (verified, `charts.d.ts`)
- Carbon for IBM.com 2.65.0 component list (verified): no stat; ships `countdown`, which formats with `Intl.NumberFormat(lc_cc, { style: 'unit', unit, unitDisplay, numberingSystem: 'latn' })`, forcing Latin digits "on sa-ar" (source comment). (verified)

## 12. Standards

- **HTML-AAM 1.0, W3C Working Draft, 4 December 2026** (verified): `dl` → `list` role (computed role "list"); `dt` → `term`; `dd` → `definition`; `data` → `generic`. Editorial note on each: "This value may change upon resolution of ARIA #1662."
- **WHATWG HTML, `dl`** (verified): content model "Either: Zero or more groups each consisting of one or more dt elements followed by one or more dd elements, optionally intermixed with script-supporting elements. Or: One or more div elements, optionally intermixed with script-supporting elements." `dl` "represents an association list consisting of zero or more name-value groups".
- **WCAG 2.2 Understanding** (verified, w3.org/WAI/WCAG22/Understanding/):
  - 1.4.1: "Color is not used as the only visual means of conveying information, indicating an action, prompting a response, or distinguishing a visual element."
  - 2.2.2: "For any moving, blinking or scrolling information that (1) starts automatically, (2) lasts more than five seconds, and (3) is presented in parallel with other content, there is a mechanism for the user to pause, stop, or hide it…" — a count-up shorter than five seconds is outside the moving clause.
  - 2.3.3 (AAA): "Motion animation triggered by interaction can be disabled, unless the animation is essential…"; Intent: "if scrolling a page causes elements to move (other than the essential movement associated with scrolling)…" — a count-up started by scrolling into view is in scope.
  - 3.1.4 (AAA): "A mechanism for identifying the expanded form or meaning of abbreviations is available." Intent: "If an abbreviation has become part of the language, it is exempt from this requirement."
  - 4.1.3: "In content implemented using markup languages, status messages can be programmatically determined through role or properties such that they can be presented to the user by assistive technologies without receiving focus."
- **Intl compact notation** (computed, Node v22.23.5, ICU 78.3, CLDR 48.0), value 1,234,567 / 1,500, short and `compactDisplay: "long"`:
  - en-US "1.2M" / "1.2 million" / "1.5K"; en-GB "1.2m" / "1.5k"
  - de-DE "1,2 Mio." / "1,2 Millionen" / **"1500"** (German does not compact thousands)
  - fr-FR "1,2 M" / "1,2 million" / "1,5 k"; es-ES "1,2 M" / "1,2 millones" / "1,5 mil"
  - ja-JP and zh-CN "123万" (ten-thousands, so the significant figures differ from en-US's "1.2M")
  - en-IN "12L" / "12 lakh"; hi-IN "12 लाख"; ar-EG "١٫٢ مليون" (Arabic-Indic digits by default)
  - Rounding: en-US compact gives "12K" for 12,345, "1.3K" for 1,250, and "1M" for 999,950 with `maximumFractionDigits: 1`.
  - Signs: `signDisplay: "exceptZero"` gives "+12.4%" (en-US), "+12,4 %" (de-DE); en-US negative uses hyphen-minus U+002D ("-5").

## 13. Colour semantics of "up"

- Mainland China: "Green means down; red, the favorite Chinese color, means up." (Linly Lin, *The rules governing the Chinese stock market*, Marketplace, 15 Jul 2015; verified via fetch tool). Secondary reports (Benzinga 2021; a *Journal of Behavioral Decision Making* abstract, "Up or down: how culture and color affect judgments") say Taiwan and Japan follow red-up and Hong Kong follows the Western convention — **search-result text only, unverified**.
- 13-internationalization-and-rtl already holds: "never name a color token after a connotation" and red "signals luck and prosperity in much of East Asia".

## 14. Headline figures and marketing claims

- Government Analysis Function, *Writing about data* (published 3 April 2025; read via fetch tool, verified): "explain the overall trend and highlight specific areas of interest"; "is a 2% rise unusual compared to previous years, other countries, or the policy target?"; example "Processing time is estimated to fall by about one-third (32%)."; "write out any abbreviations the first time they are used".
- UK Statistics Authority *Standards for statistical reports* (warning against spurious accuracy and "records") — page redirected to the National Archives and returned 403; **search-result summary only, unverified**.
- UK CAP Code (non-broadcast), section 3 (`asa.org.uk/type/non_broadcast/code_section/03.html`, read via fetch tool, verified): 3.7 "marketers must hold documentary evidence to prove claims that consumers are likely to regard as objective… The ASA may regard claims as misleading in the absence of adequate substantiation"; 3.9 "Marketing communications must not mislead by omitting significant limitations and qualifications. Qualifications may clarify but must not mislead by contradicting the claims that they qualify."; 3.10 "Qualifications must not mislead by not being presented clearly."; 3.38 comparisons "must not mislead by failing to make the basis of the comparison clear". Nothing statistic-specific. US (FTC) and EU rules not read.

## 15. Not found / not read

- Material 3 (no stat in `@material/web` 2.5.0 or MUI; M3 guidance pages not read), Spectrum 2 guidance on big numbers, Atlassian beyond the two npm 404s, Fluent design guidance, Cloudscape dashboard guidance.
- Adrian Roselli's description-list support notes (connection failed); so **how screen readers announce a one-pair `dl`** (as "list, 1 item"? term/definition?) is unverified.
- How NVDA, JAWS and VoiceOver pronounce "1.2M", "192.1k", "-8%" and "+12%" — unverified.
- Tailwind Plus Stats and Relume Stat Cards (named by the blocks-and-tiers run) — paywalled/not read.
