# Dark dialog surface: field scan

**Single-agent scan, Claude only, run 2026-12-22. RAW: not reviewed, not a `_source-text/` capture.** Starting point: prism-ds/prism3#3103. All packages were the npm `latest` on that date, downloaded and read as files. No package code was run and nothing was rendered in a browser.

**Marks.** **[S]** = read from the package file or official page named in §1. **[J]** = our reading, choice of pairing, or recommendation. Every lightness, composite and ratio is **computed** by a local script from [S] values, so it is only as good as the pairing it uses.

**Terms.**
- **L** = OKLCH lightness, 0 to 100.
- **Page : dialog** = WCAG 2 contrast between the two raw colors, with no scrim.
- **Dialog : dimmed page** = contrast between the dialog and the page after the scrim is composited over it. This is the pair a person sees at the dialog's edge.
- **Edge** = the border or ring, composited, against (dimmed page / dialog).

---

## Findings in brief

1. **Most systems make the dark dialog lighter than the page.** Material 3, Carbon, Spectrum 2, Atlassian, Radix Themes, Ant Design, current shadcn/ui and Polaris' experimental dark all do. The step is +3.6 to +9.9 L, except Ant Design's +23.9 from pure black.
2. **Fluent 2 uses the page's own color**, as does shadcn/ui's older `new-york-v4` style. **Primer goes darker** (−7.2 L).
3. **The lift is never enough on its own.** In standard dark, dialog against dimmed page runs from **1.03:1 to 1.66:1** in every system read. None reaches 3:1.
4. **Dark pages cluster at L 14 to 28.** Four sit within 1.1 L of each other: Primer 17.6, Radix 17.8, Spectrum 17.8, Material 18.7. Ant Design's pure black is the outlier.
5. **Where a system ships a high-contrast theme, most add or strengthen an edge** (Primer, Fluent, Atlassian). Material raises the container instead.

---

## 1. Sources

| System | Package and version | Files read |
|---|---|---|
| Material 3 | `@material/web` 2.5.0; `@material/material-color-utilities` 0.4.0 | `tokens/versions/v0_192/_md-comp-dialog.scss`, `_md-sys-color.scss`, `_md-ref-palette.scss`; `tokens/versions/latest/sass/_md-comp-dialog.scss` (token version 34.0.21); `dialog/internal/_dialog.scss`; `dynamiccolor/color_spec_2021.js`, `color_spec_2025.js` |
| Carbon | `@carbon/themes` 11.88.0; `@carbon/styles` 1.122.0 | `scss/generated/_themes.scss`; `scss/components/modal/_modal.scss` |
| Spectrum 2 | `@adobe/spectrum-tokens` 15.9.1; `@react-spectrum/s2` 1.9.0 | `src/color-palette.json`, `src/color-aliases.json`; `src/Modal.tsx`, `src/Dialog.tsx`, `src/Provider.tsx`, `page.css` |
| Fluent 2 | `@fluentui/tokens` 1.0.0-alpha.25; `@fluentui/react-dialog` 9.18.7; `@fluentui/react-provider` 9.22.24 | `lib/alias/{lightColor,darkColor,highContrastColor}.js`, `lib/global/colors.js`, `lib/utils/shadows.js`; `useDialogSurfaceStyles.styles.raw.js`; `useFluentProviderStyles.styles.raw.js` |
| Atlassian | `@atlaskit/tokens` 20.17.0; `@atlaskit/modal-dialog` 17.5.2 | `dist/cjs/artifacts/themes/atlassian-{light,dark}.js` and the two `-increased-contrast.js`; `modal-dialog.compiled.css` |
| Radix Themes | `@radix-ui/themes` 3.3.0; `@radix-ui/colors` 3.0.0 | `tokens/base.css`; `src/components/_internal/base-dialog.css`; `gray-dark.css` |
| Ant Design | `antd` 6.7.4; `@ant-design/fast-color` 3.0.1 | `es/theme/themes/{default,dark}/colors.js`, `es/theme/themes/shared/genColorMapToken.js`, `es/theme/util/alias.js`, `es/modal/style/index.js` |
| Primer | `@primer/primitives` 11.10.1; `@primer/react` 38.50.0 | `dist/css/functional/themes/*.css`; `dist/Dialog/Dialog-b7da369a.css` |
| shadcn/ui | registry and docs, unversioned, read 2026-12-22 | `ui.shadcn.com/r/styles/{new-york-v4,radix-nova,base-nova,radix-vega}/dialog.json`; `ui.shadcn.com/docs/theming.md` |
| Polaris (React) | `@shopify/polaris-tokens` 9.4.2; `@shopify/polaris` 13.9.5 | `src/themes/{dark,light-high-contrast,constants}.mjs`, `src/themes/base/{color,shadow}.mjs`; `build/esm/styles.css` |
| Apple | Human Interface Guidelines, *Dark Mode*, *Color* and *Sheets*; UIKit reference for `systemBackground` and `UIUserInterfaceLevel`; read 2026-12-22 | developer.apple.com page data |

