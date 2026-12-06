---
okf_version: "0.1"
type: component-brief
title: Nav Item
description: The row of a navigation — the container that holds an anchor and carries the current-location mark — split out of Link, which had been doing double duty as the body-copy link and the nav row. One Nav item serves header, side, drawer and page navigation in a horizontal and a vertical orientation, with an expandable has-children form in the vertical. A field-truth study of the indicator on the container (placement, gap, thickness, length, colour, paired cues), the neutral-at-rest item, aria-current="page" and the VoiceOver quirk, the tabbed keyboard model, the hit target, the Nav item / Link / Tabs / Menu boundaries, the responsive transform and motion — with the practice's defaults and the owner's indicator values of 2026-12-06 (full-width bar on the Tabs indicator role, 2px with a bold label, a text-colour hover, a left bar plus fill in the vertical form).
tags: [components, navigation]
category: Navigation
status: stable
aliases: [nav-item, navitem, nav-link, navigation-item, tab-nav-link, page-nav-item, header-menu-item, side-nav-link]
last-audited: 2026-12-05
timestamp: 2026-12-06
---

# Nav Item

> Link was doing double duty. It was the body-copy link and it was the row of every navigation, and the second job broke the first: a current-page bar drawn at the foot of the link's own line box sat barely further from the glyphs than the hover underline it replaced (prism3 #4980). The field never asks Link to do this. In every system whose navigation we read, a navigation row is **its own component that renders an anchor** — neutral at rest, borrowing Link's semantics and almost none of its look — and the "you are here" mark lives **on the row's container**, not under the text (`_research/_inbound/2026-12-05-link-and-nav-current-indicator/claude.md` §3.3). So navigation gets its own component, **Nav item**, and Link goes back to being the body-copy and standalone link primitive. We ship **one** Nav item, in a horizontal and a vertical orientation, serving the header, the side nav, the mobile drawer and in-page section navigation. Its whole design turns on three commitments: the indicator sits on the container with a real gap from the label; the item is neutral at rest and the current state is never carried by colour alone; and every row in a drawer — plain link or expandable parent — is built from the same item, so the rows line up by construction.

---

## 1. Framing

A Nav item is **one destination in a navigation**: an `<a href>` filling a row (or a column cell), with an optional leading icon, a label, optional trailing content, and the current-location indicator drawn on the row's box. Its host owns the landmark and the list — the app header (see patterns/app-shell), Side Navigation (see side-navigation), the navigation Drawer (see drawer), and an in-page section nav. The Nav item owns the row: its geometry, its states, its indicator, and in the vertical form its ability to expand and reveal a second level.

What it *isn't*:

- **Not Link.** Link is the body-copy and standalone link primitive — a phrase in running text, a "View all" beside a heading, a footer link list (see link). It carries no current state and no item box. Breadcrumbs keep Link for their ancestors (see breadcrumbs); a crumb trail is a path of links, not a row of destinations with one marked current.
- **Not Tabs.** Tabs swap panels in place under one URL (`role=tablist`, `aria-selected`, roving tabindex — see tabs). A row of Nav items changes the route. The routing "TabNav" the Tabs brief promised is a horizontal group of Nav items, nothing more.
- **Not a Menu item.** `role=menuitem` is for commands (see menu). A header dropdown of destinations, or a drawer's second level, is a disclosure of Nav items, not a menu.
- **Not a Pagination item or a Button.** Pagination's page items are their own (see pagination). An action that lives in a nav column — "Sign out", "New project" — is a Button, styled to sit with the rows if needed; it never takes `aria-current` and never navigates.

**Why the field builds it separately.** The shipped CSS of every system whose navigation was read draws the current mark on a separate nav component, not on the body-copy Link: Carbon's `header__menu-item` and `side-nav__link`, Primer's `UnderlineNav.Item` and NavList item, Radix's `TabNav.Link`, Polaris's `Navigation.Item`, Fluent's `NavItem`, Spectrum's `SideNav-itemLink`, USWDS's header and side-nav styles, SLDS's context bar and vertical nav. Each renders an `<a href>`; none uses link colour at rest, the link underline, or visited. GOV.UK is the hybrid: an `<li>` carries the indicator and the `<a>` inside reuses the link mixins with no underline and no visited state — and keeps its labels in link blue, the one exception to neutral-at-rest in the set (field run §2, §3.3, from package source read 2026-12-05).

**The owner's decisions (2026-12-05 and 2026-12-06).** Recorded on prism3 #4981 and taken here as the practice's position: navigation gets its own component, separate from Link, named Nav item; one Nav item to start, in horizontal and vertical orientations; the navigation component owns the current-page indicator, drawn on the item's container with a real gap from the label (about 10–14px, from the spacing scale); the item is neutral at rest; Breadcrumbs keep Link for their ancestors; Link loses its selected state and gains a tone (interactive by default, neutral per instance), and Link's quiet look is `tone: neutral` with `standalone`; it ships with prism3 #4344. Prism3 is the first worked example.

