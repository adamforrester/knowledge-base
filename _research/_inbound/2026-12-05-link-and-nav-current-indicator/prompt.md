# Prompt: Link, current-page indicators, and links inside and outside navigation

Single-agent run (Claude only, 2026-12-05). No external-agent run was made; add one under this folder as `external-agent.md` if the topic gets a full dual-agent pass. Raised by the Prism3 engine's Navigation pilot (prism3 #4871) and its follow-ups #4980 (selected-indicator gap) and #4981 (neutral or interactive Link). The raw output is `claude.md`, unedited.

The brief below is the one the agent was given, verbatim apart from removing the local output path.

---

Research task (read-only; no commits, no pushes, no GitHub writes). The owner of the Prism3 design-token engine is rethinking the **Link** component and how a "selected/current" indicator works, in and out of navigation. They want to understand how the field handles it before deciding. Your job is evidence, not the decision.

## What prompted this
A Navigation pilot found (a) Link's selected indicator sits too close to the text (issue #4980), and (b) the owner wants Link neutral by default with an optional interactive color (#4981, options A: tone axis neutral/interactive, lever picks the interactive color; B: both ship, lever removed, interactive = brand primary; C: keep lever, neutral only inside nav components like Page nav and Breadcrumb). The owner adds: in nav, the selection indicator is often NOT attached to the text link at all, but is an underline/bar/pill on the container. They want to think through color, the selection indicator, and how Link shows up inside vs outside nav.

Read these issues with `gh api repos/prism-ds/prism3/issues/<n>` and their comments (REST only): #4980, #4981, #4982, #4871 (pilot results), #4344 (resting link state `rest`).

## Sources to read
1. **Prism3 today** (read-only): the Link component def and every def that contains or resembles Link — grep `packages/engine/components/` for link, page-nav, breadcrumb, tabs, nav, menu. Note its parts, states, the selected/current indicator (where it is drawn, what gap token), color lever, underline policy, and contrast contracts. Also the KB component brief for Link if one exists.
2. **Knowledge base** (this vault): grep for link, navigation, underline, selected, current, aria-current, tabs, indicator. Include numbered files, `_research/`, `_notes/`, `_source-text/`. Note the vault's existing POV and gaps (check `09-gaps-and-open-questions.md`).
3. **The field** (web): at least these systems' Link and navigation components (top nav / header nav, side nav, tabs, breadcrumb, pagination): Material 3, Carbon, Polaris, Atlassian, Primer, Spectrum, Fluent 2, GOV.UK, USWDS, Lightning (SLDS), Base Web or Radix Themes, Apple HIG, and a couple of strong product sites/brand systems if they document it. Plus standards and research: WCAG 2.2 1.4.1 (Use of Color) and technique G183 (3:1 link vs body text + non-color cue on hover/focus), 1.4.11, 2.4.7 / 2.4.11 / 2.4.13 focus, `aria-current="page"` (ARIA APG), and NN/g or Baymard on underlines, link color and nav indicators.

## Questions to answer, each with cited evidence
- **Color:** brand/interactive color vs neutral/inherit vs per-context. Do systems ship tone/variant axes (e.g. Primer `muted`, Atlassian subtle, Carbon `inline`, Polaris monochrome/`removeUnderline`)? How do they handle inverse/dark surfaces and visited?
- **Underline policy:** always, inline-only, hover-only, standalone vs inline; how they meet 1.4.1 when not underlined.
- **Selected/current indicator:** where it lives — attached to the text (underline under the label), or on the container (bottom border on a top-nav item, side bar/pill on a side-nav item, tab indicator bar). Gap from text, thickness, length (text width vs item width), color (brand vs neutral), whether it animates/slides between items, and how `aria-current` is exposed. Is a nav item built FROM Link, or a separate component that only looks like one?
- **Inside vs outside nav:** how the same link looks in body copy, in a footer, in a header nav, in a side nav, in breadcrumbs. Which systems use one component with variants vs separate components.
- **States:** rest, hover, pressed, focus-visible, current/selected, visited, disabled — which exist and which systems drop (e.g. disabled links).
- Anything the field does that Prism3's current model can't express.

## Output
1. A one-paragraph summary of the field's consensus and its real splits.
2. A comparison table: system × (default color, tone/variants, underline policy, current-indicator placement & form, nav item = Link?, visited, disabled).
3. Sections for each question above, with citations (URL + date accessed, or file path for the KB and repo).
4. What Prism3 does today (with file:line refs) and where it diverges.
5. What the knowledge base already says, and what it lacks (candidate gaps).
6. Implications for the owner's open decisions: #4981 A/B/C, #4980 gap, and the "indicator on the container" idea. Lay out options with trade-offs and give a recommendation, but label it clearly as a recommendation — design is the owner's call.

Mark anything you could not verify. Don't name clients, brands under engagement, or people (the reference brand is "the reference brand"). Use they/them.