---

## 2. Dark

Page and dialog hex values and scrims are [S], with two exceptions. Ant Design's are worked out by hand from its [S] formula (black lightened 12%), and shadcn/ui's are converted from [S] OKLCH values. Which token stands for "the page" is [S] where a system's root sets it (Spectrum, Fluent, Radix) or names it so (Primer, Carbon, Material, Atlassian, Polaris), and [J] for Ant Design.

| System | Page (L) | Dialog (L) | Step | Page : dialog | Scrim | Dialog : dimmed page | Edge (vs dimmed / vs dialog) |
|---|---|---|---|---|---|---|---|
| Material 3 | `#141218` (18.7) | `#2B2930` (28.6) | +9.9 | 1.29 | black 32% | 1.35 | none |
| Carbon g90 | `#262626` (26.9) | `#393939` (34.5) | +7.6 | 1.31 | black 60% | 1.66 | 1px `#6F6F6F` (3.81 / 2.30) |
| Carbon g100 | `#161616` (20.0) | `#262626` (26.9) | +6.8 | 1.20 | black 60% | 1.32 | 1px `#525252` (2.55 / 1.94) |
| Spectrum 2 | `#111111` (17.8) | `#222222` (25.2) | +7.4 | 1.19 | black 44% | 1.25 | transparent |
| Fluent 2 | `#292929` (28.1) | `#292929` (28.1) | 0 | 1.00 | black 50% | 1.26 | transparent |
| Atlassian | `#1F1F21` (24.0) | `#2B2C2F` (29.3) | +5.3 | 1.18 | `#101214` 60% | 1.28 | 1px `#BDBDBD` 12% ring in the shadow (1.27 / 1.01) |
| Radix Themes | `#111111` (17.8) | `#191919` (21.3) | +3.6 | 1.07 | black 60% | 1.15 | 1px white 17% ring in the shadow (1.56 / 1.36) |
| Ant Design | `#000000` (0) | `#1F1F1F` (23.9) | +23.9 | 1.27 | black 45% | 1.27 | none |
| Primer | `#0D1117` (17.6) | `#010409` (10.4) | **−7.2** | 1.09 | `#212830` 40% | 1.18 | 1px `#3D444D` ring in the shadow (1.77 / 2.09) |
| Primer dimmed | `#212830` (27.4) | `#2A313C` (31.1) | +3.8 | 1.14 | `#262C36` 40% | 1.11 | same ring (1.48 / 1.33) |
| shadcn/ui, nova and vega | `#0A0A0A` (14.5) | `#171717` (20.5) | +6.0 | 1.10 | black 10% plus blur | 1.11 | 1px foreground 10% ring (1.24 / 1.11) |
| shadcn/ui, `new-york-v4` | `#0A0A0A` (14.5) | `#0A0A0A` (14.5) | 0 | 1.00 | black 50% | 1.03 | 1px white 10% border (1.29 / 1.25) |
| Polaris, `dark-experimental` | `#1A1A1A` (21.8) | `#303030` (30.9) | +9.1 | 1.32 | black 50% | 1.47 | transparent |

Apple is in §5: its behavior is documented, its background values are not.

**Shadow in dark [S]:**
- **Stronger than light:**
  - Fluent: 12% and 14% become 24% and 28%.
  - Atlassian: the main layer goes from 15% to 36%.
  - Primer: 4% and 12% become 40%.
  - Radix: its dark shadow layers use stronger blacks.
