---
okf_version: "0.1"
type: component-brief
title: Stat
description: The display of one figure that matters on its own, with the words that make it mean something — a value, its label and, when it applies, a change against a stated period and a source. A single-agent brief from the blocks-and-tiers second wave (issue #67). The field ships it in two genres that read in opposite orders, a label-first dashboard metric and a value-first marketing big number; ours is one Stat with both orders and a StatGroup row, no separate BigNumber. The value and label read as one phrase in visual order; a change is text with a direction word and a comparison period, never colour or an arrow alone; direction and whether it is good are separate data, and trend colour is off unless the metric's owner supplies sentiment; the value is never coloured and never animated; headline figures use the long form ("1.2 million"); values arrive formatted from a shared formatNumber utility; the change text meets 4.5:1; no heading on the value; no live region on the Stat.
tags: [components, data, marketing]
category: Data
status: stable
aliases: [statistic, kpi, metric, big-number, stat-card, key-figure, headline-figure, number-display]
last-audited: 2026-12-12
timestamp: 2026-12-13
---

# Stat

> A Stat is a number large enough to be the point of the block it sits in, and almost every failure we found in shipped code comes from treating the number as the whole component. The number is the easy part. What a listener hears around it — whether "56.1% +1.8%" is good news, what the change is measured against, whether "1.2M" was said as a word, whether the figure they heard was the real one or the zero a count-up started from — is where the field goes wrong, and it goes wrong in public: the example code of three systems colours a change by its sign alone, so a falling return rate shows red and a rising bounce rate green. The field also ships Stat in two genres that read in opposite orders, a dashboard metric ("Revenue, $1,340") and a marketing big number ("119 open consultations"). Ours is one Stat that does both (§13). Within it we take positions on reading order, on how a change is written (as text, with its direction and period), and on keeping a change's direction apart from whether it is good. Trend colour is off unless the metric's owner supplies sentiment, and the value never counts up (§13).

---

## 1. Framing

A Stat displays **one figure and the words that make it mean something**: a **value**, its **label**, and, when they apply, a **change** against a stated comparison, a **unit**, short **context** text and a **source**. It is a tier 1 component in 36's model: one job and its own anatomy, a content model but no behaviour (See 36-composition-tiers-and-sections). It is hosted by two families the blocks-and-tiers run names: the marketing **stats strip** ("headline, stats (value + label)", two witnesses) and the app **metric / stat cards** ("value, label, delta, sparkline", five witnesses) (`_research/_inbound/2026-11-18-blocks-and-tiers/claude.md`, §C).

**Who ships it.** Checked by package contents and source on 2026-12-12 (`_research/_inbound/2026-12-12-component-stat/claude-scan.md`, §0):

- **Dashboard kits ship a Stat, label first.** Chakra UI (`Stat`, 3.38.0), Mantine (`Stat`, new in 9.9.0 on 4 Dec 2026), Ant Design (`Statistic`, 6.7.3) and Tremor (`Metric` with `BadgeDelta`, 3.18.7). Polaris App Home, Cloudscape and shadcn/ui ship none but compose one: Polaris's *Metrics card* composition, Cloudscape's `KeyValuePairs` with a large-value text style, shadcn's `dashboard-01` section cards.
- **Marketing systems ship a big number, value first.** GOV.UK's Publishing Components *Big number* (72.2.0) and GitHub's marketing system Primer Brand (`Statistic`, 0.83.0). Both make the value and its label **one sentence**: "119 Open consultations", "+25% increase in developer speed".
- **Product systems mostly ship neither.** No stat, statistic, metric or KPI component in `@carbon/react` 1.122.1, `@shopify/polaris` 13.9.5, `@primer/react` 38.49.0, Fluent 2 (9.75.3), Spectrum 2 (1.9.0), MUI (9.6.0), Material Web (2.5.0) or AEM Core Components; no Atlassian package by either name.

**Ours (§13):** one **Stat** with two reading orders, and a **`StatGroup`** for a row. In the **metric** order the label names the measure and comes first ("Active users, 92,410, up 12.4% from last month"); in the **headline** order the value comes first and the label completes the sentence ("119 open consultations"). We do not ship two components, a dashboard `Stat` (or `KPI`) and a marketing `BigNumber`: the parts and floors are the same either way, and one name and one Figma component serve both audiences.

What a Stat **isn't**: a **chart** or sparkline (a Stat may sit beside one in a card; the chart is its own component — See 09-gaps-and-open-questions §5.2 and `components/index.md`, Chart); a **Price** (money with a reference price and a sale state — see price); a **Progress** indicator (a value against a goal that the user is waiting on — see progress); a **Badge** (a status token; a change may be *styled* like one, but it is text the Stat owns — see badge); a **countdown timer** (a ticking value with its own 2.2.1 and live-region questions; Ant and Mantine fold one in, we don't); or a **Table** cell (figures read in comparison across rows — see table). A figure inside a sentence is Text.

## 2. Anatomy and parts

All parts are set through props; none is a slot (§15 `anatomy`):

