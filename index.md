---
okf_version: "0.1"
type: practice-area
title: Design Systems Knowledge Base
description: Adam Forrester's vault on design systems consulting at VML. Numbered files imply both reading order and DS engagement phase.
tags: [index]
timestamp: 2026-12-13
---

# Design Systems Knowledge Base

A personal knowledge base on design systems consulting, maintained by Adam Forrester for day-to-day reference at VML. The audience is one practitioner; the voice is opinionated and first-person plural. Numbered files follow a phase model: 00 cross-cutting, 01–08 engagement phases, 09 gaps, 10+ extensions. Numbering anomalies (00, 00b, 00d) reflect when files were added; they aren't gaps to fix.

## Cross-cutting

* [Principles and Philosophy](/00-principles-and-philosophy.md) - The practice's POV: the ten principles, where we converge with and diverge from the field.
* [Agency Context](/00b-agency-context.md) - VML as agency context: how DS work fits the agency commercial reality, and the gap between "what good looks like" and the world we operate in.
* [Commercial Model](/00d-commercial-model.md) - How VML scopes, resources, and prices DS engagements. Working document, not fixed formula.
* [Team and Discipline](/00e-team-and-discipline.md) - DS-team-as-discipline at agency scale: hiring, the practitioner-count arc, the agency-to-client handoff, internal rituals, career paths, distributed-team patterns, burnout. The people-and-craft layer beneath 00d's commercial model and 07's governance.

## Engagement phases

* [Discovery and Strategy](/01-discovery-and-strategy.md) - Discovery phase: strategic alignment, audits, stakeholder mapping, maturity baseline, pilot scoring.
* [Design Foundations](/02-design-foundations.md) - Tokens, theming, naming, the Figma → DTCG → Style Dictionary pipeline. The bedrock layer.
* [Component Library](/03-component-library.md) - Component model: anatomy, properties, layout, composition primitives, components-as-data.
* [Documentation](/04-documentation.md) - Docs strategy for two audiences (humans and machines). Storybook/MDX plus machine-readable metadata and registries from one source.
* [Development Support](/05-development-support.md) - Dev pipeline, Storybook, headless vs. opinionated, CI quality gates, MCP/AI integration, adoption enablement, owned-tooling architecture (the portable core / plugin-as-adapter).
* [Pilot and Implementation](/06-pilot-and-implementation.md) - Running the pilot product team: validating the system in production, building the executive coalition for scale.
* [Governance and Adoption](/07-governance-and-adoption.md) - Governance models, contribution flow, adoption mechanics. The phase that decides whether the system survives the engagement.
* [Ongoing Maintenance](/08-ongoing-maintenance.md) - Post-launch operating model, retainer shapes, KPIs. The phase the practice sells the least.

## Gaps

* [Gaps and Open Questions](/09-gaps-and-open-questions.md) - Practice gaps and unanswered questions across the corpus. Sourced inventory of what we don't yet have a POV on.

## Extensions

