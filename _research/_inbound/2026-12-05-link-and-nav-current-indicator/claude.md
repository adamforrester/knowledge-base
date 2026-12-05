# Link, current-page indicators, and links inside and outside navigation: field evidence for #4980 and #4981

Research only. Prepared 2026-12-05 for the owner's decisions on #4980 (the indicator gap), #4981 (neutral or interactive Link) and the "indicator on the container" idea raised in #4982 and #4871. The design calls belong to the owner. Section 6 gives a recommendation and labels it as one.

**How the evidence was gathered.** The docs sites primer.style and carbondesignsystem.com were rate-limited for this session's fetch tool. So the hard numbers below come from each system's **published npm package source**, read as CSS or SCSS. These were downloaded 2026-12-05 to the scratchpad and read only, never executed. The packages were:

- govuk-frontend 6.6.0
- @uswds/uswds 3.14.0
- @carbon/styles 1.121.0
- @primer/react 38.48.0
- @radix-ui/themes 3.3.0
- @shopify/polaris 13.9.5
- @salesforce-ux/design-system 2.264.3
- @material/web 2.5.0
- @fluentui/react-nav 9.4.11 and @fluentui/react-tabs 9.12.7
- @atlaskit/link 5.1.8
- @spectrum-css/link 7.2.0, @spectrum-css/sidenav 7.2.0 and @spectrum-css/tabs 6.2.0

Web-search summaries (accessed 2026-12-05) cover the standards and the research. Shipped CSS is stronger evidence than a docs page for "what the system actually does", but it does not show the system's stated rationale. Anything marked **[unverified]** was not confirmed from source or a primary page.

---

## 1. Summary

The field agrees on three things and splits on three.

**Where the field agrees:**
- **A link in running text is colored and underlined.** Underlined at rest is standard. A few systems rely on 3:1 against body text instead, as G183 allows.
- **The current page is exposed with `aria-current="page"`.** It is never shown by color alone.
- **In navigation, the "you are here" mark almost never sits on the link's text.** It is a bar, a fill or a pill **on the item's container**: a bottom bar on a top-nav or tab item, a left bar or pill and/or a tinted fill on a side-nav item. It sits 8 to 16px from the text, or more, and spans the item's width rather than the word's.

