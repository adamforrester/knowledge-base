You are researching the Button Group component for a senior
design systems practitioner at a digital agency. The output is a
field-truth study of how the leading design systems handle this
component — what they converge on, where they diverge, and what
the practice's opinionated default should be when starting from
scratch.

This is not an introductory guide. Assume the reader knows what a
button group is, knows what a design system is, and has shipped
multiple component libraries. Explain the non-obvious — the prop
choices field leaders disagree on, the accessibility decisions that
are still contested, the implementation traps that recur across
codebases.

Scope: the ACTION button group — a set of related action buttons
(a dialog or form footer, a page-header action bar, a card's
actions) whose order, emphasis and overflow the group governs. Out
of scope: the selection group (ToggleButtonGroup / Segmented
Control), which is already briefed; treat it only as a boundary.
The owned behaviour to interrogate is overflow and ordering: what
a button group does that a plain flex row (a Stack) does not.

Field-leader systems to survey (web, unless the component is
mobile-first):

- Shopify Polaris (including the web-components ButtonGroup and its
  primary-action / secondary-actions slots)
- Adobe Spectrum
- Google Material 3 (including Material 3 Expressive button groups)
- IBM Carbon (including the ButtonSet component in code)
- GitHub Primer
- Atlassian Design System
- Amazon Cloudscape
- Microsoft Fluent
- GOV.UK Design System
- Nathan Curtis on button groups as repeating items and slots
- Shopify Hydrogen (where it diverges from Polaris)
- Base Web (Uber)

Mobile reference (where the component has a mobile dimension):

- Apple Human Interface Guidelines
- Material 3 (Compose / mobile)
- Microsoft Fluent / Windows app guidance

Platform conventions for button order are in scope: Windows versus
macOS versus GNOME, primary-leading versus primary-trailing, and what
the web should do given it has no platform owner. Use primary
sources.

Cite each system referenced with a version date — e.g., (Polaris
12.0, 2025), (Material 3, 2024), (Spectrum 2024.4). Currency
matters; section 14 of the brief is the auditable record. Cite URL
and access date; mark anything you cannot verify; never invent.

Output structure — follow this 15-section spine:

1. Framing — what this component is, what it isn't, why systems
   disagree on it.
2. Anatomy and parts — structural model, named parts, slot
   vocabulary.
3. Properties / API — converged prop set across field leaders;
   divergences with reasoning.
4. States and variants — runtime states (rest / hover / focus-
   visible / pressed / disabled / loading / error / empty / read-
   only) vs. intentional variants (size / tone / density /
   emphasis); canonical matrix.
5. Usage guidance — when to use, when not to use, what to use
   instead.
6. Accessibility — component-specific concerns. The reader has
   read 14-accessibility, 17-accessibility-annotation-contract,
   and 28-web-accessibility-implementation; do not re-state the
   theory; identify what is specific to this component (ARIA
   pattern, keyboard model, focus contract, AT announcements,
   the WCAG SC the component participates in).
7. Content guidelines — labels, tone, error / empty / CTA copy
   patterns.
8. Motion and transition — entry / exit, state transitions,
   reduce-motion contract.
9. Internationalization — RTL behaviour, text expansion, locale
   concerns.
10. Naming — what the field calls it; the practice's default;
    aliases consumers will reach for.
11. Implementation notes — framework-specific gotchas, prop-vs-
    slot decisions, headless-vs-opinionated tension.
12. Related and alternative components — typed relationships
    (composes with / alternative to / supersedes / superseded by).
13. Field POV evolution — how the leading systems' position has
    changed; recent shifts worth flagging.
14. Sources cited — every system referenced, with version dates.
15. Agent-consumable schema — a fenced YAML block representing
    the brief's structured content as the practice's opinionated
    `.ai.json` shape for this component. Free-form YAML; the
    schema is the structured projection of sections 1–13. Cover:
    identity (id, name, aliases, category, status), API (props
    with type/default/required/deprecated/description),
    composition (composes-with, alternative-to, supersedes,
    superseded-by), accessibility (wcag-criteria, aria-attributes,
    keyboard-model, focus-behavior), states, variants, content
    (label-pattern, error-pattern, empty-pattern). The schema
    must not contradict any prose section above; if it does, the
    prose wins and the schema is wrong.

Output format: Structured markdown. Use H2 headings that match
the numbered spine above. Synthesize findings — do not list
sources mechanically. Where the field has consensus, state it
clearly; where decisions are context-dependent, provide decision
frameworks rather than declaring a winner. Where claims depend on
current platform state — feature names, version flags, ARIA
attributes that recently changed — date them and note the
verification path.

Depth: Expert audience. Do not explain what a button group is —
explain who owns the order of the buttons (the author or the
component), what happens when they stop fitting (wrap, stack or
collapse into a menu), when the group earns a toolbar role, and why
a group that does neither ordering nor overflow is just a Stack.