* [CMS and Platform Integration](/10-cms-and-platform-integration.md) - DS in CMS environments. The seam between component governance and content governance. AEM (classic Sites and Edge Delivery Services blocks) and Drupal at depth.
* [Mobile and Cross-Platform](/11-mobile-and-cross-platform.md) - iOS, Android, Flutter. Tokens as the shared layer; native vs. custom component decisions; platform-specific token delivery.
* [Figma Practice](/12-figma-practice.md) - Figma at professional depth. Library architecture, component construction, Variables, Dev Mode/Code Connect/MCP, branching, performance, deprecation.
* [Internationalization and RTL](/13-internationalization-and-rtl.md) - i18n, l10n, and RTL as DS architecture. Logical properties, text expansion, multi-script typography, locale-aware tokens, RTL component mirroring.
* [Accessibility](/14-accessibility.md) - Accessibility encoded into the DS architecture. Pair tokens for contrast, ARIA encapsulation, focus management, the four-layer model, conformance under EAA / Section 508.
* [AI in Design Systems](/15-ai-in-ds.md) - AI integration across the DS lifecycle. Components-as-data as architectural prerequisite. MCP server architecture, Figma MCP and Code Connect, three-level context maturity, the generative brand pipeline (design.md brief, extract→generate, the fidelity report).
* [Mobile Accessibility Implementation](/16-mobile-accessibility-implementation.md) - Mobile accessibility implementation depth across Flutter, Jetpack Compose, SwiftUI/UIKit, and React Native.
* [Accessibility Annotation Contract](/17-accessibility-annotation-contract.md) - What designers specify in Figma so engineers can implement accessibility faithfully. Per-concern annotation spec across mobile (iOS, Android, Flutter, Compose, RN) and web (ARIA, forced-colors, prefers-reduced-motion, landmark, headingLevel, inert).
* [Motion Foundations](/18-motion-foundations.md) - Motion as a first-class foundation primitive. Three tiers — token primitives and roles, motion patterns, components — with decision frameworks, an out-of-scope list, a minimum viable pattern set, reduce-motion as substitution, performance budget.
* [Motion Implementation - Web](/19-motion-implementation-web.md) - Web motion in 2026. CSS / WAAPI / View Transitions primitives, the linear() spring revolution, library landscape, INP / LoAF / compositor-only performance.
* [Motion Implementation - Mobile](/20-motion-implementation-mobile.md) - Mobile motion across SwiftUI / UIKit, Compose, Flutter, RN. Cross-framework spring parameter mapping, shared element transitions, threading and 120Hz.
* [Motion Spec and Handoff](/21-motion-spec-and-handoff.md) - The designer-to-developer micro-interaction spec gap. Figma Motion as of late 2026 (adequate for timed motion, inadequate for behaviour), the eight-field sufficient spec, the layered handoff contract, the pattern spec as source with Figma styles generated from it.
* [Token Architecture Extensions](/22-token-architecture-extensions.md) - The spec-and-architecture layer beneath 02. DTCG 2025.10 at practitioner depth, composite-token fidelity gap, computed/relational tokens, density as a theming dimension.
* [Typography Tokenisation](/23-typography-tokenisation.md) - Three-tier mandatory typography stack, brand voice as a system constraint, type pairing as a token-system decision, modular scales with the display pivot, fluid type with clamp() + container queries, variable fonts as a tokenisation problem, font loading and CWV-tuned font-display, metric-matched fallbacks.
* [Tokens at Scale](/24-tokens-at-scale.md) - Operational layer for enterprise multi-brand token systems. Multi-collection-not-multi-mode, Generative Token pattern, blast-radius-weighted RACI, the Cascade Report, semver-for-tokens.
* [AI-Aware Patterns and Conversational UI](/25-ai-aware-patterns-and-conversational-ui.md) - AI patterns the DS ships to consumers (chat, streaming, citation, refusal, tool-call). Field survey, production-grade triad, EU AI Act Article 50.
* [Adaptive Interfaces - Foundations](/26-adaptive-interfaces-foundations.md) - Six lineages of adaptive UI, Sentient Design as adopted vocabulary, four-tier pattern catalogue, agent typology, personalization vs. adaptation, EU AI Act Article 5.
* [Adaptive Interfaces - Implementation](/27-adaptive-interfaces-implementation.md) - Engineering companion to 26. Five-rung spectrum, tool-calls as UI primitive, RAG, multi-step agentic flows, four-tier memory, streaming UI, eval-driven QA, cost modelling.
* [Web Accessibility Implementation](/28-web-accessibility-implementation.md) - ARIA 1.3, the user-preference media-query surface, APG composite-widget patterns, live regions, native form primitives, contrast and focus, the four-engine × four-AT test matrix, the cross-root ARIA limit that keeps interactive internals in the light DOM, and the cross-engine divergences that change implementation decisions.
* [Per-Component Documentation Template](/29-per-component-documentation-template.md) - The 17-section spine of a single component's docs page, per-section depth, four-audience entry points, generation-vs-authoring seam with CI freshness check, tooling decisions, anti-patterns, the version-zero YAML schema the practice ships in week one.
* [Generated-From-Data Documentation as Commercial Default](/30-generated-from-data-documentation.md) - The architecture that treats the component data file as the source of truth, the pipeline shape, the upfront engineering investment with phased adoption (Phase 1 baseline / Phase 2 Code Connect and Figma sync / Phase 3 custom MCP server), the per-component hours redistribution, the ~30-component break-even, the 5-question decision tree, the migration playbook, the cluster relationship to AI-readiness, the commercial pitch, and the tooling realities where the field is genuinely behind in 2026.
* [Color Systems](/31-color-systems.md) - Three-tier color architecture, gradients as the category most systems skip (thin and opt-in, stops alias the ramp), OKLCH-as-authoring + sRGB/P3 as render targets, the WCAG-2-as-floor / APCA-as-quality-bar discipline, how surface context is encoded (element-inverse as a name, region-inverse as a platform mode) and where the inverse marker sits, the orthogonal-axes theming model with the mode-or-name discriminator, the dark-mode lift pattern and forced-colors transparent-border trick, contrast-anchored ramp generation, the brand-vs-UI carve-out, isolated data-vis namespaces, native platform translation as integration not mapping, and the seven-field AI-readable color schema.
* [Auditing Design Systems](/32-auditing-design-systems.md) - Auditing as a discipline at agency scale: the nine-lane methodology (token / component / accessibility / content / motion / code / governance / adoption / agent-readiness, the last adapted from one team's harness and not yet run), the productised audit engagement (3-day / 5-day / 10-day shapes with priced ranges), the reporting template with bell-shaped severity distribution and "62 shades of gray" buy-in, continuous audit and drift detection in CI, and the audit ↔ Six Signs ↔ maturity diagnostic Discovery triad as the practice's highest-leverage productised offering.
* [White-Label Systems](/33-white-label-systems.md) - White-label DS as an engagement type: the two shapes (white-label-for-resellers vs. white-label-as-starter), the architecture decision tree for when the brand-generation engine pays back (5 primitives floor, ~5 resellers break-even, 5-question tree), the headless-vs-opinionated visual-vs-behaviour split, the commercial shape with **Pattern 6** added to 00d and the recurring brand-onboarding retainer ($5k / $12k / $25k+ tiers, three SLAs) as the answer to the run-phase pricing gap, and the Prism positioning closure (resolves 09 §3.2) — Prism2 as white-label-as-starter, the technology-team-adoption gap as the load-bearing constraint, the Prism2 → Prism3 investment shape.
* [MCPs for DS Practice](/34-mcps-for-ds-practice.md) - The developer's-workstation MCP stack a senior DS practitioner should have configured by default (Figma Dev Mode + Console / Storybook / axe-core / Style Dictionary / firecrawl / one search MCP / per-engagement custom DS MCP), the two-layer architecture distinguishing workstation-as-standardisation-IP from custom-DS-MCP-server-as-productised-asset, the §1.27a truncation-fallback pattern, and the runbook the new senior practitioner follows on day one.
* [Layout, Grid, and Breakpoints](/35-layout-grid-and-breakpoints.md) - The layout foundation the vault was missing: five t-shirt min-width breakpoints (mobile-first, brand authors the values, ranges derive), the 12-column grid as a design artifact rather than the load-bearing code contract (CSS Grid + container queries do the real work), gutters and margins as aliases of the spacing scale, fluid-first containers with a max cap and a narrow reading width (the fluid-vs-fixed duplication collapsed), breakpoints as Figma modes in a separate layout collection, and the two-knob generation lever (breakpoint floors + base column count) for the white-label engine.
* [Composition Tiers and Sections](/36-composition-tiers-and-sections.md) - The tiers between component and page: atomic, composed, pattern (beside the size ladder, not a rung on it), section, template. Button group, card, date picker and carousel as composed components; the pattern, section and template contract shapes; layout variation as a setting unless the regions change; presets outside the compatibility surface; landmark structure as a section-contract clause; the commerce-weighted base section catalogue and its prune rule; "section" as the tier name with "block" a vendor alias; sections as a third layer; a block library as the most visible deliverable, not the most valuable.

## Component, pattern and section briefs

* [Component Briefs Catalogue](/components/index.md) - Field-truth studies of individual components — how the leading systems handle them, where they converge, where they diverge, and the practice's defaults. Upstream of 29's docs page and 30's data file.
* [Pattern Briefs Catalogue](/patterns/index.md) - Field-truth studies of cross-component patterns — the recurring compositions of components that solve a problem (Forms-as-a-system, Filtering, wizards, app shells, page templates), resolved as decision rules. Upstream of an engagement's pattern library and the practice's POV on composition (03).
* [Section Briefs Catalogue](/sections/index.md) - Field-truth studies of page sections, the authorable page regions keyed to page role (hero, feature band, product grid, FAQ) that themes and CMSs call sections or blocks. Schema only so far: regions with allowed fillers and counts, layout options, responsive reading order, content model, landmark clause. The third layer beside components and patterns (36).
* [Schema Decisions](/decisions/index.md) - The one decision log for the component, pattern and section schemas: a numbered record per change to a schema's shape or to the rules that version it, each naming the schema it changes and the version it produced; the changelog the planned MCP server serves.

## Vocabulary

* [Glossary](/GLOSSARY.md) - Vault-specific and practice-adjacent vocabulary. Common DS terms not defined; reach for it when a term reads as internal-tier IP.

## Working directories

These are not authoritative content. They sit alongside the numbered files as inputs and drafts.

* `_source-text/` - raw `.txt` source material (external articles, internal decks, transcripts). Read-only inputs; cited when synthesising.
* `_research/` - dual-agent research workspace. Drafts only. See `_research/README.md` for the convention.
* `_notes/` - intermediate synthesis notes that fed the numbered files. Lower authority than the numbered files.