In every system read here, nav items are **a separate component, or a container wrapping a link**, styled neutral. They are not the body-copy Link. The one exception is a single top-nav pattern (GOV.UK's service navigation) that keeps nav labels in link blue.

**Where the field splits:**
1. **Link color.** Most systems default the Link to the brand/interactive color and offer a **neutral tone as a variant**:
   - Primer `muted`
   - Atlassian `subtle`
   - Spectrum `secondary`
   - Polaris `monochrome`
   - GOV.UK `muted` / `text`
   - Radix `color` / `highContrast`

   Nav items are neutral at rest almost everywhere.
2. **Indicator color.** The current-item indicator is usually the brand/accent color: Carbon, GOV.UK, USWDS, Material, Fluent, SLDS and Primer NavList. Some systems deliberately use a non-link accent or a neutral:
   - Primer UnderlineNav uses a coral `underlineNav-borderColor-active`.
   - Spectrum tabs default to a neutral indicator, with an "emphasized" accent option.
   - Carbon's side nav pairs a neutral fill with a blue bar.
3. **Disabled links.** Carbon keeps a disabled link. Most systems and the knowledge base say render plain text instead.

Prism3 today agrees with the field on underline policy, `aria-current` and dropping disabled. It diverges in two ways:
- **It draws the current-page bar on Link itself, at the foot of the text's line box.** That is the root of #4980.
- **One brand lever picks Link's single color** (`linkPalette`), so neutral and interactive links cannot coexist. That is #4981.

---

## 2. Comparison table

"Item" means a nav item. "Bar" means an indicator stroke drawn as a box, pseudo-element or inset shadow. The source for each row is in §3.

| System | Link default color | Link tone / variants | Underline policy | Current indicator: placement and form | Nav item = Link? | Visited | Disabled link |
|---|---|---|---|---|---|---|---|
| **GOV.UK** | link blue | `muted` (secondary text → text on hover), `text` (body color), `inverse`, `no-visited-state` | Underlined at rest; hover thickens to ~3px. Nav uses `no-underline` (underline on hover only) | **Service navigation:** a **5px bottom border on the `<li>`** in link color; padding 15px top, 10px between text box and border; mobile becomes a **5px left border** | Container `<li>` holds a link styled no-underline, no-visited; label in link blue | Yes (purple); turned off in nav | No [no mixin found] |
| **USWDS** | `primary` (`$theme-link-color`) | — | Underlined in body (default `a`) | **Header:** a **4px (0.5 unit) bottom bar in `primary`**, on `.usa-current` and **on hover too**. **Side nav:** a **4px pill-ended left bar** + link color + bold | Separate nav styles: header labels **`base-dark` neutral bold**, primary on hover; side nav `base-dark` | Yes (theme) | No |
| **Carbon** | `$link-primary` (blue) | `inline`; inverse tokens (`link-inverse`); visited opt-in; sizes sm/md/lg | **Standalone:** none at rest, underline on hover, focus and active. **Inline:** always | **Header:** a **3px bar at the item's bottom edge**, full item width (+4px), `$border-interactive` (blue); text goes from `text-secondary` to `text-primary`. **Side nav:** a **3px left bar** + `background-selected` fill + weight 600 | Separate (`header__menu-item`, `side-nav__link`), neutral text | Opt-in (`--visited`) | **Yes** (`--disabled`, `text-disabled`) |
| **Primer** | `fgColor-accent` (blue) | `muted` (gray, blue on hover); `inline` | Hover underline. `inline` underlines when the user turns on the **link-underline preference** (`data-a11y-link-underlines`) | **UnderlineNav:** a **2px bar at the item's bottom, full item width**, offset 8px below a 32px pill item (≈14px from text), on a 1px baseline. Color **coral `underlineNav-borderColor-active`, not link blue**. Label goes semibold with a bold-width reserve; hover is a gray fill. **NavList:** a **4px rounded left bar** (accent) + a selected fill + semibold | Separate components, **neutral `fgColor-default`** | [unverified in source] | No (renders `<button>` for actions) |
| **Radix Themes** | accent color | `color` (any palette), `highContrast`; `underline` = auto, hover, always or none | `auto` = hover, but **always** when high-contrast or inheriting color | **TabNav:** a **2px accent bar at the trigger's bottom, full width**, on a 1px baseline; text from gray-a11 to gray-12; hover is a gray fill | Separate `TabNav.Link`, neutral | — | Cursor only |
| **Polaris** | `text-link` (blue) | **`monochrome`** (inherits current color, underlined), **`removeUnderline`** | **Underlined at rest** by default (`text-decoration-color: border-tertiary`); `removeUnderline` shows it on hover | **Admin side nav:** a **selected fill** (`nav-bg-surface-selected`) + brand icon; the 3px left-bar rule ships **transparent** | Separate `Navigation.Item`, neutral `text` | — | — |
| **Atlassian** | `ds-link` (blue) | **`subtle`** (`text-subtle`, no underline at rest), **`inverse`** (`text-inverse`) | Default **underlined at rest**; subtle on hover | [unverified: side-nav selected treatment not read] | [unverified] | Yes (`link-visited` purple; inverse keeps white) | — |
| **Spectrum** | accent | **`secondary`** (neutral), **`quiet`** (no underline), `staticWhite` / `staticBlack` | **Underlined by default**; quiet on hover only | **Side nav:** a **selected background fill** + color, no bar. **Tabs:** an indicator bar, **neutral by default**, accent when "emphasized" | Separate `SideNav-itemLink` | — | — |
| **Fluent 2** | brand | [Link appearance `subtle`, inline: unverified this session] | [unverified] | **Nav:** a **4×20px brand pill, 16px left of the item**, fades in; label semibold; icon brand-colored; text `NeutralForeground2`. **Tabs:** a 2 or 3px brand bar that **slides between tabs** (animated offset and scale) | Separate `NavItem`, neutral | — | — |
| **Material 3** | n/a: M3 ships no Link [unverified; search found none] | — | — | **Tabs:** primary = a **3px bar with rounded top, under the content's width** (or full width by option); secondary = 2px full width. Primary color; **animates between tabs**. **Nav bar / rail:** a **pill behind the icon** (secondary-container) [from SAP Fiori's M3 derivative] | Separate | — | — |
| **SLDS (Lightning)** | brand blue | [unverified] | `a` has **no underline at rest**, hover underline [base CSS] | **Context bar (app top nav):** a **3px brand bar at the item's TOP**, bounces in on activation. **Vertical nav:** a **4px inset left bar** + tinted fill + bold | Separate | — | — |
| **Apple HIG** | tint color | — | — | **Sidebar:** selection row tinted by the accent color (falls back to label color when unfocused, per forum reports). **Tab bar:** tint on the selected item; HIG suggests monochrome tab bars over colorful content | Separate | — | — |
| **Prism3 today** | `color.text.link.*` from `linkPalette` (follows action color, or one palette) | `style` standalone/inline, `weight`, `size`, `surface` default/inverse. **No tone axis** | Standalone: hover, pressed and focus. Inline: always | **On Link itself:** a 2px `border-width.thick` bar **at the foot of the text's line box**; brand setting Partial (50% of the title, centered) or Full | PageNav.Item **nests Link**; BreadcrumbItem nests Link inline | Code only | No (by design) |

---

## 3. The questions, with evidence

### 3.1 Color: brand/interactive, neutral, or per context?

**Link defaults to the interactive color nearly everywhere.** The defaults:
- Primer `--fgColor-accent`
- Carbon `$link-primary`
- Polaris `--p-color-text-link`
- Atlassian `--ds-link`
- GOV.UK `govuk-functional-colour(link)`
- USWDS `$theme-link-color: "primary"`
- Spectrum: accent

