---
okf_version: "0.1"
type: component-brief
title: Button Group
description: The action button group — a set of related action buttons whose order, emphasis and overflow the group governs. A single-agent brief and the catalogue's first to carry the SCALES `slots` and `subcomponents` keys. It holds the line 36 drew (a group with no ordering and no overflow rule is a Stack), splits the action group from the selection group toggle-button and segmented-control already cover, takes ordering away from the author (role slots, the primary on the alignment edge, DOM order equal to visual order), and chooses between stacking and collapsing into a menu by context.
tags: [components, form, composition, slots]
category: Form
status: stable
aliases: [button-set, button-bar, actions, footer-actions]
last-audited: 2026-12-06
timestamp: 2026-12-06
---

# Button Group

> Every system has a button group and almost none agree on what it does. Read the shipped code and the name covers four different things: a spacing wrapper, a layout governor that stacks when the buttons stop fitting, a set of role slots that decides which button is primary, and a toolbar with arrow-key focus. A fifth, the connected group, is not an action group at all. We hold the line 36 drew: a button group is a composed component only because it owns two behaviours no button owns, **ordering and overflow**. A group that does neither is a Stack with a name, and should be a Stack (See 36-composition-tiers-and-sections). This brief takes positions on who owns the order (the group, by role, not the author), which side the primary sits on (the edge the group is aligned to), and what happens when the buttons stop fitting (stack in footers, collapse into a menu in action bars).

---

## 1. Framing

A Button Group is a set of two or more related **action** buttons shown together — a dialog or form footer, a page-header action bar, a card's actions — where the group decides the order the buttons appear in, how their emphasis is distributed, and what happens when they no longer fit. It stands on Button (see button) and adds nothing to any one button; what it adds belongs to the set.

The field ships four components under this one name, and the code shows it more clearly than the docs do:

- **A spacing wrapper.** GOV.UK's `govuk-button-group` is a CSS object that lines up buttons and links and handles their gaps; Atlassian's `ButtonGroup` is `inline-flex` with a 4px gap and a `role="group"`. Neither orders nor overflows anything.
- **A layout governor.** Spectrum's ButtonGroup "handles overflow for a grouping of buttons whose actions are related to each other" by switching to a vertical layout when the row stops fitting. Carbon's `ButtonSet` stacks, and in fluid mode re-sorts its children by kind.
- **A role-slotted set.** Polaris's web component takes buttons only in a `primary-action` slot and a `secondary-actions` slot and refuses a mismatched variant.
- **A toolbar.** Cloudscape's ButtonGroup is a toolbar of icon actions (`role="toolbar"`, roving focus, menu items); Fluent has no ButtonGroup and uses Toolbar; Primer's ButtonGroup becomes one when given `role="toolbar"`.

**The second and third are this component. The first is a Stack. The fourth is a Toolbar** — a different contract, with a different keyboard model (§6), which we name as an alternative rather than fold in.

What a Button Group *isn't* is the **selection group**. A ToggleButtonGroup, and the Segmented Control it becomes when presented as one connected control, owns a *value* — which option is on — and the toggle-button and segmented-control briefs cover it (see toggle-button, segmented-control). The visual tell is the **connected** treatment: buttons joined with collapsed inner radii (Polaris `gap="none"`, Primer's ButtonGroup, Material 3's connected button group). Material says it plainly: "Avoid using a connected button group when none of the buttons can be toggled" (Material 3 Expressive, Compose docs, 2026). Our position follows: **joined buttons signal one control with a shared value, so the action group never uses the connected treatment.** The one exception is a split button (an action plus a menu of related actions), which is its own small component and not a group.

## 2. Anatomy and parts

- **Container** — a flex row, or a column when stacked. It owns the gap, the alignment edge and the overflow measurement.
- **Role slots** — where the buttons go, by role rather than by position (§3, §15 `slots`):
  - **primary** — at most one high-emphasis action ("The main action for this group, displayed with high visual emphasis", Polaris, 2026).
  - **secondary** — one or more supporting actions at lower emphasis.
  - **dismiss** — at most one safe, non-destructive way out (Cancel, Close, Not now). No web system has this slot; Windows does — `ContentDialog` separates `PrimaryButton`, `SecondaryButton` and a required `CloseButton`, and positions each itself (Windows App SDK, 2026). Apple's HIG positions the default button and the Cancel button separately too. We take the slot because the dismiss action has its own placement rules and is the one action that must never collapse into a menu.
- **Overflow trigger** — generated by the group when it collapses: a menu button ("More actions") that holds the secondary actions that no longer fit. Material calls it the overflow indicator, Fluent the `OverflowMenu`; Cloudscape makes the author place it as a `menu-dropdown` item that defaults to an ellipsis icon.
- **Sub-group dividers** — only in the toolbar shape (Cloudscape renders a divider and a `role="group"` around each named sub-group). Not part of the action group.

