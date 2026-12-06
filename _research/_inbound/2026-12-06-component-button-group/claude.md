# Button Group — Claude research run (single-agent)

**Run type: single-agent, Claude only.** There is no `external-agent.md` in this folder and none is planned for this pass. Every system claim below was read from a primary source on 2026-12-06 (a documentation page, the shipped package's type declarations, or the component source on the default branch), unless it is marked **UNVERIFIED**. Where a page could not be read (JavaScript-rendered, 404, truncated) that is said, and the claim is either dropped or marked. Quotes are verbatim from the fetched text; page text read through a summarising fetch tool is quoted only where the tool returned it as a quote.

Issue: adamforrester/knowledge-base#67. Tier placement from 36-composition-tiers-and-sections: Button group is a composed (tier 2) component whose owned behaviour is overflow and ordering.

---

## 0. Evidence table

| System | Ships as | Ordering owned by | Overflow | Role / keyboard | Source read |
|---|---|---|---|---|---|
| Polaris (App Home web components) | `s-button-group`, slots `primary-action` / `secondary-actions` | The component, by slot (author cannot put a primary in the secondary slot — it does not render) | Not documented | `accessibilityLabel` only; role not documented | shopify.dev doc page, api_version v2.0 |
| Carbon | `ButtonSet` (code), "button group" (guidance) | The component sorts children by `kind` — **only when `fluid`** | `stacked`, and `fluid` auto-stacks via a CSS custom property + ResizeObserver | No role | `ButtonSet.tsx` on `main`; Button usage page, updated 15 Oct 2026 |
| Spectrum (React Spectrum v3 and S2) | `ButtonGroup` | Author | Switches to vertical when children overflow the width | No role | S2 `ButtonGroup.tsx` on `main`; v3 and S2 doc pages |
| Spectrum design data | `button-group` | — | `overflowMode: wrap | collapse`, default `wrap` | — | opensource.adobe.com/spectrum-design-data |
| Primer | `ButtonGroup` | Author | None | No role by default; `role="toolbar"` opt-in turns on arrow-key focus zone | `ButtonGroup.tsx` + `.module.css` on `main` |
| Atlassian | `ButtonGroup` (subcomponent of Button) | Author | None | Always `role="group"` + `aria-label` from `label` / `aria-labelledby` from `titleId` | `@atlaskit/button` 25.8.6 dist |
| Cloudscape | `ButtonGroup` (icon actions) | Author (data array) | No automatic overflow; an explicit `menu-dropdown` item is the overflow | Always `role="toolbar"` + roving arrow navigation; nested `group` items get `role="group"` | `src/button-group/interfaces.ts` + `internal.tsx` on `main` |
| Material 3 Expressive (Compose) | `ButtonGroup` (standard) + connected pattern | Author | Standard group moves extra items into an overflow menu via `overflowIndicator`; "should stay on a single line rather than wrapping" | n/a (Compose) | developer.android.com Compose button-group page |
| Fluent 2 / Fluent UI React v9 | **No ButtonGroup** — `Toolbar` + `Overflow` primitives | Author, with `priority` / `pinned` per overflow item | Priority overflow into `OverflowMenu` | `Toolbar` is `role="toolbar"` + arrow navigation | `@fluentui/react-components` 9.75.3 and `@fluentui/react-overflow` type declarations; Toolbar source |
| GOV.UK | `govuk-button-group` (CSS object) | Author | Column on mobile, row + wrap from tablet | None | Button page; `_button-group.mixin.scss` on `main` |
| Curtis | `buttonGroup` as an explicit repeating-items group | — | — | — | `_source-text/ext-curtis-slots-repeating-items.txt` |

---

## 1. Framing

The field agrees that a button group is a set of related buttons shown together. It does not agree on what the group *does*. Read the shipped code and four distinct components hide under one name:

1. **A spacing wrapper.** GOV.UK (`govuk-button-group`, a CSS object), Atlassian (`display: inline-flex; gap: 4px` plus `role="group"`). The group owns gap and alignment and nothing else. (Primer's ButtonGroup also orders and overflows nothing, but it is always connected — see type 5.)
2. **A layout governor.** Spectrum ("ButtonGroup handles overflow for a grouping of buttons whose actions are related to each other") switches to vertical when the buttons stop fitting; Carbon `ButtonSet` stacks and, in fluid mode, re-sorts.
3. **A role-slotted action set.** Polaris's web component takes buttons in `primary-action` and `secondary-actions` slots and refuses mismatched variants.
4. **A toolbar.** Cloudscape's ButtonGroup is an icon-action toolbar (`role="toolbar"`, roving focus, menu-dropdown items); Fluent has no ButtonGroup at all and uses Toolbar; Primer turns into one with `role="toolbar"`.

And a fifth that is not an action group at all: the **connected** group (Primer's joined-radius ButtonGroup, Polaris `gap="none"`, M3's connected button group, which "replace[s] segmented buttons"). M3 says outright: "Avoid using a connected button group when none of the buttons can be toggled." That is the selection group the toggle-button and segmented-control briefs already cover.

36's discriminator settles which of these is a composed component: a group with no overflow and no ordering rule is a Stack. Types 2 and 3 are the composed component; type 1 is a Stack with a name; type 4 is a different component (Toolbar).

## 2. Anatomy

- **Container** — a flex row (or column when stacked).
- **Items** — buttons; GOV.UK also admits links ("Any links within a button group will automatically align with the buttons", GOV.UK Button page).
- **Role slots** (Polaris): `primary-action` — "The main action for this group, displayed with high visual emphasis", accepts one button with `variant="primary"` or `"auto"`; `secondary-actions` — "Supporting actions displayed with less emphasis", one or more buttons with `variant="secondary"` or `"auto"`. "A child without a `slot` does not appear."
- **Dismiss / close slot** — not a web system's slot, but Windows ContentDialog models it: `CloseButton` ("Required - Represents the safe, nondestructive action … Appears as the rightmost button"), `PrimaryButton` ("Appears as the leftmost button"), `SecondaryButton` ("Appears as the middle button"). Apple HIG names the Cancel button's position separately from the default button's.
- **Overflow trigger** — M3 `ButtonGroupDefaults.OverflowIndicator(menuState)`; Fluent `OverflowMenu`; Cloudscape `menu-dropdown` item with `iconName` defaulting to `ellipsis`.
- **Dividers / sub-groups** — Cloudscape `group` items render a divider and `role="group"` with `aria-label` from the group's `text`.

Curtis's repeating-items architecture applies: name the slot `items` rather than `children`; default content of about three items, but "There are cases where two (such as actions in an alert) or other counts make more sense"; repeating slots "generally require one or more items: minItems: 1". He lists "button in buttonGroup" as an explicit group and "actions in an alert, toolbar or dialog" as repeating items in a component area (`_source-text/ext-curtis-slots-repeating-items.txt`).

## 3. Properties / API

Converged (present in most systems that ship code):

- `orientation` — Spectrum (`'horizontal' | 'vertical'`, default horizontal; "Setting this to 'vertical' will prevent any switching behaviors"), Carbon `stacked`.
- `align` — Spectrum `'start' | 'end' | 'center'`, default `'start'`; "Generally, button groups should be start-aligned to follow content" (React Spectrum v3 page).
- A group-level disable — Spectrum `isDisabled`: "Whether the Buttons in the ButtonGroup are all disabled."
- A group-level size — Spectrum S2 `size` (default `'M'`); Primer restricts the group to medium and small ("ButtonGroups only support medium (default) and small Button sizes").
- An accessible name — Polaris `accessibilityLabel`, Atlassian `label` / `titleId`, Cloudscape `ariaLabel` ("Use this to provide a unique accessible name for each button group on the page").
- A fill mode — Carbon `fluid` ("button set resize to the size of the container up to a maximum dependent on the number of buttons"). Carbon's usage page: "Each button will essentially span 50% of its container with a programmatic 16px gutter between them", but also notes some fluid and hanging examples "are not available for production use."
- Gap — Polaris `gap: "base" | "none"` ("none: No spacing, creating a connected button group").

Divergent:

- **Who owns the order.** Polaris (by slot) and Carbon (by `kind` sort) take it from the author; everyone else renders authored order.
- **Overflow strategy.** Stack (Spectrum, Carbon, GOV.UK mobile), collapse to menu (M3 standard, Fluent, Cloudscape explicit), wrap (GOV.UK tablet+, Spectrum design-data default `overflowMode: wrap`), none (Primer, Atlassian).
- **Items as children versus data.** Cloudscape takes an `items` array of typed objects (`icon-button`, `icon-toggle-button`, `menu-dropdown`, `file-input`, `icon-copy-to-clipboard`, `group`) and fires `onItemClick` with the id. Everyone else takes child buttons.

## 4. States and variants

The group has no runtime state of its own beyond the cascaded disabled and the layout state (horizontal / stacked / collapsed). Carbon tracks `isStacked` in state; Spectrum tracks `hasOverflow`; M3 tracks the overflow menu's open state. Loading and error belong to the individual buttons (Cloudscape items carry `loading` / `loadingText`, `disabledReason`).

Variants: orientation, alignment, fluid, size cascade. Connected (`gap="none"`) is a variant in Polaris and Primer but a different component in M3.

## 5. Usage — counts and placement guidance (verbatim where possible)

- Carbon: "Button groups should be used when there are either two or three actions that a user needs to consider." "Any more than three actions should be grouped meaningfully using menu buttons." (Carbon Button usage, last updated 15 Oct 2026.)
- Cloudscape global actions (dated 10 Feb 2023): "For less than five actions, use individual buttons." "For more than five actions, use a button dropdown to collapse non-primary actions." Order: "Place buttons in this order: View details, Edit, Delete, Create [resource name]"; "When the primary action isn't a create action, place it last."
- Polaris: "Avoid including too many buttons, which can overwhelm merchants."
- Primer Button: "Never put more than one [primary] in a group of buttons, and rarely use more than one per page."
- Fluent 2 Button usage: "Only use one primary button in a layout for the most important action." "Always give the primary button action prominent placement, either on top of or to the left of other actions." "In right-to-left languages, primary button placement will be on the right."
- Atlassian ButtonGroup usage: "Group buttons logically into sets based on usage and importance." "Select a single button variation and don't mix them." "The main action of a button group can be a primary button."
- M3 Compose: standard group "moves extra items into an overflow menu when space is limited. Button groups should stay on a single line rather than wrapping to a second line." Wear OS `ButtonGroup`: "use no more than 3 buttons" (search-result snippet of the Wear reference; not read directly — **UNVERIFIED**).

## 6. Ordering — the platform conventions (primary sources)

| Source | Rule | Read |
|---|---|---|
| Windows 7 UX guide, Dialog boxes (updated 2025-07-24; carries a note that it "has not been updated for newer versions of Windows") | "Right-align commit buttons in a single row across the bottom of the dialog box". "Present the commit buttons in the following order: 1. OK/[Do it]/Yes 2. [Don't do it]/No 3. Cancel 4. Apply (if present) 5. Help (if present)". "If you have many related commit buttons, consolidate them using split buttons". | learn.microsoft.com/…/uxguide/win-dialog-box |
| Windows App SDK, Dialog controls (ms.date 2026-07-15) | "The 'do it' action button(s) should appear as the leftmost buttons. The safe, nondestructive action should appear as the rightmost button." "In general, the affirmation button should be on the left (the primary button) and the cancel button (the secondary button) should be on the right." | learn.microsoft.com/…/dialogs-and-flyouts/dialogs |
| Apple HIG, Alerts | "In general, place the button people are most likely to choose on the trailing side in a row of buttons or at the top in a stack of buttons. Always place the default button on the trailing side of a row or at the top of a stack. Cancel buttons are typically on the leading side of a row or at the bottom of a stack." | developer.apple.com HIG JSON for `alerts` |
| GNOME HIG, Dialogs | "Always ensure that the cancel button appears first, before the affirmative button." "In left-to-right locales, this is on the left." | developer.gnome.org/hig/patterns/feedback/dialogs.html |
| Carbon Button usage (15 Oct 2026) | "a primary button will be left-aligned and positioned to the left of the secondary/tertiary button on full-page designs." Within wizards and dialogs, "The primary button will be right-aligned and appear to the right of the secondary/tertiary button". "This guidance has changed. Previously we advocated maintaining the primary button position to the right of the secondary button when the button group was left-aligned." Stacked: "the primary button is always on top and the secondary or tertiary button is below." | carbondesignsystem.com/components/button/usage/ |
| GOV.UK Button | Align the primary action button to the left edge of the form; examples put the default button first and a secondary button or Cancel link after. | design-system.service.gov.uk/components/button/ |
| Fluent 2 Button usage | Primary "on top of or to the left of other actions"; on the right in RTL. | fluent2.microsoft.design |
| NN/g (Nielsen, 26 May 2008) | "Following platform conventions is more important than optimizing an individual dialog box." For web apps: use the order most of your users' platform uses; failing that, "OK first, Cancel last." | nngroup.com/articles/ok-cancel-or-cancel-ok/ |
| Material Design 2, Dialogs | Dismissive actions "are placed directly to the left of a confirming action"; stacked, "Confirming actions appear above dismissive actions." | search-result text only — **UNVERIFIED** for M2, and the M3 rule could not be read (m3.material.io renders client-side) |
| Spectrum guidelines, Button group | Reported by a search engine as "The order of button priority should match the alignment of surrounding text", and stacked groups with "the most critical or primary action at the bottom". | spectrum.adobe.com/page/button-group returned **404** on 2026-12-06; **UNVERIFIED** |

**Reading.** Two conventions exist and neither has won. Windows and Fluent put the positive action first (leading); Apple, GNOME and (for dialogs) Carbon put it last (trailing). Carbon's 2026 change is the most useful single data point for the web: it decoupled order from a fixed side and tied it to alignment — primary on the left in left-aligned full-page layouts, on the right in right-aligned dialogs and wizards. That is the same as "the primary sits on the edge the group is aligned to", and it is what the unverifiable Spectrum line also reportedly says. Stacked, the platforms that say anything put the primary on top (Apple, Carbon, M2-reported); Spectrum reportedly puts it at the bottom (unverified).

## 7. Ordering — what the code actually does

**Carbon `ButtonSet` (main, read 2026-12-06):**

```ts
const buttonOrder = (kind) =>
  ({ ghost: 1, 'danger--ghost': 2, tertiary: 3, danger: 5, primary: 6 })[kind] ?? 4;
```

The sort multiplies by `(isStacked ? -1 : 1)`, so the primary renders last in a row and first when stacked — consistent with the usage page. Two findings the verification pass did not record:

1. **The sort only reaches the DOM in fluid mode.** The render returns `{sortedChildren}` inside the fluid inner wrapper and plain `{children}` otherwise. A non-fluid ButtonSet renders authored order. So "ButtonSet re-sorts its children by kind" (verification-2026-12-06, §4, and 36) is true of `fluid` ButtonSets only.
2. **The sort runs after paint.** The source comment: "useEffect fires after paint so there is a brief flash-of-unsorted-order risk". The order is computed in state, so the reordering is real DOM order (good for focus order), but it lands one frame late.

Because Carbon reorders the DOM rather than using CSS `order`, visual order and focus order agree. A CSS-only reorder (`flex-direction: row-reverse`, `order`) would split them: WCAG 2.4.3 Focus Order and 1.3.2 Meaningful Sequence. Chrome's `reading-flow` property ("controls the order that elements in a flex, grid, or block layout are exposed to accessibility tools", values `flex-visual` / `flex-flow` for flex; "available from Chrome 137", developer.chrome.com, 1 May 2025) is the platform's fix in progress. Cross-browser status on 2026-12-06 not checked — **UNVERIFIED**.

**Polaris** enforces role by slot and variant ("Other variants, such as `variant="primary"`, don't render, and the console shows a warning"). The docs do not say on which side the primary renders, and the component's source is not public — **UNVERIFIED**.

**Spectrum S2** measures each child (`child.offsetLeft < 0 || child.offsetLeft + child.offsetWidth > maxX`) under a ResizeObserver on the parent and flips orientation to vertical. It never reorders.

## 8. Overflow — the four strategies

| Strategy | Who | Fits |
|---|---|---|
| **Stack** (switch to column) | Spectrum (measured), Carbon (`stacked`, fluid auto-stack), GOV.UK (column below tablet) | Two or three labelled actions in a footer or form end |
| **Collapse** into a "more" menu | M3 standard (`overflowIndicator`), Fluent (`Overflow` + `OverflowItem` with `priority` — "A higher priority means the item overflows later" — or `pinned` — "the item will never overflow"; `minimumVisible`), Carbon guidance (>3 → menu buttons), Cloudscape guidance (>5 → button dropdown) | Header action bars, card and row actions, toolbars |
| **Wrap** to more lines | GOV.UK tablet+, Spectrum design-data default | Low-stakes groups where order across lines is still readable |
| **None** | Primer, Atlassian | Fixed small groups the author keeps small |

Fluent's priority model is the most complete: per-item priority, pinned items, a minimum visible count, and a divider model. M3 is the only system that states the single-line rule for a collapsing group.

## 9. Accessibility

- **Role.** Three positions in shipped code: none (Carbon, Spectrum, Primer default, GOV.UK); always `group` (Atlassian); always `toolbar` (Cloudscape). Primer's prop doc: "Set to `toolbar` to enable arrow key navigation between buttons."
- **APG Toolbar:** "A toolbar is a container for grouping a set of controls, such as buttons, menubuttons, or checkboxes." "Use toolbar as a grouping element only if the group contains 3 or more controls." Keyboard: Tab / Shift+Tab move into and out of the toolbar; Left / Right Arrow move between controls; Home / End optional.
- **Reading.** `role="toolbar"` is a promise of arrow-key roving focus; Primer and Cloudscape only set it with the focus zone in place. A dialog footer of two or three buttons is not a toolbar — each button is its own tab stop. `role="group"` with a name is useful when there are several groups on a page and the group name helps; an unnamed `role="group"` adds noise.
- **Disabled.** Cloudscape's `disabledReason` makes a disabled item focusable to expose its reason; Atlassian: "Avoid disabled buttons wherever possible. Never put tooltips on disabled buttons, this is not accessible." (Both align with the Button brief's focusable-inactive position.)
- **Overflow trigger** must be a menu button with an accessible name; Cloudscape's `menu-dropdown` `text` is "The name of the menu button shown as a tooltip".
- **Reflow.** Stacking at narrow widths is the group's contribution to WCAG 1.4.10 Reflow; text resizing (1.4.4) is what usually triggers the overflow, not just viewport width — Spectrum's ResizeObserver approach catches both, a media query does not.

## 10. i18n

- Fluent: "In right-to-left languages, primary button placement will be on the right."
- With logical properties (`margin-inline-end`, as Primer's CSS uses) and flex `start` / `end`, the group mirrors without code; order by role mirrors with it because DOM order is the reading order in both directions.
- Text expansion is what drives overflow in practice; a fixed-width group (Carbon fluid 50% columns) truncates or wraps labels before it stacks.

## 11. Naming

`ButtonGroup` (Polaris, Primer, Spectrum, Atlassian, Cloudscape, M3, MUI — MUI not read this run), `ButtonSet` (Carbon code), `govuk-button-group` (GOV.UK), none (Fluent — Toolbar). Cloudscape's ButtonGroup is semantically a toolbar of icon actions, which makes the name collide across systems.

## 12. Evolution

- M3 Expressive (Compose material3 1.4 era; the Japanese post cited by search was written against 1.4.0-alpha15, June 2025) introduced standard and connected button groups; "Connected button groups replace segmented buttons."
- Carbon changed its primary-placement guidance to follow alignment ("This guidance has changed…"), date of change not stated on the page.
- Fluent v9 has no ButtonGroup; overflow is a separate primitive.
- Polaris moved to web components with role slots (the legacy React ButtonGroup page now redirects to shopify.dev/docs/api/polaris).

## 13. Not covered / could not verify

- Base Web: its ButtonGroup is a selection group (`mode`), already recorded in segmented-control; not re-read.
- Shopify Hydrogen: no button-group component found; not pursued.
- MUI ButtonGroup: not read.
- m3.material.io pages (button groups overview, dialogs) render client-side and returned only a heading; Compose docs used instead.
- spectrum.adobe.com/page/button-group: 404.
- Polaris web component's rendered order and role: not documented, source not public.
- Curtis's *Subcomponents* (2022): not read (already unverified in `_schema.md`).

## 14. Sources (all accessed 2026-12-06)

- Polaris App Home, Button group (api_version v2.0) — https://shopify.dev/docs/api/app-home/polaris-web-components/actions/buttongroup
- Primer, ButtonGroup — https://primer.style/product/components/button-group/ ; source https://raw.githubusercontent.com/primer/react/main/packages/react/src/ButtonGroup/ButtonGroup.tsx and `ButtonGroup.module.css`
- Primer, Button — https://primer.style/product/components/button/
- React Spectrum v3 ButtonGroup — https://react-spectrum.adobe.com/react-spectrum/ButtonGroup.html ; S2 — https://react-spectrum.adobe.com/ButtonGroup ; source https://raw.githubusercontent.com/adobe/react-spectrum/main/packages/%40react-spectrum/s2/src/ButtonGroup.tsx
- Spectrum design data, button-group — https://opensource.adobe.com/spectrum-design-data/components/button-group
- Cloudscape, Button group — https://cloudscape.design/components/button-group/ (page truncated); source https://raw.githubusercontent.com/cloudscape-design/components/main/src/button-group/interfaces.ts and `internal.tsx`
- Cloudscape, Global actions (10 Feb 2023) — https://cloudscape.design/patterns/general/actions/global-actions/
- Carbon, ButtonSet source — https://raw.githubusercontent.com/carbon-design-system/carbon/main/packages/react/src/components/ButtonSet/ButtonSet.tsx
- Carbon, Button usage (last updated 15 Oct 2026) — https://carbondesignsystem.com/components/button/usage/
- Atlassian, Button group — https://atlassian.design/components/button/button-group/examples and /usage ; `@atlaskit/button` 25.8.6 `dist/es2019/containers/button-group.js` via unpkg
- Material 3 Expressive, Compose button groups — https://developer.android.com/develop/ui/compose/components/button-group
- Fluent UI React v9 — `@fluentui/react-components` 9.75.3 and `@fluentui/react-overflow` type declarations via unpkg; Toolbar source https://raw.githubusercontent.com/microsoft/fluentui/master/packages/react-components/react-toolbar/library/src/components/Toolbar/useToolbar.ts
- Fluent 2, Button usage — https://fluent2.microsoft.design/components/web/react/core/button/usage
- GOV.UK Design System, Button — https://design-system.service.gov.uk/components/button/ ; source https://raw.githubusercontent.com/alphagov/govuk-frontend/main/packages/govuk-frontend/src/govuk/objects/_button-group.mixin.scss
- W3C WAI-ARIA APG, Toolbar pattern — https://www.w3.org/WAI/ARIA/apg/patterns/toolbar/
- Chrome for Developers, `reading-flow` (1 May 2025) — https://developer.chrome.com/blog/reading-flow
- Microsoft, Windows 7 dialog boxes (updated 2025-07-24) — https://learn.microsoft.com/en-us/windows/win32/uxguide/win-dialog-box
- Microsoft, Windows App SDK dialog controls (2026-07-15) — https://learn.microsoft.com/en-us/windows/apps/design/controls/dialogs-and-flyouts/dialogs
- Apple HIG, Alerts — https://developer.apple.com/design/human-interface-guidelines/alerts (read via the HIG JSON endpoint)
- GNOME HIG, Dialogs — https://developer.gnome.org/hig/patterns/feedback/dialogs.html
- Jakob Nielsen, *OK–Cancel or Cancel–OK?* (NN/g, 26 May 2008) — https://www.nngroup.com/articles/ok-cancel-or-cancel-ok/
- Nathan Curtis, Figma slots for repeating items (2026) — `_source-text/ext-curtis-slots-repeating-items.txt`; *Slots in design systems* — `_source-text/ext-curtis-slots-in-design-systems.txt`
- Blocks-and-tiers verification pass — `_research/_inbound/2026-11-18-blocks-and-tiers/verification-2026-12-06.md`
