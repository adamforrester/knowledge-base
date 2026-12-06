# Blind second pass — motion pattern timing benchmark

Run 2026-12-06 by an independent Claude agent that did not see the first pass (`claude.md`) or any issue summarizing it. Same brief, verbatim (`prompt.md`). Raw output, unedited after the run.

---

## 0. Method, provenance tags, and versions read

Every number below carries one of three provenance tags:

- **[DOC]**: documented guidance on the system's own doc site.
- **[TOK]**: a published token value (npm package as published, or the token source in the system's own repo).
- **[CODE]**: shipped component code (the published npm build of the system's own component library).

"not stated" means I looked in the sources listed and found no value. **[DERIVED]** marks a number I computed, with the formula shown. Access date for every source is **2026-12-06** unless noted otherwise.

Package versions actually read (npm `latest` on 2026-12-06):

| System | Token package | Component code read |
|---|---|---|
| Material 3 | `@material/web@2.5.0` tokens (`tokens/versions/latest/sass/_md-sys-motion.scss`, `tokens/v0_192`); androidx Compose M3 `MotionTokens.kt`, `StandardMotionTokens.kt`, `ExpressiveMotionTokens.kt` (androidx-main); MDC-Android `docs/theming/Motion.md` (master) | `@material/web@2.5.0` (dialog, menu, ripple, tabs, switch, checkbox, focus ring, slider); MDC-Android master (`MaterialFade`, `MaterialFadeThrough`, `MaterialSharedAxis`, `BaseTransientBottomBar`, `FloatingActionButtonImpl`) |
| Carbon | `@carbon/motion@11.58.0` (published 2026-12-02), `tokens/motion.tokens.json` + `tokens/surfaces.tokens.json` | `@carbon/styles@1.121.0` SCSS |
| Atlassian | `@atlaskit/tokens@20.15.0` (published 2026-11-25), `atlassian-motion` theme | `@atlaskit/motion@10.0.4` |
| Fluent 2 | `@fluentui/tokens@1.0.0-alpha.25` (v9 theme motion values); `@fluentui/react-motion@9.16.6` `motionTokens` | `@fluentui/react-motion-components-preview@0.15.11`, `react-dialog@9.18.7`, `react-popover@9.14.11`, `react-menu@9.25.10`, `react-drawer@9.13.6`, `react-accordion@9.12.6`, `react-toast@9.8.6`, `react-tabs@9.12.7`, `react-switch@9.7.8`, `react-button` latest, `react-carousel` latest |
| Apple | not applicable (no token package) | SwiftUI API reference (developer.apple.com JSON doc data) |
| Polaris | `@shopify/polaris-tokens@9.4.2` | `@shopify/polaris@13.9.5` `build/esm/styles.css` |
| Spectrum | `@adobe/spectrum-tokens@15.9.1` (has **no** motion tokens); `@spectrum-css/tokens@16.0.2` (has `--spectrum-animation-*`); React Spectrum S2 `@react-spectrum/s2@1.9.0` `style/spectrum-theme.ts` | `@spectrum-css/modal@7.2.0`, `popover`, `tooltip`, `underlay`, `tray`, `tabs`, `switch`, `checkbox` (latest); `@react-spectrum/s2@1.9.0` `src/*.tsx` |
| Primer | `@primer/primitives@11.10.0` (`src/tokens/base/motion/*.json5`, `src/tokens/functional/motion/motion.json5`, `dist/fallbacks`) | `@primer/react@38.48.0` built CSS |
| IBM (separate from Carbon) | `@ibm/motion@0.3.1` (legacy, README says "in development… stable release later this year (2018)") | n/a |

---

## 1. Per-pattern duration and easing, by system

Base scales first, then each pattern.

### 1.0 Base scales (for reference)

**Material 3 [TOK]** (`@material/web` latest; same in Compose `MotionTokens.kt`):
- Durations: short1–4 = 50/100/150/200ms; medium1–4 = 250/300/350/400ms; long1–4 = 450/500/550/600ms; extra-long1–4 = 700/800/900/1000ms.
- Easing: standard `(0.2, 0, 0, 1)`; standard-accelerate `(0.3, 0, 1, 1)`; standard-decelerate `(0, 0, 0, 1)`; emphasized-accelerate `(0.3, 0, 0.8, 0.15)`; emphasized-decelerate `(0.05, 0.7, 0.1, 1)`; legacy `(0.4, 0, 0.2, 1)`; legacy-accelerate `(0.4, 0, 1, 1)`; legacy-decelerate `(0, 0, 0.2, 1)`; linear.
- In the `latest` Sass, `$easing-emphasized: $easing-standard`, so `emphasized` is aliased to `(0.2, 0, 0, 1)`. In the older `v0_192` values map, `easing-emphasized` is also `cubic-bezier(0.2, 0, 0, 1)`. MDC-Android documents emphasized as a two-segment path: `M 0,0 C 0.05, 0, 0.133333, 0.06, 0.166666, 0.4 C 0.208333, 0.82, 0.25, 1, 1, 1` [DOC, MDC-Android Motion.md]. `@material/web` code uses its own approximation `EMPHASIZED: 'cubic-bezier(.3,0,0,1)'`, with the comment "`EASING.EMPHASIZED` is approximated with unknown accuracy" [CODE, `internal/motion/animation.js`].
- Springs [TOK], as (damping ratio, stiffness):

| Spring | Standard scheme | Expressive scheme |
|---|---|---|
| fast spatial | 0.9, 1400 | 0.6, 800 |
| default spatial | 0.9, 700 | 0.8, 380 |
| slow spatial | 0.9, 300 | 0.8, 200 |
| fast effects | 1.0, 3800 | 1.0, 3800 |
| default effects | 1.0, 1600 | 1.0, 1600 |
| slow effects | 1.0, 800 | 1.0, 800 |

  Sources: Compose `StandardMotionTokens.kt` and `ExpressiveMotionTokens.kt`; `@material/web` latest Sass carries the standard set. Compose `MaterialTheme` defaults to `motionScheme = standard()` [CODE, `MaterialTheme.kt` line 179]. MDC-Android usage [DOC]: fast is for "small components like switches and buttons", default for "animations that partially cover the screen like a bottom sheet or nav drawer", slow for "full screen animations".
- [DERIVED] Assuming mass m = 1: ω0 = √k; undamped period T = 2π/√k; approximate 2% settle time ≈ 4/(ζ·ω0) for ζ < 1 and ≈ 5.83/ω0 for ζ = 1; overshoot = exp(−ζπ/√(1−ζ²)).

| Spring | T | settle | overshoot |
|---|---|---|---|
| std fast spatial | 168ms | ≈119ms | 0.2% |
| std default spatial | 237ms | ≈168ms | 0.2% |
| std slow spatial | 363ms | ≈257ms | 0.2% |
| effects fast | 102ms | ≈95ms | 0 |
| effects default | 157ms | ≈146ms | 0 |
| effects slow | 222ms | ≈206ms | 0 |
| expressive fast spatial | 222ms | ≈236ms | 9.5% |
| expressive default spatial | 322ms | ≈256ms | 1.5% |
| expressive slow spatial | 444ms | ≈354ms | 1.5% |

**Carbon [TOK]** (`@carbon/motion@11.58.0`) and [DOC] (carbondesignsystem.com/elements/motion/overview):
- Durations: fast-01 70ms, fast-02 110ms, moderate-01 150ms, moderate-02 240ms, slow-01 400ms, slow-02 700ms.
- Easing: standard productive `(0.2, 0, 0.38, 0.9)`, standard expressive `(0.4, 0.14, 0.3, 1)`, entrance productive `(0, 0, 0.38, 0.9)`, entrance expressive `(0, 0, 0.3, 1)`, exit productive `(0.2, 0, 1, 0.9)`, exit expressive `(0.4, 0.14, 1, 1)`.
- Inconsistency [DOC]: the overview checklist asks "Do micro-interactions fall within a static duration ranging from 90–120 ms?", but the fast-01 token is 70ms.
- New in this package: `surfaces.tokens.json`, composite "transition" recipes (see 1.7).

**Atlassian [TOK]** (`@atlaskit/tokens@20.15.0`, `atlassian-motion` theme) and [DOC] (atlassian.design/foundations/motion; /applying-motion):
- Durations: instant 0, xxshort 50, xshort 100, short 150, medium 200, long 250, xlong 400, xxlong 600ms.
- Easing: out.bold `(0, 0.4, 0, 1)`; out.practical `(0.4, 1, 0.6, 1)`; in.practical `(0.6, 0, 0.8, 0.6)`; inout.bold `(0.4, 0, 0, 1)`; out.expo `(0.16, 1, 0.3, 1)`; out.quart `(0.25, 1, 0.5, 1)`; plus a spring as a CSS `linear()` easing that peaks at 1.024 (2.4% overshoot, read from the token's sample points).
- [DOC] Ranges: "Interactions: 50–150ms" for hover and press; "Transitions: 150–400ms" for elements entering, exiting or moving.
- [DOC] Gating: "Motion updates are also behind the feature flag `platform-dst-motion-uplift`, and the semantic tokens currently apply only to a limited set of components."
- Legacy `@atlaskit/motion` [CODE] uses a different scale: durations small 100, medium 350, large 700ms (`durationStep = 25`). Its curves are `easeOut (0.2,0,0,1)`, `easeIn (0.8,0,0,0.8)`, and `easeInOut (0.15,1,0.3,1)`; that last one is an ease-out shape despite its name.

**Fluent 2 [TOK]** (v9 theme):
- Durations: ultraFast 50, faster 100, fast 150, normal 200, gentle 250, slow 300, slower 400, ultraSlow 500ms.
- Easing: decelerateMax `(0.1, 0.9, 0.2, 1)`, decelerateMid `(0, 0, 0, 1)`, decelerateMin `(0.33, 0, 0.1, 1)`, accelerateMax `(0.9, 0.1, 1, 0.2)`, accelerateMid `(1, 0, 1, 1)`, accelerateMin `(0.8, 0, 0.78, 1)`, easyEase `(0.33, 0, 0.67, 1)`, easyEaseMax `(0.8, 0, 0.2, 1)`, linear.
- [DOC] fluent2.microsoft.design/motion states no numeric durations or curves. It is qualitative only: "Give larger elements more time to animate than smaller elements."

**Apple**:
- HIG Motion [DOC] gives no durations or curves.
- SwiftUI [DOC, API reference]:
  - `Animation.default` is `spring(response: 0.55, dampingFraction: 1.0, blendDuration: 0.0)`. "Prior to iOS 17… the `default` animation is `easeInOut`."
  - `easeInOut` default duration is 0.35s.
  - `spring(response: 0.5, dampingFraction: 0.825, blendDuration: 0)` defaults.
  - `interactiveSpring(response: 0.15, dampingFraction: 0.86, blendDuration: 0.25)`.
  - `spring(duration: 0.5, bounce: 0.0)` and `Spring(duration: 0.5, bounce: 0.0)` defaults.
  - `.smooth`, `.snappy` and `.bouncy` default `duration: 0.5`, `extraBounce: 0.0`. Abstracts: smooth = "no bounce", snappy = "small amount of bounce", bouncy = "higher amount of bounce". The **numeric bounce of snappy and bouncy is not stated** in the API reference.
  - Apple's own example: `Spring(duration: 0.5, bounce: 0.3)` → `(mass, stiffness, damping) = (1.0, 157.9, 17.6)`.
- [DERIVED] Matching that example: stiffness = (2π/duration)², damping = (1 − bounce)·4π/duration, so damping ratio ζ = damping / (2√(stiffness·mass)) = 1 − bounce. Check: (2π/0.5)² = 157.9; 0.7·4π/0.5 = 17.6.
  - Default spring (response 0.55, ζ 1.0): k = 130.5, 2% settle ≈ 5.83/√k ≈ 510ms.
  - `spring()` (0.5, 0.825): k = 157.9, overshoot ≈ 1.0%.
  - `interactiveSpring` (0.15, 0.86): k = 1754.6, settle ≈ 111ms.
- WWDC23 "Animate with springs" [DOC, video transcript] gives bounce guidance, not preset values: "A small bounce, like around 15%… And for larger bounce values like 30%, you do start to feel some noticeable bounciness"; "be cautious about using values higher than around 0.4"; "When you're not sure, use a spring with bounce 0".

**Polaris [TOK]** (`@shopify/polaris-tokens@9.4.2`):
- Durations: 0/50/100/150/200/250/300/350/400/450/500/5000ms.
- Easing: ease `(0.25, 0.1, 0.25, 1)` ("A great default for any user interaction"); ease-in `(0.42, 0, 1, 1)` ("Use sparingly"); ease-out `(0.19, 0.91, 0.38, 1)` ("Use sparingly"); ease-in-out `(0.42, 0, 0.58, 1)` ("A good default for transitions triggered by the system"); linear.
- No semantic duration roles.
- [DOC] The old motion guidance URL polaris-react.shopify.com/design/motion now 301-redirects to shopify.dev/docs/api/polaris. **Documented motion guidance: not found.**

**Spectrum**:
- `@adobe/spectrum-tokens@15.9.1` carries **no** motion tokens (I searched every `src/*.json`).
- `@spectrum-css/tokens@16.0.2` [TOK]:
  - animation-duration-0/100/200/300/400/500/600/700/800/900/1000/2000/4000/6000 = 0/130/160/190/220/250/300/350/400/450/500/1000/2000/3000ms.
  - Easing: ease-in-out `(0.45, 0, 0.4, 1)`, ease-in `(0.5, 0, 1, 1)`, ease-out `(0, 0, 0.4, 1)`, linear.
- React Spectrum S2 [CODE, `style/spectrum-theme.ts`]: the same four curves (`default` = in-out `(0.45, 0, 0.4, 1)`, preceded by a `// TODO` comment). The style macro's `transition:` and `animation:` default to 150ms with the `default` curve.
- [DOC] spectrum.adobe.com/page/motion states no numbers; it says Spectrum 2 motion "is still being developed".

**Primer [TOK]** (`@primer/primitives@11.10.0`):
- Base: duration 0/50/100/200/…/1000ms; easing ease `(0.25, 0.1, 0.25, 1)`, easeIn `(0.7, 0.1, 0.75, 0.9)`, easeOut `(0.3, 0.8, 0.6, 1)`, easeInOut `(0.6, 0, 0.2, 1)`, linear.
- Functional:
  - Durations: micro 100 ("hover, focus ring, and color shifts"), short 200 ("expand/collapse, toggles, and visibility changes"), medium 300 ("entering or exiting the viewport, such as modals and dropdowns"), long 500 ("Use sparingly").
  - Easing: hover = ease, enter = easeOut, exit = easeIn, move = easeInOut.
  - Transitions: hover 100ms ease; stateChange 200ms easeInOut; enter 300ms easeOut; exit 200ms easeIn.
- [DOC] The primer.style motion page could not be located (search returned nothing; the foundations URL I tried has no motion content).

**IBM (separate from Carbon)**:
- ibm.com/design/language/animation/overview [DOC] is qualitative. Productive "leans toward efficiency and responsiveness", expressive "is enthusiastic and vibrant". No UI durations or curves.
- `@ibm/motion@0.3.1` [TOK, legacy 2018] computes duration from distance and size. For example, productive fade = `max(0.002·adjustedSize + 80, 0)` ms and expressive fade = `max(0.01·adjustedSize + 130, 0)` ms.
- Its curves are the Carbon set with one difference: productive easeInOut is `(0.2, 0.2, 0.38, 0.9)`, not Carbon's `(0.2, 0, 0.38, 0.9)`.

### 1.1 Micro state change (hover, focus, selected, toggle)

| System | Value | Tag |
|---|---|---|
| M3 | Ripple hover state layer `opacity 15ms linear, background-color 15ms linear`. Switch: track/handle colour 67ms linear; handle size 250ms `(0.2,0,0,1)`; handle travel `margin 300ms cubic-bezier(0.175, 0.885, 0.32, 1.275)` (overshoot). Checkbox: select 350ms emphasized-decelerate, deselect 150ms emphasized-accelerate (transform), opacity 50ms linear. Focus ring: 600ms total (25% grow, 75% shrink) `(0.2,0,0,1)`. | [CODE] `@material/web` |
| Carbon | fast-01 70ms "button and toggle". Button `background/box-shadow/border-color/outline 70ms entrance productive`. Toggle `70ms exit productive`. Tabs colour/border 70ms standard productive. List/menu item backgrounds 110ms. | [TOK]/[DOC]/[CODE] |
| Atlassian | List item hover 50ms out.practical; list item pressed/selected 100ms; button hovered/pressed 150ms out.practical; input / input-selection / input-toggle 150ms out.practical; tab colour 150ms. [DOC] "If someone will trigger this motion dozens of times a day, keep it under 150ms." | [TOK]/[DOC] |
| Fluent | Button `background, border, color` 100ms (durationFaster) easyEase; switch 200ms (durationNormal) easyEase. | [CODE] |
| Apple | not stated | — |
| Polaris | Checkbox backdrop 100ms ease-out; checkbox icon 150ms ease-out; radio 100/150ms ease-out. | [CODE] |
| Spectrum | Switch background/border 130ms ease-in-out (CSS keyword, not token); checkbox 130ms ease-in-out; S2 default transition 150ms `(0.45,0,0.4,1)`. | [CODE] |
| Primer | Token: hover 100ms ease `(0.25,0.1,0.25,1)`. Code: Button 80ms `(0.65,0,0.35,1)` on hover, none on `:active`; ToggleSwitch 80ms `(0.5,1,0.89,1)`; ActionList item background 33.333ms linear; checkbox colours 80ms `(0.33,1,0.68,1)`. | [TOK]/[CODE] |
| IBM | [legacy] productive micro durations computed (fade ≈ 80ms floor) | [TOK, legacy] |

### 1.2 Fade

| System | Value | Tag |
|---|---|---|
| M3 | `MaterialFade`: incoming 400ms (medium4) emphasized-decelerate, outgoing 150ms (short3) emphasized-accelerate. Dialog scrim 500ms linear in / 150ms linear out. Container opacity 50ms linear. | [CODE] MDC-Android, `@material/web` |
| Carbon | fast-02 110ms "Micro-interactions such as fade in"; modal opacity 240ms entrance expressive / 240ms exit expressive; tooltip fade 70ms standard productive. | [TOK]/[CODE] |
| Atlassian | `iconography.enter.fade` 250ms out.bold / `exit.fade` 250ms in.practical; fade-fast 50/50ms; blanket 250ms inout.bold / 200ms in.practical. | [TOK] |
| Fluent | `Fade` 200ms easyEase, symmetric by default; variants: snappy 150ms, relaxed 250ms. | [CODE] |
| Apple | not stated (HIG suggests fades as reduced-motion substitutes) | [DOC] |
| Polaris | Backdrop fade-in 200ms (no easing given, so CSS default `ease`); popover opacity 100ms ease. | [CODE] |
| Spectrum | Underlay: 300ms ease-out in after a 160ms delay; 190ms ease-in out. S2 modal underlay 250ms in / 130ms out. | [CODE] |
| Primer | Overlay appear 200ms `(0.33,1,0.68,1)`; tooltip appear 100ms ease-in. | [CODE] |

### 1.3 Crossfade

| System | Value | Tag |
|---|---|---|
| M3 | `MaterialFadeThrough` 450ms (long1) emphasized; incoming starts at scale 0.92. | [CODE] MDC-Android |
| Atlassian | Icon cycle swap `iconography.enter/exit.cycle-up` 400ms `(0.65,0,0.35,1)` | [TOK] |
| Spectrum S2 | Under reduced motion, toasts crossfade via view transitions instead of moving | [CODE] `Toast.tsx` comment |
| Carbon, Fluent, Apple, Polaris, Primer | not stated | — |

### 1.4 Indicator move (tab or segmented indicator)

| System | Value | Tag |
|---|---|---|
| M3 | Tab indicator 250ms emphasized (`@material/web` approximation `(.3,0,0,1)`); no animation under reduced motion. | [CODE] |
| Carbon | No moving indicator in v11 tabs; border colour 70ms standard productive. | [CODE] |
| Atlassian | The indicator does not slide. It fades and nudges: enter 150ms out.bold with an 8px slide plus fade, exit 100ms in.practical. | [TOK] |
| Fluent | TabList indicator `transform` 300ms (durationSlow) decelerateMax; 0.01ms under reduced motion. | [CODE] |
| Apple | not stated | — |
| Polaris | not found | — |
| Spectrum | CSS: tabs indicator 130ms ease-in-out `(0.45,0,0.4,1)`. S2: Tabs and SegmentedControl indicator 200ms ease-out `(0,0,0.4,1)`, none under reduced motion. | [CODE] |
| Primer | SegmentedControl knob `inset` 200ms easeInOut `(0.6,0,0.2,1)`. The built CSS fallback is malformed: `var(--base-duration-200,[ object Object ])`. | [CODE] |

### 1.5 Reveal on view (scroll-triggered)

Not stated by any of the nine systems. The nearest guidance is Carbon choreography [DOC]: "staggering the entrance of table content by 20 ms significantly reduces the cognitive load", with a total cap of 500ms (see 1.11).

### 1.6 Line draw (stroke or path draw, e.g. checkmark)

| System | Value | Tag |
|---|---|---|
| M3 | Checkbox mark (transform/size of two bars, not a stroke draw): 350ms emphasized-decelerate on select, 150ms emphasized-accelerate on deselect. | [CODE] |
| Carbon | No checkbox transition in `@carbon/styles` checkbox SCSS (instant). | [CODE] |
| Atlassian | Covered only by `input-selection` (stroke and fill 150ms out.practical). | [TOK] |
| Fluent | not found (no transition in react-checkbox lib) | [CODE] |
| Apple | not stated | — |
| Polaris | True path draw: `stroke-dashoffset 2→0`, 150ms, **linear**. | [CODE] |
| Spectrum | Checkbox 130ms ease-in-out (opacity/transform, not a stroke draw). | [CODE] |
| Primer | Checkmark wipe via `clip-path`: in 80ms `(0.65,0,0.35,1)` after an 80ms delay; out 80ms. | [CODE] |

### 1.7 Surface or sheet enter and exit

| System | Surface | Enter | Exit | Tag |
|---|---|---|---|---|
| M3 | Dialog | 500ms emphasized (translateY −50px; container height 35%→100%) | 150ms emphasized-accelerate | [CODE] `@material/web` |
| M3 | Menu | 500ms emphasized | 150ms emphasized-accelerate | [CODE] |
| M3 | Snackbar | slide/fade-in 500ms (long2) emphasized | fade-out 250ms (medium1) | [CODE] MDC-Android |
| M3 | FAB show/hide | 500ms (long2) emphasized | 250ms (medium1) emphasized-accelerate | [CODE] MDC-Android |
| Carbon | Modal | 240ms entrance expressive (opacity + translate from −24px) | 240ms exit expressive | [CODE] |
| Carbon | Tooltip | 70ms standard productive | — | [CODE] |
| Carbon | `surface.contextual` (icon→tooltip/popover) | 110ms entrance expressive, scale 0.96→1 | exit expressive | [TOK] |
| Carbon | `surface.invoke` (button→modal/menu/popover) | 240ms standard expressive | same | [TOK] |
| Carbon | `surface.expand` (card→side panel) | 240ms standard productive | same | [TOK] |
| Carbon | Toast | moderate-02 240ms "toast" | — | [TOK] description |
| Atlassian | Popup/dropdown | 150ms out.practical, 8px slide + fade | 100ms in.practical, 4px | [TOK] |
| Atlassian | Modal | 250ms inout.bold, scale 95→100 | 200ms in.practical | [TOK] |
| Atlassian | Flag (toast) | 250ms out.bold | 200ms in.practical | [TOK] |
| Atlassian | Panel / side nav | 200ms out.expo | 200ms out.quart | [TOK] |
| Atlassian | Spotlight | 250ms inout.bold | 200ms in.practical | [TOK] |
| Atlassian | Blanket | 250ms | 200ms | [TOK] |
| Fluent | Dialog | 250ms (gentle) decelerateMid, scale 0.85→1 | 250ms accelerateMin | [CODE] |
| Fluent | Popover and menu | 400ms (slower) decelerateMid, fade + 10px slide | **none**: "There is no exit animation; the surface unmounts immediately." | [CODE] |
| Fluent | Drawer | small 250 / medium 300 / large 400 / full 500ms decelerateMid | same duration, accelerateMin | [CODE] |
| Fluent | `Scale` default | 250ms decelerateMax | 200ms accelerateMax | [CODE] |
| Fluent | Toast | `CollapseDelayed`: size 200ms, then opacity 400ms after a 200ms stagger | opacity 400ms, then size 200ms after a 400ms stagger | [CODE] |
| Apple | Sheets, popovers | not stated (system-provided) | — | — |
| Polaris | Modal | 200ms ease (fade-up) | same | [CODE] |
| Polaris | Popover | 100ms ease | same | [CODE] |
| Polaris | Toast | 400ms, timing overridden to ease-in on `--enter` (the class name is truncated in the build output) | 200ms ease-in | [CODE] |
| Polaris | Sheet | 300ms ease | same | [CODE] |
| Polaris | Tooltip | 50ms ease-out after a 100ms delay | — | [CODE] |
| Spectrum CSS | Modal | 250ms ease-out after a 160ms delay | 130ms ease-in | [CODE] |
| Spectrum CSS | Tray | 250ms `(0,0,0.4,1)` after a 160ms delay | 130ms `(0.5,0,1,1)` | [CODE] |
| Spectrum CSS | Popover and tooltip | 130ms ease-in-out | same | [CODE] |
| Spectrum S2 | Modal | 250ms after a 160ms delay | 130ms | [CODE] |
| Spectrum S2 | Popover and tooltip | 200ms | 200ms, curve `in` | [CODE] |
| Primer | Token | enter 300ms easeOut | exit 200ms easeIn | [TOK] |
| Primer | Overlay and Dialog (centre) | 200ms `(0.33,1,0.68,1)`, scale 0.5→1 | none in CSS | [CODE] |
| Primer | Side and bottom sheet | 250ms `(0.33,1,0.68,1)` | none in CSS | [CODE] |
| Primer | Tooltip | 100ms ease-in | — | [CODE] |

### 1.8 Expand/collapse (height track and chevron)

| System | Height track | Chevron | Tag |
|---|---|---|---|
| M3 | No accordion in `@material/web`. Dialog container height 500ms emphasized open / 150ms emphasized-accelerate close. | — | [CODE] |
| Carbon | Code: accordion content `max-block-size`/padding 110ms **entrance productive**. Token `surface.disclosure`: blockSize 150ms, entrance productive on enter, exit productive on exit. Doc: standard easing for "Expanding tiles and the sorting of table rows". | 110ms standard productive | [CODE]/[TOK]/[DOC] |
| Atlassian | Legacy `ResizingHeight`: 350ms `easeInOut` = `(0.15,1,0.3,1)`, an ease-out shape. Label enter via grid-column 150ms out.practical; exit 100ms in.practical. | `IconMotion.Rotate` 90° over 250ms (long) out.bold | [CODE]/[TOK] |
| Fluent | `Collapse` (used by AccordionPanel): size and opacity 200ms **easyEaseMax `(0.8,0,0.2,1)`**, symmetric | `transform 200ms ease-out` | [CODE] |
| Apple | not stated | not stated | — |
| Polaris | `Collapsible` max-height 100ms **ease-out `(0.19,0.91,0.38,1)`** | — | [CODE] |
| Spectrum | S2 Disclosure: height 150ms **default in-out `(0.45,0,0.4,1)`**, none under reduced motion | 150ms default | [CODE] |
| Primer | Token `stateChange`: 200ms **easeInOut `(0.6,0,0.2,1)`**, described as "toggles, expand/collapse" | — | [TOK] |

### 1.9 Carousel step

| System | Value | Tag |
|---|---|---|
| Fluent | `react-carousel` (Embla) `duration` default 25. That is Embla's unitless physics parameter, not ms; converting it to ms is not possible without Embla internals. Autoplay interval 4000ms. | [CODE] |
| M3, Carbon, Atlassian, Polaris, Spectrum, Primer, Apple | not stated (no carousel motion values found) | — |

### 1.10 Settle after release (snap or fling settle)

| System | Value | Tag |
|---|---|---|
| Apple | `interactiveSpring(response 0.15, dampingFraction 0.86, blendDuration 0.25)`, "intended for driving interactive animations"; WWDC23: "Bounce can also make sense… at the end of a gesture". `UIScrollView.DecelerationRate.normal` / `.fast` are documented, but their numeric values are not stated in the doc text. | [DOC] |
| M3 | Spring tokens (see 1.0); fast spatial for small components | [TOK]/[DOC] |
| Atlassian | `easing.spring` `linear()`, 2.4% overshoot; used on avatar hover 250ms | [TOK] |
| Others | not stated | — |

### 1.11 Stagger (interval and cap)

| System | Interval | Cap | Tag |
|---|---|---|---|
| M3 | Menu items: interval = (500 − 250)/n ms on open, i.e. items spread across a fixed window; close interval = (150 − initial delay − 50)/n | Implicit (fixed window) | [CODE] `menu.js` |
| Carbon | 20ms (table content) | "total time is still within 500 ms" | [DOC] choreography |
| Atlassian | `StaggeredEntrance` `delayStep = 50`; delay = ceil(ln(d + 1) · 50 · 1.5), where d = row + column distance from the top-left element (logarithmic) | None; logarithmic growth | [CODE] |
| Fluent | `Stagger` `itemDelay` 100ms (durationFaster), `itemDuration` 200ms. [DOC] "starting with larger gaps and gradually shortening them". | not stated | [CODE]/[DOC] |
| Apple, Polaris, Spectrum, Primer | not stated | — | — |

---

## 2. Systems covered

All nine are covered above: Material 3, Carbon, Atlassian, Fluent 2, Apple HIG + SwiftUI, Polaris, Spectrum (Spectrum CSS + S2), Primer, and IBM. IBM's brand-level guidance is qualitative, and its only numeric package is the legacy `@ibm/motion` (2018).

---

## 3. Exit versus enter

### Stated rules
- **Atlassian [DOC]**: "Entrances and exits are not symmetrical." "Exits should be shorter, faster, and less dramatic." Exits should "reduce the duration by 50ms or 100ms compared to the entrance." "Make exit motion faster than entrances so dismissed elements don't block someone's workflow." Legacy `@atlaskit/motion` [CODE] hard-codes `EXITING_MOTION_MULTIPLIER = 0.5`.
- **Carbon [DOC]**: no faster-exit rule. "if an element leaves the view but stays nearby, ready to reappear upon user action, use standard easing instead"; "reversing entrance motion signals cancellation".
- **Fluent [DOC]**: not stated. Code defaults: `Fade`, `Slide` and `Collapse` exit duration "Defaults to the `duration` param for symmetry".
- **M3**: doc pages on m3.material.io did not render for fetch (JS-only), so **any M3 stated rule is unverified**. MDC-Android Motion.md states only "duration should increase as the area/traversal of an animation increases".
- **Primer, Polaris, Spectrum, Apple**: not stated.

### Per-system exit/enter ratio table (exit ÷ enter, from paired values)

| System | Pair (enter → exit) | Ratio | Tag |
|---|---|---|---|
| M3 | Dialog 500 → 150 | 0.30 | [CODE] |
| M3 | Menu 500 → 150 | 0.30 | [CODE] |
| M3 | MaterialFade 400 → 150 | 0.375 | [CODE] |
| M3 | Checkbox 350 → 150 | 0.43 | [CODE] |
| M3 | Snackbar 500 → 250; FAB 500 → 250 | 0.50 | [CODE] |
| Carbon | Modal 240 → 240; all `surfaces` recipes share one duration | 1.00 | [CODE]/[TOK] |
| Atlassian | Popup, avatar, form message 150 → 100; tab indicator 150 → 100; label 150 → 100 | 0.67 | [TOK] |
| Atlassian | Modal, flag, spotlight, blanket 250 → 200 | 0.80 | [TOK] |
| Atlassian | Panel, side nav 200 → 200; icon fade 250 → 250 | 1.00 | [TOK] |
| Atlassian | Panel content 150 → 50 | 0.33 | [TOK] |
| Atlassian | Legacy motion package | 0.50 (fixed) | [CODE] |
| Fluent | Dialog 250 → 250; drawer; Fade/Slide/Collapse defaults | 1.00 | [CODE] |
| Fluent | `Scale` 250 → 200 | 0.80 | [CODE] |
| Fluent | Popover and menu 400 → none | 0 (no exit) | [CODE] |
| Primer | Tokens: enter 300 → exit 200 | 0.67 | [TOK] |
| Primer | Overlay, Dialog: 200/250 → none | 0 (no exit) | [CODE] |
| Polaris | Toast 400 → 200 | 0.50 | [CODE] |
| Polaris | Modal 200 → 200; popover 100 → 100; sheet 300 → 300 | 1.00 | [CODE] |
| Spectrum | Modal and tray 250 → 130 (CSS and S2) | 0.52 | [CODE] |
| Spectrum | Underlay 300 → 190 | 0.63 | [CODE] |
| Spectrum | Popover and tooltip (CSS 130/130; S2 200/200) | 1.00 | [CODE] |
| Apple | not stated | — | — |

[DERIVED] Across the paired surface values above (excluding the "no exit" zeros), the ratios span 0.30–1.00. They cluster at about 0.5 (M3 snackbar/FAB, Polaris toast, Spectrum modal, Atlassian legacy), about 0.67–0.8 (Atlassian tokens, Primer tokens), and 1.0 (Carbon, Fluent, Polaris modal). Only Atlassian states a rule, and that rule is subtractive (−50 or −100ms), not a ratio.

---

## 4. Reduced motion

| System | Behaviour | Tag |
|---|---|---|
| M3 | Removed per component: tab indicator returns the end state, no animation (`shouldReduceMotion()`); focus ring `animation:none`; slider label `transition-duration:0`. Doc-level guidance not retrieved (m3.material.io JS-only). No reduced-motion token twins in the token set. | [CODE] |
| Carbon | Removed: components set `transition: none` / `animation: none` under `prefers-reduced-motion: reduce` (modal, modal container, toggle, tooltip, overflow menu). [DOC] The overview page does not mention `prefers-reduced-motion`; it says "Always provide alternatives for interface state transitions". No reduced twins in `@carbon/motion`. | [CODE]/[DOC] |
| Atlassian | Zeroed or removed. [DOC] "Currently, when reduced motion is active, motion is off and instant." [CODE] Legacy util sets `animation: none; transition: none`; `IconMotion` sets `transition-duration: 0s` (the pose still changes); KeyframesMotion skips the exit and calls `onFinish` immediately; Resizing is suppressed. | [DOC]/[CODE] |
| Fluent | Near-zero: `DEFAULT_REDUCED_MOTION_ATOM = { duration: 1 }` (1ms) for motion atoms, which can define a custom `reducedMotion` override (substitution supported). CSS components use `transition-duration: 0.01ms`. [DOC] "Design for and include a 'no motion' setting". | [CODE]/[DOC] |
| Apple | Substituted. [DOC, HIG Accessibility] "reducing automatic and repetitive animations, including zooming, scaling, and peripheral motion": "Tightening animation springs to reduce bounce effects", "Tracking animations directly with people's gestures", "Avoiding animating depth changes in z-axis layers", "Replacing transitions in x-, y-, and z-axes with fades to avoid motion", "Avoiding animating into and out of blurs". | [DOC] |
| Polaris | Removed for the tooltip only (`animation:none`, 2 rules in the whole stylesheet); modal, popover, toast and collapsible are not gated. | [CODE] |
| Spectrum | Spectrum CSS: not handled (no `prefers-reduced-motion` in the modal/popover/tooltip/underlay/tray/tabs/switch/checkbox packages). S2: removed for Disclosure, Tabs, SegmentedControl, SideNav; Toast substitutes a crossfade. [DOC] "motion over large surface areas needs to support browser and system settings for reduced motion." | [CODE]/[DOC] |
| Primer | Removed: Overlay, Dialog, Tooltip and SegmentedControl animate only under `prefers-reduced-motion: no-preference` (opt-in); ToggleSwitch `transition: none`. Button, Checkbox and ActionList are not gated. No reduced twins in primitives. | [CODE] |
| IBM | not stated | — |

---

## 5. Press feedback

| System | Press-down | Release | Press scale | Latency budget | Tag |
|---|---|---|---|---|---|
| M3 | Ripple grows over 450ms `(0.2,0,0,1)` from 0.2 origin scale; touch delay 150ms before the press begins; minimum press 225ms. Switch handle grows to 28px over 100ms linear. | Ripple fades over 375ms linear; switch handle back over 250ms `(0.2,0,0,1)` | None (ripple, not scale). MDC-Android doc: pressed button shape/size uses the fast spatial spring and colour uses the fast effects spring. | not stated (150ms touch delay is a scroll-disambiguation wait, not a budget) | [CODE]/[DOC] |
| Carbon | Button 70ms entrance productive (all states) | same | none | [DOC] "Do user actions receive immediate feedback that's seen and felt?"; "Do micro-interactions use `ease-out` on user input?" (no number) | [CODE]/[DOC] |
| Atlassian | `button.pressed` 150ms out.practical; list item pressed 100ms; xshort 100ms "component press feedback" | not separately stated | none | [DOC] "Start motion immediately on interactions to avoid perceptible lags"; frequent motion "under 150ms" | [TOK]/[DOC] |
| Fluent | Button 100ms easyEase | same (symmetric transition) | none | not stated | [CODE] |
| Apple | not stated | not stated | not stated | not stated | — |
| Polaris | not found | — | none found | not stated | — |
| Spectrum | S2 `pressScale`: `perspective(max(h, w/3, 24)px) translate3d(0,0,-2px)` while pressed; default 150ms `(0.45,0,0.4,1)` | same 150ms | [DERIVED] scale = p/(p+2), where p = max(h, w/3, 24). Example: 32×96px button gives p = 32, scale = 0.941; a 24px control gives 0.923. [DOC] "the button scales down on the down state". | not stated | [CODE]/[DOC] |
| Primer | Button `:active` → `transition: none` (instant) | hover 80ms `(0.65,0,0.35,1)` | none | not stated | [CODE] |

---

## 6. Easing strength

### 6.1 Current curves per system and scheme

| System | Enter | Exit | Standard | Notes |
|---|---|---|---|---|
| M3 standard scheme | std-decelerate `(0,0,0,1)` | std-accelerate `(0.3,0,1,1)` | `(0.2,0,0,1)` | [TOK] |
| M3 emphasized | emph-decelerate `(0.05,0.7,0.1,1)` | emph-accelerate `(0.3,0,0.8,0.15)` | path (doc) / `(0.2,0,0,1)` (web token alias) / `(.3,0,0,1)` (web code) | [TOK]/[DOC]/[CODE] |
| M3 legacy | `(0,0,0.2,1)` | `(0.4,0,1,1)` | `(0.4,0,0.2,1)` | [TOK]; absent from MDC-Android's documented seven easings |
| Carbon productive | `(0,0,0.38,0.9)` | `(0.2,0,1,0.9)` | `(0.2,0,0.38,0.9)` | [TOK] |
| Carbon expressive | `(0,0,0.3,1)` | `(0.4,0.14,1,1)` | `(0.4,0.14,0.3,1)` | [TOK] |
| Atlassian | out.bold `(0,0.4,0,1)`; out.practical `(0.4,1,0.6,1)` | in.practical `(0.6,0,0.8,0.6)` | inout.bold `(0.4,0,0,1)` | [TOK]. "Bold" is the entrance curve and "practical" the interaction curve; no productive/expressive split by that name. |
| Fluent | decelerateMax/Mid/Min | accelerateMax/Mid/Min | easyEase / easyEaseMax | [TOK]; three strengths per direction |
| Polaris | ease-out `(0.19,0.91,0.38,1)` | ease-in `(0.42,0,1,1)` | ease `(0.25,0.1,0.25,1)` | [TOK] |
| Spectrum | `(0,0,0.4,1)` | `(0.5,0,1,1)` | `(0.45,0,0.4,1)` | [TOK]/[CODE] |
| Primer | easeOut `(0.3,0.8,0.6,1)` (components use `(0.33,1,0.68,1)`) | easeIn `(0.7,0.1,0.75,0.9)` | easeInOut `(0.6,0,0.2,1)`; hover = CSS ease | [TOK]/[CODE] |
| Apple | not stated as curves; springs (see 1.0) | — | default spring ζ = 1.0, response 0.55 | [DOC] |

### 6.2 Is the draft softer or stronger than the field? [DERIVED]

Metric (mine, not any system's): I sampled each cubic-bezier numerically. For enter curves I took progress at 25% and 50% of the duration and the time fraction to reach 90% progress (higher progress and earlier 90% mean a stronger front-load). For exit curves I took progress at 50% and 75% of the duration (lower means a stronger hold-then-accelerate). Script: Newton-free bisection on x(t), 60 iterations.

**Enter curves**

| Curve | y(0.25) | y(0.5) | t at 90% |
|---|---|---|---|
| **Draft `(0,0,0.2,1)` = M3 legacy-decelerate** | 0.58 | 0.84 | 0.60 |
| M3 standard-decelerate / Fluent decelerateMid `(0,0,0,1)` | 0.69 | 0.89 | 0.52 |
| M3 emphasized-decelerate | 0.83 | 0.95 | 0.36 |
| Carbon entrance productive | 0.44 | 0.73 | 0.73 |
| Carbon entrance expressive | 0.52 | 0.81 | 0.63 |
| Atlassian out.bold | 0.79 | 0.93 | 0.42 |
| Atlassian out.practical | 0.55 | 0.88 | 0.53 |
| Atlassian out.expo | 0.83 | 0.97 | 0.33 |
| Fluent decelerateMax | 0.85 | 0.97 | 0.32 |
| Fluent decelerateMin | 0.40 | 0.83 | 0.59 |
| Primer easeOut token | 0.53 | 0.83 | 0.60 |
| Primer component `(0.33,1,0.68,1)` | 0.58 | 0.87 | 0.54 |
| Polaris ease-out | 0.74 | 0.94 | 0.42 |
| Spectrum ease-out | 0.46 | 0.77 | 0.67 |
| CSS `ease-out` (reference) | 0.38 | 0.68 | 0.74 |

Median y(0.5) of the 14 field curves (excluding the draft and CSS) = 0.885. **The draft enter curve (0.84) is softer than the field median.** It is stronger than Carbon (both schemes), Spectrum, Primer's token and Fluent's Min, and weaker than M3 standard-decelerate, M3 emphasized-decelerate, Atlassian bold/expo, Fluent Max/Mid and Polaris.

**Exit curves**

| Curve | y(0.5) | y(0.75) |
|---|---|---|
| **Draft `(0.4,0,1,1)` = M3 legacy-accelerate** | 0.32 | 0.63 |
| M3 standard-accelerate | 0.37 | 0.67 |
| M3 emphasized-accelerate | 0.15 | 0.41 |
| Carbon exit productive | 0.38 | 0.66 |
| Carbon exit expressive | 0.39 | 0.67 |
| Atlassian in.practical | 0.19 | 0.50 |
| Fluent accelerateMax | 0.08 | 0.17 |
| Fluent accelerateMid | 0.11 | 0.31 |
| Fluent accelerateMin | 0.19 | 0.57 |
| Primer easeIn | 0.26 | 0.65 |
| Polaris ease-in (= CSS ease-in) | 0.32 | 0.62 |
| Spectrum ease-in | 0.28 | 0.59 |

Median y(0.5) of the 11 field exit curves (excluding the draft; Polaris counted once) = 0.26. **The draft exit (0.32) is softer than the field median.** It holds back less than Atlassian, Fluent (all three), M3 emphasized, Primer and Spectrum, and slightly more than M3 standard-accelerate and Carbon.

**Standard curves**

| Curve | y(0.25) | y(0.5) | y(0.75) |
|---|---|---|---|
| **Draft default `(0.2,0,0,1)` = M3 standard** | 0.61 | 0.88 | 0.98 |
| M3 legacy standard `(0.4,0,0.2,1)` | 0.24 | 0.78 | 0.96 |
| Carbon standard productive | 0.31 | 0.68 | 0.91 |
| Carbon standard expressive | 0.26 | 0.75 | 0.95 |
| Atlassian inout.bold | 0.41 | 0.86 | 0.97 |
| Fluent easyEase | 0.16 | 0.50 | 0.84 |
| Fluent easyEaseMax | 0.05 | 0.50 | 0.95 |
| Primer easeInOut | 0.10 | 0.70 | 0.96 |
| Polaris ease | 0.41 | 0.80 | 0.96 |
| Polaris ease-in-out | 0.13 | 0.50 | 0.87 |
| Spectrum ease-in-out | 0.14 | 0.61 | 0.93 |

**The draft default is the most front-loaded "standard" curve in the field.** It is more front-loaded than every other system's standard curve, and also more front-loaded than the draft's own enter curve: y(0.25) is 0.61 for the default against 0.58 for the enter. [DERIVED] So in the draft, the default role decelerates harder than the enter role.

### 6.3 Mixing legacy Material curves with M3's standard curve

- The draft's three curves are exactly M3 `legacy-decelerate (0,0,0.2,1)`, `legacy-accelerate (0.4,0,1,1)` and M3 `standard (0.2,0,0,1)` [TOK, `@material/web` latest].
- M3's own token set ships both families side by side, but with the "legacy" names. MDC-Android's documented curve system lists seven easings (standard ×3, emphasized ×3, linear) and does not list the legacy ones [DOC].
- The M3 pairing for `standard` is `standard-decelerate (0,0,0,1)` / `standard-accelerate (0.3,0,1,1)`.
- **Whether mixing legacy enter/exit with M3 standard is a documented or known pattern: not stated** in any source I could retrieve. I found no system that recommends it.

### 6.4 Which curve systems give a height track

| System | Height-track curve | Tag |
|---|---|---|
| Carbon | Entrance productive `(0,0,0.38,0.9)` on open (code and `surface.disclosure` token), exit productive on close (token). The doc says *standard* easing for expanding tiles, which conflicts. | [CODE]/[TOK]/[DOC] |
| Fluent | easyEaseMax `(0.8,0,0.2,1)`, symmetric, 200ms | [CODE] |
| Atlassian | Legacy: `(0.15,1,0.3,1)` (named easeInOut, behaves as a strong ease-out), 350ms | [CODE] |
| Polaris | Ease-out `(0.19,0.91,0.38,1)`, 100ms | [CODE] |
| Spectrum S2 | Default in-out `(0.45,0,0.4,1)`, 150ms | [CODE] |
| Primer | easeInOut `(0.6,0,0.2,1)`, 200ms (stateChange token) | [TOK] |
| M3 | Dialog container height uses emphasized (open) / emphasized-accelerate (close) | [CODE] |
| Apple | not stated | — |

[DERIVED] The split is about even: in-out/standard (Fluent, Spectrum S2, Primer, Carbon doc) against decelerate (Carbon code, Polaris, Atlassian legacy, M3 open).

---

## 7. Open / unverified register

1. **M3 documented guidance** (m3.material.io "Applying easing and duration", "Motion overview") renders client-side and returned only a title to WebFetch and a text proxy. Any M3 doc-stated pattern durations, exit rule, reduced-motion rule, or legacy-mixing position is **unverified**. M3 numbers here come from tokens and code only.
2. **M3 `emphasized`** has three non-identical representations: the doc path, the web token aliased to `(0.2,0,0,1)`, and the web code approximation `(.3,0,0,1)`. Which one a token layer should treat as "emphasized" is unresolved.
3. **SwiftUI `.snappy` / `.bouncy` numeric bounce** is not in the API reference. The WWDC23 transcript gives "around 15%" and "30%" only as illustrative bounce levels, not as preset values.
4. **`UIScrollView.DecelerationRate` numeric values** are not stated in the doc text retrieved.
5. **Primer motion docs page** was not found; Primer numbers come from primitives and `@primer/react` CSS only.
6. **Polaris motion docs**: the old URL redirects to shopify.dev and no motion guidance was located. Polaris React 13.9.5 was read; the newer Polaris web components were **not** checked.
7. **Fluent 2 docs** give no numbers; all Fluent values are v9 tokens and code. `@fluentui/tokens` is an alpha package (1.0.0-alpha.25), but its motion values match `motionTokens` in `@fluentui/react-motion@9.16.6`.
8. **Carbon internal inconsistencies**: the doc's 90–120ms micro range against the 70ms token; accordion code (110ms) against the `surface.disclosure` token (150ms); "standard" easing for expansion in the doc against entrance easing in code and token.
9. **Atlassian**: the docs comparison table appears to have Entry/Exit headers swapped (noted by the fetch summary). Semantic tokens are gated behind `platform-dst-motion-uplift` and apply to a limited set of components.
10. **Fluent carousel** `duration: 25` is in Embla units; no ms conversion attempted.
11. **Polaris toast enter** timing-function override: the class selector is truncated in my extraction (`--enter, …`), so whether ease-in applies to enter, exit or both is not fully verified.
12. **Primer SegmentedControl** built CSS fallback is malformed (`[ object Object ]` and a bare number list for easing). The rule works only if the primitives CSS variables are loaded. Observed defect, not investigated further.
13. **Reveal on view, carousel step and settle-after-release** are essentially undocumented across the field. Treat "not stated" here as a real gap, not a retrieval miss.
14. Settle times in 1.0 and 5 use a 2% approximation formula; they are not exact solutions.
15. The easing-strength metric in 6.2 is mine (sampled progress), not a system-published measure.

---

## 8. Sources (all accessed 2026-12-06)

**Material 3**
- https://registry.npmjs.org/@material/web/-/web-2.5.0.tgz (`tokens/versions/latest/sass/_md-sys-motion.scss`, `tokens/v0_192/_md-sys-motion.scss`, `internal/motion/animation.js`, `dialog/internal/animations.js`, `menu/internal/menu.js`, `ripple/internal/ripple.js`, `tabs/internal/tab.js`, `switch|checkbox|focus|slider/internal/*-styles.cssresult.js`)
- https://raw.githubusercontent.com/androidx/androidx/androidx-main/compose/material3/material3/src/commonMain/kotlin/androidx/compose/material3/tokens/MotionTokens.kt
- https://raw.githubusercontent.com/androidx/androidx/androidx-main/compose/material3/material3/src/commonMain/kotlin/androidx/compose/material3/tokens/StandardMotionTokens.kt
- https://raw.githubusercontent.com/androidx/androidx/androidx-main/compose/material3/material3/src/commonMain/kotlin/androidx/compose/material3/tokens/ExpressiveMotionTokens.kt
- https://raw.githubusercontent.com/androidx/androidx/androidx-main/compose/material3/material3/src/commonMain/kotlin/androidx/compose/material3/MaterialTheme.kt
- https://raw.githubusercontent.com/material-components/material-components-android/master/docs/theming/Motion.md
- https://raw.githubusercontent.com/material-components/material-components-android/master/lib/java/com/google/android/material/transition/MaterialFade.java (also `MaterialFadeThrough.java`, `MaterialSharedAxis.java`, `snackbar/BaseTransientBottomBar.java`, `floatingactionbutton/FloatingActionButtonImpl.java`)
- https://m3.material.io/styles/motion/easing-and-duration/applying-easing-and-duration (did not render)
- https://m3.material.io/styles/motion/overview/how-it-works (did not render)

**Carbon / IBM**
- https://unpkg.com/@carbon/motion@11.58.0/tokens/motion.tokens.json
- https://unpkg.com/@carbon/motion@11.58.0/tokens/surfaces.tokens.json
- https://registry.npmjs.org/@carbon/styles/-/styles-1.121.0.tgz (`scss/components/{modal,accordion,toggle,tabs,button,overflow-menu,structured-list,notification}`, `scss/utilities/_tooltip.scss`)
- https://carbondesignsystem.com/elements/motion/overview/
- https://carbondesignsystem.com/elements/motion/choreography/
- https://www.ibm.com/design/language/animation/overview/
- https://registry.npmjs.org/@ibm/motion (0.3.1 tarball: `README.md`, `dist/getCurve.js`, `dist/getDuration.js`)

**Atlassian**
- https://registry.npmjs.org/@atlaskit/tokens/-/tokens-20.15.0.tgz (`dist/esm/artifacts/themes/atlassian-motion.js`, `dist/esm/artifacts/tokens-raw/atlassian-motion.js`)
- https://registry.npmjs.org/@atlaskit/motion/-/motion-10.0.4.tgz (`dist/es2019/utils/{durations,curves,exiting-durations,reduce-motion-as-per-user-preference}.js`, `entering/*`, `resizing/*`)
- https://atlassian.design/foundations/motion
- https://atlassian.design/foundations/motion/applying-motion

**Fluent 2**
- https://registry.npmjs.org/@fluentui/tokens/-/tokens-1.0.0-alpha.25.tgz
- https://registry.npmjs.org/@fluentui/react-motion/-/react-motion-9.16.6.tgz (`lib/hooks/useAnimateAtoms.js`)
- https://registry.npmjs.org/@fluentui/react-motion-components-preview/-/react-motion-components-preview-0.15.11.tgz
- https://registry.npmjs.org/@fluentui/react-dialog/-/react-dialog-9.18.7.tgz; react-popover-9.14.11; react-menu-9.25.10; react-drawer-9.13.6; react-accordion-9.12.6; react-toast-9.8.6; react-tabs-9.12.7; react-switch-9.7.8; react-button (latest); react-carousel (latest)
- https://fluent2.microsoft.design/motion

**Apple**
- https://developer.apple.com/tutorials/data/design/human-interface-guidelines/motion.json (HIG Motion)
- https://developer.apple.com/tutorials/data/design/human-interface-guidelines/accessibility.json (HIG Accessibility)
- https://developer.apple.com/tutorials/data/documentation/swiftui/animation/default.json
- https://developer.apple.com/tutorials/data/documentation/swiftui/animation/spring(response:dampingfraction:blendduration:).json
- https://developer.apple.com/tutorials/data/documentation/swiftui/animation/interactivespring(response:dampingfraction:blendduration:).json
- https://developer.apple.com/tutorials/data/documentation/swiftui/animation/easeinout.json
- https://developer.apple.com/tutorials/data/documentation/swiftui/spring/init(duration:bounce:).json
- https://developer.apple.com/tutorials/data/documentation/swiftui/spring.json
- https://developer.apple.com/tutorials/data/documentation/swiftui/animation/{smooth,snappy,bouncy}.json and the `(duration:extrabounce:)` variants
- https://developer.apple.com/tutorials/data/documentation/uikit/uiscrollview/decelerationrate-swift.struct/normal.json (and `/fast.json`)
- https://developer.apple.com/videos/play/wwdc2023/10158/

**Polaris**
- https://registry.npmjs.org/@shopify/polaris-tokens/-/polaris-tokens-9.4.2.tgz (`dist/esm/src/themes/base/motion.mjs`)
- https://registry.npmjs.org/@shopify/polaris/-/polaris-13.9.5.tgz (`build/esm/styles.css`)
- https://polaris-react.shopify.com/design/motion (301 to https://shopify.dev/docs/api/polaris)

**Spectrum**
- https://registry.npmjs.org/@adobe/spectrum-tokens/-/spectrum-tokens-15.9.1.tgz
- https://registry.npmjs.org/@spectrum-css/tokens (16.0.2 tarball)
- https://registry.npmjs.org/@spectrum-css/{modal,popover,tooltip,underlay,tray,tabs,switch,checkbox} (latest tarballs; modal 7.2.0)
- https://registry.npmjs.org/@react-spectrum/s2/-/s2-1.9.0.tgz (`style/spectrum-theme.ts`, `src/{pressScale.ts,Modal.tsx,Popover.tsx,Tooltip.tsx,Disclosure.tsx,Tabs.tsx,SegmentedControl.tsx,Toast.tsx,Button.tsx}`)
- https://spectrum.adobe.com/page/motion/

**Primer**
- https://registry.npmjs.org/@primer/primitives/-/primitives-11.10.0.tgz (`src/tokens/base/motion/*.json5`, `src/tokens/functional/motion/motion.json5`, `dist/fallbacks/*/motion/motion.json`, `dist/css/functional/motion/*.css`)
- https://registry.npmjs.org/@primer/react/-/react-38.48.0.tgz (`dist/{Overlay,Dialog,SegmentedControl,ToggleSwitch,Button,TooltipV2,Checkbox,ActionList}/*.css`)
- https://primer.style/product/getting-started/foundations/motion/ (no motion content found)

---

## 9. Compact table: pattern × system → duration / curve

Abbreviations: dec = decelerate, acc = accelerate, ns = not stated, ⟶ = enter / exit. Tags as above; see sections 1.1–1.11 for provenance.

| Pattern | M3 | Carbon | Atlassian | Fluent 2 | Apple | Polaris | Spectrum | Primer |
|---|---|---|---|---|---|---|---|---|
| Micro state | 15ms linear (hover layer); switch 67ms linear / 250ms std [CODE] | 70ms entrance-prod (button), exit-prod (toggle) [CODE] | 50ms (list hover) / 150ms (button) out.practical [TOK] | 100ms easyEase (button) [CODE] | ns | 100–150ms ease-out [CODE] | 130ms ease-in-out (CSS); 150ms `(0.45,0,0.4,1)` (S2) [CODE] | 100ms ease [TOK]; 80ms `(0.65,0,0.35,1)` [CODE] |
| Fade | 400 emph-dec ⟶ 150 emph-acc (MaterialFade) [CODE] | 110ms (fast-02) [TOK]; modal 240 entrance-exp ⟶ 240 exit-exp [CODE] | 250 out.bold ⟶ 250 in.practical [TOK] | 200ms easyEase both [CODE] | ns | 200ms ease (backdrop) [CODE] | 300 ease-out ⟶ 190 ease-in (underlay) [CODE] | 200ms `(0.33,1,0.68,1)` [CODE] |
| Crossfade | 450ms emphasized (FadeThrough) [CODE] | ns | 400ms `(0.65,0,0.35,1)` (icon cycle) [TOK] | ns | ns | ns | ns | ns |
| Indicator | 250ms emphasized [CODE] | none (70ms colour) [CODE] | 150 out.bold ⟶ 100 in.practical (fade+nudge) [TOK] | 300ms decelerateMax [CODE] | ns | ns | 130ms ease-in-out (CSS); 200ms ease-out (S2) [CODE] | 200ms `(0.6,0,0.2,1)` [CODE] |
| Reveal on view | ns | 20ms stagger, ≤500ms total [DOC] | ns | ns | ns | ns | ns | ns |
| Line draw | 350 emph-dec ⟶ 150 emph-acc (mark) [CODE] | none [CODE] | 150ms out.practical [TOK] | ns | ns | 150ms linear dashoffset [CODE] | 130ms ease-in-out [CODE] | 80ms `(0.65,0,0.35,1)` +80ms delay [CODE] |
| Surface: dialog | 500 emph ⟶ 150 emph-acc [CODE] | 240 entrance-exp ⟶ 240 exit-exp [CODE] | 250 inout.bold ⟶ 200 in.practical [TOK] | 250 decMid ⟶ 250 accMin [CODE] | ns | 200 ease ⟶ 200 ease [CODE] | 250 ease-out (+160 delay) ⟶ 130 ease-in [CODE] | 200 `(0.33,1,0.68,1)` ⟶ none [CODE]; token 300 easeOut ⟶ 200 easeIn [TOK] |
| Surface: menu/popover | 500 emph ⟶ 150 emph-acc [CODE] | 110 entrance-exp (contextual) / 240 std-exp (invoke) [TOK] | 150 out.practical ⟶ 100 in.practical [TOK] | 400 decMid ⟶ none [CODE] | ns | 100 ease ⟶ 100 ease [CODE] | 130 ease-in-out both (CSS); 200 ⟶ 200 `in` (S2) [CODE] | 200 `(0.33,1,0.68,1)` ⟶ none [CODE] |
| Surface: tooltip | ns | 70ms std-prod [CODE] | (popup) 150 ⟶ 100 [TOK] | ns | ns | 50ms ease-out +100 delay [CODE] | 130 (CSS); 200 (S2) [CODE] | 100ms ease-in [CODE] |
| Surface: toast | 500 emph ⟶ 250 (snackbar) [CODE] | 240ms (moderate-02) [TOK desc.] | 250 out.bold ⟶ 200 in.practical (flag) [TOK] | size 200 + opacity 400, staggered [CODE] | ns | 400 ⟶ 200 ease-in [CODE] | ns | ns |
| Surface: drawer/sheet | ns | 240 std-prod (expand) [TOK] | 200 out.expo ⟶ 200 out.quart [TOK] | 250–500 decMid ⟶ same accMin [CODE] | ns | 300ms ease [CODE] | 250 (+160) ⟶ 130 (tray) [CODE] | 250 `(0.33,1,0.68,1)` ⟶ none [CODE] |
| Expand/collapse height | ns (no accordion) | 110ms entrance-prod [CODE]; 150ms token [TOK] | 350ms `(0.15,1,0.3,1)` (legacy) [CODE] | 200ms easyEaseMax both [CODE] | ns | 100ms ease-out `(0.19,0.91,0.38,1)` [CODE] | 150ms `(0.45,0,0.4,1)` (S2) [CODE] | 200ms `(0.6,0,0.2,1)` [TOK] |
| Chevron | ns | 110ms std-prod [CODE] | 250ms out.bold (rotate 90°) [CODE] | 200ms ease-out [CODE] | ns | ns | 150ms default (S2) [CODE] | ns |
| Carousel step | ns | ns | ns | Embla 25 (unitless); autoplay 4000ms [CODE] | ns | ns | ns | ns |
| Settle after release | springs: std fast spatial ζ 0.9 / k 1400 … expressive ζ 0.6 / k 800 [TOK] | ns | spring `linear()`, 2.4% overshoot [TOK] | ns | interactiveSpring 0.15s / ζ 0.86 [DOC] | ns | ns | ns |
| Stagger | (500−250)/n window (menu) [CODE] | 20ms, cap 500ms total [DOC] | ceil(ln(d+1)·75)ms, no cap [CODE] | 100ms interval, 200ms item [CODE] | ns | ns | ns | ns |
| Reduced motion | removed per component [CODE] | removed (none) [CODE] | off and instant [DOC] | 1ms / 0.01ms [CODE] | substitute (fades, tighter springs) [DOC] | tooltip only [CODE] | CSS: none; S2: removed / crossfade [CODE] | removed (opt-in animations) [CODE] |
| Exit ÷ enter | 0.30–0.50 [CODE] | 1.00 [CODE/TOK] | rule: −50/−100ms [DOC]; tokens 0.33–1.0 | 1.00 (0.8 Scale; 0 popover) [CODE] | ns | 0.5 (toast) / 1.0 [CODE] | 0.52 (modal) / 1.0 (popover) [CODE] | 0.67 [TOK]; 0 in code |

IBM is omitted from this table: its brand guidance has no UI values, and its only numeric source (`@ibm/motion` 0.3.1, 2018) computes durations from distance and size. The productive fade floor is ≈80ms and the expressive fade floor ≈130ms [TOK, legacy].