- **Value** — the figure, formatted (§3, §9). Always present unless loading or unavailable (§4).
- **Label** — what the figure counts. Always present: a number without a label is a decoration. In the metric order it comes before the value; in the headline order it follows and completes the sentence.
- **Unit** — "hr", "GB", "%", "/ 100" — visually smaller beside the value, in the same text run so it is read with it (Chakra `ValueUnit`, Mantine and Ant `prefix`/`suffix`).
- **Change** — the delta: a signed amount, a **direction word** and the **comparison period**, "up 12.4% from last month". Optional (§3, §6).
- **Context** — one short line: "since last month", "of 100 GB", "Visitors for the last 6 months". Chakra's `HelpText`, Primer Brand's `Description`.
- **Source** — for a public claim, a footnote marker on the value that links to a source note with the source and its date (§7). Optional.
- **Icon** — a decorative glyph beside the label or value (Mantine `Stat.Icon`, Chakra's docs). Hidden from assistive technology.

**What Stat does not own:** the card or surface around it (see card), a sparkline or chart (a Chart's job, placed by the card), an info toggletip on the label (placed by the host — see popover), and the link a whole metric tile often is (§6).

**A group is a list of terms.** A row of metric-order Stats is one `dl` with a `div` per Stat, label in `dt`, value and change in `dd`; a headline strip is a `ul` of one-sentence items (§6). Tremor's KPI blocks do exactly this (`<dl><div><dt>Unique visitors</dt><dd>10,450 …</dd></div>…</dl>`), and WHATWG allows `div` wrappers ("Or: One or more div elements"). A single Stat on its own is not a `dl` (§6). The group container is `StatGroup` (§13).

## 3. Properties / API

The field's prop shapes, read from shipped code on 2026-12-12 (scan §1–§9):

- **Chakra** — compound parts only: `Stat.Root` (`size: sm | md | lg`), `Label`, `ValueText`, `ValueUnit`, `HelpText`, `UpIndicator`, `DownIndicator`, `StatGroup`. No value prop; the docs put a `FormatNumber` inside `ValueText`.
- **Mantine** — shorthand props *and* compound parts: `label`, `value`, `prefix`, `suffix`, `decimalScale`, `thousandSeparator`, `formatter`, `diff` (a number), `positiveDirection: up | down | none`, `diffFormatter`, `diffLabels`, `withDiffIcon`, `animate`, `loading`, `icon`, `size`, `color`.
- **Ant** — `title`, `value`, `precision`, `groupSeparator`, `decimalSeparator`, `formatter`, `prefix`, `suffix`, `loading`. No change prop; the docs put an arrow icon in `prefix` and colour the whole value.
- **Primer Brand** — `Statistic.Heading` (the value) and `Statistic.Description` (the label), `size`, `variant: default | boxed`, `padding`, `animate`.
- **GOV.UK Big number** — `number` (string or number), `label`, `href`.
- **Tremor** — `BadgeDelta` `deltaType` (increase, moderateIncrease, decrease, moderateDecrease, unchanged), `isIncreasePositive`.

Ours:

- **`value`** — string, formatted. Required. **Values arrive formatted** (§13), from a shared `formatNumber` utility over `Intl.NumberFormat`, the sibling of Price's `formatMoney`, so every surface formats the same way. It is 13's boundary for every number display ("The component receives a string and styles it" — See 13-internationalization-and-rtl) and the boundary Price keeps (see price §3, §11). Mantine and Ant format inside with separator strings rather than `Intl`, which is how Ant ends up grouping every locale by threes (scan §3).
- **`label`** — string. Required.
- **`order`** — `metric | headline`, default `metric`. Chooses the reading order (§2, §13).
- **`unit`** — string, optional, rendered in the value's text run.
- **`change`** — optional object: `{ text, direction, sentiment, comparison }`.
  - `text` — the visible change, formatted: "+12.4%", "−0.8 pts".
  - `direction` — `up | down | none`. Drives the arrow and the hidden direction word.
  - `sentiment` — `positive | negative | neutral`, **default `neutral`**, which draws no colour. Supplied by the metric's owner; it drives the change's colour only, never the value's (§13).
  - `comparison` — string, the period or baseline: "from last month", "vs. target". Required when `change` is set.
- **`context`** — string, optional.
- **`source`** — `{ marker, href }`, optional; the footnote marker on the value and the id of the source note (§7).
- **`raw`** — optional machine value (a decimal string) for `<data value>` (§11).
- **`size`** — `sm | md | lg`, mapped to the type ramp (see text).
- **`loading`** — boolean (§4).

**Direction and sentiment are separate props, and that is the load-bearing choice.** Mantine's docs state the reason better than we can: "Set `positiveDirection="down"` when lower is better … This only changes the color. The arrow and screen-reader label still indicate whether the value increased or decreased" (Mantine 9.9.1). Tremor's `isIncreasePositive` and Carbon Charts' separate `deltaArrow.direction` and `status` make the same split. Chakra, Ant's demo, Polaris's example and Tremor's own KPI blocks couple colour to the sign, and their example code shows what that costs: Polaris colours "Return Rate 3.2%, down 0.8%" as `critical`, and Tremor's block colours "Bounce rate 56.1% +1.8%" green (scan §7, §9). Whether a rising number is good depends on the measure — costs, errors, churn, latency, returns — and only the data owner knows it.

**Stat never does arithmetic.** It does not compute the change from two values, round it or pick its sign. Mantine's default formatter rounds a delta to one decimal and decides direction from the rounded figure; that is a reporting decision, and it belongs with whoever owns the metric (Government Analysis Function, *Writing about data*: "is a 2% rise unusual compared to previous years, other countries, or the policy target?").

## 4. States and variants

Stat has **no interactive state**. When a whole metric tile is a link (GOV.UK's `href`, Polaris's `s-clickable`), the link carries the link states (see link); the Stat inside it does not change.

**Data states:**

- **ready** — value present.
- **loading** — reserve the value's line height with a skeleton (see skeleton) and keep the label visible; hide the change. Mantine does this and sets `aria-busy` on the root; we put `aria-busy` on the region that is refreshing, not on each Stat, so a dashboard of twelve does not announce twelve busy states (§6).
- **unavailable** — no value for this period. Render "—" with a hidden "No data" or, better, the words: "Not available". Never "0", which is a value. Never an empty `dd`.
- **no change** — direction `none`: "No change from last month", neutral sentiment, no arrow.

**Variants:** `size`, `order`, and the two optional parts (change, context). **No tone axis on the value** (§13). Ant's demo and Mantine's `color` prop colour the value itself; a coloured value carries meaning a listener never gets, and it competes with brand colour in a marketing strip. A **boxed** surface (Primer Brand's `variant="boxed"`) is a card's job (see card).

## 5. Usage guidance

- **Use** for a figure that is the point of its block: the stats strip on a marketing page, the KPI row at the top of a dashboard, a headline figure in a report page, the summary above a table.
- **Don't use**
  - for money a customer pays → **Price** (see price);
  - for progress toward a goal the user is waiting on → **Progress** (see progress);
  - for many figures compared across rows → **Table** (see table);
  - for a status → **Badge** (see badge);
  - for a figure in a sentence → **Text**.
- **Two to four across, never a wall.** The blocks-and-tiers witnesses lay stats out "2–4 across". Past four, nobody reads them as headlines; that is a table.
- **A change needs a comparison or it is noise.** "+12%" says nothing; "up 12% from last month" says what moved and against what. Analysis Function: "explain the overall trend and highlight specific areas of interest". If there is no meaningful comparison, leave the change out.
- **Marketing figures need a source.** A public claim of a number is an objective claim. The UK CAP Code requires marketers to "hold documentary evidence to prove claims that consumers are likely to regard as objective", and says qualifications "must not mislead by not being presented clearly" (CAP Code, rules 3.7 and 3.10). The Stat carries a footnote marker; the source note sits with the block (§7). What other markets require is unread (09 §1.49).
- **Round headline figures.** A headline is a takeaway, not a ledger: "1.2 million", "about one-third (32%)". The exact figure belongs in the table or report the Stat summarises.

## 6. Accessibility

Stat is static text, so the whole of its accessibility is reading order, the words in the change, and colour. Component-specific:

- **Value and label are one phrase, in visual order.** GOV.UK's acceptance criterion is the rule we take: "communicate number value and label (if present) in a single dictation when read with a screen reader" (GOV.UK Publishing Components 72.2.0, *Big number*). Two of its details are worth copying: the value is `inline-block` and the label `block`, "to make them stack vertically but be announced as one element by JAWS and NVDA", and a visually hidden space sits between them so the two are never read run together as "119Open" (template comment; untested by us). Primer Brand reaches the same result by putting the description inside the value's paragraph.
- **A single Stat is not a `dl`; a group is.** HTML-AAM maps `dl` to the `list` role, `dt` to `term` and `dd` to `definition` (W3C Working Draft, 4 Dec 2026). Chakra renders every Stat as its own `dl`, so a row of four is four one-item lists. Its own docs then place a `Badge` and a `div` directly inside the `dl`, which the WHATWG content model does not allow (scan §1). Our rule: a lone Stat is text in a `div`; a row is one `dl` with a `div` per Stat (Tremor's blocks; scan §7). The headline order cannot use a `dl` at all, because a `dd` cannot precede its `dt`; a strip of headline Stats is a `ul` of one-sentence items. How screen readers announce a one-pair `dl` was not tested (§15 `notes.unverified`).
- **The value is not a heading.** Polaris's Metrics card makes each label an `s-heading`, and Primer Brand names its value `Statistic.Heading` (though it renders a `p`). A row of four headings adds four stops to heading navigation for four numbers. A Stat's label becomes a heading only when it titles a card that holds more than the Stat (a chart, a table), and then the card owns the heading (see card).
- **A change is text with a direction word, never an arrow or colour alone (1.4.1, 1.1.1).** Mantine is the model: the arrow is `aria-hidden`, the signed figure is in `<bdi dir="ltr">`, and a visually hidden " increase" / " decrease" / " no change" follows, translatable through `diffLabels`. Ant's arrow icons are exposed as `role="img"` named "arrow-up" (from `@ant-design/icons`), and Chakra's and Tremor's arrows are bare `svg` with no name. **Our default is a fully visible change — "up 12.4% from last month" — so there is nothing hidden to drift**; a compact "+12.4%" beside a visible comparison is allowed when the hidden direction word goes with it. The sign alone is not enough: "+" and "-" are punctuation a screen reader may skip or read as "dash", and that is unverified.
- **Direction is not sentiment.** The arrow and the direction word follow the number; the colour, if any, follows the sentiment the data owner supplied (§3). Trend colour is off unless the metric's owner supplies sentiment: `neutral` is the default (§13), so a metric nobody classified gets no green or red at all — the failure mode is a missing colour, not a wrong one.
- **Red and green are the same colour to many readers.** Simulating deuteranopia on Ant's demo colours (`#3f8600` up, `#cf1322` down) gives two olive browns 1.03:1 apart (Machado et al. 2009 matrix; indicative, scan §3). Colour can add to the direction word and arrow; it cannot replace them.
- **Change text meets 4.5:1.** It is text, usually small. Chakra's `fg.success` (`#16a34a`) is 3.30:1 on white and Mantine's light-scheme green (`#2b8a3e`) 4.37:1, below 4.5:1 for normal text; Ant's `#3f8600` passes at 4.54:1 (computed). Use checked status-foreground tokens, never a raw palette step (See 31-color-systems).
- **No live region on a Stat.** A dashboard that refreshes twelve Stats with `aria-live` reads twelve numbers at the user. When a refresh matters, the region announces once — "Figures updated 10:42" — through the toast live-region pattern (see toast); 4.1.3 asks for status messages to be programmatically determinable, not for every value to speak.
- **Count-up animation and assistive technology.** A count-up library writes each frame's number into the DOM. countup.js (2.10.1) also **replaces the server-rendered value with its start value, 0**, the moment it is constructed, so a screen reader that reaches the figure before the animation runs, a crawler, and a page whose script fails all get "0" (scan §4). Mantine's `RollingNumber` avoids this: the root is `role="img"` named with the final value and every rolling digit is `aria-hidden`. Its `withLiveRegion` opt-in turns the root into `role="status"`; leave it off, since a Stat carries no live region. This is one more reason a Stat never animates its value (§8).
- **Abbreviations need their expansion.** "1.2M", "192.1k" and "12L" are abbreviations; WCAG 3.1.4 (AAA) asks for "a mechanism for identifying the expanded form", and how screen readers say "1.2M" is unverified. Ours (§13) is the long form in headline order ("1.2 million"); a dense metric row may use compact notation ("1.2M") with the full value reachable as text in the table or report the row summarises.
- **Linked tiles.** When a whole metric is one link (GOV.UK, Polaris), the link's accessible name is the whole Stat: keep it short. GOV.UK underlines the label rather than the number. Never nest a second link (an info link, a source footnote) inside the tile link; move the footnote outside.
- **Labels wrap, values never truncate.** Mantine truncates the label with an ellipsis; a truncated label is a value with no meaning at 320px or at 200% text (1.4.10, 1.4.4). Mantine's docs already say "Values and deltas are never truncated"; the label needs the same rule.
- **WCAG SCs:** 1.1.1 (arrow and icon names), 1.3.1 (value–label association), 1.3.2 (reading order), 1.4.1, 1.4.3, 1.4.4, 1.4.10, 3.1.4 (AAA, abbreviations), 4.1.3 (refresh announcements).

## 7. Content guidelines

- **Label: a noun phrase that names what is counted**, in sentence case: "Active users", "Return rate", "Open consultations". In headline order the label completes the sentence and starts lower case if the brand's style allows: "119 open consultations".
- **Change: direction word, amount, comparison.** "Up 12.4% from last month", "Down 0.8 points vs. Q2", "No change from last week". Use **percentage points** for a change in a rate ("conversion up 0.4 points"), not "up 0.4%", which is a different claim. Use the proper minus (U+2212) or the word, never a hyphen in a visible figure; `Intl` with `signDisplay: "exceptZero"` gives "+12.4%" but an en-US hyphen-minus for negatives (scan §12).
- **Unit: always.** "5.2 min", "82 / 100 GB", "4.28%". A bare number with the unit in the label ("Duration (min)") is a table header habit.
- **Precision: what the decision needs.** Headline figures round ("about one-third (32%)" is the Analysis Function's own example); metric rows show the precision the metric is managed at. Compact notation rounds hard: `Intl` gives "12K" for 12,345 and "1M" for 999,950 with one fraction digit (scan §12).
- **Source and date for every public claim.** A footnote marker on the value ("¹") links to a note under the block that names the source, its scope and its date — for example "¹ Survey of 1,204 customers, March 2026." The note is part of the block, in reading order, not a tooltip (CAP 3.10: qualifications "must not mislead by not being presented clearly").
- **Not superlatives.** "Highest ever" and "record" are claims about history the figure alone does not prove; the UK Statistics Authority's standards reportedly warn against labelling "highest since" figures as "records" (unverified).
- **Error / empty:** unavailable renders "Not available" (§4); a Stat has no error message of its own.

## 8. Motion and transition

**None. A Stat never animates its value** (§13): no count-up, no rolling digits, no entrance animation on the value. The value is rendered final, in the HTML, and changes in place when data refreshes. The reasons, in order: the start-at-zero trap in the most-used library (§6), which ships the wrong number to anyone the animation has not reached; a figure that moves cannot be read until it stops; and a count-up started by scrolling into view is "motion animation triggered by interaction" under 2.3.3 (AAA), which countup.js's scroll spy does with no reduced-motion check (scan §4, §12).

A gated contract was considered and rejected (§13): animate once, in under one second, only under `prefers-reduced-motion: no-preference`, from a final value already in the HTML and the accessible name. Even gated, it ships a moving figure that cannot be read until it stops, and not every tool holds the gate: Mantine's `RollingNumber` roll has no reduced-motion query in 9.9.1, by our reading of its stylesheet, though NumberFlow's `respectMotionPreference` defaults to true. Motion around the Stat, such as a card's entrance, follows the system's reduce-motion contract (See 18-motion-foundations; 19-motion-implementation-web).

## 9. Internationalization

Formatting rules for whatever produces the string — the application, through the shared `formatNumber` utility (§3, §13). Outputs from Node v22.23.5 (ICU 78.3, CLDR 48.0):

- **Grouping and decimals come from the locale.** Ant's formatter groups every locale by threes. Its separator props change only the characters, so `en-IN` gets 1,234,567 rather than 12,34,567 unless the author supplies a `formatter` (scan §3). Use `Intl.NumberFormat` (See 13-internationalization-and-rtl).
- **Compact notation is locale data, not a suffix.** 1,234,567 is "1.2M" in `en-US`, "1.2m" in `en-GB`, "1,2 Mio." in `de-DE`, "123万" in `ja-JP` and `zh-CN`, "12L" in `en-IN`, "١٫٢ مليون" in `ar-EG`. 1,500 is "1.5K" in `en-US` but "1500" in `de-DE`, which does not compact thousands. Appending "K" or "M" to a divided number is wrong in most of these. `compactDisplay: "long"` gives the spoken form: "1.2 million", "1,2 Millionen", "12 lakh".
- **Significant figures move with the grouping.** `ja-JP`'s 万 is ten thousand, so "123万" keeps three significant figures where `en-US` keeps two; a layout sized for "1.2M" must allow for that.
- **Signs and percentages through `signDisplay` and `style: "percent"`**: "+12.4%" in `en-US`, "+12,4 %" in `de-DE` (a no-break space before the percent sign).
- **Direction of the change in RTL.** Wrap the change figure in `<bdi>` (Mantine uses `<bdi dir="ltr">`) so "+12%" is not reordered in an RTL label. The arrow means up and down, not forward and back, so it does not mirror (See 13-internationalization-and-rtl on icon directionality).
- **Colour meaning varies by market.** In mainland China "Green means down; red, the favorite Chinese color, means up" (Linly Lin, *The rules governing the Chinese stock market*, Marketplace, 15 Jul 2015); a Western green-up mapping reads backwards there. This is why sentiment is data and trend colour maps from semantic tokens that a market can remap (13: "never name a color token after a connotation").
- **Digits.** `ar-EG` defaults to Arabic-Indic digits; Carbon for IBM.com forces Latin digits for every locale with `numberingSystem: 'latn'`. Which one a market shows is the locale's choice (`-u-nu-latn`), not the component's.
- **Text expansion** hits labels and change text ("from last month" in German or Finnish); both wrap below the value.

## 10. Naming

The field: `Stat` (Chakra, Mantine), `Statistic` (Ant, Primer Brand), `Metric` (Tremor, Polaris's *Metrics card*), *Big number* (GOV.UK), "KPI cards" (Tremor Blocks), "stat cards" and "stats" (Relume, Tailwind Plus, per the blocks-and-tiers run). **`Stat`**, with **`StatGroup`** for a row (§13) — the shortest, the name the two newest kits use, and the name issue #67 and 36 already use. Aliases to map: `Statistic`, `Metric`, `KPI`, `BigNumber` (a search alias, not a second component), `KeyFigure`. The change is `change` in our props, `diff` in Mantine, `delta` in Tremor and Carbon Charts, "trend" in Polaris's and Chakra's docs; we take `change` because it reads in plain language and does not imply a sign.

## 11. Implementation notes

- **Value as a string, raw value optional.** The value arrives formatted (§3); `raw` renders into `<data value="1234567">1.2 million</data>` so analytics and tests read the exact figure. HTML-AAM maps `data` to `generic`, so it adds nothing for assistive technology.
- **Tabular numerals in metric rows, proportional in headlines.** Mantine and shadcn set `tabular-nums` so figures align and do not jitter on refresh; Chakra sets `proportional-nums`. A row of KPIs that refresh wants tabular; a single 80px marketing number looks better proportional (See 23-typography-tokenisation).
- **Server-render the final value.** Any client-side formatting or animation must start from the value already in the HTML (§6, §8).
- **Change data comes from the metric owner.** The engine or analytics layer supplies `direction`, `sentiment` and `comparison`; a Stat that infers sentiment from sign is the Polaris and Tremor example bug.
- **One `dl` per group, not per Stat** (§6). In React, a `StatGroup` in metric order renders the `dl` and each Stat renders a `div` with `dt` and `dd` when inside one; in headline order it renders a `ul` with an `li` per Stat; and plain text in reading order when alone.
- **Figma:** one component with an `order` variant, booleans for change, context and source, and a `sentiment` variant that is `neutral` by default. The hidden direction word lives in code; document it in the component description so designers know it exists.

## 12. Related and alternative components

- **Composes with:** Text (every part is set in the ramp — see text), Icon (the decorative glyph and the change arrow — see icon). Stat places no other catalogue component.
- **Hosted by:** Card (the metric card is a domain card — see card), Section (the stats strip — see section and 36), Grid (rows of Stats — see grid), the summary above a Table (see table).
- **Sits beside:** a Chart or sparkline in a metric card (not yet briefed; See 09-gaps-and-open-questions §5.2), Progress (a Stat with a bar under it, as in Chakra's docs — see progress), Badge (a status beside the figure — see badge).
- **Alternative to:** Price (money a customer pays — see price), Progress (progress toward a goal), Table (figures compared across rows), Text (a figure in a sentence).
- **Supersedes:** hand-built "big number" markup per template; a change shown as a coloured number or a bare arrow.
- **Superseded by:** nothing in the catalogue.

(Tier 1 in 36's model. The stats strip and metric-card families are in 36 and the blocks-and-tiers run; number formatting is 13's; trend colour tokens are 31's.)

## 13. Field POV evolution

1. **Dashboard kits took it on late, and are still taking it on.** Chakra and Ant have had one for years; Mantine added `Stat` in 9.9.0 on 4 December 2026, with the field's best accessibility model for the change (hidden direction word, `aria-hidden` arrow, sentiment apart from direction) and a value-rolling animation that, by our reading, ignores reduced motion.
2. **Sentiment split from direction.** Tremor's `isIncreasePositive`, Carbon Charts' separate `deltaArrow` and `status`, and Mantine's `positiveDirection` all decouple colour from sign. The example code of Polaris, Tremor Blocks and Ant still couples them.
3. **Marketing systems treat the number and its label as one sentence.** GOV.UK's Big number and Primer Brand's Statistic both make value plus label one dictation; GOV.UK has iterated on the CSS to keep NVDA and JAWS reading it as one element.
4. **Product systems have not shipped one.** Carbon, Polaris, Primer, Fluent, Spectrum, Material and Atlassian compose metrics from Text, Heading and Badge, or leave them to charting libraries.

**Decided** (owner decision, 2026-12-13, on the calls first held for the owner):

- **Identity and naming: one `Stat` with `order: metric | headline`, and a `StatGroup` row.** `StatGroup` renders the row as one `dl` (a headline strip, whose value precedes its label, renders as a `ul`, §6). *Considered and rejected:* two components, a dashboard `Stat`/`KPI` and a marketing `BigNumber` (GOV.UK and Primer Brand ship the big number; Chakra, Mantine, Ant and Tremor the metric). The parts and floors are the same either way, so the second component would be a second name and a second Figma component for one content model.
- **Trend colour: optional, and off unless the metric's owner supplies sentiment** (`positive | negative | neutral`, default `neutral`). A coloured change maps through status-foreground tokens a market can remap, at 4.5:1. The value itself is never coloured. *Considered and rejected:* no trend colour at all (shadcn's section cards), which throws away a signal the owner can supply; green-up/red-down by sign (Chakra, Ant's demo, Polaris's example, Tremor Blocks), which colours a falling return rate red and a rising bounce rate green (§3), reads backwards in mainland China (§9) and collapses under deuteranopia (§6); and a coloured value (Ant's demo, Mantine's `color`). The floors stand: a direction word and comparison in text, the arrow hidden, change text at 4.5:1, direction apart from sentiment.
- **Count-up: never. A Stat never animates its value.** *Considered and rejected:* a gated contract — once, under one second, only under `prefers-reduced-motion: no-preference`, from a final value already in the HTML and the accessible name (Mantine `RollingNumber`, NumberFlow, Ant's react-countup demo, Primer Brand `animate`). The analysis in §6 and §8 is the reason: countup.js prints its start value, 0, over the server-rendered figure; a moving figure cannot be read until it stops; scroll-triggered count-up is 2.3.3 interaction-triggered motion; and Mantine's roll ignores reduced motion by our reading.
- **Abbreviation: headline Stats use the long form** ("1.2 million"); **dense metric rows may use compact notation** ("1.2M") **with the full value reachable as text in the table or report the row summarises.** *Considered and rejected:* the short form everywhere (Chakra's "192.1k", GOV.UK's "1M"), which puts an abbreviation (3.1.4) in the figure a page leads with.
- **Formatting: the app formats; Stat receives formatted strings.** 13's boundary stands, and Price keeps it too (see price §13). A shared `formatNumber` utility wraps `Intl.NumberFormat`, so every surface formats the same way. *Considered and rejected:* Stat taking a number and a locale and formatting inside (Mantine and Ant, with separator strings — which is how Ant groups every locale by threes, §9).
- **Catalogue placement: Data**, beside Table, List and Tree (Price sits under Commerce, owner decision 2026-12-12, #158). *Considered and rejected:* a content or marketing heading, which the catalogue does not have.

## 14. Sources cited

Single-agent raw scan; every source below was read on **2026-12-12** unless marked unverified. The raw scan, with source paths, computed contrast and `Intl` tables, is `_research/_inbound/2026-12-12-component-stat/claude-scan.md`.

- Chakra UI, `@chakra-ui/react` 3.38.0 (npm via jsDelivr): `dist/esm/components/stat/stat.js`, `dist/types/components/stat/stat.d.ts`, `dist/esm/theme/recipes/stat.js`, `dist/esm/theme/semantic-tokens/colors.js`, `dist/esm/theme/tokens/colors.js`, `dist/esm/components/icons.js`; docs https://chakra-ui.com/docs/components/stat.mdx
- Mantine, `@mantine/core` 9.9.1 (npm): `esm/components/Stat/` (`StatBase`, `StatDiff`, `StatValue`, `StatLabel`, `StatCountdown`), `esm/components/RollingNumber/`, `styles.css`; docs https://mantine.dev/llms/core-stat.md and https://mantine.dev/llms/core-rolling-number.md; release dates from the npm registry
- Ant Design, `antd` 6.7.3 (npm): `es/statistic/Statistic.js`, `Number.js`, `Timer.js`, `Countdown.js`; docs https://ant.design/components/statistic.md ; `@ant-design/icons` 6 `es/components/AntdIcon.js`
- Primer Brand, `@primer/react-brand` 0.83.0 (npm): `esm/Statistic/Statistic.js`, `Statistic.d.ts`, `docs/components/Statistic/index.md`
- GOV.UK Publishing Components 72.2.0, *Big number* — https://components.publishing.service.gov.uk/component-guide/big_number ; template and stylesheet on `alphagov/govuk_publishing_components` main (`app/views/govuk_publishing_components/components/_big_number.html.erb`, `app/assets/stylesheets/govuk_publishing_components/components/_big-number.scss`)
- Tremor, `@tremor/react` 3.18.7 (npm): `Metric`, `BadgeDelta` and `lib/utils.js`; Tremor Blocks KPI cards — https://blocks.tremor.so/blocks/kpi-cards
- shadcn/ui registry, `new-york-v4` `dashboard-01` (`section-cards.tsx`) and `card` — https://ui.shadcn.com/r/styles/new-york-v4/dashboard-01.json
- Shopify Polaris App Home, *Metrics card* composition (api_version v2.0) — https://shopify.dev/docs/api/app-home/patterns/compositions/metrics-card.md
- Cloudscape, `@cloudscape-design/components` 3.0.1439 (npm): `key-value-pairs/internal.js`, `key-value-pairs/interfaces.d.ts`, `box/interfaces.d.ts`
- Carbon Charts, `@carbon/charts` 1.27.28 (npm), `dist/interfaces/charts.d.ts`; Carbon for IBM.com, `@carbon/ibmdotcom-web-components` 2.65.0, component list and `countdown`
- countup.js 2.10.1 (npm), `dist/countUp.js`; NumberFlow 0.6.2 (npm, and https://number-flow.barvian.me)
- Package contents checked for absence: `@carbon/react` 1.122.1, `@shopify/polaris` 13.9.5, `@primer/react` 38.49.0, `@fluentui/react-components` 9.75.3, `@react-spectrum/s2` 1.9.0, `@mui/material` 9.6.0, `@material/web` 2.5.0; AEM Core WCM Components (main, via jsDelivr); npm 404 for `@atlaskit/stat` and `@atlaskit/statistic`; ONS Design System component list
- W3C HTML-AAM 1.0 (Working Draft, 4 Dec 2026) — https://www.w3.org/TR/html-aam-1.0/
- WHATWG HTML, the `dl` element — https://html.spec.whatwg.org/multipage/grouping-content.html
- W3C, *Understanding WCAG 2.2*: 1.4.1, 2.2.2, 2.3.3, 3.1.4, 4.1.3 — https://www.w3.org/WAI/WCAG22/Understanding/
- Government Analysis Function, *Writing about data* (3 Apr 2025) — https://analysisfunction.civilservice.gov.uk/policy-store/writing-about-data
- Committee of Advertising Practice, UK Code of Non-broadcast Advertising, section 3 (rules 3.7, 3.9, 3.10, 3.38) — https://www.asa.org.uk/type/non_broadcast/code_section/03.html
- Linly Lin, *The rules governing the Chinese stock market*, Marketplace (15 Jul 2015) — https://www.marketplace.org/story/2015/07/15/rules-governing-chinese-stock-market
- Node v22.23.5 (ICU 78.3, CLDR 48.0), `Intl.NumberFormat` outputs computed locally
- Blocks-and-tiers run, §C — `_research/_inbound/2026-11-18-blocks-and-tiers/claude.md`
- **Unverified:** UK Statistics Authority, *Standards for statistical reports* (archived page returned 403; search summary only); the Machado, Oliveira and Fernandes (2009) deuteranopia matrix coefficients (entered from memory); Taiwan, Japan and Hong Kong colour conventions (search-result text); Adrian Roselli's description-list support notes (not reachable).

## 15. Agent-consumable schema

```yaml
identity:
  id: stat
  name: Stat
  aliases: [statistic, kpi, metric, big-number, stat-card, key-figure, headline-figure, number-display]
  category: data
  status: stable
description: >
  One figure that matters on its own, with the words that make it mean
  something: a value and its label, and optionally a unit, a change against a
  stated comparison, one line of context and a source. Tier 1 (atomic, content
  model, no behaviour). One Stat with two reading orders, metric (label first)
  and headline (value first, the label completing the sentence), and a
  StatGroup row; no separate KPI or BigNumber component (owner decision
  2026-12-13, §13). Value and label read as one phrase in visual order; a
  change is text with a direction word and a comparison period, never colour
  or an arrow alone; direction and sentiment are separate data, and trend
  colour is off unless the metric's owner supplies sentiment; the value is
  never coloured and never animated; headline figures use the long form;
  values arrive formatted (formatNumber over Intl); change text at 4.5:1; no
  heading on the value; no live region; never arithmetic. Not a chart, not a
  Price, not Progress, not a Badge, not a countdown timer, not a table cell.
anatomy:
  parts:   # all set through props; no slots
    - "value — formatted string; in the same text run as the unit; final value always in the server HTML"
    - "label — required noun phrase; first in metric order, completes the sentence in headline order"
    - "unit — beside the value, same text run"
    - "change — visible signed figure + direction word + comparison ('up 12.4% from last month'); arrow aria-hidden; figure in <bdi>"
    - "context — one short line"
    - "source — footnote marker on the value linking to a source note in the block"
    - "icon — decorative, aria-hidden"
  group: "a row of Stats is ONE dl with a div per Stat (dt label, dd value + change) in metric order; a headline strip is a ul of one-sentence items; a lone Stat is text in a div; the group container is StatGroup"
api:
  inherits: null
  data-model: "value arrives formatted from a shared formatNumber utility over Intl (13's boundary, as Price with formatMoney); change direction, sentiment and comparison are supplied by the metric owner, never inferred"
  props:
    - {name: value, type: string, default: null, required: true, description: "formatted figure (formatNumber over Intl.NumberFormat upstream); long form in headline order ('1.2 million'); compact in dense metric rows only, with the full value reachable as text in the table or report the row summarises"}
    - {name: label, type: string, default: null, required: true, description: "what is counted; noun phrase"}
    - {name: order, type: "enum [metric, headline]", default: metric, required: false, description: "reading order: label-first metric or value-first headline (§13)"}
    - {name: unit, type: string, default: null, required: false, description: "rendered in the value's text run"}
    - {name: change, type: "{text: string, direction: enum [up, down, none], sentiment: enum [positive, negative, neutral], comparison: string}", default: null, required: false, description: "text is the visible signed figure; direction drives arrow + hidden word; sentiment, supplied by the metric owner, drives the change's colour only (default neutral = no colour; never the value's); comparison required when change is set"}
    - {name: context, type: string, default: null, required: false, description: "one short line of context"}
    - {name: source, type: "{marker: string, href: string}", default: null, required: false, description: "footnote marker on the value; the note sits in the block, outside any tile link"}
    - {name: raw, type: string, default: null, required: false, description: "exact decimal for <data value>; machine-readable only"}
    - {name: size, type: "enum [sm, md, lg]", default: md, required: false, description: "maps to the type ramp"}
    - {name: loading, type: boolean, default: false, required: false, description: "skeleton at the value's line height; label stays; change hidden"}
  constraints:
    - "no prop computes, rounds or signs a change"
    - "sentiment never inferred from direction"
    - "change.comparison required when change is set"
states:
  runtime: []   # not focusable; a linked tile's states belong to the link
  data: [ready, loading, unavailable, no-change]
  unavailable: "'Not available' (or '—' with hidden 'No data'); never 0, never an empty dd"
  loading: "skeleton at the value's line height; aria-busy on the refreshing region, not each Stat"
variants:
  size: [sm, md, lg]
  order: [metric, headline]
  tone: "none on the value; change colour optional, off unless sentiment is supplied, through remappable status tokens at 4.5:1"
accessibility:
  wcag-criteria: ["1.1.1", "1.3.1", "1.3.2", "1.4.1", "1.4.3", "1.4.4", "1.4.10", "3.1.4", "4.1.3"]
  aria-attributes: "none on the Stat; arrow and icon aria-hidden; no role=img on the number (the value never animates); no aria-live"
  keyboard-model: "none — not focusable; a linked tile is one link"
  focus-behavior: "none; DOM order = visual order"
  reading-order: "value and label one phrase in visual order (GOV.UK 'single dictation'); value inline-block, label block, a hidden space between"
  semantics: "lone Stat: text in a div; group in metric order: one dl, div per Stat; headline strip: ul; value never a heading; label a heading only when it titles a card holding more"
  change: "visible direction word + amount + comparison by default; compact '+12.4%' only with a hidden direction word; arrow aria-hidden; figure in <bdi>"
  colour: "never the only carrier; red/green collapse under deuteranopia (Ant demo 1.03:1 simulated, indicative); change text >= 4.5:1 via checked status tokens (Chakra fg.success 3.30:1, Mantine green-9 4.37:1 fail)"
  live-updates: "Stat never announces; the region announces one refresh message via the toast live-region pattern"
  abbreviations: "short compact forms are abbreviations (3.1.4 AAA); long form in headline order; compact only in dense metric rows, with the full value reachable as text in the table or report the row summarises"
  reflow: "labels wrap, values never truncate"
content:
  label-pattern: "noun phrase naming what is counted, sentence case; in headline order the label completes the sentence"
  change-pattern: "direction word + amount + comparison: 'Up 12.4% from last month'; percentage POINTS for a change in a rate; minus sign U+2212 or the word, not a hyphen"
  unit-pattern: "always beside the value ('5.2 min', '82 / 100 GB')"
  precision: "headline figures rounded; metric rows at the precision the metric is managed at; beware compact rounding (12,345 -> '12K')"
  source-pattern: "footnote marker on the value; note under the block with source and date; not a tooltip"
  error-pattern: "none of its own"
  empty-pattern: "'Not available'; never 0"
  avoid: "'record', 'highest ever' without the history to prove it"
motion:
  default: "none, always: no count-up, no rolling digits, no entrance animation; value changes in place (owner decision 2026-12-13)"
  rejected: "a gated count-up (once, under 1s, reduced-motion-gated, from a final value in the HTML) — still unreadable while moving, and not every tool holds the gate (Mantine RollingNumber has no reduced-motion query by our reading; NumberFlow respects it by default)"
  trap: "countup.js 2.10.1 prints startVal 0 over the server value on construction; scroll-spy count-up is 2.3.3 interaction-triggered motion with no reduced-motion check"
  reduce-motion: "instant"
i18n:
  formatting: "Intl.NumberFormat: grouping, decimals, digits from the locale; never separator strings (Ant groups every locale by threes)"
  compact: "locale data: en-US 1.2M, en-GB 1.2m, de-DE 1,2 Mio. (and 1500 uncompacted), ja/zh 123万, en-IN 12L, ar-EG ١٫٢ مليون; compactDisplay long for the spoken form"
  signs: "signDisplay exceptZero; percent style; de-DE '+12,4 %' (no-break space before the percent sign)"
  bidi: "change figure in <bdi>; the up/down arrow does not mirror"
  colour-meaning: "mainland China red = up, green = down; sentiment is data and trend colour maps through remappable semantic tokens"
  expansion: "labels and change text wrap below the value"
implementation:
  - "value as string + optional raw for <data value>"
  - "tabular-nums in refreshing metric rows; proportional in large headline figures"
  - "server-render the final value; no client formatting or animation that starts from another number"
  - "change direction, sentiment and comparison come from the metric owner"
  - "StatGroup renders the dl (a ul for a headline strip); a Stat renders div > dt + dd inside it and plain text alone"
  - "Figma: order variant, booleans for change/context/source, sentiment variant default neutral; hidden direction word documented in the description"
composition:
  composes-with: [text, icon]
  hosted-by: [card, section, grid, table]
  sits-beside: [progress, badge, chart]
  alternative-to: [price, progress, table, text]
  supersedes: ["per-template big-number markup", "a change shown as a coloured number or a bare arrow"]
  superseded-by: null
notes:
  inherited: "formatting boundary from 13-internationalization-and-rtl (as Price); status colour tokens from 31-color-systems; live-region refresh pattern from toast; tier placement and the stats-strip and metric-card families from 36 and the blocks-and-tiers run §C"
  contested:
    - "identity: one Stat with metric and headline orders vs separate dashboard Stat/KPI and marketing BigNumber (GOV.UK and Primer Brand ship the big number; Chakra, Mantine, Ant, Tremor the metric) — decided: one Stat with order metric | headline and a StatGroup row; no BigNumber (owner decision, 2026-12-13)"
    - "trend colour (and whether the value itself takes a colour): optional, sentiment as per-metric data defaulting to neutral (Mantine positiveDirection, Tremor isIncreasePositive, Carbon Charts) vs no colour (shadcn) vs green-up/red-down by sign (Chakra, Ant demo, Polaris example, Tremor Blocks) — decided: optional, off unless the metric owner supplies sentiment, through remappable tokens at 4.5:1; the value is never coloured (owner decision, 2026-12-13)"
    - "count-up animation: never vs allowed once, under 1s, reduced-motion-gated, from a final value already in the HTML (Mantine RollingNumber, NumberFlow, Ant's react-countup demo, Primer Brand animate) — decided: never; a Stat never animates its value (owner decision, 2026-12-13)"
    - "abbreviated display: long compact form in headline order, short in dense rows vs short everywhere (Chakra docs, GOV.UK '1M') — decided: long form in headline Stats; compact in dense metric rows with the full value reachable as text in the table or report the row summarises (owner decision, 2026-12-13)"
    - "formatting boundary: values arrive formatted (13, as Price) vs Stat formats (Mantine, Ant with separator strings) — decided: the app formats through a shared formatNumber utility; Stat receives strings (owner decision, 2026-12-13)"
    - "catalogue placement: Data (beside Table, List and Tree; Price is under Commerce per #158) vs a content or marketing heading — decided: Data (owner decision, 2026-12-13)"
    - "markup: lone Stat as text, group as one dl with div wrappers (practice; Tremor Blocks, Cloudscape dl) vs a dl per Stat (Chakra) vs plain divs throughout (Mantine, Ant) vs heading labels (Polaris)"
    - "change wording: fully visible direction word and comparison (practice) vs compact sign with hidden direction word (Mantine) vs sign and colour only (Tremor Blocks, Ant demo)"
  unverified:
    - "how NVDA, JAWS and VoiceOver announce a one-pair dl (list of one? term/definition?) — not tested; Roselli's notes unreachable"
    - "how screen readers pronounce '1.2M', '192.1k', '12L', '+12%' and '-8%' — not tested"
    - "GOV.UK's inline-block/block plus hidden-space technique reads as one dictation in current NVDA and JAWS — their claim, not tested"
    - "Mantine RollingNumber ignores prefers-reduced-motion in 9.9.1 — our reading of styles.css, not tested in a browser"
    - "deuteranopia simulation figures — Machado et al. 2009 matrix entered from memory; indicative only"
    - "Taiwan, Japan (red up) and Hong Kong (green up) market conventions — search-result text only"
    - "UK Statistics Authority guidance on spurious accuracy and 'records' — page unreadable (403)"
    - "advertising-claim rules beyond the UK CAP Code (FTC, EU) — not read (09 §1.49)"
    - "Primer Brand useAnimation and NumberFlow's accessibility model mid-animation — not read"
    - "whether Chakra's Badge text in the trend examples takes fg.success/fg.error exactly — not read"
    - "Material 3, Spectrum 2, Fluent, Atlassian and Cloudscape guidance pages on big numbers or dashboards — not read"
  trap: "colour by sign (Polaris 'Return Rate' critical on a fall; Tremor Blocks 'Bounce rate +1.8%' green); count-up printing 0 over the real value; a dl per Stat; the value as a heading; truncated labels; Ant's three-digit grouping in every locale"
  evolution: "Mantine added Stat (9.9.0, 4 Dec 2026) with a hidden direction word and sentiment apart from direction; Tremor and Carbon Charts already decoupled them; marketing systems (GOV.UK, Primer Brand) treat value plus label as one sentence; product systems still compose metrics rather than ship one"
```

---

*Provenance: single-agent raw scan, `_research/_inbound/2026-12-12-component-stat/claude-scan.md` (12 December 2026; Claude only — no `external-agent.md`, so no second agent has checked any claim here), issue #67. Path B: straight from the raw scan to this brief, no synthesis file. The scan read primary sources only — published npm packages at the versions named (via jsDelivr), docs pages the systems serve as markdown, GOV.UK's template source on its default branch, the W3C and WHATWG documents, the CAP Code and the Analysis Function guidance — each on 2026-12-12; contrast ratios and `Intl` outputs were computed, not read. Nothing was tested in a browser, with a screen reader, in forced colours or in RTL, and the announcement claims are listed in `notes.unverified`. The stats-strip and metric-card families that host Stat come from 36 and the blocks-and-tiers run. Practice positions, argued from the sources rather than read off any one of them: value and label as one phrase in visual order; a lone Stat as text and a group as one `dl`; no heading on the value; a change written as a direction word, an amount and a comparison, with the arrow hidden; direction kept apart from sentiment, which is the metric owner's data; change text at 4.5:1; no live region on a Stat; no arithmetic. The six design calls first held for the owner are decided in §13 (owner decision, 2026-12-13): identity and naming (one Stat with two orders and a `StatGroup`), trend colour (off unless sentiment is supplied), count-up animation (never), abbreviated display (long form in headlines), the formatting boundary (the app formats, through `formatNumber`), and catalogue placement (Data). None is held. Conformant to `components/_schema.md`; it has no `slots`, because no part accepts another catalogue component as a filler, and no `subcomponents`, because every part is set through props rather than shipped as an export. A dual-agent second pass, and a screen-reader test of the one-phrase reading order, the `dl` grouping and compact-notation pronunciation across NVDA, JAWS and VoiceOver, are worth running before a dashboard engagement relies on them.*