**The indicator's visual values (2026-12-06).** The owner decided them from the indicator boards (KB #90, the same text on prism3 #4981), taking the recommendation on each: the indicator colour is the role shared with Tabs, so a tab row and a nav row read as one family; the bar runs the full item width, replacing the earlier Partial (50%) default; the current item pairs the bar with a bold label whose bold width is reserved, so the bar is 2px (3px only where a brand drops the bold and the bar is the sole resting cue); hover is a quiet text-colour step with no fill and no bar preview; the vertical form is an inline-start bar plus a subtle fill, with plain and expandable rows sharing a 44px height and a 16px inset. The table in §4 keeps the field's range beside each decided default.

**What stays open.** Nothing in the indicator's design. The exact gap step is the engagement's spacing scale; whether a client-routed horizontal row slides its indicator is allowed, not settled (§8); and when one item should split into horizontal and vertical components is a rule, not yet tested on an engagement.

## 2. Anatomy and parts

Inside the host's `<nav aria-label>` and `<ul>`:

- **Item container** — the `<li>`, and the anchor's box that fills it. This is the geometry the indicator, the hover fill and the focus ring all share. The anchor fills the container edge to edge, so **the hit target is the whole row, not the label**.
- **Anchor** — the `<a href>`, the label embedded directly inside it (Link's accessible-name rule). It carries `aria-current="page"` when it is the current page.
- **Leading icon** — optional. Expected in the vertical form (it persists in a collapsed rail — see side-navigation), uncommon in the horizontal.
- **Label** — short, neutral at rest. When the current state adds weight, the label reserves its bold width so neighbours don't move (§11).
- **Trailing content** — optional: a count Badge (its meaning in the item's accessible name — see badge), an external-link glyph, or, on an expandable parent, the disclosure chevron.
- **Current-location indicator** — drawn on the container, never under the text line. Horizontal: a bar on the **block-end edge** (bottom) of the item box. Vertical: a bar on the **inline-start edge** plus a subtle fill (owner, 2026-12-06, #90; §4).
- **Disclosure (vertical only)** — on a has-children item: a `button[aria-expanded]` and the nested `<ul>` of level-2 Nav items it controls (§3, §6).

**The gap is part of the anatomy, not a styling detail.** The indicator sits **8 to 16px from the label's text box** across the field: GOV.UK's service navigation about 10px (a 5px border, with bottom padding of 15px less the border), Primer's UnderlineNav about 14px (a 2px bar 8px below a 32px pill), Carbon's UI shell header about 15px (a 3px bar at the foot of a 48px item). No system read places a bar at the foot of the text's own line box (field run §3.3). The gap comes from the item's own padding, so it exists at rest as well as when current — the row's footprint never changes with state.

## 3. Properties / API

The practice default is a composable item rendered by its host (the side-navigation model: `NavItem` and `NavGroup` with `asChild`), not a monolithic `items` array.

- **`href`** — required on a link row. A Nav item with no destination is not a Nav item (Link's no-href rule, inherited).
- **`current`** — boolean, normally derived from the route by the host, not set by hand. Sets `aria-current="page"` on the anchor and is the styling hook (§11). A section-scope variant — the item for the section the current page sits *inside* — is covered in §6.
- **`orientation`** — `horizontal` | `vertical`. Set by the host through context (the header and a page nav are horizontal; the side nav and drawer are vertical), not per item. The responsive transform flips it (§5).
- **`icon`**, **`badge` / trailing slot** — optional; the badge's count joins the accessible name.
- **`children` / has-children** — vertical only. Nested Nav items revealed by a disclosure. With **`expanded` / `defaultExpanded` / `onExpandedChange`**. A parent that is itself a page renders the link **and** an adjacent chevron button (side-navigation's Disclosure Navigation Hybrid); a parent that is only a grouping renders the whole row as the disclosure button.
- **`asChild`** — the router polymorphism, inherited from Link: merge the item's styling onto a framework router's Link and emit one real `<a href>` (see link §11).

What it deliberately does **not** have: **no `tone`** (neutral at rest is the component's design, not an option); **no `disabled`** (render the destination absent, or plain text, per Link — a disabled nav row is a destination the user cannot reach, so don't list it); **no `visited`** (navigation turns visited off — GOV.UK applies its no-visited mixin in nav, Carbon makes visited opt-in, and the Link brief already omits it for nav; field run §3.1).

## 4. States and variants

**States:** rest / hover / pressed / focus-visible / current — and current combines with hover, pressed and focus-visible. A has-children parent adds expanded / collapsed. No visited, no disabled (§3).

- **Rest is neutral.** Carbon's header item `text-secondary`, Primer's `fgColor-default`, Radix's `gray-a11`, USWDS's `base-dark`, Fluent's `NeutralForeground2`, Polaris's `text` — nav items are neutral at rest almost everywhere (field run §3.1). GOV.UK keeps link blue; we don't follow it. A row of blue labels reads as a block of body links and spends the interactive colour on what placement already says.
- **Hover must not read as current.** Baymard's testing found current-scope highlights that clashed with other highlights "defeating the very purpose of the highlight" (Baymard Institute, May 2020 — `_source-text/ext-baymard-highlight-current-scope.txt`). Whatever form hover takes, current must still stand apart from it at a glance.
- **Focus-visible is a ring on the item box**, distinct from the indicator. Primer draws focus as an inset 2px accent ring; Carbon's current item adds a 2px focus border (field run §3.5). A focus ring that looks like the current bar is two signals collapsed into one.
- **Current** is the indicator plus at least one paired cue (below). It stays a live link (§6).

### The current-location indicator

The field's range and the practice's default. The visual values were left open for the owner's board when the brief merged and decided on 2026-12-06 (KB #90, prism3 #4981); the range column stays so the next engagement can see what the default was chosen from.

| Property | Field range (source: field run §3.3) | Practice default | Status |
|---|---|---|---|
| **Placement** | On the container in every system read: bottom bar on horizontal items, left bar / pill and/or fill on vertical items. SLDS's context bar puts it at the **top** | On the container. Block-end edge horizontal; inline-start edge vertical | Settled |
| **Gap from label** | 8–16px from the text box (GOV.UK ≈10, Primer ≈14, Carbon ≈15) | A real gap in that range, from the item's own padding, present at rest | Settled (the exact step is the engagement's spacing scale) |
| **Thickness** | 2px (Primer, Radix, Material secondary) – 3px (Carbon, Material primary, SLDS) – 4–5px (USWDS, GOV.UK, Fluent pill, Primer NavList). Thicker where the bar is the only resting cue — GOV.UK and USWDS keep label weight and use 4–5px | **3px** when the bar is the only resting cue; **2px** when paired with a weight change. With the bold label below, 2px is the default unless a brand drops the bold | Decided (owner, 2026-12-06 — KB #90 / prism3 #4981) |
| **Length** | Item width is the majority (Carbon, GOV.UK, USWDS, Primer UnderlineNav, Radix, Material secondary, SLDS); content width in Material primary tabs; a short fixed pill in Fluent Nav (4×20px). Nothing matches a 50%-of-label centred bar | **Full item width** — it reads as the row being current, not the word | Decided (owner, 2026-12-06 — KB #90 / prism3 #4981); replaces the owner's earlier Partial (50%) default (Q10 B on prism3 #3380, recorded on KB #45) |
| **Colour** | Brand/interactive in the majority (Carbon, GOV.UK, USWDS, Material, Fluent, SLDS, Primer NavList, Radix). Deliberately not the link colour: Primer UnderlineNav (coral), Spectrum tabs (neutral unless "emphasized") | The dedicated **indicator role shared with Tabs** (`color.interactive.primary.indicator.*`), so a tab row and a nav row read as one family and the indicator can differ from link ink when a brand's action colour is near-black | Decided (owner, 2026-12-06 — KB #90 / prism3 #4981) |
| **Paired cues** | Weight (Primer semibold with a width reserve; Carbon side nav 600; USWDS, Fluent, SLDS bold); text step (Carbon `text-secondary`→`text-primary`; Radix gray-a11→gray-12); fill (Carbon, Primer NavList, Polaris, Spectrum, SLDS side navs) | The bar's geometry is itself a non-colour cue, so a paired cue is optional by rule. The default pairs the bar with a **bold label**, its bold width reserved at rest so neighbours don't move | Settled (the rule); decided (the cue: owner, 2026-12-06 — KB #90 / prism3 #4981) |
| **Hover form** | A colour step (Carbon), a fill (Primer, Radix), a preview of the bar (USWDS shows the bar on hover too) | A quiet **text colour step**. No fill, no bar preview — hover never borrows the current state's marks | Decided (owner, 2026-12-06 — KB #90 / prism3 #4981) |
| **Vertical form** | Left bar (Carbon side nav, USWDS pill-ended, SLDS inset, Primer NavList rounded 4px); fill only (Polaris, Spectrum); bar + fill (Carbon, Primer NavList, SLDS). GOV.UK switches its 5px bottom border to a 5px **left** border on mobile | An **inline-start bar plus a subtle fill**. Plain and expandable rows share one height (44px) and one inline inset (16px) | Decided (owner, 2026-12-06 — KB #90 / prism3 #4981) |

**Variants:** `orientation` (horizontal / vertical); with icon; with badge; has-children (vertical only). No emphasis or tone axis.

## 5. Usage guidance

- **Use a Nav item** for every row of a navigation that has a current location: header (top) navigation, the side nav, the mobile navigation drawer, and in-page section navigation (a horizontal row of sibling pages under a section heading — the "page nav" case).
- **The current state is not optional.** NN/g calls failing to indicate the current location "probably the single most common mistake we see on website menus" (NN/g, *Menu-Design Checklist*, Jun 2024 — `_source-text/ext-nng-menu-design-current-location.txt`). Baymard's benchmark now finds **96% of sites** don't highlight the user's current scope in the main navigation, up from 95% in 2025 (Baymard Institute, Oct 2026 — `_source-text/ext-baymard-ecommerce-navigation-best-practice.txt`). In 2020 the same guideline stood at 66% (Baymard Institute, May 2020 — `_source-text/ext-baymard-highlight-current-scope.txt`); Baymard doesn't say whether its sample changed in between, so read the rise as a worse current picture, not a measured trend.

**Decision frameworks:**

- **Nav item vs Link.** Does the item sit in a set of destinations where one is the current location? Nav item. Is it a link in running text, a standalone "View all", or a footer list with no current state? Link — neutral tone and standalone style for the footer list (see link §4). Breadcrumb ancestors stay Link.
- **Nav item vs Tabs.** Does selecting it change the URL and load a destination? A row of Nav items, `aria-current`, tabbed keyboard. Does it swap a panel in place? Tabs, `aria-selected`, roving tabindex (see tabs §5). The two look alike by design — they share the indicator colour role (owner, 2026-12-06, KB #90) — and must never share semantics.
- **Nav item vs Menu.** Destinations are Nav items, even in a dropdown; commands are a Menu (see menu). A header item that opens a panel of destinations is a disclosure button revealing Nav items, not `aria-haspopup="menu"`.
- **Nav item vs Button.** A row that acts in place (sign out, open a dialog, create) is a Button; style it to sit with the rows, never give it `aria-current`.

**One item or two.** Most systems split the horizontal and vertical item: Carbon ships `header__menu-item` and `side-nav__link`; Primer ships `UnderlineNav.Item` and the NavList item. GOV.UK's service navigation is **one** item that turns vertical on mobile, its bottom border becoming a left border (field run §2, §3.3). We start with one, because the responsive transform is the common case — the same destinations, the same item model, rendered as a header row on desktop and drawer rows on mobile — and one item makes the two renders agree by construction. **Split when the vertical form's anatomy outgrows what a horizontal row can honour**: when it needs leading icons, badges, expandable children and rail collapse as a matter of course, and the horizontal item would be carrying props that are invalid in its orientation; or when the two forms need different token sets (a fill-led vertical against a bar-led horizontal) that no longer share a scale. The signal is an API where orientation-only props outnumber shared ones. Splitting later is cheap if the item model (label, href, icon, badge, children, current) is shared from the start.

### What a design system should not do

- **Draw the indicator under the text line.** A bar at the foot of the label's line box crowds the descenders and reads as an underline, which in a link family means "hover" (prism3 #4980). Put it on the container.
- **Build the nav item from the body Link.** Nesting Link inherits link colour by construction, ties the current state to the body primitive, and makes Link carry a selected state body copy never needs. Share Link's semantics (the anchor, `asChild`, Enter), not its look.
- **Show current by colour alone.** A colour-only current state needs 3:1 between the two states to satisfy 1.4.11, and still fails users who can't tell the hues apart (1.4.1). The bar, a weight change or a fill gives a non-colour cue (field run §3.3).
- **Let the row grow when it becomes current.** Reserve the indicator's space and the bold width at rest.
- **Deactivate the current item.** It stays a link (§6).
- **Use `role=menu` or roving tabindex for navigation** (§6).
- **Mix Accordion headers and Link rows in a drawer.** They don't line up (§11).

## 6. Accessibility

- **The landmark and list are the host's.** `<nav aria-label>` with a unique name (a page has several navs), then `<ul>`/`<li>` so AT announces "item N of M" (see side-navigation §6, breadcrumbs §6). The Nav item is the `<li>` and its anchor.
- **`aria-current="page"` on the anchor**, never on the `<li>` and never as a class alone. Carbon styles `a[aria-current='page']`; Primer styles `[aria-current]:not([aria-current=false])`; MDN and web.dev recommend the attribute over an `.active` class (field run §3.3). WCAG's technique G128 asks for the current location to be shown "by changing the state of the item".
- **The VoiceOver quirk decides where the attribute goes.** VoiceOver announces "current page" only on links in some configurations and is silent on buttons and list items (see 28-web-accessibility-implementation, §Where APG guidance disagrees with current AT behaviour). So `aria-current` belongs on the `<a>`. A grouping-only parent row is a `<button>` and never carries `aria-current`; if the visual treatment ever has to be inert, include "current" in the accessible name as well (28's workaround).
- **The current item stays a link.** Baymard is explicit that the current-scope item keeps its selected styling and must not be deactivated (Baymard Institute, May 2020). Re-activating the current page is harmless; a dead row in the tab order is not.
- **Section scope.** When the current page sits *inside* a section — a product page under "Women" in the header — the section's Nav item shows the current-scope treatment (Baymard's finding). Only the exact page takes `aria-current="page"`. Our default for the section item is `aria-current="true"` (the generic "current item in a set" value — see link §6). (Unverified, KB #92: whether GOV.UK's service navigation uses the same value for an active-but-not-current item is not confirmed in the field run, so we don't lean on it as a precedent.) In a multi-level side nav the rule from side-navigation stands: the current child is `page`, its ancestor is expanded and visually indicated, not marked `page`.
- **Expandable rows are Disclosure, not `role=menu`.** A has-children parent is a `button[aria-expanded]` with `aria-controls` pointing at the nested list of Nav items (the Accordion mechanics — see accordion; side-navigation §6). `role=menu` makes AT expect Tab to leave and arrows to move, which breaks Tab-through-links; Ant's `role=menu`-for-nav is the documented anti-pattern. A parent that is also a page is a link plus an adjacent chevron button.
- **Keyboard: tabbed, not roving.** Tab moves through the anchors (and disclosure buttons) in order; Enter follows a link; Space or Enter toggles a disclosure. No arrow-key model. This is the opposite of Tabs' roving tablist, and the reason a routing row must not be built from Tabs.
- **Hit target and minimum height.** The anchor fills the item, so the target is the row. WCAG 2.5.8 (AA) sets a 24×24px floor; the practice floor is **44px minimum height** for vertical rows and drawer rows (the 44pt touch target side-navigation inherits from Apple HIG and 2.5.5's AAA size). Horizontal header items run taller in the field — Carbon 48px, GOV.UK 60px (field run §3.3).
- **Contrast.** Label text 4.5:1 at rest and current (1.4.3). The indicator is a graphical object needed to understand state, so it holds **3:1 against the adjacent background** (1.4.11). The focus ring is visible (2.4.7) and not obscured by a sticky header (2.4.11).
- **WCAG SCs:** 1.3.1, 1.4.1, 1.4.3, 1.4.11, 2.4.4, 2.4.7, 2.4.8 (location), 2.4.11, 2.5.8, 4.1.2.

## 7. Content guidelines

Labels are **one to three words, noun-led, matching the destination's page title**, in sentence case (side-navigation §7). **Horizontal items don't wrap**: when the row runs out of room, the host overflows into a "More" disclosure (the Priority+ rule in patterns/app-shell), never a two-line header item. **Vertical items wrap to two lines at most, then the label is rewritten.** Don't write "current" or "you are here" into the visible label — the indicator and `aria-current` carry it. A count badge reads as part of the name ("Inbox, 3 unread").

## 8. Motion and transition

- **Page-to-page navigation doesn't slide.** The page reloads, so there is nothing to slide from; the indicator simply appears on the new page. SLDS bounces its context-bar indicator in (`navBounceIn`, 0.15s) and Fluent's Nav fades its pill in (field run §3.3); a short fade is the most a full-reload nav needs.
- **A client-routed horizontal row may slide its indicator**, the way Tabs do (Material and Fluent tabs animate the indicator between items; see tabs §8). No source read settles whether a routed top nav should — it is allowed, not required, and it uses `transform`, not `left`/`width`, at Tabs' ~150–200ms.
- **Hover** is a short text colour step with no fill (owner, 2026-12-06, #90); **press** is a short colour or fill transition (see link §8). **Expand/collapse** of a has-children row inherits Accordion's height animation (see accordion §8).
- Under `prefers-reduced-motion: reduce`, snap the indicator and the disclosure. (See 18-motion-foundations, 19-motion-implementation-web.)

## 9. Internationalization

Draw the vertical indicator with logical properties (`inset-inline-start`, `border-inline-start`) so it moves to the right edge under `dir="rtl"` with no extra code; the horizontal bar on the block-end edge is unaffected. Leading icons and the disclosure chevron swap sides, and the chevron mirrors. **Text expansion** (+30–50% for de/ru) is why horizontal rows need the overflow rule and why the bold-width reserve must be computed from the localised label, not a fixed width (§11). Labels and the host's `aria-label` localise. (See 13-internationalization-and-rtl.)

## 10. Naming

The field names the row after its host or its shape: Carbon `header__menu-item` / `side-nav__link`, Primer `UnderlineNav.Item` / NavList item, Radix `TabNav.Link`, Polaris `Navigation.Item`, Fluent `NavItem`, Spectrum `SideNav-itemLink` (field run §3.3). **The practice default is `NavItem`** ("Nav item" in prose) — the name Side Navigation already gives its row — for every orientation and host. A horizontal group of Nav items in a labelled nav is what the Tabs brief called `TabNav`; we keep `TabNav` as an alias, not a component. Aliases to map: `NavLink`, `NavigationItem`, `TabNav.Link`, `UnderlineNav.Item`, `PageNav.Item`, `HeaderMenuItem`, `SideNavLink`. Avoid `MenuItem` for a nav row — it says `role=menuitem`.

## 11. Implementation notes

- **Draw the indicator as a pseudo-element on the item box** (`::after` positioned at `inset-block-end: 0` for horizontal, `inset-inline-start: 0` for vertical), full item width or height minus any inset. It must not take layout space, so state changes never move the row.
- **The gap is padding, at rest.** The label-to-indicator gap comes from the item's block-end (or inline-start) padding, present on every row. A gap added only to the current row breaks the "the box does not move" rule; a bar pinned to the line box's foot has no gap at all — prism3's measured case put the bar's top edge about 2px below the em box, roughly 5px under the baseline, at 16/24 type (field run §4, an estimate).
- **Style off the attribute.** `[aria-current="page"]` (and `="true"` for section scope) is the CSS hook — Carbon and Primer both do this — so the visual and the accessible state cannot drift apart.
- **Weight change with a width reserve.** If current adds weight, reserve the bold width at rest so neighbours don't shift — Primer's UnderlineNav does it; prism3's Tab does it with a label reserve. The usual technique is a hidden bold copy of the label (`::after { content: attr(data-label); font-weight: <bold>; visibility: hidden; block-size: 0 }`), which tracks the localised string.
- **The drawer's rows line up by construction.** prism3 #4975 measured what happens when a drawer mixes Accordion headers with Link rows: the header had a 44px floor, a 16px inset and label type; the Link row had a 24px height, no inset and body type. Three mismatches in one column. The fix is structural: **every drawer row — plain link and has-children parent — is a vertical Nav item**, sharing one min height, one inline inset and one label style. The has-children row adds a chevron and a disclosure; level-2 rows are Nav items indented by one inset step. Don't assemble a drawer from Accordion plus Link.
- **Router integration** — `asChild` onto the framework router's Link, one real `<a href>` (see link §11); the host derives `current` from the route (exact match → `page`; ancestor of the route → `true`).
- **Don't hand-roll** the disclosure — reuse Accordion's `button[aria-expanded]` mechanics or native `<details>` where the row layout allows (see accordion).

## 12. Related and alternative components

- **Stands on:** Link's semantics (the `<a href>` contract, Enter, `asChild` — see link), Disclosure/Accordion mechanics for has-children rows (see accordion), Icon (see icon), Badge (see badge).
- **Hosted by:** the app header (see patterns/app-shell), Side Navigation (see side-navigation), the navigation Drawer (see drawer), an in-page section nav.
- **Alternative to:** Link (body copy, standalone, footer lists — see link), Tabs (in-place panels — see tabs), Menu (commands — see menu), Breadcrumbs' crumbs (a path, still Link — see breadcrumbs), Pagination items (see pagination), Button (actions in a nav column).
- **Supersedes:** Link's `navigation` variant and Link's current/selected state; nav rows built by nesting the body Link; the separate page-nav item brief proposed in KB issue #45 (page nav is a horizontal Nav item group).
- **Superseded by:** a split horizontal/vertical item, if the split conditions in §5 are met.

(The routing row the Tabs brief promised and Side Navigation already named — see tabs for the in-place-panel boundary and the shared indicator role, side-navigation for the vertical host and the Disclosure Navigation Hybrid, drawer for the mobile host, link for the anchor contract and the tone axis, breadcrumbs for why crumbs stay Link, patterns/app-shell for the header that places a horizontal row. 03-component-library; 29 for the docs template.)

## 13. Field POV evolution

1. **The nav row became its own component.** Every system whose navigation was read ships a nav item separate from its Link and neutral at rest; GOV.UK's link-blue service navigation is the holdout (field run §3.3, 2026).
2. **The indicator moved to the container and to the attribute.** Bars, pills and fills on the item box, styled off `aria-current` rather than an `.active` class (Carbon, Primer; MDN and web.dev guidance).
3. **The routing tab was split off from Tabs** — Primer's `UnderlineNav` vs `UnderlinePanels` — which is the same separation Nav item makes from the other side (see tabs §13).
4. **Visited left navigation.** Turned off in nav (GOV.UK) or opt-in (Carbon) — kept for content links only.
5. **The current location is still the most common miss** (NN/g, Jun 2024; Baymard, Oct 2026: 96% of sites, against 66% in May 2020).
6. **The practice's own correction (2026-12-05).** Link had carried a current-page bar on its own line box; the crowding it produced (prism3 #4980) and the brand-wide link colour that couldn't mix tones (prism3 #4981) led to the owner's split: Nav item for navigation, Link back to body copy with a tone.

## 14. Sources cited

- Field-evidence run — `_research/_inbound/2026-12-05-link-and-nav-current-indicator/claude.md` (5 Dec 2026). Shipped CSS/SCSS read from published packages, 2026-12-05: govuk-frontend 6.6.0, @uswds/uswds 3.14.0, @carbon/styles 1.121.0, @primer/react 38.48.0, @radix-ui/themes 3.3.0, @shopify/polaris 13.9.5, @salesforce-ux/design-system 2.264.3, @material/web 2.5.0, @fluentui/react-nav 9.4.11 and react-tabs 9.12.7, @spectrum-css/sidenav 7.2.0 and tabs 6.2.0, plus @atlaskit/link 5.1.8 and @spectrum-css/link 7.2.0 for the tone claim in link (Atlassian's navigation was not read). Package source shows behaviour, not stated rationale.
- NN/g, *Menu-Design Checklist: 17 UX Guidelines*, guideline 5 (Jun 2024) — `_source-text/ext-nng-menu-design-current-location.txt`.
- Baymard Institute, *Highlight the User's Current Scope in the Main Navigation (66% of Sites Don't)* (May 2020) — `_source-text/ext-baymard-highlight-current-scope.txt`.
- Baymard Institute (Edward Scott), *Homepage and Category Navigation UX 2026: 10 Pitfalls and Best Practices*, pitfall 4 (published Aug 2024, updated Oct 2026) — `_source-text/ext-baymard-ecommerce-navigation-best-practice.txt`.
- prism3 #4980 (the indicator crowding), #4981 (the owner's decisions, 2026-12-05), #4975 (the Accordion-header vs Link-row measurement), Dec 2026.
- WCAG 2.2 (W3C Recommendation, Oct 2023) — SC 1.3.1, 1.4.1, 1.4.3, 1.4.11, 2.4.4, 2.4.7, 2.4.8, 2.4.11, 2.5.8, 4.1.2; technique G128. MDN and web.dev on `aria-current` (accessed 2026-12-05, via the field run).
- The VoiceOver `aria-current` quirk — 28-web-accessibility-implementation.

## 15. Agent-consumable schema

```yaml
identity:
  id: nav-item
  name: Nav Item
  aliases: [nav-item, navitem, nav-link, navigation-item, tab-nav-link, page-nav-item, header-menu-item, side-nav-link]
  category: navigation
  status: stable
description: >
  One destination in a navigation: a row (or column cell) whose anchor fills
  the item box, neutral at rest, with the current-location indicator drawn on
  the CONTAINER with a real gap (8-16px) from the label. One component, two
  orientations (horizontal: header, page nav; vertical: side nav, drawer, with
  an expandable has-children form). NOT Link (body copy / standalone /
  footer lists; breadcrumb ancestors), NOT Tabs (in-place panels), NOT a Menu
  item (commands), NOT a Button (actions).
anatomy:
  structure: "host nav[aria-label] > ul > li (item container) > a[href] (fills the item; aria-current here) [leading icon + label + trailing badge/chevron] + indicator (pseudo-element on the item box)"
  indicator: "horizontal: block-end edge; vertical: inline-start edge and/or fill; NEVER under the text line"
  gap: "8-16px from the label's text box (GOV.UK ~10, Primer ~14, Carbon ~15), from the item's own padding, present at rest"
  disclosure: "vertical only: button[aria-expanded] + aria-controls -> nested ul of level-2 Nav items"
api:
  inherits: "link (a[href] contract, Enter, asChild router) — semantics only, not the look"
  props:
    - {name: href, type: string, required: true, description: "destination; no href => not a Nav item"}
    - {name: current, type: boolean, default: false, description: "route-derived by the host; sets aria-current=page on the anchor (section scope: aria-current=true)"}
    - {name: orientation, type: enum, values: [horizontal, vertical], description: "set by the host via context; flips in the responsive transform"}
    - {name: icon, type: slot, required: false}
    - {name: badge, type: slot, required: false, description: "count joins the accessible name"}
    - {name: children, type: "NavItem[]", required: false, description: "vertical only; disclosure-revealed level 2"}
    - {name: expanded/defaultExpanded/onExpandedChange, type: "boolean/function", required: false}
    - {name: asChild, type: boolean, default: false, description: "router polymorphism, one real <a href>"}
  absent: "no tone (neutral at rest by design), no disabled (omit the destination), no visited"
states:
  runtime: [rest, hover, pressed, focus-visible, current, current+hover, current+pressed, current+focus-visible]
  has-children: [expanded, collapsed]
  rules:
    rest: "neutral ink (field majority; GOV.UK link blue is the exception we don't follow)"
    hover: "must not read as current (Baymard 2020: make the highlight unique)"
    focus: "ring on the item box, distinct from the indicator"
    current: "indicator + stays a live link; never colour alone"
variants:
  orientation: [horizontal, vertical]
  axes: [with-icon, with-badge, "has-children (vertical only)"]
  indicator:
    placement: "container — SETTLED"
    gap: "8-16px from label, padding at rest — SETTLED (step is the engagement's scale)"
    thickness: "field 2-5px; 3px when sole resting cue, 2px when paired with weight (default 2px with bold label) — DECIDED owner 2026-12-06 (KB #90)"
    length: "field: item width (majority) / content width / short pill; full item width, replaces Partial 50% — DECIDED owner 2026-12-06 (KB #90)"
    colour: "field: brand/interactive majority, Primer coral + Spectrum neutral as deliberate exceptions; indicator role shared with Tabs (color.interactive.primary.indicator.*) — DECIDED owner 2026-12-06 (KB #90)"
    paired-cues: "weight (with width reserve) / text step / fill — rule SETTLED; bar + bold label with bold width reserved — DECIDED owner 2026-12-06 (KB #90)"
    hover-form: "text colour step; no fill, no bar preview — DECIDED owner 2026-12-06 (KB #90)"
    vertical-form: "inline-start bar + subtle fill; plain and expandable rows share 44px height, 16px inset — DECIDED owner 2026-12-06 (KB #90)"
accessibility:
  wcag-criteria: ["1.3.1", "1.4.1", "1.4.3", "1.4.11", "2.4.4", "2.4.7", "2.4.8", "2.4.11", "2.5.8", "4.1.2"]
  aria-attributes: "aria-current=page on the <a> (never the li, never a class alone); aria-current=true for section scope (GOV.UK parallel unverified); aria-expanded + aria-controls on the disclosure button"
  voiceover: "VoiceOver announces 'current page' only on links in some configurations, silent on buttons/li (28) -> attribute on the anchor; a grouping-only parent button never takes aria-current"
  keyboard-model: "TABBED, not roving; Enter follows a link; Space/Enter toggles a disclosure; no arrow keys"
  focus-behavior: "visible ring on the item box, not confusable with the indicator; not obscured by a sticky header (2.4.11)"
  hit-target: "anchor fills the item; 2.5.8 floor 24x24; practice min height 44px for vertical/drawer rows; header items run 48-60px in the field"
  contrast: "label 4.5:1 at rest and current; indicator 3:1 against adjacent background"
  disclosure-not-menu: "has-children = Disclosure (Accordion mechanics), NOT role=menu; link-and-toggle parent = link + adjacent chevron button"
content:
  label-pattern: "1-3 words, noun-led, matches page title, sentence case"
  error-pattern: "n/a"
  empty-pattern: "n/a — a nav with no destinations is not rendered"
  wrap: "horizontal never wraps (host overflows to More / Priority+); vertical wraps to 2 lines max then rewrite"
  current-text: "never write 'current' into the visible label"
motion:
  page-to-page: "no slide (page reloads); at most a short fade-in (Fluent) or bounce (SLDS 0.15s)"
  client-routed: "may slide like Tabs (transform, ~150-200ms); not settled by any source — allowed, not required"
  expand-collapse: "inherits Accordion"
  reduce-motion: "snap indicator and disclosure"
i18n:
  rtl: "vertical indicator via logical properties (inline-start) flips; icons and chevron swap and mirror"
  expansion: "+30-50%; overflow rule for horizontal; bold-width reserve computed from the localised label"
implementation:
  - "indicator = pseudo-element on the item box (block-end / inline-start), takes no layout space"
  - "gap = item padding present at rest; never added only when current; never pinned to the line box foot"
  - "style off [aria-current] (Carbon, Primer), not a class"
  - "weight change reserves bold width (hidden bold copy of the label via attr())"
  - "drawer: every row (plain + has-children) is a vertical Nav item — one min height, one inset, one label style (prism3 #4975: Accordion header 44px/16px/label type vs Link row 24px/0/body type)"
  - "router: asChild onto the framework Link; host derives current (exact -> page, ancestor -> true)"
composition:
  composes-with: [link (semantics), accordion (disclosure), icon, badge]
  alternative-to: [link, tabs, menu, breadcrumbs, pagination, button]
  supersedes: ["Link's navigation variant and current/selected state", "nav rows built by nesting the body Link", "the separate page-nav item brief (KB #45)"]
  superseded-by: ["a split horizontal/vertical item, when orientation-only props outnumber shared ones"]
notes:
  contested:
    - "one item vs a horizontal/vertical split (Carbon, Primer split; GOV.UK one item) — practice: one to start"
    - "whether a client-routed horizontal row slides its indicator"
  trap:
    - "indicator under the text line (crowds descenders, reads as hover underline)"
    - "nav item built from the body Link (inherits link colour, forces a selected state onto Link)"
    - "colour-only current state (1.4.1 / 1.4.11)"
    - "row grows when current (no reserved gap or bold width)"
    - "deactivated current item"
    - "role=menu or roving tabindex for nav"
    - "drawer assembled from Accordion headers + Link rows (misaligned by construction)"
  unverified:
    - "GOV.UK service navigation's aria-current=true for active-but-not-current items (from memory, not the field run)"
    - "the #4980 geometry is an estimate from typical font metrics, not a Figma measurement"
  evolution: "nav row separated from Link everywhere; indicator to the container + attribute hook; routing tab split from Tabs; visited off in nav; current location still the most common miss"
```

---

*Provenance: claude-only research run, `_research/_inbound/2026-12-05-link-and-nav-current-indicator/` (5 December 2026), raised by the prism3 Navigation pilot and filed as KB issues #85 (the indicator and nav-item-vs-Link gap) and #86 (link tone). The run read shipped CSS/SCSS from eleven systems' published packages (Atlassian's link package only, not its navigation) rather than docs pages, which were rate-limited; the hard numbers (gaps, thicknesses, lengths, colours) are package-source readings, and stated rationale is absent where docs weren't read. The owner's decisions of 2026-12-05 and 2026-12-06 on prism3 #4981 are taken as the practice's position: a separate navigation component named Nav item, one item with horizontal and vertical orientations, the nav component owning the current-page indicator on its container with a real gap from the label, the item neutral at rest, Breadcrumbs keeping Link, Link losing its selected state and gaining a tone (quiet = neutral + standalone), shipping with prism3 #4344. The full-width Length default replaces the owner's earlier Partial (50%) default (KB #45). prism3 #4975 supplied the drawer-row measurement. The NN/g and Baymard claims are captured in `_source-text/` (accessed 2026-12-05); Baymard's current figure, 96% (Oct 2026), was captured on 2026-12-06 (KB #91), with the 2020 figure of 66% kept as history. The specific visual values — colour, thickness, length, paired cue, hover form, vertical form — were recorded as ranges and leans when the brief merged and decided by the owner on 2026-12-06 from the indicator boards (KB #90, prism3 #4981). The brief supersedes the page-nav item brief proposed in KB #45. Conformant to `components/_schema.md`. Fulfils the routing-nav promise in tabs §12.*
