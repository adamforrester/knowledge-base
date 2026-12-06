# Carousel — Claude run (single-agent)

**Run type: single-agent.** Claude only, run 2026-12-06 against `prompt.md` in this folder. There is no `external-agent.md`; no second agent has run the prompt. Every claim below was read from a primary source on 2026-12-06 (documentation page, published package source on npm/jsDelivr, or a theme's source on GitHub) unless it is marked **UNVERIFIED**. Where a claim is my reading of source code rather than a documented statement, it says "source reading". Nothing here was tested with a screen reader.

Tooling notes: m3.material.io and the Apple HIG pages render only their title to the fetch tool; Material 3 was read from the Material Components for Android docs and the Android Compose docs, and the HIG page-controls page from Apple's JSON data endpoint. The GitHub API was blocked for most repos; raw.githubusercontent.com and jsDelivr worked, so package presence/absence was checked by listing published package files on jsDelivr.

---

## 0. Survey table — who ships what (2026-12-06)

| System | Ships a carousel? | Evidence |
|---|---|---|
| W3C APG | Pattern (widget contract): basic, tabbed, grouped | https://www.w3.org/WAI/ARIA/apg/patterns/carousel/ (no page date; accessed 2026-12-06) |
| Material 3 | Yes — Android (MDC) and Compose; layouts multi-browse, uncontained, hero (start/center), full-screen | MDC docs `docs/components/Carousel.md` https://raw.githubusercontent.com/material-components/material-components-android/master/docs/components/Carousel.md ; Compose https://developer.android.com/develop/ui/compose/components/carousel (both accessed 2026-12-06) |
| Material Web (`@material/web` 2.5.0, 15 Jul 2026) | No component; carousel-item **tokens** only (`_md-comp-carousel-item.scss`) | jsDelivr file listing of `@material/web@2.5.0` (accessed 2026-12-06) |
| Carbon (core, `@carbon/react` 1.122.1) | No — no carousel file in the published package | jsDelivr file listing (accessed 2026-12-06) |
| Carbon for IBM.com (`@carbon/ibmdotcom-web-components` 2.65.0, published 2 Dec 2026) | Yes — `c4d-carousel`, a paged card carousel | `es/components/carousel/carousel.d.ts` and `carousel.js` on jsDelivr (accessed 2026-12-06) |
| AEM Core Components | Yes — Carousel v1, since Core Components 2.2.0 (Oct 2018) | https://experienceleague.adobe.com/en/docs/experience-manager-core-components/using/wcm-components/carousel (last updated 13 May 2026; accessed 2026-12-06) |
| AEM Edge Delivery Services | Yes — Carousel block in the Block Collection | `blocks/carousel/carousel.js` + `.css`, https://raw.githubusercontent.com/adobe/aem-block-collection/main/blocks/carousel/ (accessed 2026-12-06) |
| Spectrum 2 (`@react-spectrum/s2` 1.9.0) / React Aria Components (1.23.0, 2 Dec 2026) | No — only a `Slideshow` icon in S2; nothing in RAC | jsDelivr file listings (accessed 2026-12-06) |
| Fluent 2 (`@fluentui/react-carousel` 9.9.17, 24 Nov 2026) | Yes (React) — built on `embla-carousel` ^8.5.1 + `embla-carousel-autoplay` + `embla-carousel-fade` | npm registry metadata + `dist/index.d.ts` + `lib/` source on jsDelivr (accessed 2026-12-06) |
| Shopify Dawn 16.2.0 | Yes — `slideshow` section | https://raw.githubusercontent.com/Shopify/dawn/main/sections/slideshow.liquid (accessed 2026-12-06) |
| Shopify Horizon 4.5.0 | Yes — `slideshow` section + `slideshow.js` component | https://raw.githubusercontent.com/Shopify/horizon/main/sections/slideshow.liquid , `assets/slideshow.js` (accessed 2026-12-06) |
| Polaris (`@shopify/polaris` 13.9.5) | No | jsDelivr file listing (accessed 2026-12-06). Polaris web components not checked — **UNVERIFIED** |
| Primer (`@primer/react` 38.48.0) | No | jsDelivr file listing (accessed 2026-12-06) |
| Atlassian | No package named `@atlaskit/carousel` on npm | npm registry 404 (accessed 2026-12-06). Absence of a carousel elsewhere in Atlaskit **UNVERIFIED** |
| Embla Carousel 8.6.0 | Headless engine; zero ARIA in core | `embla-carousel@8.6.0/esm/embla-carousel.esm.js` — no `aria`/`role` strings; positions with `translate3d` (source reading, accessed 2026-12-06) |
| Swiper 14.5.0 (27 Nov 2026) | Engine with an A11y module | https://swiperjs.com/swiper-api (accessed 2026-12-06) |
| Splide 4.1.4 (last release 9 Nov 2022) | Engine, accessibility-first defaults | https://splidejs.com/guides/accessibility/ (accessed 2026-12-06) |
| Apple HIG | Page controls (the dots), not a carousel | https://developer.apple.com/tutorials/data/design/human-interface-guidelines/page-controls.json (accessed 2026-12-06) |

**Finding:** the product systems (Carbon core, Spectrum/React Aria, Polaris, Primer, Atlassian) ship none; Fluent is the one product system that does. Material ships it on Android/Compose but not on the web. Every marketing/CMS/commerce surface checked (Carbon for IBM.com, AEM Core, EDS, Dawn, Horizon) ships one. This matches the blocks-and-tiers run's placement (`_research/_inbound/2026-11-18-blocks-and-tiers/claude.md`).

---

## 1. Framing

A carousel shows a sequence of items in a fixed viewport and moves through them on request (and, sometimes, on a timer). APG's definition: "A carousel presents a set of items, referred to as slides, by sequentially displaying a subset of one or more slides" (APG carousel, accessed 2026-12-06, verbatim on a second fetch).

The field splits into **two genres that share a name**:

1. **Slideshow (one-up).** One slide fills the viewport; a picker shows position; optionally auto-rotates. Dawn and Horizon `slideshow`, AEM Core Carousel, EDS Carousel, APG's examples, Fluent with `groupSize={1}`.
2. **Rail / multi-item (n-up, paged).** Several items visible; next/previous moves a page; a status reads "1 / 3". Carbon for IBM.com `c4d-carousel` (card carousel, `pageSize`), Material 3 multi-browse/uncontained/hero, Fluent with `groupSize="auto"`, commerce "recommendations" rails.

Systems disagree on the carousel because (a) product systems refuse to ship it at all; (b) auto-rotation is contested at the research level (NN/g against, Baymard for desktop); (c) the slide picker has two ARIA shapes (tabs vs grouped buttons); (d) the substrate splits between native scroll-snap and JS transform engines.

What it isn't: Tabs (peer panels with labels, no motion — tabs.md); Pagination (navigation through a result set — pagination.md); a section (the carousel band is a page region that contains a carousel — 36).

## 2. Anatomy and parts

APG's terminology (accessed 2026-12-06): **slide**; **rotation control** ("starts and stops automatic rotation"); **next/previous slide controls**; **slide picker controls** ("often dots"). Container gets `aria-roledescription="carousel"`.

Field parts:
- **Root/region** — `role=region` (or `group`) + `aria-roledescription=carousel` + label (APG; Splide; Dawn line 30–32; EDS `block.setAttribute('role','region')`; Fluent `useCarousel` `role: 'region'`).
- **Viewport / track** — the clipping window and the moving strip (Fluent `CarouselViewport` + `CarouselSlider` with `role: 'group'`; Carbon for IBM.com `_containerNode` + `_contentsNode`).
- **Slide** — `role=group` + `aria-roledescription=slide` (basic/grouped) or `role=tabpanel` (tabbed). Fluent `CarouselCard` = `tabpanel`; Dawn/Splide = `group`+`slide`.
- **Previous / next** — native buttons (APG). Fluent `CarouselButton navType="prev"|"next"`.
- **Rotation control** — play/pause button. Fluent `CarouselAutoplayButton`; Dawn/Horizon pause/play; AEM "Play"/"Pause" labels.
- **Picker** — tabs (APG tabbed; Fluent `CarouselNav`=`tablist`, `CarouselNavButton`=`tab`; Splide pagination=`tablist`), grouped buttons (APG grouped; EDS indicator buttons in `nav`), thumbnails (Fluent `CarouselNavImageButton`; Horizon `thumbnails` style), counter (Dawn `counter`, Horizon `counter`, Carbon for IBM.com `formatStatus` → "1 / 3").
- **Live region** — wrapper with `aria-live` (APG; Splide track; Dawn `aria-live="polite"` + `aria-atomic="true"`; Carbon for IBM.com `_announcementNode`; Fluent `useAnnounce`).

Fluent's export list (9.9.17): `Carousel`, `CarouselAutoplayButton`, `CarouselButton`, `CarouselCard`, `CarouselNav`, `CarouselNavButton`, `CarouselNavContainer`, `CarouselNavImageButton`, `CarouselSlider`, `CarouselViewport`, `CarouselProvider` (dist/index.d.ts). It is the most decomposed compound API in the survey.

Material 3 anatomy (MDC docs): container + large/medium/small carousel items; no controls, no picker, no rotation in the documented anatomy. Navigation is scroll/swipe with `CarouselSnapHelper`.

## 3. Properties / API

Converged:
- **Active index, controlled/uncontrolled** — Fluent `activeIndex`/`defaultActiveIndex`/`onActiveIndexChange`; AEM "Active Item" (slide shown on load); Carbon for IBM.com `start` ("zero-based index of the left-most card").
- **Items per view / per page** — Fluent `groupSize: number | 'auto'` ("Recommended to set to '1' when using full page carousel cards"); Carbon for IBM.com `pageSize` / `--c4d--carousel--page-size` CSS custom property, auto from viewport; Compose `preferredItemWidth` / `itemWidth`.
- **Loop** — Fluent `circular` (default false).
- **Alignment** — Fluent `align: 'center'|'start'|'end'` (default `center`).
- **Drag** — Fluent `draggable` (default false).
- **Motion** — Fluent `motion: 'slide'|'fade'` (default slide); duration "not in milliseconds because Carousel uses an attraction physics simulation … Only values between 20-60 are recommended, 25 is the default."
- **Announcement formatter** — Fluent `announcement(index, totalSlides, slideGroupList)`; Carbon for IBM.com `formatStatus` (default `${currentPage} / ${pages}`) and `formatAnnouncement` (default "Slide N of M. Showing X items.").
- **Localised control labels** — Carbon for IBM.com `nextButtonText`/`prevButtonText`; AEM Accessibility tab (Label, Previous, Next, Play, Pause, Tablist); Swiper `prevSlideMessage`/`nextSlideMessage`; EDS `placeholders`.

Autoplay API — the divergence:

| Source | Default on? | Interval default | Pause on hover | Pause on focus | Stop on interaction |
|---|---|---|---|---|---|
| Fluent 9.9.17 | Only exists if `CarouselAutoplayButton` is rendered; button `initialState: false` (source) — but the doc comment says "If CarouselAutoplayButton is present, auto-play will default to true on mount" | `autoplayInterval` 4000 ms | yes, temporary (viewport `hasMouse`) | yes, temporary; "Will enable autoplay (if initialized) when focus exits viewport" | Embla `stopOnInteraction: true` |
| Embla Autoplay 8.6.0 | `playOnInit: true` | `delay: 4000` | `stopOnMouseEnter: false` | `stopOnFocusIn: true` | `stopOnInteraction: true` |
| Swiper 14.5.0 | opt-in module | `delay` 3000 | `pauseOnMouseEnter: false` | — | `disableOnInteraction: true` |
| Splide 4.1.4 | opt-in | — | `pauseOnHover` default on | `pauseOnFocus` default on | — |
| AEM Core | author setting; Design dialog sets default | "Transition Delay" (no default stated) | yes by default ("Disable automatic pause on hover" to turn off) | not stated | not stated |
| Dawn 16.2.0 | `auto_rotate` default **false** | `change_slides_speed` 3–9 s, step 2, default 5 | — | — | — |
| Horizon 4.5.0 | `autoplay` default **false**, only when `display_mode == 'full_frame'` | `autoplay_speed` 3–7 s, default 4 | `mouseenter` → `suspend` | **none found** in `slideshow.js` (source reading) | dragging calls `pause()` (sets `paused`) |
| EDS block | no autoplay at all | — | — | — | — |
| Carbon for IBM.com | no autoplay (no autoplay/interval code; the two `setTimeout`s are intersection/scroll debounces — source reading) | — | — | — | — |
| Material 3 (MDC/Compose) | no autoplay documented | — | — | — | — |

Fluent's doc-comment vs code conflict is worth flagging: the `useCarouselAutoplayButton_unstable` hook uses `useControllableState({ state: checked, defaultState: defaultChecked, initialState: false })` (lib source, accessed 2026-12-06), which reads as off-by-default unless `defaultChecked` is passed. Not runtime-tested — **UNVERIFIED** which one ships behaviourally.

## 4. States and variants

Runtime states: per carousel — **rotating / paused (temporary: hover, focus, hidden tab) / stopped (user)**; at-start / at-end (prev/next disabled when not looping — Dawn and EDS disable or hide; Carbon for IBM.com renders `pagesSince <= 1` logic, source reading); dragging (Horizon `dragging` attribute); single-slide (EDS `isSingleSlide = rows.length < 2` suppresses indicators and buttons). Per slide — **current / visible-not-current (n-up) / off-screen (inert)**. Per picker item — selected.

Variants: genre (slideshow vs rail), items-per-view, peek (Material hero "hinting at the next item in line"), layout (Material multi-browse/uncontained/hero/full-screen), picker style (Dawn dots/counter/numbers; Horizon none/dots/counter/thumbnails), appearance (Fluent `flat`|`elevated`), motion (slide/fade), arrow style (Horizon `icons_style`, default `arrows_large`).

## 5. Usage guidance (research)

- NN/g, Nielsen, *Auto-Forwarding Carousels and Accordions Annoy Users and Reduce Visibility*, 19 Jan 2013 — https://www.nngroup.com/articles/auto-forwarding/ (accessed 2026-12-06): a user missed a discount in a box rotating every 5 s, visible ~20% of the time; "I didn't have time to read it. It keeps flashing too quickly." Recommendation: change panels only when users request it.
- NN/g, Pernice, *Carousel Usability*, 14 Sep 2013, last reviewed 7 Aug 2026 — https://www.nngroup.com/articles/designing-effective-carousels/ (accessed 2026-12-06): five or fewer frames; no auto-advance on mobile; if auto-advancing, time it at about 3 words per second; dots are a weak cue; show count and current; signal more with arrows or a cut-off item; anything important must also appear elsewhere.
- Baymard, Scott, *Homepage Carousel*, 30 Apr 2019, updated 3 Apr 2025 — https://baymard.com/blog/homepage-carousel (accessed 2026-12-06): "carousel slides should autorotate on desktop sites (but not on mobile sites)"; rotate "after 5–7 seconds", up to 10 s for text-heavy slides; "Autorotation should be paused on hover"; stop when the user actively changes slides; ~33% of top US/EU ecommerce desktop sites have a carousel and 46% of homepage carousels have UX performance issues. The full guideline set is behind Baymard's paid access — only the public article was read.
- Apple HIG, Page controls — "More than about 10 dots are hard to count at a glance"; page controls "don't represent hierarchical or nonsequential page relationships"; "Use page controls on collections of full-screen pages."

**Divergence:** NN/g and Baymard agree on no autorotate on mobile, on timing in seconds-per-content, and that critical content must not live only in a carousel. They disagree on desktop autorotation: NN/g (2013) says user-initiated only; Baymard (2019/2025) recommends it on desktop because rotation spreads exposure and signals carousel-ness.

## 6. Accessibility

**APG contract (accessed 2026-12-06):**
- Rotation stops when keyboard focus enters: "automatic slide rotation stops when any element in the carousel receives keyboard focus. It does not resume unless the user activates the rotation control."
- "Stops rotating whenever the mouse is hovering over the carousel." (About This Pattern, verbatim.)
- "If present, the rotation control is the first element in the Tab sequence inside the carousel." (Keyboard Interaction, verbatim.)
- Prev/next/rotation controls don't move focus on activation.
- Container: `region` or `group`; `aria-roledescription="carousel"`; label via `aria-labelledby`/`aria-label`, which should **not** contain "carousel".
- Rotation control label changes with state ("Stop slide rotation" / "Start slide rotation"); it has **no `aria-pressed`**.
- Slide: `group` + `aria-roledescription="slide"`; name by label or position ("3 of 10"), since groups don't support `aria-setsize`/`aria-posinset`; the label should not contain "slide".
- Optional wrapper: `aria-atomic="false"`; `aria-live="off"` while rotating, `"polite"` when not.
- Tabbed: slides are `tabpanel` (no roledescription); pickers are `tab` in a `tablist` labelled e.g. "Choose slide to display"; Tabs pattern keyboard.
- Grouped: picker container `group` with label; pickers are buttons; current picker `aria-disabled="true"` (not `disabled`, so it stays reachable); grouped is the least keyboard-friendly because each picker is a Tab stop.

**WCAG 2.2:**
- SC 2.2.2 Pause, Stop, Hide (A) — moving content that starts automatically, lasts more than five seconds and sits in parallel with other content needs a mechanism to pause, stop or hide it; auto-updating content has no five-second exception. The Understanding doc says the mechanism "must provide the user with a means to pause that does not tie up the user or the focus so that the page cannot be used", and that "Having an animation stop only so long as a user has focus on it" is not a pause mechanism. The page does not mention carousels by name; it names "auto-advancing presentations". https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html (accessed 2026-12-06). **Implication (my reading):** hover-pause and focus-pause are not sufficient on their own; a visible rotation control is required whenever autoplay exists. Fluent satisfies this structurally — autoplay cannot exist without `CarouselAutoplayButton`.
- SC 2.5.7 Dragging Movements (AA) — the Understanding doc uses a draggable news-teaser carousel as its example; the fix is forward/backward buttons operable by single click/tap. Swipes are path-based and fall under SC 2.5.1, so a single-pointer alternative cannot itself be a swipe. https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html (accessed 2026-12-06).
- SC 2.3.3 Animation from Interactions (AAA) — "Motion animation triggered by interaction can be disabled…"; technique C39 is `prefers-reduced-motion`. https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html (accessed 2026-12-06).
- SC 2.4.11 Focus Not Obscured (Minimum) — not checked against a carousel-specific source. My reasoning only: in a peek/n-up rail, a focused card that is partly clipped by the viewport edge is obscured unless the engine scrolls it into view (Swiper `scrollOnFocus: true` default; Carbon for IBM.com `_handleScrollFocus`/`_handleFocus`). **Reasoning, not a sourced claim.**

**WAI carousels tutorial** (updated 13 Apr 2017) — https://www.w3.org/WAI/tutorials/carousels/animations/ (accessed 2026-12-06): pause on `mouseenter`, resume on `mouseleave`; pause on `focusin`, resume on `focusout`; update the play/pause button's content rather than replacing it (replacement loses focus); `aria-hidden` on the incoming slide during transition. **This conflicts with APG**, which says rotation does not resume after focus leaves unless the user activates the rotation control. Fluent follows the tutorial (resumes on focus exit); APG is the newer and normative-adjacent source.

**Field implementations:**
- Off-screen slides: Carbon for IBM.com toggles `inert` and `aria-hidden` as items cross `minIntersectionRatio = 0.75` (source comment: "As items cross the minIntersectionRatio `inert` and `aria-hidden` are toggled"); Fluent `CarouselCard` "non-active card content will be set to inert"; Splide sets `aria-hidden="true"` and `tabindex="-1"` on focusables in hidden slides (and warns `tabindex="0"` elements are not covered); EDS sets `aria-hidden` on non-current slides and `tabindex=-1` on their links (only `a` elements — source reading).
- Live region: Splide turns it off when autoplay starts and back on when paused (APG model). Dawn has `aria-live="polite"` + `aria-atomic="true"` on the slider. **Horizon renders `aria-live="polite"` statically on the slideshow and its JS never toggles it** (source reading — no `aria-live` reference in `slideshow.js`), so an autoplaying Horizon slideshow would announce every rotation. Not AT-tested.
- Picker semantics: Fluent and Splide are tabbed (tablist/tab, `aria-selected`, roving). EDS indicators are buttons in a `<nav aria-label="Carousel Slide Controls">` with `aria-current` on the active one — neither APG shape, and it adds a navigation landmark per carousel. Horizon picker controls are `<button>`s carrying `aria-selected` with no `tab` role (source reading of `snippets/slideshow-controls.liquid`); `aria-selected` is not a supported state on `button`.
- Rotation control as toggle: Fluent `CarouselAutoplayButtonProps = ToggleButtonProps & …`, i.e. a toggle button, which in Fluent renders `aria-pressed` — **inferred from the type, not runtime-checked; UNVERIFIED**. APG says the rotation control has no `aria-pressed` and changes its label instead.
- Rotation control first: AEM Core's Design dialog offers "Prepend control elements", which "places the controls before the carousel items to improve accessibility".
- Swiper A11y module defaults: `enabled: true`, `containerRole: null`, `containerRoleDescriptionMessage: null`, `itemRoleDescriptionMessage: null`, `slideRole: 'group'`, `slideLabelMessage: '{{index}} / {{slidesLength}}'`, `prevSlideMessage: 'Previous slide'`, `nextSlideMessage: 'Next slide'`, `scrollOnFocus: true`. So default Swiper gives slides `group` but no `aria-roledescription` on container or slide unless configured.
- Splide root: `region` unless the element is a `<section>`; `aria-roledescription="carousel"`; slides `group` + "slide"; labels "%s of %s".
- Reduced motion: Splide sets `speed`/`rewindSpeed` to 0 and does not start autoplay under `prefers-reduced-motion: reduce`. Horizon makes transitions instant (`const instant = prefersReducedMotion() || !animate`) but autoplay still starts if enabled (source reading — no other `prefersReducedMotion` use). EDS CSS sets `scroll-behavior: smooth` with no reduced-motion override in `carousel.css` (source reading).
- Hidden tab: Horizon suspends on `visibilitychange` when `document.hidden`.

## 7. Content guidelines

- Container label names the content, not the widget (APG: not "carousel"). Dawn's `accessibility_info` setting ("Describe the slideshow for those using screen readers", default "Slideshow about our brand") and AEM's "Label" field make the label an authored field.
- Slide labels: unique names preferred, else "N of M" (APG). AEM: "Set item's aria label to its title". EDS uses the slide's heading via `aria-labelledby`.
- NN/g: five or fewer frames; descriptive, recognisable labels; avoid ad-like content; vague link text kills scent ("Rewarding.Life.Style").
- Timing by content: NN/g ~3 words/second; Baymard 5–7 s, up to 10 s for text-heavy.
- Dawn caps slides at 5 (`"limit": 5` on the slide block).

## 8. Motion

- Fluent: Embla attraction physics, duration 20–60 (unitless), default 25; `slide` or `fade` (fade via `embla-carousel-fade`).
- Horizon: `viewTransition` import; instant under reduced motion.
- Splide: zero speed under reduced motion; drag and swipe transitions kept.
- Apple HIG: "Avoid animating page transitions during scrubbing … Use the animated scrolling transition only for tapping."
- WAI tutorial: hide the transitioning slide from AT during the transition.

## 9. Internationalization

- Horizon imports `getDirectionMultiplier` and `isRTL` in `slideshow.js` (source reading) — the drag/scroll math flips by direction.
- Fluent: Embla `direction` option threaded through `useEmblaCarousel` (source reading).
- Carbon for IBM.com and Fluent localise announcements through formatter functions; AEM through the Accessibility tab; EDS through `placeholders`; Dawn/Horizon through theme locale keys (`sections.slideshow.*`, `accessibility.slide_status`).
- The vault already holds "Carousels. Mirror swipe direction; auto-advance moves right-to-left" (13-internationalization-and-rtl).

## 10. Naming

Field names: Carousel (APG, Material, Carbon for IBM.com, AEM, EDS, Fluent); Slideshow (Dawn, Horizon section names; S2 icon); Swiper/Splide/Embla as engine names; "slider" colloquially (Fluent `CarouselSlider` is the moving track; Dawn's DOM id `Slider-…`). Collision: "Slider" is the form range control in every system.

## 11. Implementation notes

- **Substrate split.** Native scroll container + `scroll-snap-type: x mandatory` (EDS: `overflow: scroll clip`, `scroll-snap-align: start`, `scrollTo`); JS transform engines (Embla `translate3d`; Fluent via Embla; Swiper). Carbon for IBM.com uses a scroll container plus IntersectionObserver (source reading). Native scroll gives free touch momentum, keyboard scroll and find-in-page reach; JS engines give loop, fade and autoplay plugins.
- **CSS carousel primitives.** `::scroll-button()`, `::scroll-marker`, `::scroll-marker-group`, `:target-current` shipped in Chrome 135 (Chrome blog, 20 Mar 2025, https://developer.chrome.com/blog/carousels-with-css , accessed 2026-12-06). MDN browser-compat-data (accessed 2026-12-06): `::scroll-marker` and `::scroll-button` Chrome 135, Firefox false, Safari false; experimental, standard-track. MDN: a `scroll-marker-group` gives the scroller `tablist`/`tab` semantics (https://developer.mozilla.org/en-US/docs/Web/CSS/::scroll-marker , last modified 17 Apr 2026). Chrome blog: scroll buttons are real buttons; markers "reports like a tablist"; cyclic scrolling not yet available. No autoplay in the platform feature.
- **Inert off-screen content** is the convergent fix for focus wandering into invisible slides (Carbon for IBM.com, Fluent); Splide's `tabindex=-1` approach misses `tabindex="0"` elements by its own admission.
- **Equal-height cards** — Carbon for IBM.com carries `_setSameHeight` and selectors for card heading/eyebrow/footer to equalise card parts across the rail (source reading).
- **Engine maintenance.** Splide's last npm release is 4.1.4 (9 Nov 2022); Embla 8.6.0 (4 Apr 2025); Swiper 14.5.0 (27 Nov 2026) — registry metadata, accessed 2026-12-06.

## 12. Related

Tabs (APG's tabbed carousel reuses the Tabs pattern); Pagination (the counter/status); Button/Icon Button (controls); Toggle Button (Fluent's rotation control); Image; Card (Carbon for IBM.com carousel holds cards); Section (the band — Dawn/Horizon slideshow are sections; 36).

## 13. Field POV evolution

- 2013: NN/g against auto-forwarding.
- 2017: WAI tutorial (pause on hover/focus, resume on leave).
- 2018: AEM Core Carousel v1.
- APG pattern with basic/tabbed/grouped variants (page undated; copyright 2026).
- 2019 → 2025: Baymard pro-desktop-autorotation, updated 2025.
- 2024–2026: Fluent 2 React Carousel on Embla; autoplay only exists through a rendered control.
- Mar 2025: Chrome 135 ships CSS carousel primitives; not baseline as of Dec 2026.
- Commerce themes moved to autoplay **off by default** (Dawn `auto_rotate: false`; Horizon `autoplay: false`).

## 14. Sources (all accessed 2026-12-06)

- W3C APG Carousel pattern — https://www.w3.org/WAI/ARIA/apg/patterns/carousel/
- W3C WAI Carousels tutorial (13 Apr 2017) — https://www.w3.org/WAI/tutorials/carousels/ and /animations/
- WCAG 2.2 Understanding 2.2.2 — https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html
- WCAG 2.2 Understanding 2.5.7 — https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html
- WCAG 2.2 Understanding 2.3.3 — https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html
- Material Components for Android, Carousel docs — https://raw.githubusercontent.com/material-components/material-components-android/master/docs/components/Carousel.md
- Android Compose carousel — https://developer.android.com/develop/ui/compose/components/carousel
- `@material/web` 2.5.0 file listing — https://data.jsdelivr.com/v1/package/npm/@material/web@2.5.0/flat
- `@carbon/ibmdotcom-web-components` 2.65.0 — https://cdn.jsdelivr.net/npm/@carbon/ibmdotcom-web-components@2.65.0/es/components/carousel/carousel.d.ts and carousel.js
- `@carbon/react` 1.122.1 file listing — https://data.jsdelivr.com/v1/package/npm/@carbon/react@1.122.1/flat
- AEM Core Components Carousel — https://experienceleague.adobe.com/en/docs/experience-manager-core-components/using/wcm-components/carousel
- AEM Block Collection carousel — https://raw.githubusercontent.com/adobe/aem-block-collection/main/blocks/carousel/carousel.js and carousel.css
- `@fluentui/react-carousel` 9.9.17 — https://cdn.jsdelivr.net/npm/@fluentui/react-carousel@9.9.17/dist/index.d.ts and lib/components/*
- `embla-carousel-autoplay` 8.6.0 — https://cdn.jsdelivr.net/npm/embla-carousel-autoplay@8.6.0/esm/embla-carousel-autoplay.esm.js ; `embla-carousel` 8.6.0 esm
- Swiper API — https://swiperjs.com/swiper-api
- Splide accessibility guide — https://splidejs.com/guides/accessibility/
- Shopify Dawn slideshow — https://raw.githubusercontent.com/Shopify/dawn/main/sections/slideshow.liquid ; locales/en.default.schema.json
- Shopify Horizon slideshow — https://raw.githubusercontent.com/Shopify/horizon/main/sections/slideshow.liquid ; assets/slideshow.js ; snippets/slideshow-controls.liquid
- React Aria Components 1.23.0, `@react-spectrum/s2` 1.9.0, `@primer/react` 38.48.0, `@shopify/polaris` 13.9.5 — jsDelivr file listings
- NN/g auto-forwarding (19 Jan 2013) — https://www.nngroup.com/articles/auto-forwarding/
- NN/g carousel usability (14 Sep 2013, reviewed 7 Aug 2026) — https://www.nngroup.com/articles/designing-effective-carousels/
- Baymard homepage carousel (30 Apr 2019, updated 3 Apr 2025) — https://baymard.com/blog/homepage-carousel
- Apple HIG Page controls — https://developer.apple.com/tutorials/data/design/human-interface-guidelines/page-controls.json
- Chrome blog, CSS carousels (20 Mar 2025) — https://developer.chrome.com/blog/carousels-with-css
- MDN `::scroll-marker` (17 Apr 2026) — https://developer.mozilla.org/en-US/docs/Web/CSS/::scroll-marker ; MDN browser-compat-data `css/selectors/scroll-marker.json`, `scroll-button.json`

## Unverified / not checked

- Material 3 web guidelines (m3.material.io would not render): whether M3 guidance says anything about autoplay, controls or web.
- Fluent: whether autoplay is on or off on mount when `CarouselAutoplayButton` is rendered without `defaultChecked` (doc comment vs `initialState: false`); whether the rotation control renders `aria-pressed` (inferred from `ToggleButtonProps`).
- Horizon: no focus-pause and a static `aria-live="polite"` — source reading of `slideshow.js` and `slideshow.liquid`, not runtime- or AT-tested.
- Atlassian: absence beyond the missing `@atlaskit/carousel` package name.
- Polaris web components (2025): not checked.
- Baymard's paid guideline set — only the public article read.
- The SC 2.4.11 peek-card point is my reasoning, not a sourced claim.