- **Same in both modes:** Polaris (`shadow-600`) and shadcn/ui `new-york-v4` (`shadow-lg`, no dark override).
- **None on the dialog as shipped:** Material web, Spectrum 2's `Modal`, Carbon's default modal, and shadcn/ui nova and vega. Material's token set does carry `container-elevation: level3`, but the web package lists it as unsupported.
- **White, not black:** Ant Design's dark shadow color is `rgba(255,255,255,0.2)`, scaled by 5 to 12% per layer. The result is a faint glow of 1 to 2.4%.

---

## 3. Light

| System | Page (L) | Dialog (L) | Page : dialog | Scrim | Dialog : dimmed page | Edge |
|---|---|---|---|---|---|---|
| Material 3 | `#FEF7FF` (98.4) | `#ECE6F0` (93.3) | 1.16 | black 32% | 1.91 | none |
| Carbon white | `#FFFFFF` (100) | `#F4F4F4` (96.7) | 1.10 | black 60% | 5.22 | 1px `#C6C6C6` |
| Carbon g10 | `#F4F4F4` (96.7) | `#FFFFFF` (100) | 1.10 | black 60% | 6.14 | 1px `#E0E0E0` |
| Spectrum 2 | `#FFFFFF` | `#FFFFFF` | 1.00 | black 44% | 3.24 | transparent |
| Fluent 2 | `#FFFFFF` | `#FFFFFF` | 1.00 | black 40% | 2.85 | transparent |
| Atlassian | `#FFFFFF` | `#FFFFFF` | 1.00 | `#050C1F` 46% | 3.21 | soft 1px shadow line |
| Radix Themes | `#FFFFFF` | `#FFFFFF` | 1.00 | black 40% | 2.85 | 1px black 6% ring |
| Ant Design | `#F5F5F5` (97.0) [J] | `#FFFFFF` (100) | 1.09 | black 45% | 3.60 | none |
| Primer | `#FFFFFF` | `#FFFFFF` | 1.00 | `#C8D1DA` 40% | **1.18** | 1px `#D1D9E0` 25% ring |
| shadcn/ui, nova and vega | `#FFFFFF` | `#FFFFFF` | 1.00 | black 10% plus blur | **1.25** | 1px foreground 10% ring |
| shadcn/ui, `new-york-v4` | `#FFFFFF` | `#FFFFFF` | 1.00 | black 50% | 3.98 | 1px `#E5E5E5` |
| Polaris | `#F1F1F1` (95.8) | `#FFFFFF` (100) | 1.13 | black 50% | 4.38 | transparent |

**In light the scrim does the work.** Six of the ten packaged systems use the page's own white for the dialog and let the dimmed page separate it. A black scrim has room to darken a white page. It has almost none on a dark one, which is why the same recipe collapses to about 1.0 to 1.7:1 in dark.

**Ant Design's page is a judgement.** `colorBgLayout` (`#F5F5F5`) is the ground of its Layout component. On a plain white page the dialog matches the page, and the dimmed contrast is 3.35:1.

---

## 4. High contrast

| System | What ships | Page | Dialog | Dialog : dimmed page | Edge (vs dimmed / vs dialog) |
|---|---|---|---|---|---|
| Primer, dark HC [S] | theme | `#010409` | `#010409` | 2.89 | 1px `#B7BDC8` ring (3.77 / 10.88) |
| Primer, light HC [S] | theme | `#FFFFFF` | `#FFFFFF` | 2.12 | 1px `#454C54` 25% ring (1.36 / 2.88) |
| Atlassian, dark increased contrast [S] | theme | `#1F1F21` | `#2B2C2F` | 1.28 | 1px inset `#E9F0FB` 50% (5.47 / 4.27) |
| Atlassian, light increased contrast [S] | theme | `#FFFFFF` | `#FFFFFF` | 3.21 | 1px inset `#1E1F21` 50% (1.01 / 3.25) |
| Fluent, Teams high contrast [S] | theme | `#000000` | `#000000` | 1.00 | 1px `#FFFFFF` (21 / 21) |
| Material 3, dark, contrast level 1 | algorithm | tone 6 | tone 25 | about 1.7 | none |
| Material 3, light, contrast level 1 | algorithm | tone 98 | tone 85 | about 1.6 | none |