**What the group does not have** is a header, a description or an error message. Curtis's point that "components with items often have additional elements not in the slot" (*Figma slots for repeating items*, 2026, `_source-text/ext-curtis-slots-repeating-items.txt`) applies to a checkbox group; an action group's only non-slot element is the generated overflow trigger.

## 3. Properties / API

The converged surface, across the systems that ship code:

- **`align`** — `start | end | center`. Spectrum defaults to `start` ("Generally, button groups should be start-aligned to follow content", React Spectrum v3). In our model `align` also decides which side the primary sits on (below), so it is not a cosmetic prop.
- **`orientation`** — `horizontal | vertical`; Spectrum's `vertical` "will prevent any switching behaviors". We add `auto` as the default: horizontal until it does not fit, then whatever `overflow` says.
- **`overflow`** — `stack | collapse | wrap`. No system names this axis; each picks one strategy and ships it. We name it, because the right strategy depends on where the group lives (§5).
- **`fill`** (Carbon's `fluid`) — buttons share the container width. Carbon: "Each button will essentially span 50% of its container with a programmatic 16px gutter between them."
- **`size`** and **`isDisabled`** — cascaded to every button (Spectrum S2 `size`, default `M`; `isDisabled`: "Whether the Buttons in the ButtonGroup are all disabled"). Primer limits a group to medium and small. A group of mixed sizes is a defect, so size is a group prop, not a button prop.
- **accessible name** — `aria-label` / `aria-labelledby` (Polaris `accessibilityLabel`, Atlassian `label` / `titleId`, Cloudscape `ariaLabel`). Optional; §6 says when it earns its place.

**Ordering — the load-bearing divergence.** Two systems take the order away from the author: Polaris by slot, Carbon by sorting children on `kind` (fluid sets only; `ghost`, `danger--ghost`, `tertiary`, everything else, `danger`, `primary`, in that order, reversed when stacked — Carbon `ButtonSet.tsx`, read 2026-12-06). Everyone else renders the order the author wrote. **Our default is that the group owns the order, through role slots**, with `order="as-authored"` as an escape hatch for the rare group whose order is semantic (a sequence: Back, Next). The argument is consistency: across a product, the primary is in the same place in every footer only if no individual author decides where it goes. Slots make the role explicit in the markup. A kind-sort infers role from appearance, which breaks the moment a team restyles a secondary.

**The primary sits on the alignment edge.** This is our rule, and it reconciles conventions that look opposed. Carbon changed its own guidance to it: "a primary button will be left-aligned and positioned to the left of the secondary/tertiary button on full-page designs", while in wizards and dialogs "The primary button will be right-aligned and appear to the right of the secondary/tertiary button" — "This guidance has changed. Previously we advocated maintaining the primary button position to the right of the secondary button when the button group was left-aligned" (Carbon Button usage; the page is stamped 15 Oct 2026, the change dates from July 2020, carbon-website #1306). The stacked case follows the same rule: "the position of the primary button adheres to the alignment guidance above" (Carbon Button usage, https://carbondesignsystem.com/components/button/usage/, checked 2026-12-06). GOV.UK aligns the primary to the left edge of the form. Dialog footers end-align, which puts the primary on the right, matching the dialog brief's existing default (see dialog §9). So:

- `align="end"` (dialog and drawer footers, wizard steps): dismiss, secondary, primary — primary at the trailing edge.
- `align="start"` (the end of a full-page form, a page section): primary, secondary, dismiss — primary at the leading edge, under the content the eye just finished.
- `align="center"`: primary first. Rare; it is the alignment of marketing CTAs, which are seldom groups.

Spectrum's guidelines reportedly state the same idea — "The order of button priority should match the alignment of surrounding text" — but the page returned a 404 on 2026-12-06 and the line is unverified (§15 `notes.unverified`).

## 4. States and variants

The group has **no interactive state of its own**. Hover, focus, pressed, loading and disabled belong to each button (see button §4). What the group carries is **layout state** — `row`, `stacked` or `collapsed` — and a cascaded `disabled`. Carbon holds `isStacked` in component state; Spectrum holds `hasOverflow`; Material holds the overflow menu's open state. Expose the layout state (a `data-layout` attribute) so tests and screenshots can assert it.

**Variants:** `align`, `orientation`, `overflow`, `fill`, and the cascaded `size`. **No `connected` variant** (§1). No tone axis: emphasis lives on the buttons, and the group's job is to keep it legal — at most one primary (Primer: "Never put more than one [primary] in a group of buttons"; Fluent 2: "Only use one primary button in a layout for the most important action").

## 5. Usage guidance

- **Use** when two or more related actions resolve the same context and their relative order and emphasis must be consistent: dialog, drawer and form footers; a page or section header's action bar; card and row actions.
- **Don't use**
  - for a single action → **Button**;
  - for buttons that only need spacing and will never reorder or overflow → **Stack** (36's rule, and GOV.UK's honest floor: a layout class);
  - for a set where one option is on → **ToggleButtonGroup** / **Segmented Control** (see toggle-button, segmented-control);
  - for a dense command surface of icon actions with arrow-key navigation → **Toolbar** (§6);
  - for navigation → **Link** or a nav pattern, even when the links look like buttons (see link).
- **How many.** Carbon: "Button groups should be used when there are either two or three actions that a user needs to consider. Any more than three actions should be grouped meaningfully using menu buttons." Cloudscape's global-actions threshold is higher: "For less than five actions, use individual buttons"; "For more than five actions, use a button dropdown to collapse non-primary actions" (Cloudscape, 10 Feb 2023). **Our default is three visible buttons in a footer and up to five in a header action bar**, with the rest in the overflow menu. The difference is the job: a footer asks for a decision, a header offers a toolbox.
- **Choosing the overflow strategy** — our framework, by context:
  - **Footer of two or three labelled actions → `stack`.** Every action stays visible and full-label at narrow widths. Spectrum, Carbon and GOV.UK all do this.
  - **Header or row action bar → `collapse`.** Secondary actions fold into a "More actions" menu by priority; the primary and the dismiss action never fold. Material's standard group, Fluent's `Overflow` and the Carbon and Cloudscape menu thresholds all point here. Material adds the rule that makes it work: groups "should stay on a single line rather than wrapping to a second line."
  - **`wrap` → only when order across lines still reads.** GOV.UK wraps from tablet up. It is the cheapest strategy and the worst for scanning, because a second line has no clear relation to the first.

## 6. Accessibility

Stands on Button (see button §6). Group-specific:

- **No role by default; `role="group"` when named; never `role="toolbar"` for an action group.** Shipped code splits three ways: no role (Carbon, Spectrum, Primer by default, GOV.UK), always `group` (Atlassian), always `toolbar` (Cloudscape). `role="toolbar"` is a promise of a keyboard model — "Left Arrow: Moves focus to the previous control", "Right Arrow: Moves focus to the next control", one tab stop for the set — and the APG limits it: "Use toolbar as a grouping element only if the group contains 3 or more controls" (WAI-ARIA APG, Toolbar). Primer only sets it with its arrow-key focus zone attached ("Set to `toolbar` to enable arrow key navigation between buttons"). A dialog footer is not a toolbar: Cancel and Save are each their own tab stop, and a screen-reader user expects to Tab to them. `role="group"` plus a name helps when one page holds several groups and the name tells them apart ("Order actions"); unnamed, it is noise, so we only render the role when a name is given.
- **DOM order is visual order.** If the group reorders by role, it must reorder the **DOM**, not the paint. `flex-direction: row-reverse` and `order` move the buttons on screen and leave focus and reading order where they were, which fails 2.4.3 Focus Order and 1.3.2 Meaningful Sequence. Carbon does this correctly (fluid sets only) — it sorts children in state, so the DOM changes — but late (§11). CSS `reading-flow: flex-visual` makes a visual reorder the reading order too ("available from Chrome 137", Chrome for Developers, 1 May 2025); until cross-browser support is confirmed, it is a progressive enhancement, not the mechanism.
- **Order consequence for focus.** In an end-aligned footer, DOM order puts Cancel before the primary, so Tab reaches the safe choice first. GNOME wants this for its own reason: "Always ensure that the cancel button appears first, before the affirmative button" (GNOME HIG, Dialogs). Initial focus is the dialog's decision, not the group's (see dialog §6 — never a destructive button).
- **The overflow trigger** is a menu button with a visible or accessible name ("More actions"), `aria-haspopup="menu"` and `aria-expanded` (see menu). When the group collapses, items move into the menu in the same relative order they had in the row, so the reading order of the actions does not change.
- **Stacking is the group's contribution to 1.4.10 Reflow.** Trigger it on the container's measured width, not a viewport media query: text resize under 1.4.4 makes buttons outgrow their row at any viewport. Spectrum measures with a ResizeObserver for this reason.
- **Disabled actions.** Prefer a focusable inactive button with a reason to a natively disabled one (see button §4); Cloudscape's `disabledReason` makes a disabled item focusable to expose why, and Atlassian says "Never put tooltips on disabled buttons, this is not accessible."
- **WCAG SCs:** 2.4.3, 1.3.2, 1.4.10, 1.4.4, 4.1.2 (the overflow trigger), 2.5.8 (target spacing between adjacent buttons), plus each button's own.

## 7. Content guidelines

The group's content is its buttons' labels, and the Button brief's rules hold (see button §7). Two are the group's own:

- **Labels say what each choice does, as a pair.** In a decision footer the primary echoes the task ("Delete project") and the dismiss action is the plain way out ("Cancel"). Windows: "Use positive commit buttons that are specific responses to the main instruction, instead of generic labels such as OK or Yes/No", and "Use Cancel or Close for negative commit buttons" so users don't have to read every button to find the way out (Windows 7 UX guide, https://learn.microsoft.com/en-us/windows/win32/uxguide/win-dialog-box, checked 2026-12-06). Apple: "Always use 'Cancel' to title a button that cancels the alert's action" (Apple HIG, Alerts, https://developer.apple.com/design/human-interface-guidelines/alerts, checked 2026-12-06).
- **The overflow menu's label names the set, not "More".** "More actions" is the floor; a header bar whose overflow holds export actions can say "Export".

## 8. Motion and transition

The group does not animate its layout changes. A stack-to-row or collapse-to-row change happens when the container resizes, and animating it makes buttons move under a pointer that was about to press one. Material's standard group animates **press** (width and shape changes between neighbours) — a press interaction of the Expressive language, not a layout one, and something we would leave out of a default. Under `prefers-reduced-motion: reduce`, any press interaction becomes an instant state change (See 18-motion-foundations).

## 9. Internationalization

- **Mirror by logical properties, not by reordering.** With `start` / `end` alignment and inline-axis gaps (`gap`, or `margin-inline-*`, never `margin-left`), the group mirrors in RTL without code, and role ordering mirrors with it because DOM order is the reading order in both directions. Fluent: "In right-to-left languages, primary button placement will be on the right." (See 13-internationalization-and-rtl.)
- **Platform order is a choice, made once.** Windows puts the action first: commit buttons right-aligned, "1. OK/[Do it]/Yes 2. [Don't do it]/No 3. Cancel" (Windows 7 UX guide); "The 'do it' action button(s) should appear as the leftmost buttons. The safe, nondestructive action should appear as the rightmost button" (Windows App SDK, 2026). Apple puts it last: "Always place the default button on the trailing side of a row or at the top of a stack. Cancel buttons are typically on the leading side of a row or at the bottom of a stack" (Apple HIG, Alerts). GNOME agrees with Apple. **We don't flip by detected OS on the web.** A product in a browser is its own platform, and changing order per OS means the same product behaves differently for the same user on two machines. NN/g's advice for web apps is to follow the platform most users are on, or else "OK first, Cancel last" (Nielsen, 2008). Ours differs on purpose: the alignment-edge rule (§3) gives the primary-trailing order in dialogs and the primary-leading order on pages. Native apps follow their platform.
- **Text expansion triggers overflow.** German and Finnish labels push a three-button footer past its width long before a narrow viewport does. Test overflow with pseudo-localized strings, not only a narrow window. A `fill` group (equal-width columns) truncates or wraps labels before it stacks, so give fill groups a minimum width per button.

## 10. Naming

`ButtonGroup` is the field default (Polaris, Primer, Spectrum, Atlassian, Cloudscape, Material 3). Carbon ships `ButtonSet` in code and calls it a "button group" in guidance. GOV.UK has `govuk-button-group`. Fluent has no such component. The name collides: Cloudscape's ButtonGroup is a toolbar of icon actions, and Material's covers both the action group and the connected selection group. **The practice default is `ButtonGroup`** for the action group, with `ToggleButtonGroup` for the selection group (see toggle-button) and `Toolbar` for the roving-focus command surface. Aliases to map: `ButtonSet`, `ButtonBar`, `Actions`, `FooterActions`. Not `ActionGroup`: the segmented-control brief already maps Spectrum's ActionGroup as a selection-group alias (see segmented-control §10), and one name should not point at two components.

## 11. Implementation notes

- **Slots over a kind-sort.** Role slots (`primary`, `secondary`, `dismiss`) make the order deterministic and checkable: a lint can fail a second primary, a primary in the secondary slot, or a dismiss action in the overflow menu. Carbon's sort infers role from `kind`, so a team that restyles a secondary as a tertiary moves it. In React the slots can be props (`primary={<Button/>}`) or marked children; in web components, named slots, as Polaris does.
- **Compute order at render, not after paint.** Carbon sorts in a `useEffect`, and its source admits the cost: "useEffect fires after paint so there is a brief flash-of-unsorted-order risk". Derive the order from slots during render; the only thing that needs measuring is the layout state.
- **Carbon reorders only in fluid mode.** The sorted children are rendered inside the fluid wrapper; a non-fluid `ButtonSet` renders `children` as authored. So "ButtonSet re-sorts its children by kind" (36, and the blocks-and-tiers verification pass) holds for `fluid` sets only. It still owns ordering where Carbon uses it, in fluid footers of dialogs and tearsheets. Carbon says fluid buttons are "never left-aligned in a layout or a container" (Carbon, *Button usage*, checked 2026-12-06), and we read that as why the code always sorts the primary to the trailing edge. That is why 36's placement stands.
- **Stacking reverses the order.** In a row the primary is on the alignment edge; stacked, it goes on top (Carbon: "the primary button is always on top"; Apple: "at the top of a stack"). That is a DOM reorder at a width threshold, and it changes tab order along with the visual order. That is correct; a stacked group whose focus order still runs in row order is the bug. Spectrum's guidelines reportedly put the primary at the bottom of a stack; unverified, and we don't follow it.
- **Measure the container, with hysteresis.** Spectrum measures each child's `offsetLeft + offsetWidth` against the group's width under a ResizeObserver on the parent. Measure the row's natural width once, then compare the container to it, or a group that stacks becomes narrower, fits again, unstacks and loops.
- **Collapse with priority, not position.** Fluent's overflow model is the one to copy: per-item `priority` ("A higher priority means the item overflows later"), `pinned` ("the item will never overflow"), and `minimumVisible` (`@fluentui/react-overflow`, 2026). Pin the primary and the dismiss action; give secondaries a priority; overflow from lowest priority up.
- **Hidden measurement copy.** A collapsing group usually measures an off-screen copy of all items. Mark it `aria-hidden` and `inert`, or screen readers and Tab will find every action twice.

## 12. Related and alternative components

- **Composes with:** Button (every item — see button), Menu (the overflow menu — see menu), Link (GOV.UK lets a link sit in the group — "Any links within a button group will automatically align with the buttons"; we allow it in the secondary and dismiss slots, most often for a Cancel that navigates away — see link), Tooltip (icon-only items — see tooltip).
- **Hosted by:** Dialog and Drawer footers (see dialog, drawer), Form (the submit row — see form), Card actions (see card), page and section headers.
- **Alternative to:** Stack (when the set neither orders nor overflows — see stack), ToggleButtonGroup and Segmented Control (when the set holds a value — see toggle-button, segmented-control), Toolbar (a roving-focus command surface; not yet briefed), Menu alone (when every action is secondary).
- **Supersedes:** ad-hoc flex rows of buttons with hand-placed primaries; footers reordered by `row-reverse`.
- **Superseded by:** Stack, when the ordering and overflow rules are switched off — at that point the component has no reason to exist.

(Tier 2 in 36's model; the tier definitions, the Stack rule and the slot clause are in 36-composition-tiers-and-sections, and the slot and subcomponent keys in `components/_schema.md`. See dialog for the footer it most often fills, toggle-button for the selection group boundary, and 03-component-library for the Group / GroupItem pattern this is one instance of.)

## 13. Field POV evolution

1. **From wrapper to governor.** The oldest button groups (GOV.UK's class, Atlassian's) handle spacing only. The newer ones own behaviour: Spectrum's measured stacking, Carbon's `ButtonSet` sort, Material's overflow menu, Polaris's role slots.
2. **Carbon tied primary placement to alignment** and said so on the page, reversing its earlier fixed primary-right stance. Carbon made this change in July 2020 (carbon-website #1306) and still flags it on the page.
3. **Material 3 Expressive split standard from connected groups** and retired segmented buttons in favour of the connected group ("Connected button groups replace segmented buttons"). Material now says in its own docs what the toggle-button and segmented-control briefs assumed: the joined look means selection.
4. **Fluent kept overflow out of the group altogether.** Fluent UI React v9 (9.75.3) ships no ButtonGroup: overflow is a standalone primitive (`@fluentui/react-overflow`, with `Overflow`, `OverflowItem` and `OverflowMenu`), and the command surface is `Toolbar`. Overflow can be a capability any group uses, not a component.
5. **Polaris moved from a gap-and-variant React component to role slots** in its web components. The slots `primary-action` and `secondary-actions` are a role-typed slot contract no other system we read ships for this component.

## 14. Sources cited

Single-agent run; every source below was read on **2026-12-06** unless marked unverified. The raw run, with verbatim quotes, is `_research/_inbound/2026-12-06-component-button-group/claude.md`; three quotes in §7 (the two Windows 7 label rules and Apple's "Always use 'Cancel'") and Carbon's stacked-alignment line in §3 are not in the run and were checked live in review, with the URL cited inline.

- Shopify Polaris, App Home web components, Button group (api_version v2.0) — https://shopify.dev/docs/api/app-home/polaris-web-components/actions/buttongroup
- IBM Carbon, `ButtonSet.tsx` on `main` — https://raw.githubusercontent.com/carbon-design-system/carbon/main/packages/react/src/components/ButtonSet/ButtonSet.tsx
- IBM Carbon, Button usage (last updated 15 Oct 2026) — https://carbondesignsystem.com/components/button/usage/
- Adobe Spectrum, React Spectrum v3 ButtonGroup (added 3.0.0) — https://react-spectrum.adobe.com/react-spectrum/ButtonGroup.html ; Spectrum 2 ButtonGroup — https://react-spectrum.adobe.com/ButtonGroup ; S2 source — https://raw.githubusercontent.com/adobe/react-spectrum/main/packages/%40react-spectrum/s2/src/ButtonGroup.tsx
- Adobe Spectrum design data, button-group (`overflowMode: wrap | collapse`) — https://opensource.adobe.com/spectrum-design-data/components/button-group
- GitHub Primer, ButtonGroup — https://primer.style/product/components/button-group/ ; source — https://raw.githubusercontent.com/primer/react/main/packages/react/src/ButtonGroup/ButtonGroup.tsx ; Button — https://primer.style/product/components/button/
- Atlassian, Button group — https://atlassian.design/components/button/button-group/usage ; `@atlaskit/button` 25.8.6, `dist/es2019/containers/button-group.js` (via unpkg)
- Amazon Cloudscape, Button group — https://cloudscape.design/components/button-group/ (doc page truncated; read from source) ; source — https://raw.githubusercontent.com/cloudscape-design/components/main/src/button-group/interfaces.ts and `internal.tsx` ; Global actions (10 Feb 2023) — https://cloudscape.design/patterns/general/actions/global-actions/
- Google Material 3 Expressive, Compose button groups — https://developer.android.com/develop/ui/compose/components/button-group (m3.material.io renders client-side and could not be read)
- Microsoft Fluent UI React v9 — `@fluentui/react-components` 9.75.3 and `@fluentui/react-overflow` type declarations (via unpkg); Toolbar source — https://raw.githubusercontent.com/microsoft/fluentui/master/packages/react-components/react-toolbar/library/src/components/Toolbar/useToolbar.ts ; Fluent 2 Button usage — https://fluent2.microsoft.design/components/web/react/core/button/usage
- GOV.UK Design System, Button — https://design-system.service.gov.uk/components/button/ ; `_button-group.mixin.scss` on `main` — https://raw.githubusercontent.com/alphagov/govuk-frontend/main/packages/govuk-frontend/src/govuk/objects/_button-group.mixin.scss
- W3C WAI-ARIA Authoring Practices, Toolbar pattern — https://www.w3.org/WAI/ARIA/apg/patterns/toolbar/
- Chrome for Developers, `reading-flow` (1 May 2025) — https://developer.chrome.com/blog/reading-flow
- Microsoft, Windows 7 UX guide, Dialog boxes (updated 24 Jul 2025, not revised for later Windows) — https://learn.microsoft.com/en-us/windows/win32/uxguide/win-dialog-box
- Microsoft, Windows App SDK, Dialog controls (15 Jul 2026) — https://learn.microsoft.com/en-us/windows/apps/design/controls/dialogs-and-flyouts/dialogs
- Apple Human Interface Guidelines, Alerts — https://developer.apple.com/design/human-interface-guidelines/alerts
- GNOME Human Interface Guidelines, Dialogs — https://developer.gnome.org/hig/patterns/feedback/dialogs.html
- Jakob Nielsen, *OK–Cancel or Cancel–OK?* (NN/g, 26 May 2008) — https://www.nngroup.com/articles/ok-cancel-or-cancel-ok/
- Nathan Curtis, Figma slots for repeating items (2026) — `_source-text/ext-curtis-slots-repeating-items.txt` ; *Slots in design systems* — `_source-text/ext-curtis-slots-in-design-systems.txt` ; *Component Examples as Data* (May 2026) — `_source-text/ext-curtis-component-examples-as-data.txt`
- Figma, slots GA changelog (10 Jun 2026) — `_source-text/ext-figma-slots-ga-changelog.txt`
- Blocks-and-tiers verification pass — `_research/_inbound/2026-11-18-blocks-and-tiers/verification-2026-12-06.md`
- **Unverified:** Spectrum's Button group guidelines page (https://spectrum.adobe.com/page/button-group, 404 on 2026-12-06; read only as search-result text); Material Design 2 and 3 dialog action order (search-result text only); the Wear OS ButtonGroup three-button guidance (search-result snippet).

## 15. Agent-consumable schema

```yaml
identity:
  id: button-group
  name: Button Group
  aliases: [button-set, button-bar, actions, footer-actions]
  category: form
  status: stable
description: >
  A set of two or more related ACTION buttons whose order, emphasis and
  overflow the group governs: dialog, drawer and form footers, header action
  bars, card actions. Tier 2 (composed): it owns ORDERING (by role slot; the
  primary sits on the alignment edge; DOM order = visual order) and OVERFLOW
  (stack in footers, collapse into a priority menu in action bars). Not a
  Stack (no ordering, no overflow), not a ToggleButtonGroup / Segmented
  Control (owns a value), not a Toolbar (roving focus). Never connected.
api:
  inherits: null   # stands on button for every item, but the group's own props are layout and order
  props:
    - {name: align, type: "enum [start, end, center]", default: start, required: false, description: "alignment edge; ALSO decides the primary's side — primary sits on the alignment edge (end: dismiss, secondary, primary; start: primary, secondary, dismiss)"}
    - {name: orientation, type: "enum [auto, horizontal, vertical]", default: auto, required: false, description: "auto = horizontal until it does not fit, then per overflow; vertical disables switching"}
    - {name: overflow, type: "enum [stack, collapse, wrap]", default: stack, required: false, description: "stack for footers of 2-3 labelled actions; collapse into a More menu by priority for header/row action bars (primary and dismiss pinned); wrap only when order across lines still reads"}
    - {name: order, type: "enum [by-role, as-authored]", default: by-role, required: false, description: "by-role computes order from slots at render; as-authored is the escape hatch for semantic sequences (Back, Next)"}
    - {name: fill, type: boolean, default: false, required: false, description: "buttons share the container width (Carbon fluid); set a per-button minimum width"}
    - {name: size, type: "enum [small, medium, large]", default: medium, required: false, description: "cascaded to every button; mixed sizes are a defect"}
    - {name: isDisabled, type: boolean, default: false, required: false, description: "cascades to every button"}
    - {name: aria-label / aria-labelledby, type: string, default: null, required: false, description: "optional; when given, the group renders role=group with this name"}
    - {name: overflowLabel, type: string, default: "More actions", required: false, description: "accessible and visible name of the generated overflow trigger; name the set where possible"}
  constraints:
    - "at least 2 items across all slots (a group of one is a Button)"
    - "visible count <= 3 in footers, <= 5 in header action bars; the rest in the overflow menu"
    - "at most one primary; primary and dismiss never collapse"
slots:
  - name: primary
    allowed: [button]
    min: 0
    max: 1
    repeat: false
    default-content: "one primary Button ('Save'); example only"
    note: "at most one primary per group; never collapses into the overflow menu"
  - name: secondary
    allowed: [button, link]
    min: 0
    max: null
    repeat: true
    default-content: "one secondary Button; example only — Curtis: two items, not three, suit an action set"
    note: "link allowed (GOV.UK aligns links with the buttons); collapses into the overflow menu by priority when overflow=collapse"
  - name: dismiss
    allowed: [button, link]
    min: 0
    max: 1
    repeat: false
    default-content: "'Cancel'; example only"
    note: "the safe, non-destructive way out (Windows CloseButton); a link when Cancel navigates away; pinned, never collapses"
subcomponents:
  - name: overflow-trigger
    kind: configuration
    ref: menu
    description: "generated by the group when overflow=collapse: a menu button (aria-haspopup=menu, aria-expanded) holding collapsed secondaries in their row order"
  - name: item
    kind: composable
    ref: button
    description: "each Button placed in a role slot; size and disabled come from the group"
states:
  runtime: []   # the group has no interactive state; each item carries button states
  layout: [row, stacked, collapsed]
  inherits: button   # per item
  group: [disabled (cascades)]
variants:
  size: [small, medium, large]
  align: [start, end, center]
  orientation: [auto, horizontal, vertical]
  overflow: [stack, collapse, wrap]
  fill: [false, true]
  connected: "NOT a variant — joined buttons signal a shared value (toggle-button-group / segmented-control)"
accessibility:
  inherits: button
  wcag-criteria: ["2.4.3", "1.3.2", "1.4.10", "1.4.4", "4.1.2", "2.5.8"]
  aria-attributes: "no role by default; role=group + aria-label when named; never role=toolbar for an action group; overflow trigger aria-haspopup=menu + aria-expanded"
  keyboard-model: "each button its own Tab stop (NOT a toolbar's roving arrows); toolbar role only with 3+ controls AND an arrow-key focus model (APG) — that is the Toolbar component"
  focus-behavior: "DOM order = visual order: reorder the DOM, never CSS order/row-reverse; stacking reorders and changes tab order with the visual order; end-aligned footers put dismiss first in tab order; initial focus is the host's (dialog) decision"
  reflow: "stack/collapse on measured container width (catches 1.4.4 text resize), not a viewport media query"
content:
  label-pattern: "primary echoes the task ('Delete project'); dismiss is plain ('Cancel'); no OK/Yes/No pairs"
  overflow-label: "'More actions' at minimum; name the set ('Export') where it is coherent"
  error-pattern: "none of its own; errors belong to the host (form, dialog)"
  empty-pattern: "none — a group with fewer than two items renders as its single Button or nothing"
motion:
  layout-change: "none — stack/collapse/unstack happens instantly; animating it moves buttons under the pointer"
  press: "Material 3 Expressive neighbour width/shape press interaction is optional and out of the default; reduce-motion -> instant"
i18n:
  rtl: "mirror by logical properties and start/end alignment, never by reordering; role order follows DOM in both directions"
  platform-order: "one web order, no OS sniffing: primary on the alignment edge (dialogs: primary trailing; pages: primary leading); native apps follow their platform (Windows action-first, Apple/GNOME action-last)"
  expansion: "text expansion is the usual overflow trigger; test with pseudo-localization; fill groups need a per-button min width"
implementation:
  - "role slots over a kind-sort: deterministic, lintable (second primary, primary in secondary, dismiss in overflow)"
  - "compute order at render; Carbon sorts in useEffect and flashes unsorted order for a frame"
  - "Carbon ButtonSet re-sorts only when fluid; non-fluid renders children as authored"
  - "stacked: primary on top (Carbon, Apple) — a DOM reorder at a width threshold"
  - "measure the row's natural width once and compare the container to it (hysteresis), or stack/unstack loops"
  - "collapse with priority + pinned + minimumVisible (Fluent react-overflow model); pin primary and dismiss"
  - "hidden measurement copy must be aria-hidden + inert"
  - "Figma: slots carry preferred instances and min/max natively since 10 Jun 2026 but warn rather than block; the slot contract is the source of truth"
composition:
  composes-with: [button, menu, link, tooltip]
  alternative-to: [stack, toggle-button-group, segmented-control, toolbar, menu]
  supersedes: ["ad-hoc flex rows with hand-placed primaries", "footers reordered with row-reverse"]
  superseded-by: ["stack, when ordering and overflow are switched off"]
notes:
  inherited: "button substrate for every item; the tier placement and the Stack rule from 36-composition-tiers-and-sections; the selection group from toggle-button and segmented-control"
  contested:
    - "who owns order: the group by role (practice; Polaris slots, Carbon kind-sort) vs the author (Spectrum, Primer, Atlassian, GOV.UK, Material)"
    - "primary side: alignment edge (practice; Carbon since 2020) vs fixed trailing (Apple, GNOME, Carbon dialogs) vs fixed leading (Windows, Fluent 2, NN/g web default)"
    - "overflow: stack (Spectrum, Carbon, GOV.UK) vs collapse (Material, Fluent, Carbon/Cloudscape menu thresholds) vs wrap — practice: by context"
    - "role: none vs group (Atlassian) vs toolbar (Cloudscape) — practice: none, group when named, toolbar is a different component"
    - "stacked primary position: top (practice; Carbon, Apple) vs bottom (Spectrum, unverified)"
    - "visible-count threshold: 3 (Carbon) vs 5 (Cloudscape) — practice: 3 in footers, 5 in header bars"
  unverified:
    - "Spectrum guidelines 'order of button priority should match the alignment of surrounding text' and 'primary action at the bottom' when stacked — page 404 on 2026-12-06, search-result text only"
    - "Material Design 2/3 dialog action order (dismissive left of confirming; confirming above when stacked) — search-result text only; m3.material.io unreadable"
    - "Wear OS ButtonGroup 'no more than 3 buttons' — search-result snippet"
    - "Polaris web component's rendered order (which side primary-action renders) and its ARIA role — undocumented, source not public"
    - "CSS reading-flow cross-browser status after Chrome 137 — not checked"
    - "Curtis's Subcomponents (2022) for the configuration/composable split — snippets only (as in _schema.md)"
  trap: "CSS order/row-reverse to put the primary on the right: visual order and focus order split (2.4.3, 1.3.2)"
  evolution: "wrapper -> governor; Carbon tied primary side to alignment (2020); Material 3 Expressive split standard from connected and retired segmented buttons; Fluent made overflow a standalone primitive; Polaris moved to role slots"
```

---

*Provenance: single-agent research run, `_research/_inbound/2026-12-06-component-button-group/` (6 December 2026), Path B — straight from the raw run to this brief, no synthesis file. There is no external half; every system claim was read from a primary source the same day (doc pages, shipped type declarations, or component source on the default branch), and the claims that could not be read are listed in `notes.unverified` rather than asserted. Filed under issue #67 from the blocks-and-tiers promotion, which placed Button group in tier 2 with overflow and ordering as its owned behaviour (See 36-composition-tiers-and-sections). Reading Carbon's source refined 36 and its verification pass on one point: `ButtonSet` re-sorts by kind only in fluid mode, and does it after paint. 36's placement stands. The date of Carbon's alignment change was corrected in review: it is 2020 (carbon-website #1306), not the page's 2026 stamp. The brief is the first to carry the SCALES `slots` and `subcomponents` keys from `components/_schema.md`. The practice's own calls, marked as ours in the prose: the group owns order through role slots including a `dismiss` slot no web system ships; the primary sits on the alignment edge; no OS-sniffed order on the web; overflow chosen by context (stack in footers, priority collapse in action bars); no role by default and never `toolbar`; no connected variant. The selection group is deliberately left to toggle-button and segmented-control. A dual-agent second pass is worth running if the alignment-edge rule or the three-versus-five threshold is challenged in an engagement.*
