---
okf_version: "0.1"
type: component-brief
title: Carousel
description: The composed component that owns sequential display — a field-truth study of a component absent from almost every product system and present on every marketing and commerce platform. Covers the two genres sharing one name (the one-up slideshow and the paged multi-item rail), the auto-rotation contract (off by default, a visible rotation control whenever it exists, stop on focus without resuming, stop for good on any user navigation, never on mobile, never under reduced motion), the APG basic/tabbed/grouped shapes resolved to a tabbed picker or a status line, inert off-screen slides, the live region that goes quiet while rotating, the native scroll-snap versus JS-engine substrate, and the carousel-versus-carousel-band boundary (the mechanism is tier 2, the band is a section) — with the practice's defaults and the first use of the `slots` and `subcomponents` keys.
tags: [components, layout, composed]
category: Layout
status: stable
aliases: [slideshow, gallery, rail, scroller, swiper, slider (avoid)]
last-audited: 2026-12-06
timestamp: 2026-12-06
---

# Carousel

> Carousel is the catalogue's first brief written for the composed tier from the start, and the one component the field's two halves disagree about most plainly: the product systems we survey — Carbon core, Spectrum and React Aria, Polaris, Primer, Atlassian — ship none, while every marketing, CMS and commerce surface we checked ships one. That split is the section-surface signal 36 describes, and it is why we keep Carousel optional in a product core and mandatory in a commerce or brand catalogue. The brief turns on one rule and one boundary. **The rule: rotation is the user's, not the page's.** Auto-rotation ships off, exists only with a visible control that stops it, stops when keyboard focus enters, and never restarts by itself. **The boundary: a Carousel owns the sequencing behaviour; a carousel band is a section that contains one.** Heading, intro copy, "view all" link and surface belong to the band; previous, next, the picker, the rotation timer and the slide semantics belong to the Carousel (See 36-composition-tiers-and-sections).

---

## 1. Framing

A carousel shows an ordered set of items through a fixed viewport and moves through them on request. The W3C APG's definition is the cleanest: "A carousel presents a set of items, referred to as slides, by sequentially displaying a subset of one or more slides" (APG Carousel pattern, accessed 2026-12-06; run, `_research/_inbound/2026-12-06-component-carousel/claude.md` §1). That "one or more" hides the first thing a team has to decide, because **the field ships two genres under one name**:

- **Slideshow (one-up).** One slide fills the viewport, a picker shows position, and it may auto-rotate. Shopify Dawn and Horizon's `slideshow` sections, AEM Core Components' Carousel, the EDS Carousel block, both APG examples, and Fluent's `Carousel` with `groupSize={1}`. The PDP image gallery is this genre with a thumbnail picker.
- **Rail (multi-item, paged).** Several items are visible, previous and next move a page, and a status line reads "1 / 3". Carbon for IBM.com's `c4d-carousel` (a card carousel paged by `pageSize`), Material 3's multi-browse, uncontained and hero layouts, Fluent with `groupSize="auto"`, and every commerce recommendations row (run §0, §1).

**We treat them as two variants of one component, not two components**, because they share the region, the controls, the off-screen contract and the live region, and differ in the picker and in whether auto-rotation is even allowed (§3). Material and Carbon for IBM.com are the rail witnesses; the commerce themes are the slideshow witnesses; Fluent ships both through one `groupSize` prop.

**Who ships it is itself the finding.** Checked by package contents on 2026-12-06: `@carbon/react` 1.122.1, `@react-spectrum/s2` 1.9.0 (a `Slideshow` icon only), React Aria Components 1.23.0, `@primer/react` 38.48.0 and `@shopify/polaris` 13.9.5 carry no carousel; there is no `@atlaskit/carousel` package. Material ships one on Android and Compose but not on the web — `@material/web` 2.5.0 has carousel-item tokens and no component. Fluent 2 is the one product system that ships it, in React only (run §0). The marketing and commerce side — Carbon for IBM.com, AEM Core, EDS, Dawn, Horizon — all ship one.

What it *isn't*, and these are the boundaries the brief holds:

- **Not Tabs** — Tabs are labelled peer panels with no motion and no sequence; a tabbed carousel *borrows* the Tabs keyboard contract for its picker but is ordered, positional and may move (see tabs).
- **Not Pagination** — Pagination navigates a result set and is a `nav` of links; a carousel's "2 of 5" is a status, not a destination (see pagination).
- **Not a section** — a carousel band is a page region with a headline, intro and action that contains a Carousel. The Carousel cannot be a section because a section owns no behaviour beyond layout (See 36-composition-tiers-and-sections; `sections/_schema.md`).
- **Not a grid you couldn't fit** — if every item matters equally and the set is small, show them all in a Grid (see grid). A carousel hides content by construction, and the research on what users miss is the reason (§5).

Why systems disagree: whether to auto-rotate at all (NN/g against, Baymard for desktop), which picker semantics to use (APG offers tabbed and grouped and the field mixes them), whether the substrate is native scrolling or a JavaScript engine, and whether a product system should ship it at all.

## 2. Anatomy and parts

The APG names four parts — **slide**, **rotation control**, **next and previous slide controls**, and **slide picker controls** ("often dots") — inside a container carrying `aria-roledescription="carousel"` (APG, accessed 2026-12-06). The field adds a viewport, a status line and a live region. Fluent 2 ships the most decomposed compound API in the survey — `Carousel`, `CarouselViewport`, `CarouselSlider`, `CarouselCard`, `CarouselButton`, `CarouselAutoplayButton`, `CarouselNav`, `CarouselNavButton`, `CarouselNavImageButton`, `CarouselNavContainer` (`@fluentui/react-carousel` 9.9.17, 24 Nov 2026, `dist/index.d.ts`; run §2). Our parts:

- **Root** — the labelled container: `role=group` (our default, §6) or `region`, plus `aria-roledescription="carousel"` and an accessible name.
- **Viewport** — the clipping window. On the native substrate it is the scroll container with `scroll-snap-type`; on an engine it is the frame the track translates inside.
- **Track** — the strip of slides. Fluent's `CarouselSlider` (`role: 'group'`); EDS's `ul.carousel-slides`.
- **Slide** — one item: `role=group` + `aria-roledescription="slide"` + a name, or `role=tabpanel` when the picker is tabs (APG). Holds the filler — an Image, a Card, a text-and-button composition.
- **Previous / Next** — native `<button>`s with fixed, localised labels. Mandatory whenever there is more than one slide, because they are the WCAG 2.5.7 single-pointer alternative to dragging (§6).
- **Rotation control** — a play/pause `<button>`, **present if and only if auto-rotation exists** (Fluent's structural rule, which we adopt, §3).
- **Picker** — the position control: tabs (dots or numbers rendered as a `tablist`), thumbnails (also a `tablist`), or absent.
- **Status** — the "2 of 5" line. The rail's position indicator; also used by slideshows that drop the picker (Dawn's `counter` and Horizon's `counter` styles).
- **Live region** — the wrapper whose politeness switches with rotation (§6).

**Slots and subcomponents.** This is the first brief to carry the SCALES `slots` and `subcomponents` keys (See `components/_schema.md`). The one slot that takes catalogue components is **`slides`** — a repeating slot of `Carousel.Slide`, each of which takes a filler from an allow-list. The controls are **configuration** subcomponents: the parent renders them, so the consumer relabels or restyles but does not place them, because their order is part of the accessibility contract (rotation control first, §6). `Carousel.Slide` is **composable**: the consumer places it and fills it. The header — headline, intro, "view all" — is deliberately not a Carousel slot; it is a region of the carousel band (§12).

## 3. Properties / API

No substrate to inherit. The converged surface, with our defaults:

- **`variant`** — `slideshow` | `rail`. Default `slideshow`. It decides the picker default, whether `autoplay` is permitted, and what the status announces. Fluent expresses the same split through `groupSize: number | 'auto'`, recommending `1` "when using full page carousel cards" (run §3); we name it, because the accessibility contract differs and a number does not say so.
- **`label`** / **`labelledBy`** — required, one or the other. In a carousel band, `labelledBy` points at the band's headline (§6). The label names the content, never the widget: "Summer collection", not "Carousel" (APG).
- **`activeIndex` / `defaultActiveIndex` / `onActiveIndexChange`** — controlled and uncontrolled, as Fluent (`activeIndex`, `defaultActiveIndex`, `onActiveIndexChange`), AEM ("Active Item") and Carbon for IBM.com (`start`) all do (run §3). **Index, not key** — the opposite of our Tabs default (tabs §3). Slides are an ordered sequence whose position *is* their meaning ("3 of 5"), and they are rarely reordered at runtime; Tabs' mis-mapping risk comes from mutable peer collections. A slideshow whose slides are personalised per visitor should still key its React children.
- **`itemsPerView`** — rail only. `number` | `'auto'`, default `'auto'` (computed from a container-query breakpoint, as Carbon for IBM.com computes `pageSize` from the `--c4d--carousel--page-size` custom property). Next and previous move by a page, not an item.
- **`peek`** — rail only, default `true`: the next item is visibly cut off at the trailing edge. NN/g lists "an image cut off at the edge" as a cue that more content exists, and Material's hero layout is built on "hinting at the next item in line" (run §5, §2).
- **`loop`** — default `false`. Fluent's `circular` also defaults to false. We permit `true` only for an auto-rotating slideshow, where NN/g's advice to keep cycling rather than stop at the last frame applies (run §5). A looping rail has no end, so "3 of 3" stops meaning anything.
- **`autoplay`** — slideshow only. `false` (default) or `{ interval }`. **Auto-rotation exists only when the rotation control is rendered**: Fluent enforces this structurally ("CarouselAutoplayButton … must be present for auto-play to be enabled"), and we adopt it because it makes the WCAG 2.2.2 mechanism impossible to forget (§6). Dawn's `auto_rotate` and Horizon's `autoplay` both default to `false` (run §3).
- **`autoplay.interval`** — default `6000` ms, floor `5000` ms. The field's defaults run short: Swiper 3000, Embla and Fluent 4000, Horizon 4 s (range 3–7), Dawn 5 s (range 3–9). Baymard recommends 5–7 s, up to 10 s for text-heavy slides; NN/g recommends timing to about three words per second (run §3, §5). **Our floor is 5 s and our recommendation is to compute it from the slide's word count**; nothing in the field rotates slower than its readers read.
- **`picker`** — `tabs` | `thumbnails` | `none`. Default `tabs` for a slideshow, `none` for a rail (which shows a status instead). No grouped-buttons option (§6).
- **`motion`** — `slide` | `fade`, default `slide`. Fluent offers both (fade through `embla-carousel-fade`).
- **`swipe`** — default `true`. Free on the native substrate; an option on engines (Fluent's `draggable` defaults to `false`). Never a substitute for previous and next.
- **`formatStatus` / `formatAnnouncement`** — locale functions for the visible status and the spoken announcement, after Carbon for IBM.com (`formatStatus` → "1 / 3"; `formatAnnouncement` → "Slide N of M. Showing X items.") and Fluent's `announcement(index, totalSlides, slideGroupList)` (run §3).
- **Control labels** — `previousLabel`, `nextLabel`, `startRotationLabel`, `stopRotationLabel`, `pickerLabel`, localised defaults. AEM puts every one of these in an author-facing Accessibility tab (Label, Previous, Next, Play, Pause, Tablist), which is the right model for a CMS-authored carousel (run §6).

## 4. States and variants

**Runtime states — carousel level:**

- **rotating** — auto-advancing; live region off.
- **paused** — temporarily held by hover or a hidden browser tab, and resumes when the cause ends. Horizon suspends on `mouseenter` and on `visibilitychange` when the document is hidden (run §6). Hover-pause is a courtesy, not the 2.2.2 mechanism.
- **stopped** — the user has stopped rotation: with the rotation control, by moving focus into the carousel, or by navigating (previous, next, picker, swipe). **Stopped is terminal until the user presses Start** (APG; §6).
- **at-start / at-end** — non-looping only. Previous or next is disabled but stays focusable (`aria-disabled`, the Button rule — see button), so a keyboard user does not lose their place when the last press disables the control they are on.
- **dragging** — mid-gesture; clicks on slide content are suppressed (Horizon sets a `dragging` attribute and cancels the next click, run §4).
- **single-item** — one slide: render the slide with no controls, picker, status or region semantics. EDS does exactly this (`isSingleSlide = rows.length < 2`, run §4). Zero slides renders nothing and the band hides itself.

**Runtime states — per slide:** **current**; **visible** (a rail's other in-view items); **off-screen** — `inert` and hidden from assistive technology (§6). **Per picker item:** selected, plus the standard rest / hover / focus-visible.

**Intentional variants:**

- **variant** — slideshow | rail (§3).
- **itemsPerView and peek** — rail only.
- **picker** — tabs (dots or numbers), thumbnails, none. Dawn offers dots / counter / numbers (default counter); Horizon none / dots / counter / thumbnails (run §4).
- **motion** — slide | fade.
- **control placement** — overlaid on the media, or outside it. NN/g warns against controls on busy backgrounds and below a fold (run §5); our default places controls outside the media on rails and in a contrast-backed cluster on slideshows.
- **size** — no size axis of its own. The slide's filler and the band's layout set the size.

Material's four layouts (multi-browse, uncontained, hero, full-screen) are recorded as a **mobile-native reference**, not adopted variants: they are Android and Compose layout strategies with size-morphing items and no web counterpart (MDC Carousel docs; Android Compose carousel docs; run §2).

## 5. Usage guidance

- **Use a rail** for a browsable set where any item is as good as the next and the page cannot afford the height — recommendations, related products, category tiles, editorial card rows.
- **Use a slideshow** for a small set of peer media items where one at a time is the point — the PDP image gallery (thumbnail picker), a lookbook, a hero with two or three messages *if the business insists*.
- **Don't use a carousel** to hold anything a user must see. NN/g and Baymard agree that most users never see every slide and that anything important has to be reachable elsewhere (run §5). Don't use it for navigation (→ Nav items or Tabs), for a result set (→ Pagination), or to fit five promotions into the space of one — that is a content decision being deferred into a component.
- **Keep slideshows to five slides or fewer.** NN/g's limit is five; Dawn caps the slide block at five; Apple's HIG says more than about ten dots "are hard to count at a glance" (run §5, §7). Rails can be longer because their status, not a dot row, carries position.
- **Decision frameworks:**
  - **Carousel vs Grid** — *are the items peers the user should compare, and is the set small?* Show them all (see grid). A carousel trades discoverability for height.
  - **Carousel vs Tabs** — *does each item have a meaningful name the user would choose by?* Named peer panels are Tabs (see tabs); an ordered sequence of similar items is a carousel.
  - **Rail vs slideshow** — *is the user browsing or being shown?* Browsing is a rail; being shown is a slideshow.
  - **Autoplay or not** — *never on mobile, never under reduced motion, and on desktop only for a slideshow of three or fewer short messages where the business accepts that later slides will mostly go unseen anyway*. This is the brief's most contested call; §6 and §13 give both sides.

**Auto-rotation is where the research disagrees, and we take a side.** NN/g's position since 2013 is that panels should change only when users ask: in their study a discount in a box rotating every five seconds was visible about 20% of the time, and the user gave up — "I didn't have time to read it. It keeps flashing too quickly" (Nielsen, *Auto-Forwarding Carousels and Accordions Annoy Users and Reduce Visibility*, NN/g, 19 Jan 2013; run §5). Baymard's position, updated in 2025, is that "carousel slides should autorotate on desktop sites (but not on mobile sites)", because rotation spreads exposure and signals that the banner is a carousel at all (Scott, *Homepage Carousel*, Baymard, 30 Apr 2019, updated 3 Apr 2025; run §5). They agree on mobile, on pausing on hover, on stopping after interaction and on content-based timing. **Our default is off, because the cost of autoplay falls on the users with the least recourse** (motor, cognitive, low-literacy, screen-reader) and the benefit is exposure for slides the business could have placed elsewhere. When a client wants it, the contract in §6 makes it survivable.

## 6. Accessibility

Do not re-derive the button, Tabs or live-region theory (See 14-accessibility, 28-web-accessibility-implementation); what is specific to a carousel is the APG contract, the rotation rules and what happens to slides you can't see.

**The APG contract** (APG Carousel pattern, accessed 2026-12-06; run §6):

- **Container** — `region` or `group`, "depending on page structure"; `aria-roledescription="carousel"`; named by `aria-labelledby` or `aria-label`, and the name should not contain the word "carousel".
- **Slides** — `group` + `aria-roledescription="slide"`, named uniquely or by position ("3 of 10"), because `group` does not support `aria-setsize` / `aria-posinset`. The name should not contain "slide".
- **Controls** — native buttons; activating previous, next or rotation does not move focus. "If present, the rotation control is the first element in the Tab sequence inside the carousel."
- **Rotation control** — its label changes with its action ("Stop slide rotation" / "Start slide rotation"), and it has **no `aria-pressed`**.
- **Rotation rules** — the carousel "Stops rotating whenever the mouse is hovering over the carousel", and "automatic slide rotation stops when any element in the carousel receives keyboard focus. It does not resume unless the user activates the rotation control."
- **Live region** — an optional slides wrapper with `aria-atomic="false"` and `aria-live="off"` while rotating, `"polite"` when not.
- **Three shapes** — *basic* (previous/next only); *tabbed* (the picker is a `tablist` of `tab`s, each slide a `tabpanel` with no roledescription, Tabs keyboard model); *grouped* (the picker is a labelled `group` of buttons, the current one `aria-disabled="true"`). The APG itself calls grouped the least keyboard-friendly, since every picker button is a Tab stop.

**Our resolutions:**

- **Root role: `group` by default, `region` only when standalone.** A carousel almost always sits in a carousel band, and the band already owns the landmark decision — a named region with its headline (See 36-composition-tiers-and-sections; see section for the don't-over-landmark rule). A second `region` inside it adds a landmark per carousel. So the Carousel defaults to `role=group` and takes its name from the band's headline by `aria-labelledby`; it renders `region` only when placed outside a band. This is our position; the APG leaves it to "page structure", and Splide's default is `region` unless the element is a `<section>` (run §6).
- **Picker: tabbed, or none.** A slideshow's picker is a `tablist`, slides are `tabpanel`s, and the picker has roving tabindex with arrows, Home and End — the APG tabbed shape, which Fluent (`CarouselNav` = `tablist`, `CarouselNavButton` = `tab`, `CarouselCard` = `tabpanel`) and Splide both ship (run §6). Thumbnails are the same `tablist` with images (Fluent's `CarouselNavImageButton`). A rail drops the picker for a status line. **We don't ship grouped**: the APG calls it the least keyboard-friendly, and the field's attempts at it drift — EDS puts its indicator buttons in a `<nav>` (a navigation landmark per carousel) with `aria-current`, and Horizon's picker buttons carry `aria-selected` with no `tab` role, a state `button` does not support (source reading, run §6). The CSS scroll-marker primitives point the same way: a `scroll-marker-group` gives the scroller `tablist`/`tab` semantics (MDN, run §11).
- **Rotation stops on focus and stays stopped.** The APG and the WAI carousels tutorial disagree here. The tutorial (updated 13 Apr 2017) pauses on `focusin` and resumes on `focusout`; Fluent follows it, re-enabling autoplay "when focus exits viewport" (`useCarouselViewport` source, run §6). The APG says rotation "does not resume unless the user activates the rotation control". **We follow the APG.** WCAG's own Understanding document for 2.2.2 says "Having an animation stop only so long as a user has focus on it" is not a pause mechanism (run §6). Resume-on-blur means a keyboard user who tabs past a slide they wanted finds it gone when they tab back.
- **Rotation also stops for good on any user navigation** — previous, next, picker or swipe. Baymard recommends it, Embla's `stopOnInteraction` defaults to `true` and Swiper's `disableOnInteraction` to `true` (run §3, §5). Hover only pauses, because the pointer leaving is not a decision.
- **The rotation control is a plain button whose label flips**, per the APG — not a toggle button. Fluent's `CarouselAutoplayButton` is typed on `ToggleButtonProps`, which suggests `aria-pressed`; we have not confirmed what it renders and keep it in `notes.unverified`. Either way it fails our "label says what pressing does" rule.
- **Off-screen slides are `inert`.** Carbon for IBM.com toggles `inert` and `aria-hidden` as items cross a 0.75 intersection ratio, and Fluent's `CarouselCard` sets non-active content `inert` (run §6). `inert` takes the subtree out of the focus order and the accessibility tree in one attribute; Splide's per-element `tabindex="-1"` approach admits it misses `tabindex="0"` elements, and EDS only demotes links. **The practice default is `inert` on every slide outside the viewport.**
- **The live region goes quiet while rotating.** Polite when the user drives, off while auto-rotating, so a screen reader is not interrupted every six seconds. Splide does this, and so does the APG (run §6). Horizon renders `aria-live="polite"` statically and its script never toggles it (source reading, run §6) — the trap in shipped form.
- **Announcement content.** Slideshow: the slide's name and position ("Linen shirts, 2 of 5"). Rail: page and range ("Page 2 of 4, showing items 5 to 8"), after Carbon for IBM.com's "Slide N of M. Showing X items." The visible "2 / 5" stays visual; the spoken string is formatted for speech (Dawn hides its `/` from assistive technology with `aria-hidden`, run §2).
- **Focus into a peek.** In a rail, a partly visible card can take focus. The engine must scroll the focused item fully into view — Swiper's `scrollOnFocus` defaults to `true`, and Carbon for IBM.com handles focus across pages (run §6). This is our reading of SC 2.4.11 (Focus Not Obscured), not a sourced claim; it sits in `notes.unverified`.

**The WCAG criteria a carousel participates in:**

- **2.2.2 Pause, Stop, Hide (A).** Applies whenever auto-rotation exists. The criterion requires a mechanism to pause, stop or hide auto-updating content presented in parallel with other content, with no five-second exception for auto-updating information. Hover or focus pausing alone does not meet it (Understanding 2.2.2, accessed 2026-12-06; run §6).
- **2.5.7 Dragging Movements (AA).** Its Understanding document uses a draggable carousel as the worked example, and the fix is forward and backward buttons operable by a single tap. The alternative cannot itself be a swipe, because a swipe is a path-based gesture under 2.5.1 (run §6). Hence previous and next are mandatory, not decorative.
- **2.5.1 Pointer Gestures (A)** — covers swipe navigation.
- **2.3.3 Animation from Interactions (AAA)** and `prefers-reduced-motion` — §8.
- **4.1.2 Name, Role, Value**, **2.1.1 Keyboard**, **2.4.3 Focus Order** (rotation control first), **1.4.11 / 2.4.13** (control and focus contrast over media), **2.4.11** (§above).

**Mobile.** 17 already requires every carousel to carry a `value` ("Page X of N"), increase and decrease actions, and a live region on native platforms (See 17-accessibility-annotation-contract). The web projection of that annotation is the status line, previous/next and the polite live region above.

## 7. Content guidelines

- **Label the content, not the widget.** "New arrivals", "Customer stories" — never "Carousel" or "Slideshow" (APG). Dawn's default description, "Slideshow about our brand", breaks the spirit of that rule in its own placeholder (run §6); the APG names only "carousel", and extending it to "slideshow" is our reading. In a band, the band's headline is the label.
- **Name slides uniquely when you can.** A product name or the slide's headline beats "3 of 5" (APG). AEM's "Set item's aria label to its title" and EDS's use of the slide heading make this cheap in a CMS (run §6, §7).
- **Rotation control labels state the action**: "Stop slide rotation" / "Start slide rotation". Not "Pause carousel", not an icon with no name.
- **Previous and next name the unit**: "Previous slide" / "Next slide" for a slideshow, "Previous page" / "Next page" for a rail — Swiper's defaults are "Previous slide" / "Next slide" (run §6).
- **One message per slide, short enough to read at the interval.** About three words per second (NN/g); Baymard allows up to ten seconds for text-heavy slides. If a slide needs longer, it is not a carousel slide.
- **Clear calls to action.** NN/g's vague-link example ("Rewarding.Life.Style") is still the anti-pattern; a slide's CTA follows the Button and Link content rules (see button, link).
- **No ad-like content.** Users skip what looks like advertising (NN/g; run §7).
- **Empty pattern:** zero slides renders nothing, and the band's content model should make the slides region required. One slide renders as a static item with no controls.

## 8. Motion and transition

- **Transitions.** A slide transition takes the system's spatial-transition duration and standard easing tokens; the run found no field figure worth adopting, so we set no carousel-specific number (See 18-motion-foundations, 19-motion-implementation-web). Fluent replaces durations with Embla's attraction physics — a unitless value, "Only values between 20-60 are recommended, 25 is the default" — which is why an engine carousel's motion cannot be tokenised in milliseconds (run §3). Fade is the calmer alternative for full-bleed slideshows.
- **During the transition**, hide the incoming slide from assistive technology until it settles (WAI carousels tutorial; run §6), so a screen reader doesn't read two slides at once.
- **Scrubbing.** Apple's HIG: "Avoid animating page transitions during scrubbing … Use the animated scrolling transition only for tapping" (run §8). Rapid previous/next presses should jump, not queue animations.
- **Reduce-motion contract.** Under `prefers-reduced-motion: reduce`: transitions are instant, **and auto-rotation does not start**. Splide does both — it sets speed to zero and does not start autoplay (run §6). Horizon makes transitions instant but still starts autoplay if enabled (source reading, run §6); EDS's carousel CSS sets `scroll-behavior: smooth` with no reduced-motion override (run §6). An instant rotation is still motion: the page changes under the reader every few seconds. Swipe keeps its 1:1 tracking, since that motion is the user's own.
- **Hidden tab.** Suspend the timer when `document.hidden` (Horizon) so the user does not return to slide four of five.

## 9. Internationalization

- **RTL mirrors the sequence.** In RTL the first slide sits at the inline-start (right), next moves leftward, the previous/next arrow icons swap, and auto-advance moves right-to-left — 13 already says so (See 13-internationalization-and-rtl). Keyboard arrows in the tabbed picker follow logical direction, as in Tabs (see tabs §9).
- **The native substrate mirrors for free.** A scroll-snap container under `dir="rtl"` scrolls from the right with no extra code. Engines need the direction passed in: Horizon's `slideshow.js` imports `getDirectionMultiplier` and `isRTL`, and Fluent passes a `direction` option to Embla (source reading, run §9).
- **Announcements and status are locale functions**, not concatenated strings — "2 of 5" is word-order-sensitive. Carbon for IBM.com's `formatStatus` / `formatAnnouncement` and Fluent's `announcement` are the precedent; AEM localises through its Accessibility tab and Dawn through theme locale keys (run §9).
- **Text expansion** hits overlaid slide copy hardest: a German headline over a fixed-ratio image overflows where English fit. Overlaid copy needs a text-expansion budget on the band's content model, or copy below the media (Dawn's `show_text_below`, run §4).

## 10. Naming

**`Carousel`** — APG, Material, Carbon for IBM.com, AEM, EDS and Fluent all use it, and so do we. Aliases consumers reach for: **Slideshow** (Shopify's section name; we use it as the name of the one-up variant), **Gallery** (the PDP image use), **Rail** (the multi-item variant; also "scroller", "shelf"), and engine names — **Swiper**, **Splide**, **Embla** — which designers often use for the whole component.

**Avoid "slider".** It is the colloquial name for a carousel in agency and WordPress vocabulary, Fluent uses `CarouselSlider` for the moving track, and Dawn's DOM ids say `Slider-…` (run §10) — but **Slider is the catalogue's range form control** (see slider). An agent asked for "a slider" must not have to guess. We map "slider (carousel sense)" as an alias and the catalogue never uses it as a name.

Subcomponent names follow Fluent's shape, trimmed: `Carousel`, `Carousel.Slide`, `Carousel.Previous`, `Carousel.Next`, `Carousel.RotationControl`, `Carousel.Picker`, `Carousel.Status`.

## 11. Implementation notes

- **Substrate: native scroll-snap for rails, an engine where a slideshow needs it.** The EDS block is the clean native example — a flex scroller with `scroll-snap-type: x mandatory`, `overflow: scroll clip`, `scroll-snap-align: start`, and `scrollTo` for the buttons (run §11). Native scrolling gives touch momentum, trackpad and keyboard scrolling, RTL and find-in-page reach without code. JavaScript engines (Embla positions with `translate3d`; Fluent wraps Embla; Swiper) give loop, fade and timed autoplay (run §11). **Our default is native for rails and an engine only when a slideshow needs fade, loop or autoplay.** The API in §3 is the same on both; the substrate is an implementation detail.
- **Engines don't make it accessible.** Embla's core contains no ARIA at all (source reading of `embla-carousel` 8.6.0, run §0). Swiper's A11y module is on by default but leaves `containerRole`, `containerRoleDescriptionMessage` and `itemRoleDescriptionMessage` null, so out of the box it gives no carousel or slide roledescription. Embla's Autoplay plugin defaults to `playOnInit: true` (run §3, §6). **The DS owns the ARIA, the defaults and the rotation rules; the engine only moves pixels.** Splide has the best accessibility defaults of the three but has not released since 4.1.4 (9 Nov 2022), which is a maintenance risk to weigh (run §11).
- **CSS carousel primitives are progressive enhancement, not a substrate.** `::scroll-button()`, `::scroll-marker`, `::scroll-marker-group` and `:target-current` shipped in Chrome 135 (Chrome blog, 20 Mar 2025); MDN's compatibility data shows Firefox and Safari without support, flagged experimental, as of 2026-12-06 (run §11). The browser gives the buttons real button semantics and the markers tab-like semantics, which matches our tabbed-picker default. It has no autoplay and no looping. Use it where present; don't depend on it.
- **`inert` beats per-element tabindex** for off-screen slides (§6). An IntersectionObserver on the viewport is the convergent way to know what is off-screen (Carbon for IBM.com, EDS, Horizon; run §6).
- **Equal-height cards in a rail** — Carbon for IBM.com equalises card headings, eyebrows and footers across the row (`_setSameHeight`, run §11). Prefer CSS subgrid on the slide where the card supports it (see card, grid); the JavaScript fallback is a resize-observer chore.
- **Media loading.** Slides beyond the first page are lazy-loaded images (see image), with the frame reserved so the rail doesn't jump. The first slideshow image is the band's largest contentful paint candidate and must not be lazy.
- **Controls over media need a contrast backing.** Arrow buttons and dots over a photograph need their own surface token to pass 1.4.11. NN/g's warning about controls on busy backgrounds is the same point from usability (run §5).
- **Rotation control first in the DOM.** AEM Core offers "Prepend control elements", which places the controls before the items "to improve accessibility" (run §6) — the APG's first-Tab-stop rule as an author setting. We make it the only order.

## 12. Related and alternative components

- **Composes with:** Button (previous, next, rotation control — see button), Icon (arrows, play/pause — see icon), Image (slide media, thumbnails — see image), Card (rail items — see card), Text and Link (slide copy and CTA — see text, link), Badge and Tag (slide overlays).
- **Borrows the contract of:** Tabs, for the picker — `tablist`/`tab`/`tabpanel`, roving tabindex, automatic activation (see tabs).
- **Contained by:** the **carousel band** section (headline, intro, "view all" link, surface; the band names the carousel and owns the landmark — See 36-composition-tiers-and-sections, `sections/_schema.md`), the **recommendations** and **category links** sections in their carousel layout option, and the PDP template's gallery region (See 36-composition-tiers-and-sections).
- **Alternative to:** Grid (show everything — see grid), Tabs (named peer panels — see tabs), Pagination (a result set — see pagination), a static hero (one message, no rotation).
- **Supersedes:** hand-rolled jQuery-era sliders and per-campaign autoplay banners with no rotation control.
- **Superseded by:** a Grid or a static hero whenever the item count drops to what fits.

(The first brief written against the composed-tier `slots` and `subcomponents` keys; tabs and pagination name it as an alternative and point here. The band that contains it is a section, briefed under `sections/` when the second-wave section briefs land.)

## 13. Field POV evolution

1. **Against, then measured.** NN/g's 2013 articles set the field's scepticism — auto-forwarding reduces visibility and annoys users (Nielsen, Jan 2013), and good carousels are few-framed, user-driven and clearly signalled (Pernice, Sep 2013, last reviewed 7 Aug 2026). Baymard's 2019 study, updated in 2025, reopened desktop autorotation with conditions. The research has converged on mobile and on the conditions; desktop autoplay remains the live disagreement.
2. **From jQuery plugins to accessible engines to platform primitives.** The WAI tutorial (2017) codified pause-on-hover-and-focus; the APG then specified basic, tabbed and grouped shapes with the stricter no-resume rule; Splide built accessibility in as defaults; Fluent 2 (React) built a full compound API on Embla; and Chrome 135 (Mar 2025) shipped CSS scroll buttons and markers. The CSS route is Chrome-only as of December 2026.
3. **Autoplay moved behind a control.** Fluent makes autoplay impossible without a rendered rotation control. Shopify's reference themes moved to autoplay **off** by default (Dawn `auto_rotate: false`; Horizon `autoplay: false`, available only on full-frame slideshows). Authoring platforms are converging on the rule this brief adopts.
4. **Product systems still decline it.** Spectrum, Carbon core, Polaris, Primer and Atlassian ship none as of December 2026, and Material ships it only on Android and Compose. That isn't drift. It confirms that the carousel is a section-surface component (See 36-composition-tiers-and-sections).

## 14. Sources cited

Single-agent run, `_research/_inbound/2026-12-06-component-carousel/` (`prompt.md`, `claude.md`; Claude only, 6 December 2026, no external-agent half). Every source below was read on **2026-12-06**; package versions are the published versions on that date.

- **W3C WAI-ARIA APG** — Carousel pattern (basic, tabbed, grouped; rotation rules; roles and properties), https://www.w3.org/WAI/ARIA/apg/patterns/carousel/ (undated page).
- **W3C WAI Carousels tutorial** (updated 13 Apr 2017) — https://www.w3.org/WAI/tutorials/carousels/ and `/animations/` (resume-on-focusout; hide the transitioning slide).
- **WCAG 2.2** (W3C Recommendation) — Understanding SC 2.2.2, https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html ; SC 2.5.7, https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html ; SC 2.3.3 (AAA, technique C39), https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html .
- **Material 3** — Material Components for Android Carousel docs (multi-browse, uncontained, hero, full-screen; `CarouselSnapHelper`), https://raw.githubusercontent.com/material-components/material-components-android/master/docs/components/Carousel.md ; Compose `HorizontalMultiBrowseCarousel` / `HorizontalUncontainedCarousel`, https://developer.android.com/develop/ui/compose/components/carousel ; `@material/web` 2.5.0 (15 Jul 2026), tokens only. m3.material.io would not render.
- **Carbon for IBM.com** — `@carbon/ibmdotcom-web-components` 2.65.0 (2 Dec 2026), `es/components/carousel/carousel.d.ts` and `carousel.js` via jsDelivr (`pageSize`, `formatStatus`, `formatAnnouncement`, `inert` + `aria-hidden` at 0.75 intersection, no autoplay). **Carbon core** — `@carbon/react` 1.122.1, no carousel.
- **AEM Core Components** — Carousel v1 (since Core Components 2.2.0, Oct 2018; page updated 13 May 2026), https://experienceleague.adobe.com/en/docs/experience-manager-core-components/using/wcm-components/carousel (autoplay, pause on hover, Accessibility tab, Prepend control elements).
- **AEM Edge Delivery Services** — Block Collection carousel, https://raw.githubusercontent.com/adobe/aem-block-collection/main/blocks/carousel/carousel.js and `carousel.css` (scroll-snap, no autoplay, `nav` indicators, single-slide suppression).
- **Microsoft Fluent 2** — `@fluentui/react-carousel` 9.9.17 (24 Nov 2026) on `embla-carousel` ^8.5.1, `dist/index.d.ts` and `lib/components/*` via jsDelivr (compound API, `groupSize`, `circular`, `autoplayInterval` 4000, autoplay only with `CarouselAutoplayButton`, tabbed nav, inert cards, resume on focus exit).
- **Adobe Spectrum / React Aria** — `@react-spectrum/s2` 1.9.0 and `react-aria-components` 1.23.0 (2 Dec 2026): no carousel.
- **Shopify** — Dawn 16.2.0 `sections/slideshow.liquid` (`auto_rotate` false, 3–9 s default 5, five-slide limit, dots/counter/numbers), https://raw.githubusercontent.com/Shopify/dawn/main/sections/slideshow.liquid ; Horizon 4.5.0 `sections/slideshow.liquid`, `assets/slideshow.js`, `snippets/slideshow-controls.liquid` (`autoplay` false, 3–7 s default 4, hover and hidden-tab suspend, RTL multiplier, static `aria-live`), https://raw.githubusercontent.com/Shopify/horizon/main/ ; Polaris `@shopify/polaris` 13.9.5: no carousel.
- **GitHub Primer** `@primer/react` 38.48.0: no carousel. **Atlassian**: no `@atlaskit/carousel` package.
- **Embla Carousel** 8.6.0 (core: no ARIA, `translate3d`; Autoplay plugin defaults `delay: 4000`, `playOnInit: true`, `stopOnFocusIn: true`, `stopOnInteraction: true`, `stopOnMouseEnter: false`), via jsDelivr.
- **Swiper** 14.5.0 (27 Nov 2026) — https://swiperjs.com/swiper-api (A11y module defaults; Autoplay `delay` 3000, `disableOnInteraction` true, `pauseOnMouseEnter` false).
- **Splide** 4.1.4 (9 Nov 2022) — https://splidejs.com/guides/accessibility/ (region/group roles, tabbed pagination, live region off during autoplay, pause on hover and focus, reduced motion).
- **Apple HIG** — Page controls (the "about 10 dots" limit; scrubbing), via https://developer.apple.com/tutorials/data/design/human-interface-guidelines/page-controls.json .
- **Chrome** — *CSS carousels*, 20 Mar 2025, https://developer.chrome.com/blog/carousels-with-css ; **MDN** `::scroll-marker` (17 Apr 2026), https://developer.mozilla.org/en-US/docs/Web/CSS/::scroll-marker , and browser-compat-data `css/selectors/scroll-marker.json`, `scroll-button.json`.
- **Nielsen Norman Group** — Nielsen, *Auto-Forwarding Carousels and Accordions Annoy Users and Reduce Visibility* (19 Jan 2013), https://www.nngroup.com/articles/auto-forwarding/ ; Pernice, *Carousel Usability* (14 Sep 2013, reviewed 7 Aug 2026), https://www.nngroup.com/articles/designing-effective-carousels/ .
- **Baymard Institute** — Scott, *Homepage Carousel* (30 Apr 2019, updated 3 Apr 2025), https://baymard.com/blog/homepage-carousel (public article only).
- **Blocks-and-tiers run** — `_research/_inbound/2026-11-18-blocks-and-tiers/claude.md` and `claude-blind-second-pass.md` (the tier-2 placement and the section-surface signal).

## 15. Agent-consumable schema

```yaml
identity:
  id: carousel
  name: Carousel
  aliases: [slideshow, gallery, rail, scroller, shelf, swiper, "slider (carousel sense; never used as a name — collides with the Slider form control)"]
  category: layout
  status: stable
description: >
  A composed (tier 2) component that shows an ordered set of items
  through a fixed viewport and moves through them on request. Two
  variants under one name: a one-up slideshow (picker, optional
  auto-rotation) and a paged multi-item rail (status line, never
  auto-rotates). Owns sequencing, rotation, the picker, slide semantics
  and the off-screen contract. NOT a section (the carousel band that
  contains it is one and owns headline, intro, action, surface and the
  landmark), NOT Tabs (named peer panels), NOT Pagination (a result set),
  NOT a substitute for showing items in a Grid. Optional in a product
  core; expected in a commerce or brand catalogue.
anatomy:
  parts:
    - {name: root, role: "group (default) | region (standalone only)", note: "aria-roledescription=carousel; named via aria-labelledby (band headline) or aria-label; name never contains 'carousel'"}
    - {name: viewport, note: "clipping window; scroll-snap container on the native substrate"}
    - {name: track, note: "strip of slides"}
    - {name: slide, role: "group + aria-roledescription=slide | tabpanel (tabbed picker)", note: "named uniquely or 'N of M'; off-screen slides inert"}
    - {name: previous-next, note: "native buttons; mandatory when >1 slide (WCAG 2.5.7 alternative to drag/swipe)"}
    - {name: rotation-control, note: "play/pause button; present if and only if autoplay exists; first in Tab order"}
    - {name: picker, note: "tablist of dots, numbers or thumbnails; slideshow only"}
    - {name: status, note: "'2 of 5' / 'page 2 of 4'; rail position indicator"}
    - {name: live-region, note: "polite when user-driven, off while rotating"}
api:
  props:
    - {name: variant, type: enum, values: [slideshow, rail], default: slideshow, required: false, description: "decides picker default, whether autoplay is permitted, and the announcement shape"}
    - {name: label | labelledBy, type: string | idref, default: null, required: true, description: "one of the two; in a carousel band, labelledBy -> the band headline; names the content, never the widget"}
    - {name: activeIndex / defaultActiveIndex / onActiveIndexChange, type: number, default: 0, required: false, description: "index, not key — position is the slide's meaning; key personalised children anyway"}
    - {name: itemsPerView, type: "number | 'auto'", default: auto, required: false, description: "rail only; auto from a container breakpoint; next/previous move a page"}
    - {name: peek, type: boolean, default: true, required: false, description: "rail only; trailing item visibly cut off to signal more"}
    - {name: loop, type: boolean, default: false, required: false, description: "true permitted only for an auto-rotating slideshow"}
    - {name: autoplay, type: "false | {interval}", default: false, required: false, description: "slideshow only; exists only when the rotation control is rendered; never on mobile, never under reduced motion"}
    - {name: autoplay.interval, type: number (ms), default: 6000, required: false, description: "floor 5000; compute from word count at ~3 words/second"}
    - {name: picker, type: enum, values: [tabs, thumbnails, none], default: "tabs (slideshow) | none (rail)", required: false, description: "no grouped-buttons option"}
    - {name: motion, type: enum, values: [slide, fade], default: slide, required: false}
    - {name: swipe, type: boolean, default: true, required: false, description: "never a substitute for previous/next"}
    - {name: formatStatus / formatAnnouncement, type: function, default: "locale defaults", required: false, description: "visible status and spoken string; word-order-safe"}
    - {name: previousLabel / nextLabel / startRotationLabel / stopRotationLabel / pickerLabel, type: string, default: "localised ('Previous slide', 'Next slide', 'Start slide rotation', 'Stop slide rotation', 'Choose slide to display')", required: false}
slots:
  - name: slides
    allowed: [carousel-slide]
    min: 1
    max: "5 (slideshow, our opinion after NN/g and Dawn's limit); unbounded (rail)"
    repeat: true
    default-content: "example only — three image slides; no consumer may depend on it"
    note: "1 slide renders static with no controls; 0 renders nothing (the band's content model should make the region required)"
  - name: slide-content
    on: carousel-slide
    allowed: [image, card, text, button, link, badge, tag]
    min: 1
    max: null
    repeat: false
    default-content: "example only — an image with an overlaid headline and one button"
    note: "fails closed: no nested carousel, no section, no overlay; product card is a domain card (card with a content model), not yet briefed"
    figma: "slots GA 10 Jun 2026 carry preferred instances and min/max counts but warn rather than block; this contract stays the source of truth"
subcomponents:
  - {name: Carousel.Slide, kind: composable, constraints: "consumer places and fills; one filler composition per slide; keyed children"}
  - {name: Carousel.Previous, kind: configuration, constraints: "rendered by parent whenever >1 slide; aria-disabled (not disabled) at the start when not looping"}
  - {name: Carousel.Next, kind: configuration, constraints: "as Previous"}
  - {name: Carousel.RotationControl, kind: configuration, constraints: "rendered iff autoplay; first in DOM and Tab order; plain button whose label flips; no aria-pressed"}
  - {name: Carousel.Picker, kind: configuration, constraints: "slideshow only; tablist with roving tabindex; thumbnails are tabs with images", inherits: tabs}
  - {name: Carousel.Status, kind: configuration, constraints: "visual '2 / 5' with the separator aria-hidden; spoken string via formatAnnouncement"}
states:
  runtime: [rest, hover, focus-visible, rotating, paused, stopped, at-start, at-end, dragging, single-item]
  notes:
    paused: "temporary — hover or hidden tab; resumes when the cause ends"
    stopped: "terminal until the user presses Start — set by the rotation control, focus entering the carousel, or any navigation (previous/next/picker/swipe)"
    per-slide: "current | visible (rail) | off-screen (inert + hidden from AT)"
    per-picker-item: "selected + rest/hover/focus-visible"
variants:
  size: "none of its own — the filler and the band's layout set it"
  variant: [slideshow, rail]
  items-per-view: "rail only — number | auto"
  peek: [on (rail default), off]
  picker: [tabs (dots/numbers), thumbnails, none]
  motion: [slide, fade]
  control-placement: [outside-media (rail default), contrast-backed cluster over media (slideshow)]
  mobile-reference: "Material 3 multi-browse / uncontained / hero / full-screen are Android/Compose layout strategies, recorded not adopted"
accessibility:
  pattern: "WAI-ARIA APG Carousel — tabbed shape for slideshows, basic shape + status for rails; grouped shape not offered"
  wcag-criteria: ["2.2.2", "2.5.7", "2.5.1", "2.3.3", "4.1.2", "2.1.1", "2.4.3", "1.4.11", "2.4.13", "2.4.11"]
  aria-attributes:
    root: "role=group (region only when standalone) + aria-roledescription=carousel + aria-labelledby|aria-label"
    slide: "role=group + aria-roledescription=slide + name | role=tabpanel (tabbed)"
    picker: "role=tablist (aria-label 'Choose slide to display') > role=tab (aria-selected, aria-controls)"
    rotation-control: "button; label flips Start/Stop slide rotation; NO aria-pressed"
    live-region: "aria-live=off while rotating, polite otherwise; aria-atomic=false"
    off-screen: "inert (covers focus + AT in one attribute)"
  keyboard-model:
    tab: "rotation control first, then previous/next, then current slide content, then the picker as one tab stop"
    picker: "arrows move between tabs (logical direction in RTL), Home/End first/last, automatic activation"
    buttons: "Enter/Space; activating previous/next/rotation does not move focus"
  focus-behavior:
    rotation: "stops when focus enters any element in the carousel and does NOT resume on focus exit (APG over the WAI tutorial and Fluent)"
    peek: "a focused partly-visible item is scrolled fully into view"
    at-end: "aria-disabled, not disabled, so focus is not lost"
  announcements:
    slideshow: "'<slide name>, 2 of 5' when user-driven; silent while rotating"
    rail: "'Page 2 of 4, showing items 5 to 8'"
  mobile: "17's native annotation — value 'Page X of N', increase/decrease actions, live region"
content:
  label-pattern: "names the content ('New arrivals'), never 'carousel'/'slideshow'; the band headline when in a band"
  slide-label: "unique name preferred (product name, slide headline); else 'N of M'; never contains 'slide'"
  control-labels: "'Previous slide'/'Next slide' (slideshow), 'Previous page'/'Next page' (rail), 'Start slide rotation'/'Stop slide rotation'"
  copy-length: "readable at the interval — about three words per second"
  error-pattern: "none of its own — a failed slide image falls back per image"
  empty-pattern: "0 slides renders nothing (band hides); 1 slide renders static with no controls"
  count: "slideshow five or fewer; nothing a user must see lives only in a carousel"
motion:
  transition: "the system spatial-transition duration + standard easing tokens (no carousel-specific number), or engine physics (Fluent/Embla unitless 20-60, default 25 — cannot be tokenised in ms)"
  during-transition: "incoming slide hidden from AT until settled"
  scrubbing: "rapid presses jump, don't queue animations"
  reduce-motion: "instant transitions AND autoplay does not start (Splide model); swipe keeps 1:1 tracking"
  hidden-tab: "suspend the timer when document.hidden"
i18n:
  rtl: "sequence starts inline-start; next moves leftward; arrow icons swap; auto-advance right-to-left; native scroll-snap mirrors free, engines need direction passed"
  locale: "status and announcement are locale functions, not concatenation"
  expansion: "overlaid copy needs a text-expansion budget in the band's content model, or copy below media"
implementation:
  - "substrate: native scroll-snap for rails (EDS model); a JS engine (Embla, Swiper) only when a slideshow needs fade, loop or autoplay — the API is identical"
  - "engines don't make it accessible: Embla core has no ARIA; Swiper's A11y module leaves roledescriptions null; Embla Autoplay plays on init — the DS owns ARIA, defaults and rotation rules"
  - "CSS ::scroll-button / ::scroll-marker: Chrome 135+, not Firefox or Safari as of 2026-12-06 — progressive enhancement only; no autoplay, no loop"
  - "inert on off-screen slides via an IntersectionObserver, not per-element tabindex"
  - "equal-height rail cards via subgrid where the card supports it"
  - "lazy-load slides past the first page with reserved frames; never lazy-load the first slideshow image"
  - "controls over media need their own surface token for 1.4.11"
  - "rotation control first in the DOM (AEM 'Prepend control elements' as the only order)"
composition:
  composes-with: [button, icon, image, card, text, link, badge, tag]
  borrows-contract-of: [tabs]
  contained-by: ["carousel band (section)", "recommendations (section, carousel layout)", "category links (section, carousel layout)", "PDP gallery region (template)"]
  alternative-to: [grid, tabs, pagination, "static hero"]
  supersedes: ["jQuery-era sliders", "autoplay banners with no rotation control"]
  superseded-by: ["grid or static hero when the item count fits"]
notes:
  contested:
    - "auto-rotation at all: NN/g (2013) user-initiated only vs Baymard (2019/2025) autorotate on desktop; practice default OFF, never on mobile or under reduced motion"
    - "resume after focus leaves: APG (no) vs WAI tutorial 2017 and Fluent (yes); practice follows APG"
    - "picker shape: APG tabbed vs grouped; practice ships tabbed or none"
    - "root role: APG 'region or group by page structure'; practice group inside a band, region standalone"
    - "rotation control as toggle (Fluent ToggleButtonProps) vs label-flipping button (APG); practice follows APG"
    - "substrate: native scroll-snap vs JS engine"
    - "whether a product core ships it at all (most don't)"
  evolution: "NN/g scepticism (2013) -> WAI tutorial (2017) -> APG tabbed/grouped with no-resume -> Splide/Fluent accessible defaults -> Chrome 135 CSS primitives (2025); autoplay moving behind a control and off by default (Fluent, Dawn, Horizon)"
  trap:
    - "a static aria-live=polite on an auto-rotating carousel announces every rotation (Horizon, source reading)"
    - "'slider' means two different components"
    - "hover/focus pause alone does not satisfy 2.2.2"
  unverified:
    - "Fluent: whether autoplay starts on mount when CarouselAutoplayButton is rendered without defaultChecked (doc comment says yes, useControllableState initialState false says no); whether it renders aria-pressed (inferred from ToggleButtonProps)"
    - "Horizon: no focus-pause and a never-toggled aria-live — source reading of slideshow.js / slideshow.liquid, not runtime or AT tested"
    - "Material 3 web guidance (m3.material.io would not render) — whether M3 says anything about autoplay or controls"
    - "Atlassian absence beyond the missing @atlaskit/carousel package; Polaris web components not checked"
    - "the 2.4.11 peek-focus point is our reasoning, not a sourced claim"
    - "Baymard's paid guideline set — only the public article was read"
    - "the 6000 ms default and 5000 ms floor are our opinion, derived from Baymard 5-7 s and NN/g ~3 words/second, not a measured threshold"
```

---

*Provenance: single-agent research run, `_research/_inbound/2026-12-06-component-carousel/` (6 December 2026; `prompt.md` and `claude.md`, Claude only — no `external-agent.md`, so no second agent has checked any claim here), issue #67. Synthesised by Path B directly from the raw output into this brief; no `_synthesis/` file. The run read primary sources only — documentation pages, published package source on npm and jsDelivr, and the Shopify and AEM theme and block source on GitHub — each on 2026-12-06. Several claims are source readings rather than documented statements, and they are marked as such in the prose and in `notes.unverified`; nothing was tested with a screen reader. m3.material.io and the Apple HIG pages did not render, so Material 3 rests on the Android and Compose docs and the HIG on Apple's JSON data. Practice positions — autoplay off by default, the 5 s floor and 6 s default, stop-on-focus-without-resume, the tabbed-or-none picker, `group` inside a band, `inert` for off-screen slides, native scroll-snap for rails, and the "never 'slider'" naming rule — are ours, argued from the sources rather than read off any one of them. The tier-2 placement and the carousel-band boundary come from 36 and the blocks-and-tiers run (`_research/_inbound/2026-11-18-blocks-and-tiers/`). Conformant to `components/_schema.md`, including the December 2026 `slots` and `subcomponents` keys.*