- **Material's high contrast is a wider step, not an edge.** `surfaceContainerHigh` moves from tone 17 to 21 to 25 in dark, and from 92 to 88 to 85 in light, at normal, medium and high contrast [S, `color_spec_2021.js`]. The ratios here use neutral grays of the same tone, so they are approximate.
- **Polaris** ships only `light-high-contrast-experimental`. It leaves page and dialog alone.
- **No high-contrast theme found** in the files read for Carbon, Spectrum 2, Radix Themes, Ant Design or shadcn/ui.

**Windows forced colors is a separate problem, and rings drawn with `box-shadow` don't survive it.** CSS Color Adjustment Level 1 says `box-shadow` computes to `none` in that mode [S].
- **Handled [S]:** Carbon (3px transparent outline), Spectrum 2 (1px transparent outline), Fluent and Polaris (transparent border), and Material web (2px `WindowText` outline).
- **At risk [J]:** Radix Themes, Primer and shadcn/ui nova draw the edge as a shadow ring, and we found no forced-colors fallback in the dialog CSS we read. Not tested in a browser.

---

## 5. Apple

- **The behavior is documented [S].** *Dark Mode* describes two sets of backgrounds: "The base colors are dimmer, making background interfaces appear to recede, and the elevated colors are brighter, making foreground interfaces appear to advance." The switch is automatic for "a popover or modal sheet".
- **UIKit has a matching level [S].** `UIUserInterfaceLevel.elevated` is "The level for content visually above your window's main content."
- **The background values are not published in the pages we read.** `systemBackground` is described only as "The color for the main background of your interface."
- **The grays are published [S].** *Color* lists system gray 6 in dark as `28, 28, 30` (`#1C1C1E`, L 22.7) and gray 5 as `44, 44, 46` (`#2C2C2E`, L 29.4). With Increase Contrast they are `36, 36, 38` and `54, 54, 56`. The page warns that values may change between releases.
- **The usual mapping is unverified [J].** Black for the base background and `#1C1C1E` for the elevated one is widely repeated. We did not find it on an Apple page. If it holds, page to sheet is 1.23:1, much like Ant Design.
- **The dimming strength is not published.** *Sheets* says only that the view or window behind is dimmed.

---

## 6. Where they agree

- **Lift, but only a little.** Eight of the ten packaged systems raise the dark dialog in their current default, and seven of those by 3.6 to 9.9 L. Apple documents the same direction.
- **The lift is a cue, not a boundary.** No dark step reaches even 1.35:1 against the raw page.
- **A black scrim buys little in dark.** It moves the ratio by about 0.35 at most, on Carbon g90, one of the lightest pages. On a pure black page it does nothing at all.
- **The dialog color is one shared "raised" or "overlay" role**, not a dialog-only color, in Atlassian, Primer, Material, Ant Design, shadcn/ui and Spectrum.

## 7. Where they split

- **Primer goes darker.** Its overlay is `#010409` on a `#0D1117` page, held by a solid `#3D444D` ring. Its dimmed theme does the opposite and lifts by 3.8 L, so this is a choice for one page color rather than a Primer-wide rule.
- **Primer's scrim is not black.** At 40% `#212830` it makes the dark page slightly *lighter* (`#0D1117` becomes `#151A21`). In dark high contrast the scrim is `#D1D7E0` at 40%, which turns a near-black page mid-gray (`#54585F`).
- **Fluent relies on the scrim and shadow.** Page and dialog share `colorNeutralBackground1`. It can afford to because it has the lightest standard dark page in the set (L 28.1).
- **Edges fall into three camps:** a visible line (Carbon, Primer, Radix, shadcn/ui, faintly Atlassian), a transparent one that appears only in high contrast or forced colors (Fluent, Polaris, Spectrum), and none (Ant Design; Material outside forced colors).
- **Spectrum's tokens and its React library disagree.** The tokens set overlay opacity to 40% in light and 60% in dark. `Modal.tsx` uses `transparent-black-500` (44%) in both.

---

## 8. What a system with a near-black page should do [J]

"Near-black" here means a page at or below about L 18.

