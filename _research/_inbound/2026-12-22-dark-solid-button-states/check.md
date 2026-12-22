# Check of the solid-button scan

**Done at filing, 2026-12-22, by a second Claude session.** It covers `claude.md` in this folder. It checks source values and arithmetic; it is not an independent research pass or an editorial review. The packages were downloaded at the versions listed there and read as files. No package code was run and nothing was rendered.

**Marks.** **[S]** = read from the file named. **[C]** = computed from [S] values. **[J]** = our reading.

---

## 1. Result

- **All fourteen rows were checked, and every fill and contrast figure reproduces** to two decimals, including the nine pressed-against-page figures.
- **One factual statement is wrong:** Chakra does not go the same way in light and dark (§3).
- **One reading is weaker than it looks:** "move the fill away from its label" fits only two of the five dark-label systems (§3).

## 2. Where each row was confirmed

Label and page colors weren't listed in the scan, so the ones used to recompute are given here. All are [S] except shadcn/ui's, converted from [S] OKLCH.

| System | File read | Label | Page |
|---|---|---|---|
| Carbon g100 | `scss/generated/_button-tokens.scss`, `_themes.scss` | `#FFFFFF` | `#161616` |
| Spectrum 2 | `src/Button.tsx` (accent 700, then 600 for hover and pressed); `src/color-palette.json`, `src/semantic-color-palette.json` for the values; `page.css` | `#FFFFFF` | `#111111` |
| Bootstrap | `dist/css/bootstrap.css` | `#FFFFFF` | `#212529` |
| Mantine | `styles.css`, `styles/Button.css` | `#FFFFFF` | `#242424` |
| Chakra UI | `theme/recipes/button.js`, `theme/semantic-tokens/colors.js`, `theme/tokens/colors.js` | `#FFFFFF` | `#09090B` |
| Fluent 2 | `alias/darkColor.js`, `global/brandColors.js`; `useButtonStyles.styles.raw.js` | `#FFFFFF` | `#292929` |
| Ant Design | `theme/themes/dark/colors.js`, `theme/themes/shared/genColorMapToken.js`, `button/style/variant.js`; `presets.js` | `#FFFFFF` | `#000000` |
| Primer | `dist/css/functional/themes/dark.css` | `#FFFFFF` | `#0D1117` |
| Radix Themes | `tokens/colors/blue.css`, `base-button.css` | `#FFFFFF` | `#111111` |
| Atlassian | `artifacts/themes/atlassian-dark.js` | `#1F1F21` | not used |
| Cloudscape | `index-visual-refresh.json` | `#0F141A` | not used |
| Material 3 | `tokens/versions/v0_192/_md-comp-filled-button.scss`, `_md-sys-state.scss`, `_md-ref-palette.scss` | `#381E72` | not used |
| shadcn/ui | `r/styles/new-york-v4/button.json`, `r/colors/neutral.json` | `#171717` | `#0A0A0A`, behind the 90% fill |
| Elastic UI Borealis | `variables/_buttons.js`, `variables/colors/_primitive_colors.js` | `#07101F` | not used |

**How the worked-out cells were computed [C]:** Chakra and shadcn/ui hover is the fill at 90% over the page. Material is the label color over the fill at 8% and 12%. Radix pressed is the hover fill times 1.08 per channel. All use plain sRGB.

**Also confirmed:**
- **The counts:** five of nine darken on hover, seven of nine are darker than rest when pressed, six of nine pressed fills are under 3:1 against the page.
- **Spectrum's token file** gives `#4069FD` at rest, moving to `#345BF8` [S].
- **WCAG 1.4.3** Understanding includes text "shown when a pointer is hovering over an object" [S].
- **WCAG 1.4.11** Understanding says no visual boundary is required when visible text or an icon identifies the control [S]. It also says hover treatments "do not themselves need to contrast 3:1 against the background" [S].

## 3. What needs correcting

**Chakra flips in light [C].** Its hover is the same rule in both modes, 90% opacity, but opacity has no direction of its own: it moves the fill toward whatever is behind. Over the dark page the blue darkens. Over a white page it lightens, from `#2563EB` to about `#3B73ED`, and the white label falls from 5.17 to 4.32. shadcn/ui uses the same technique and also lightens in light, from `#171717` to about `#2E2E2E`.

**Ant Design does keep its direction [S].** It lightens on hover and darkens when pressed in both modes (light: `#1677FF`, `#4096FF`, `#0958D9`). So the systems that go the same way in light and dark are Carbon, Spectrum, Bootstrap, Mantine and Ant Design. Chakra is not one of them. We did not check this for all fourteen.

**"Move the fill away from its label" describes the white-label group better than the dark-label one [J].**

| Group | Hover moves away from the label | Pressed ends further away than rest |
|---|---|---|
| White label | 5 of 9 | 7 of 9 |
| Dark label | 2 of 5 (Atlassian, Cloudscape) | 1 of 5 (Atlassian; Cloudscape returns to rest) |

Material, shadcn/ui and Elastic all move toward a dark label. Material and shadcn/ui keep plenty of contrast when they do (6.32 and 11.51 at the lowest). Elastic takes bigger steps, from 7.36 down to 4.47, just short of 4.5:1.

## 4. Label contrast under 4.5:1 [C]

- **Radix Themes** in all three states, including rest (3.26, 2.79, 2.47).
- **Primer** on hover and pressed (4.08, 3.61).
- **Ant Design** on hover (3.54).
- **Elastic UI Borealis** when pressed (4.47).

Bootstrap passes at rest with nothing to spare (4.50). These are color pairs, not conformance verdicts: large text has a lower bar.

## 5. Not checked

- **Nothing was rendered.** Transitions, shadows, borders and the inner pressed shadow Bootstrap defines are left out.
- **Radix on Display P3 screens.** Its blue has separate P3 values, and the figures here use the sRGB ones.
- **Apple.** The statement that it publishes no numbers for button states was not re-checked.
- **"No published standard was found"** was not re-searched. Only the two WCAG pages were read.
- **Primer's red button**, which the scan calls not comparable.
- **Other variants, brands and high-contrast themes.**

---

## Where this could land

**`31-color-systems.md`, by a separate promotion PR.** The general lesson, in draft [J]:

- **Label contrast is a requirement in every state, not only at rest.** Four of the fourteen systems have at least one state under 4.5:1.
- **Choose the direction from the label, not from the mode.** With a white label, darkening on hover and press is the common choice and adds contrast. With a dark label the field is split, so moving toward the label needs headroom at rest.
- **Don't use opacity when the direction matters.** It moves toward the page, so it can flip between light and dark.
- **A darker press can sink into a dark page.** That isn't automatically a WCAG failure, but it is a reason to look at the pressed state on the real page.

**Two passages there to reconcile:**
- **"`color-mix()` and relative color syntax"** derives hover and pressed by mixing in black at 8% and 16%, with no mention of mode or label. That suits a white label and works against a dark one.
- **"The semantic role vocabulary"** sets out `action/{default,hover,pressed,focus,inactive}` but gives no direction for the states.

**`components/button.md`** lists hover and pressed as a background shift, also without a direction.