All of these are from package source, accessed 2026-12-05. The research agrees:
- NN/g: "Textual links should be colored and underlined" (https://www.nngroup.com/articles/guidelines-for-visualizing-links, accessed 2026-12-05).
- Baymard: underline, color, and keep it consistent; "blue" as the shortcut because people map it to links (https://baymard.com/blog/formatting-links-for-usability, accessed 2026-12-05).

**A neutral tone is a common opt-in variant, never the only Link:**

| System | Neutral variant | Behavior | Source |
|---|---|---|---|
| Primer | `muted` | `fgColor-muted`, accent on hover | `@primer/react` `Link-*.css` |
| Atlassian | `subtle` | `text-subtle`, no underline at rest | `@atlaskit/link` `index.d.ts`: "A `subtle` appearance will render the link with a lighter color and no underline in resting state." |
| Spectrum | `secondary` | `neutral-content-color-*` | `@spectrum-css/link` |
| Polaris | `monochrome` | "Makes the link color the same as the current text color and adds an underline" | `Link.d.ts` |
| GOV.UK | `govuk-link-style-muted` / `govuk-link-style-text` | Secondary text / body text | `helpers/_links.scss` |
| Radix | `color`, `highContrast` | Any palette, or the 12th step | `link.props.tsx` |

None of them let a brand-wide switch replace the interactive link with the neutral one. Both always exist side by side, chosen per instance. That is the shape of #4981 option A or B, not C.

**Nav items are neutral at rest almost everywhere**, as a separate component:

| System | Rest | Current |
|---|---|---|
| Carbon header | `text-secondary` | `text-primary` |
| Primer UnderlineNav and NavList | `fgColor-default` | — |
| Radix TabNav | `gray-a11` | `gray-12` |
| USWDS header | `base-dark` | — |
| Fluent Nav | `NeutralForeground2` | — |
| Polaris Navigation | `text` | — |

The exception is GOV.UK service navigation, whose labels stay link blue with the bar in link color (`_mixin.scss` lines 72–76, 129–133).

Prism3's Tab already does this: neutral unselected ink, primary ink when selected (`packages/engine/components/tab.ts:103–113`).

**The color of the current indicator** is mostly the brand/interactive color:

| Indicator color | Systems |
|---|---|
| Brand / interactive | Carbon `$border-interactive`; GOV.UK link color; USWDS `primary`; Material `md-sys-color-primary`; Fluent `colorCompoundBrandForeground1`; SLDS `rgb(27,150,255)`; Primer NavList `borderColor-accent-emphasis`; Radix `accent-indicator` |
| Deliberately not the link color | Primer UnderlineNav (coral `underlineNav-borderColor-active`, `#fd8c73` fallback); Spectrum tabs (neutral by default, accent only when emphasized) |
| No bar, a fill | Carbon, Polaris and Spectrum side navs pair or replace the bar with a neutral selected fill |

**Inverse and dark surfaces.** The systems handle them in three ways:
- **A token swap:** Carbon `link-inverse`, Atlassian `inverse` → `text-inverse`, GOV.UK `govuk-link-style-inverse`.
- **A forced static color:** Spectrum `staticWhite` / `staticBlack`.
- **`currentcolor` inheritance:** GOV.UK's inverted service navigation sets `--govuk-text-colour` and draws the active border in `currentcolor` (`_mixin.scss` lines 235–266).

Prism3's `surface: inverse` is the token-swap model (`link.ts:101`, `:58–61`).

**Visited.** Practice is consistent: keep it for content links, turn it off in navigation.
- GOV.UK's nav applies `govuk-link-style-no-visited-state`.
- Carbon makes visited opt-in (`.cds--link--visited`).
- Atlassian ships a purple `link-visited`; the inverse appearance keeps white when visited.
- NN/g wants visited links visibly duller.
- The knowledge base agrees: use visited for content, omit it for app and nav links (`/home/user/knowledge-base/components/link.md:51`).

### 3.2 Underline policy

**Inline links are underlined at rest.** Polaris, Atlassian (default), Spectrum, GOV.UK, Carbon `--inline` and Prism3 `inline` all do this.

**Standalone and nav links show the underline on hover only.** Carbon standalone, Primer, Radix `auto`, Atlassian `subtle`, Spectrum `quiet` and GOV.UK nav (`govuk-link-style-no-underline`: none except on hover and active) all do this.

**Systems meet 1.4.1 without a resting underline in four ways:**
1. **Placement.** The link sits in a list or nav where every item is a link.
   - Baymard: dropping the underline is fine when every list item is a link, "this requires that you at least color the links consistently".
   - Primer: navigational links "don't have to be underlined because the intent is understood".
   - NN/g link-list article (https://www.nngroup.com/articles/link-list-color-on-intranets/, accessed 2026-12-05).
2. **G183: 3:1 luminance contrast between link and surrounding text.** The WCAG 2.0 version also required a cue on hover and focus. The 2.2 version reduces the test to the 3:1 check (https://www.w3.org/WAI/WCAG22/Techniques/general/G183, accessed 2026-12-05). Understanding 1.4.11 says a link color at 3:1 against the non-link text satisfies 1.4.1 (https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast, accessed 2026-12-05).
3. **A user preference.** Primer's `data-a11y-link-underlines` turns underlines on for inline links (Link CSS). Primer's accessibility guidance asks engineers to honor it for inline links without an icon or badge (https://primer.style/accessibility/links/, per search summary).
4. **Polaris** keeps the underline on and softens its color (`text-decoration-color: border-tertiary`) rather than removing it.

**What this means for a neutral Link.** A neutral link in running text will rarely reach 3:1 against neutral body text, so G183 is not available to it. **A neutral Link in body copy must be underlined at rest.** Polaris `monochrome` adds the underline for exactly this reason. Prism3's `linkPalette` lever already warns about this ("pair it with an underlined link role", `packages/engine/levers.ts:97`).

**Underline geometry:**

| System | Thickness | Offset |
|---|---|---|
| GOV.UK | `max(1px, .0625rem)`; hover `max(3px, .1875rem, .12em)` | `0.1578em` (`settings/_links.scss:19,32,48`) |
| Radix | `min(2px, max(1px, .05em))` | `calc(.025em + 2px)` |
| Prism3 | brand lever share (`core.font.underline.thickness`) | brand lever share (`core.font.underline.offset`) (`link.ts:246`, `levers.ts:249`) |

### 3.3 The selected / current indicator

**Where it lives: on the container, nearly always.** Every nav implementation read draws the mark on the item box, not under the glyphs:

| System | Pattern | Indicator | Specs | Source |
|---|---|---|---|---|
| GOV.UK | Service navigation (top) | `border-bottom` on `<li>` | 5px (`govuk-spacing(1)`); padding-bottom `15px − 5px`, so ≈10px gap below the text box; item 60px tall | `service-navigation/_mixin.scss:7,81–126` |
| GOV.UK | Service navigation (mobile) | `border-left` on `<li>` | 5px, with a negative margin so the text stays aligned | same, :114–121 |
| Carbon | UI shell header | `::after` on the full-height item | 3px, `inline-size: calc(100% + 4px)`, `inset-block-end: -2px`; item 48px high, so text sits ≈15px above | `ui-shell/header/_header.scss:294–308` |
| Carbon | Header submenu / side nav | `::after` / `::before` left bar | 3px, + `background-selected` + weight 600 | `_header.scss:315–323`, `side-nav/_side-nav.scss:382–399` |
| USWDS | Header (basic and extended) | `add-bar` bottom `::after` | 4px (0.5 unit), `primary`, **also on hover** | `usa-header/_usa-header.scss:6–12,163–166` |
| USWDS | Side nav | left bar | 4px, pill radius, + link color + bold | `uswds-core/mixins/general/nav-list.scss:51–61` |
| Primer | UnderlineNav | item `::after` | 2px, `inset: auto 0 0`, `margin-bottom: −8px` below a 32px item with 6px padding (≈14px from text); full item width; on a 1px baseline | `UnderlineTabbedInterface-*.css` |
| Primer | NavList | item `::after` | 4px wide, rounded, `height: calc(100% − 8px)`, 8px left of the item | `ActionList-*.css` |
| Radix | TabNav | trigger `::before` | 2px, bottom 0, left and right 0 | `_internal/base-tab-list.css:130–138` |
| Material | Tabs | `.indicator` | 3px rounded top, content width (primary) or 2px full width (secondary) | `tabs/internal/primary-tab-styles.css`, `secondary-tab-styles.css`, `tab.js:65–80` |
| Fluent 2 | Nav | `::after` pill | 4×20px, 16px outside the item, brand | `react-nav/lib/components/sharedNavStyles.styles.js:8–11,88` |
| SLDS | Context bar | `:before` at the **top** | 3px, full item width (−1px each side) | `salesforce-lightning-design-system.css` |
| SLDS | Vertical nav | inset box-shadow | 4px left + tint + bold | same |
| Polaris | Admin nav | selected fill | the bar ships transparent | `build/esm/styles.css` |
| Spectrum | Side nav | selected fill | no bar | `@spectrum-css/sidenav` |

**The gap from the text.** Container indicators sit **8 to 16px below the text box**. Typical values:
- GOV.UK ≈10px
- Primer ≈14px
- Carbon ≈15px
- Material and Radix: the bar sits at the bottom of a 40–48px tab, so the gap is set by the tab height [the exact values per size were not computed]

No system read places a 2px bar at the foot of the text's own line box.

**Thickness.** It runs 2px (Primer, Radix, Material secondary, Prism3) to 3px (Carbon, Material primary, SLDS) to 4–5px (USWDS, GOV.UK, Fluent pill, Primer NavList bar). **A thicker bar is standard where the bar is the only cue at rest.** GOV.UK and USWDS keep the label weight unchanged and use 4–5px bars.

**Length.** **Item width** is the majority: Carbon (+4px), GOV.UK, USWDS, Primer UnderlineNav, Radix, Material secondary, SLDS. **Content width** appears in Material primary tabs. **A short fixed pill** appears in Fluent Nav (20px tall, vertical). Prism3's Partial (50% of the title, centered) has no direct counterpart in the systems read. The nearest are Material primary (content width) and Fluent's short pill.

**Which other cues pair with the bar:**

| Cue | Systems |
|---|---|
| Weight change | Primer semibold, with a width reserve so neighbors don't move; Carbon side nav 600; USWDS side nav bold; Fluent semibold; SLDS bold |
| Text color step | Carbon `text-secondary` → `text-primary`; Radix gray-a11 → gray-12 |
| Fill | Carbon, Primer NavList, Polaris, Spectrum and SLDS side navs |

Under WCAG 1.4.11, a state shown only by a color change needs 3:1 between the two states. A bar, weight or fill gives a non-color cue (https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast, accessed 2026-12-05).

**Animation.** Tab-style indicators **slide** between items:
- Material: `ANIMATE_INDICATOR` from the previous tab's rect (`tab.js:111–134`)
- Fluent tabs: `--fui-Tab__indicator--offset` and `--scale`
- The knowledge base's Tabs brief describes the same slide (`/home/user/knowledge-base/components/tabs.md:86`)

Page-to-page nav **does not slide**, because the page reloads. SLDS bounces in (`navBounceIn 0.15s`) and Fluent Nav fades in (`durationFaster`). [Whether a client-routed top nav should slide is not settled by any source read.]

**`aria-current`.** Carbon styles on `a[aria-current='page']`; Primer styles on `[aria-current]:not([aria-current=false])`. Both use the attribute as the CSS hook. MDN and web.dev recommend `aria-current="page"` over an `.active` class (https://developer.mozilla.org/docs/Web/Accessibility/ARIA/Attributes/aria-current and https://web.dev/articles/website-navigation, accessed 2026-12-05). WCAG G128 says to show the current location "by changing the state of the item" (https://www.w3.org/WAI/WCAG21/Techniques/general/G128, accessed 2026-12-05). A VoiceOver quirk is noted in the knowledge base (`28-web-accessibility-implementation.md:254`).

**Is a nav item built from Link?** **In code: no, in every system read.**
- Separate components: `header__menu-item`, `UnderlineNav.Item`, `TabNav.Link`, `Navigation.Item`, `NavItem`, `SideNav-itemLink`.
- Each still renders an `<a href>` and borrows link semantics.
- They borrow almost none of Link's look: no link color, no underline, no visited.
- GOV.UK is the hybrid: an `<li>` container carries the indicator, and the `<a>` inside reuses the link mixins with no-underline and no-visited.

The knowledge base says the nav item "is a Link" semantically and composes Link (`side-navigation.md:37`).

**The research on why it matters.**
- NN/g calls failing to show the current location "probably the single most common mistake we see on website menus" (https://www.nngroup.com/articles/menu-design/, accessed 2026-12-05).
- Baymard: a large majority of desktop sites don't highlight the current scope. Their figures vary by year: 66% (2020), up to 95–96% in later summaries. The highlight "can be as simple as a change in the font color" but must stand apart (https://baymard.com/blog/highlight-users-navigation-scope, accessed 2026-12-05; the premium guideline detail was not read).

### 3.4 Inside nav and outside nav

| Context | What the field does | Examples |
|---|---|---|
| Body copy | Interactive color, underlined at rest | All |
| Footer and link lists | Often neutral or muted, no resting underline (placement carries the cue), hover underline | Primer `muted`, Atlassian `subtle`, GOV.UK `muted`; Baymard and NN/g allow it |
| Header / top nav | **Separate item component**, neutral text, container bottom bar when current; hover is a color step, a fill, or the bar (USWDS) | Carbon, Primer, Radix, USWDS |
| Side nav | Separate item, neutral; left bar or pill and/or fill + weight when current | Carbon, Primer NavList, Fluent, USWDS, SLDS, Polaris, Spectrum |
| Breadcrumbs | Ancestors in link color, often hover-underline only (Primer: `fgColor-link`, `text-decoration: none`, underline on hover); current crumb neutral `fgColor-default` | Primer `Breadcrumbs-*.css` |
| Pagination | Current page is a **filled chip** (`bgColor-accent-emphasis` + white), others neutral | Primer `Pagination-*.css` |

**One component with variants, or separate components?**
- The **Link primitive** is one component with tone variants: Primer, Atlassian, Spectrum, Polaris, Radix.
- **Navigation** is always separate components that render anchors.

No system read expresses the top-nav current state as a variant of its body-copy Link.

### 3.5 States

The knowledge base lists rest, hover, focus-visible, active (pressed), visited and current (`link.md:49`). In the field:
- **Focus** uses `:focus-visible` everywhere. Carbon and Polaris still style `:focus` too.
- **Pressed / active:** Carbon, Polaris, Atlassian, Spectrum.
- **Visited:** content links only (§3.1).
- **Current:** an attribute-driven style on nav components (§3.3), not on Link, except in Prism3.
- **Disabled:** Carbon ships `cds--link--disabled`. Primer, Atlassian, Polaris and GOV.UK ship no disabled link. The knowledge base says render plain text (`link.md:52`), as Prism3 does (`link.ts:330`).

On focus, WCAG 2.4.7 (AA) requires visible focus. 2.4.11 Focus Not Obscured (Minimum, AA) and 2.4.13 Focus Appearance (AAA) set the bar for a ring [cited from knowledge; the Understanding pages were not re-fetched]. A container indicator must not be confused with the focus ring: Primer draws focus as an inset 2px accent box-shadow, and Carbon's current item adds a 2px focus border.

### 3.6 What the field does that Prism3's model cannot express today

1. **A neutral and an interactive Link in the same brand.** No tone axis; `linkPalette` is brand-wide (`levers.ts:96–97`).
2. **An indicator on the container**, with its own padding and gap. Link draws the bar inside its own line box (`link.ts:186–194`). PageNav.Item has `gap: space.0` and no padding (`page-nav-item.ts:56`).
3. **A gap between label and bar.** There is no token for it: the bar is pinned to the line box's foot (`foot: true`, `component-schema.ts:1406`).
4. **A side-nav current state:** a left bar, pill and/or fill + weight. The only bar Link has is a bottom bar.
5. **A nav item whose rest ink is neutral** while body links stay interactive. PageNav.Item nests Link, so it inherits the link color by construction (`page-nav-item.ts:12–13`).
6. **A weight change on the current item without moving neighbors.** Tab does this with `labelReserve` (`tab.ts:12–14`); Link and PageNav.Item cannot (`page-nav-item.ts:23`: constant weight).
7. **Hover shown as the bar or a fill on a nav item** (USWDS, Primer, Radix). Link hover is color plus underline.
8. **An indicator thicker than 2px**, or in a color other than the link icon role. The bar is `border-width.thick`, filled with `color.icon.link.*` (`link.ts:143,156–159`).
9. **Visited** in Figma (code only) and **an animated or sliding indicator.** Neither is needed for page-to-page nav.

---

## 4. What Prism3 does today

**The Link def:** `/home/user/prism3/packages/engine/components/link.ts`.

- **Axes** (`:6–9`, `:108–117`): `style` (standalone, inline) × `weight` (emphasis, default) × `size` (x-small, small, medium, large) × `surface` (default, inverse) × `selection` (unselected, selected) × state (rest, hover, pressed, focus-visible). That is 192 members, with inline × selected excluded (`:284`).
- **Underline** (`:12–14`, `:74–82`): standalone is plain at rest and underlined at hover, pressed and focus; inline is underlined always. **The current page is never underlined.** Hover on current changes color only (Q507.4, `:55–56`). The underline geometry is a brand share (`:246`).
- **The current-page bar (Q507.1 C)** (`:50–54`, `:142–143`, `:186–194`):
  - A 2px (`border-width.thick`) filled box.
  - `foot: true`, which pins it **out of flow to the bottom edge of the Link's own row**. The row is one text line tall and has no padding (`:165–171`).
  - Filled with `color.icon.link.{default,hover,pressed,focused}` (`:156–159`).
  - Width is the brand's `currentIndicator` lever: Partial = round(0.5 × title width), centered (the default); or Full (`levers.ts:174`, `component-defs-export.ts:102`, `anatomy-figma.ts:2983–2993`). The code note says the bar is "inside the line box (an inset box-shadow or a positioned pseudo-element)" (`:240`).
- **Color lever.** `linkPalette` follows the action palette by default, or one named palette (neutral included), brand-wide (`levers.ts:96–97`). There is a neutral-palette 1.4.1 warning. `linkStateRungs` respaces hover, pressed and visited (`:133–134`). The link roles are derived and floor-clamped to 4.5:1 in `modes.ts:2300–2335` (`LINK_STATES` still reads `default` on main; the `rest` rename is held on #4344).
- **Contrast.** Lowest at rest, 4.94:1 on `background.primary`, measured for the proposal. `notes.unverified` says no gate holds Link's ink beyond the shared link-role contracts (`:61`, `:368`). **There is no gate on link-vs-body-text 3:1 (G183).** The design relies on the underline instead.
- **Dropped states.** No visited in Figma (`:231–234`), no disabled (`:330`).

**Defs that nest Link:**

| Def | How it nests Link | Source |
|---|---|---|
| PageNav.Item | Standalone, default weight; `selection` maps onto Link's (Q7 B, Q2). Container gap `space.0`, no padding. "Contrast is Link's" | `page-nav-item.ts:12–23,56,71–84,200` |
| PageNav | Item gap `space.300` / `space.200` | `page-nav.ts:66–67` |
| BreadcrumbItem | Ancestor = Link **inline** (always underlined; link ink vs `text.primary` under 3:1 in 12 of 20 cells, so color can't separate them); current = plain `color.text.primary` text, not a link | `breadcrumb-item.ts:8–15,88,106–116` |
| Banner | Link inline | `banner.ts:235–241` |

**Tab** draws its indicator on the container: a 2px bar on the list's 1px baseline, in its own role `color.interactive.primary.indicator.*`, deliberately not the text role (#3346). It has neutral unselected ink, a bold reserve, and a neutral hover bar (`tab.ts:9–28`, `:72`, `:99–113`).

**Why the indicator crowds the text (#4980): an estimate, font-dependent.** At medium (16px type, 24px line), the line box carries about 4px of half-leading below the em box. The 2px bar fills the bottom 2px of the line box. So the bar's top edge lands about **2px below the em box**, roughly 5px below the baseline. Descenders (g, p, y) come within 1–2px of it. For comparison, a brand underline at the lever's documented 25% offset sits about 4px below the baseline (`levers.ts:249`): **the bar is barely further from the text than the hover underline it replaces.** Field indicators sit about 8 to 16px from the text box (§3.3).

**Where Prism3 diverges from the field:**
- **(a)** The current mark lives on Link, not on a nav container.
- **(b)** It is attached to the text's line box with no gap token.
- **(c)** Nav items inherit link color by construction, where the field makes them neutral.
- **(d)** There is one brand-wide link color, where the field always pairs a neutral variant with the interactive one.
- **(e)** The Partial (50%) width is unusual.

**Where Prism3 agrees with the field:** underline policy, `aria-current`, no disabled link, visited in code only, the token-swap inverse, Breadcrumbs' underlined ancestors, and Tab's container bar with its own indicator role.

---

## 5. What the knowledge base says, and what it lacks

**What it says:**
- **Link brief** (`/home/user/knowledge-base/components/link.md`):
  - Variants `inline`, `standalone`, `quiet` (muted, no underline, "only where the macro-layout guarantees interactivity": footer lists, breadcrumbs, dense tables) and `inverse` (forced static color) (`:54–60`).
  - It enforces the underline for inline links and **rejects the G183 contrast-only route** ("cramps the palette and collapses in dark mode") (`:75`).
  - `aria-current` values (`:76`), visited for content but omitted in nav (`:51`), no disabled link (`:52`).
  - It lists a "Navigation" variant, a link in a `<nav>` marked `aria-current` (`:60`), but **says nothing about how the current mark looks or where it sits.** Prism3's Q289.2 A declined `quiet` for now (`link.ts:364`).
- **Side Navigation brief:** the nav item "is a Link" with an "active indicator (a left border / background fill / weight)" (`components/side-navigation.md:37`).
- **Tabs brief:** the indicator is "the underline or contained-pill"; the slide motion; routing ≠ tablist (`components/tabs.md:36,58,86,24`).
- **Pagination brief:** current = "reversed contrast or structural underline", ≥3:1 (`components/pagination.md:55`).
- **Breadcrumbs brief:** the current crumb as text with `aria-current`, the contested fork (`components/breadcrumbs.md:58–63`).
- **App shell pattern:** top vs side vs hybrid nav, `aria-current` on the active item (`patterns/app-shell.md:46–61`).
- **31-color-systems:** "a link is an interactive foreground"; interactivity is states on roles (`31-color-systems.md:55–59`).
- **28-web-accessibility-implementation:** the VoiceOver `aria-current` quirk (`:254`).

**What it lacks** (candidate gaps for `09`; it has no entry on any of these, per `09-gaps-and-open-questions.md`):
1. **There is no brief for a horizontal site or header navigation (top nav item).** `side-navigation.md` covers vertical; the Tabs brief promises "the routing `TabNav`/Link … adjacent Navigation brief to come" (`tabs.md:115`). It was never written. PageNav was built without a brief for this reason (`page-nav-item.ts:4–7`).
2. **There is no POV on the current-indicator's form and geometry:** container vs text, gap, thickness, length (item vs content vs short), color (brand vs neutral vs a dedicated indicator role), and hover vs current distinctness.
3. **There is no POV on link tone:** whether neutral is a variant or a brand setting, and how a neutral link meets 1.4.1 in body copy. `quiet` is described but not reconciled with brand color strategy.
4. **There is no POV on "nav item = Link or a separate component"** beyond semantics. The field's answer (separate component, shared anchor semantics) is not recorded.
5. Minor: no sourced figures for Baymard's current-scope finding (the numbers vary by year) or NN/g's menu-design claim. There is no `_source-text/` capture for either.

---

## 6. Implications for the owner's open decisions

### 6.1 #4981: neutral by default, with optional interactive color

| Option | What it is | For | Against |
|---|---|---|---|
| **A** | A tone axis (neutral, the default; interactive); the lever picks the interactive color | Matches the field's shape: both tones ship, chosen per instance (Primer `muted`, Atlassian `subtle`, Spectrum `secondary`, Polaris `monochrome`). Keeps brand control of the interactive color. Lets nav defs pin neutral and Banner / body pin interactive | Doubles the paint keys and adds Figma members. **A default of neutral reverses the field's default** (everyone defaults to interactive). A neutral Link in body copy must stay underlined at rest (G183 is unreachable at neutral-on-neutral), so the neutral tone needs that coupling or a guard. Probably a component-contract bump, and a token one if new neutral link roles are emitted. The neutral roles need their own 4.5:1 contract on every surface, inverse included |
| **B** | Both ship, lever removed, interactive = brand primary | Simplest Studio; no lever-dependent states | Removes a brand control some brands use (the lever exists, with a 1.4.1 warning, because brands asked for it). Interactive = primary is not always right (the reference brand's action palette is near-black; Tab needed its own indicator role for a similar reason, `tab.ts:24–28`). Contract and lever-sweep churn |
| **C** | Keep the lever; neutral only inside nav components | Smallest change; matches the field for nav (nav items are neutral and separate) | Leaves body/UI links unable to mix tones in one brand, which is the owner's stated need. A "neutral variant only in nav" is a per-context fork of Link, which the field doesn't do. It does it by **making the nav item its own component** instead |

**Recommendation (the owner decides):** **A, with interactive as the default.** Two reasons:
- Interactive is the field's default and the safe one for 1.4.1.
- Navigation should get neutral **by being its own item component** (see §6.3), not by flipping Link's default.

If the owner prefers neutral as the default, the neutral tone should force the underline wherever `style=inline`. Polaris' `monochrome` does exactly this, and the KB brief's own rule requires it (`link.md:75`).

Footer and link-list "quiet" use then becomes `tone=neutral, style=standalone`. That lands the brief's `quiet` without a fourth style.

### 6.2 #4980: the indicator gap

Choosing from the existing space scale, with no new spacing token:

| Option | What it does | For | Against |
|---|---|---|---|
| **1** | Keep the bar on Link; add a gap between label and bar (e.g. `space.100` = 8px, or `space.075` = 6px) | A local fix | Link's "box does not move" footprint rule (`link.ts:37–39`, `:53`) breaks: selected members grow taller than unselected, or every standalone member must reserve the gap, which changes every standalone link's height in running layouts |
| **2** | Raise the bar off the foot with a negative offset | Keeps the footprint | The bar then overlaps descenders; it does not solve crowding |
| **3** | Move the bar to the container (see §6.3); the item gets padding-bottom from the scale | The field's geometry (8 to 16px is typical: GOV.UK ≈10px, Primer ≈14px, Carbon ≈15px). `space.100` (8px) or `space.150` (12px) below the label box puts the bar at about 10–14px from the glyphs at medium | Touches PageNav.Item's structure and the Figma build (a Mac job); the bar's role and width lever move with it |

**Recommendation (the owner decides):** fix #4980 by **option 3** rather than tuning Link. If the owner wants a quick interim fix in Link only, reserve a single gap on every *standalone* member (`space.075` or `space.100`) so the footprint holds, and accept that standalone links grow by that amount. **Before/after frames are still owed, per the issue.**

### 6.3 "The indicator on the container"

The field is close to unanimous here. Navigation items are a separate component (or an `<li>` wrapper) that holds the anchor, and the item carries the current mark. That means a bottom bar for horizontal rows, a left bar or pill and/or a fill for vertical lists, at item width, 8 to 16px from the text, usually in the brand/indicator color. Link stays the body-copy primitive.

| Shape | What it is | Trade-off |
|---|---|---|
| **a (recommended)** | PageNav.Item (and a future site-nav item, per the #4871 gap questions) owns the indicator, its padding and its hover. It nests Link at `tone=neutral, style=standalone`, or renders its own anchor text. Link's `selection` axis and bar are retired, or kept only as a deprecated path | Matches Tab's existing model (container bar, own indicator role, bold reserve) and the field. Fixes #4980 by construction. Lets the current item add a weight change with a reserve, as Tab does. **Cost:** Link loses 48 selected members (a removal, so a component-contract major); the `currentIndicator` lever moves to the item; Studio's lever label may change. Figma: the Mac rebuild of PageNav |
| **b** | Keep Link's `selection` for inline-ish uses (e.g. a "current" link in a footer list); add container indicators in nav items | Two current-page treatments to keep coherent |
| **c** | Status quo plus a gap token | Cheapest; least like the field; the footprint problem in §6.2 |

**Points the owner should settle, all design calls:**
1. **Indicator color.** Interactive / brand (the majority) or a dedicated indicator role. Tab already uses `color.interactive.primary.indicator.*`, so reusing it would make Tabs and PageNav read as one family; Primer deliberately differs.
2. **Thickness.** 2px (Tab, Primer, Radix) or 3–4px (Carbon, USWDS, GOV.UK) when the bar is the only resting cue.
3. **Length.** Item width (majority) vs Partial 50% (Prism3's own) vs content width.
4. **Extra cues.** Whether the current item also changes weight (Primer, Carbon side nav) or text color neutral → primary (Carbon, Radix).
5. **Hover.** A color step (Prism3 today), a fill (Primer, Radix), or a preview of the bar (USWDS; Prism3 Tab's neutral hover bar).
6. **Side nav and mobile.** Left bar vs fill for the vertical form (GOV.UK switches the bar to the left on mobile). This matters for the #4871 drawer.

### 6.4 What each direction moves (for the owner's framing; not verified by running gates)

- **Tone axis (A or B):** Link's component surface (new axis), and likely `COMPONENT_CONTRACT_VERSION`. `CONTRACT_VERSION` only if new guaranteed token names are emitted (e.g. neutral link roles); reusing `color.interactive.neutral.text.*`, as Tab does, would avoid it. The lever change touches `levers.ts`, `theme-brand.ts`, Studio's Link palette row and `lint-lever-sweep`. It may want to ride the held #4344 / #1421 major batch.
- **Container indicator (§6.3 a):** removes Link's `selection` coordinates and bar part, moves `levers.currentIndicator` to PageNav.Item (`component-schema.ts:1965`), and bumps `EXECUTOR_REVISION` for the redraw. A published-library Update drops Link's selected members, so that needs a migration note for files using `selection=selected`. That includes the reference brand's Navigation pilot frames, which rely on Link's chevron swap and current state (#4871).

---

## Unverified or not covered

- Primer and Carbon docs pages (rationale text) were rate-limited. Their behavior is from package source only.
- Not read from source:
  - Atlassian's navigation selected state
  - Fluent 2 Link appearances
  - SLDS link underline guidance beyond base CSS
  - Material's lack of a Link component (no result found)
  - Apple HIG selection detail (from a search summary and forum reports)
- Baymard's percentages vary by year (66% to 96%); the premium guideline text was not read.
- WCAG 2.4.11 and 2.4.13 are cited from knowledge, not re-fetched. G183's hover and focus requirement differs between the 2.0 and 2.2 versions.
- The #4980 geometry is an estimate from the 1.5 line height and typical font metrics, not measured in Figma.
- The product and brand sites suggested in the brief were not surveyed: no time remained after the system sources, and none publish specs comparable to package CSS.