1. **Lift the dialog anyway, by about 5 to 10 L.** It matches what people see elsewhere. Don't expect it to carry the edge.
2. **Don't chase the edge with a stronger scrim.** From `#0D0D0E`, taking a black scrim from 40% to 60% moves a `#171718` dialog from 1.12:1 to 1.14:1.
3. **Don't chase it with a lighter panel either.** Reaching 3:1 against black takes a fill near `#5A5A5A` (L 47). That is a mid-gray panel, and it breaks the text colors tuned for dark surfaces.
4. **Give it a solid edge.** For 3:1 against both a `#171718` dialog and its dimmed page, the line needs to be about `#646464`. That is stronger than any standard dark theme here except Carbon g90. If that is too loud for the default theme, use a quieter line there and the full 3:1 line in high contrast. We have not settled whether WCAG 1.4.11 requires 3:1 on a dialog's edge at all.
5. **Draw it as a border or outline, or add a transparent outline beside a shadow ring**, so forced colors keeps it.
6. **Or raise the page.** A page at L 20 to 28 gives the scrim room to work: with a lift, Carbon, Atlassian and Polaris reach 1.3 to 1.7:1 there, against 1.03 to 1.35:1 for pages below L 19. The lift still matters: Primer dimmed sits in the same range with a small step and gets 1.11:1. It is the bigger decision, since cards, fields and text all move with it.
7. **In high contrast, page and dialog may match, and then the edge is mandatory.** Fluent and Primer both do this.

**For the engine that prompted this:** its default dark page (`#0D0D0E`, L 16.0, from #3103) is darker than every system here except shadcn/ui, Ant Design and probably Apple. Its step of +4.6 is within the field's range but small. Material, Spectrum and Ant Design also ship no visible edge in dark, but each lifts further (+7.4 or more). The systems with a similar or smaller step (Atlassian, Radix, Primer) all draw a line.

---

## 9. Checked against prism-ds/prism3#3103

**Confirmed:** the Atlassian, Radix, Primer and Ant Design dark values; Material's `surface-container-high` role; Primer's dark high-contrast dialog matching its page.

**Filled in or corrected:**
- **Fluent's page color** is `colorNeutralBackground1`, painted by `FluentProvider`. It is the same token as the dialog. #3103 had left this open.
- **Primer's "1px border" is a shadow ring** from `--shadow-floating-small`. The `--overlay-borderColor` token exists, but the dialog's CSS doesn't use it.
- **Primer's dark high-contrast dialog isn't held only by its line.** The light scrim adds a 2.89:1 difference behind it.
- **Material's dark values** are tone 17 on tone 6: `#2B2930` on `#141218`.

## 10. Tension with the current vault

- **`31-color-systems.md`, "Dark-mode surface elevation", describes Material's lift as white overlays of 5 to 14%.** The dialog tokens in `@material/web` 2.5.0 use fixed container tones instead. The passage looks dated and needs its own check.
- **The same section calls a heavier shadow in dark "the minority pattern"** and cites Atlassian as keeping a faint one. For dialogs in this sample, Fluent, Atlassian, Primer and Radix all make the shadow stronger in dark. That doesn't settle whether heavier is better, but the count needs revisiting.
- **`components/dialog.md` says nothing about surface color, scrim strength or edge in dark.**

## 11. Not verified

- **Nothing was rendered.** Composites assume plain sRGB alpha blending of a flat page. Blur, shadows and Display P3 values are left out of every ratio.
- **Apple's background values and dimming strength** (§5).
- **Material's guidance pages** on m3.material.io were not read. Its newer 2025 color spec uses tone 12 on tone 4 for phones in dark (about 1.2:1 dimmed). Which products use it was not checked.
- **Carbon's v12 tokens** are in the package but not active. They were not evaluated.
- **Polaris' dark theme is named experimental**, and npm marks Polaris React as deprecated in favor of web components, whose colors were not read.
- **shadcn/ui is unversioned**, and its values are for the neutral base color. A project's own copy may differ.
- **Issue #3103 was read through a page-fetch tool**, not the GitHub API. The issue's own engine figures are quoted, not re-measured, apart from the default page's 1.14:1, which our script reproduces.

---

## Where this could land

- **`31-color-systems.md`**: the dark elevation section. Size of the lift, the scrim's limits in dark, page lightness as the first lever, the dated Material description and the shadow count.
- **`components/dialog.md`**: dialog surface, scrim and edge in dark, high contrast and forced colors.
- **`12-figma-practice.md`**: nothing from this run.
