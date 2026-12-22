# Solid buttons in dark mode, hover and pressed: field scan

**Single-agent scan, Claude only, run 2026-12-22. RAW: not reviewed, not a `_source-text/` capture.** Values were read as data from published packages. Contrast was worked out from them.

**The findings are recorded as delivered, including two statements that a later check found wrong or weak. Read `check.md` in this folder before quoting anything from here.** Only the layout and connecting wording were changed for filing.

**How to read the tables.** Each state cell is the fill, then the label's WCAG 2 contrast on it. "Pressed : page" is the pressed fill against the system's own dark page.

---

## 1. White label in dark: nine systems

| System | Rest | Hover | Pressed | Direction (hover, pressed) | Pressed : page |
|---|---|---|---|---|---|
| Carbon g100 | `#0F62FE` 5.00 | `#0050E6` 6.38 | `#002D9C` 11.32 | darker, darker | 1.60 |
| Spectrum 2 | `#345BF8` 5.25 | `#2549E5` 6.64 | `#2549E5` 6.64 | darker, held | 2.84 |
| Bootstrap | `#0D6EFD` 4.50 | `#0B5ED7` 5.84 | `#0A58CA` 6.44 | darker, darker | 2.40 |
| Mantine | `#1971C2` 5.02 | `#1864AB` 6.09 | hover color, moves down 1px | darker, held | 2.55 |
| Chakra UI | `#2563EB` 5.17 | `#225AD5` 6.01 | no color of its own | darker, held (90% opacity) | 3.31 |
| Fluent 2 | `#115EA3` 6.66 | `#0F6CBD` 5.38 | `#0C3B5E` 11.65 | lighter, darker | 1.25 |
| Ant Design | `#1668DC` 5.19 | `#3C89E8` 3.54 | `#1554AD` 7.23 | lighter, darker | 2.90 |
| Primer | `#238636` 4.63 | `#29903B` 4.08 | `#2E9A40` 3.61 | lighter, lighter | 5.24 |
| Radix Themes | `#0090FF` 3.26 | `#3B9EFF` 2.79 | `#40ABFF` 2.47 | lighter, lighter | 7.63 |

## 2. Dark label in dark: five systems

| System | Rest | Hover | Pressed | Direction (hover, pressed) |
|---|---|---|---|---|
| Atlassian | `#669DF1` 6.00 | `#8FB8F6` 8.11 | `#ADCBFB` 9.96 | lighter, lighter |
| Cloudscape | `#42B4FF` 8.11 | `#75CFFF` 10.68 | `#42B4FF` 8.11 | lighter, back to rest |
| Material 3 | `#D0BCFF` 7.71 | `#C4AFF4` 6.75 | `#BEA9EE` 6.32 | overlay of the label color, 8% then 12% |
| shadcn/ui | `#E5E5E5` 14.23 | `#CFCFCF` 11.51 | no color of its own | darker (90% opacity) |
| Elastic UI Borealis | `#61A2FF` 7.36 | `#3788FF` 5.56 | `#2476F0` 4.47 | darker, darker |

## 3. What it shows

- With a white label, darker is the most common hover (five of nine), and seven of nine end up darker than rest when pressed.
- The two that only lighten lose label contrast.
- None changes the label's color between states.
- Carbon, Spectrum, Bootstrap, Mantine and Chakra go the same way in light and dark. **(Wrong for Chakra: see `check.md` §3.)**
- Six of the nine have a pressed fill under 3:1 against the page.
- **WCAG 2.2:** 1.4.3 covers text shown on hover. 1.4.11 doesn't ask for a visible edge when text or an icon identifies the control.
- No published standard was found that says which way to go.

## 4. Judgments

- **"Move the fill away from its label" is a reading of the two groups, not a rule.** **(Weak for dark labels: see `check.md` §3.)**
- Mantine's, Chakra's and Radix's rows use their blue. Primer's main button is green.
- Spectrum's row is the React button. Its token file starts at `#4069FD` 4.51 and also darkens.
- Radix presses with a brightness filter, so its pressed color was worked out.
- Material, Chakra and shadcn/ui colors are flattened from overlays or opacity.
- Primer's red button isn't comparable.
- Apple publishes no numbers for button states.

## 5. Sources, all read 2026-12-22

| System | Package and version |
|---|---|
| Carbon | `@carbon/themes` 11.88.0 (`scss/generated/_button-tokens.scss`) |
| Spectrum 2 | `@react-spectrum/s2` 1.9.0; `@adobe/spectrum-tokens` 15.9.1 |
| Bootstrap | `bootstrap` 5.3.9 |
| Mantine | `@mantine/core` 9.9.1 |
| Chakra UI | `@chakra-ui/react` 3.38.0 |
| Fluent 2 | `@fluentui/tokens` 1.0.0-alpha.25; `@fluentui/react-button` 9.11.4 |
| Ant Design | `antd` 6.7.4; `@ant-design/colors` 8.0.1 |
| Primer | `@primer/primitives` 11.10.1 |
| Radix Themes | `@radix-ui/themes` 3.3.0; `@radix-ui/colors` 3.0.0 |
| Atlassian | `@atlaskit/tokens` 20.17.0 |
| Cloudscape | `@cloudscape-design/design-tokens` 3.0.121 |
| Material 3 | `@material/web` 2.5.0 |
| shadcn/ui | registry files, `new-york-v4`, unversioned |
| Elastic UI Borealis | `@elastic/eui-theme-borealis` 8.5.0 |
| WCAG 2.2 | W3C Understanding pages |
