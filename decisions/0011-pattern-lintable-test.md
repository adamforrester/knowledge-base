---
okf_version: "0.1"
type: decision
title: "ADR-0011: The pattern lintable test names cross-component contracts"
description: The test in `patterns/_schema.md` for misfiled patterns read so strictly that it flagged every shipped pattern. It is reworded: a pattern's lintable rules are the contracts between components that no one component can hold, and a rule about one region's layout, slot counts or presets marks a section or composed component. A clarification consumers rely on, so a PATCH to patterns 1.0.1.
tags: [patterns, schema, decision]
adr: "0011"
status: accepted
decided: 2026-12-15
schema: patterns
schema-version: 1.0.1
timestamp: 2026-12-15
---

# ADR-0011 — The pattern lintable test names cross-component contracts

The owner's decision of 2026-12-15 on issue #170, recorded the same day.

## Context

The `rules` key in `patterns/_schema.md` carried a falsifier adopted from the blocks-and-tiers blind pass (See 36-composition-tiers-and-sections). It read: if a pattern's rules can be machine-verified beyond "the examples validate against the component contracts and the declared order holds", the thing is probably a section or a composed component filed in the wrong layer. When `rules` was retrofitted into the six pattern briefs (PR #169, ADR-0008), the review found that this test, read literally, flags all six. Each one checks contracts that span components: focus moving from a submit to an error summary, a request aborted when a newer query supersedes it, a loading region that keeps its height. None of these is a section's contract. They are the reason a pattern exists, and no one component's contract can hold them.

## Decision

**A pattern's lintable rules are the contracts between components that no single component can hold.** These include focus hand-off between components, the declared order of steps or fields, and timing and announcements across a view. **A lintable rule about one region's own layout marks a section or a composed component filed in the wrong layer.** Examples are the clauses of a section's contract: regions with counts, a layout-option enum, presets, a content model. The test still separates patterns from sections; it now does it by what the rule is about, not by whether it goes beyond the examples validating.

## Consequences

- The six shipped patterns pass the test. Two rules sit nearest the line and are read as pattern contracts. View-state orchestration's minimum-height rule holds one height across the loading, empty and error states, which are different components swapped into one region. Data-collection recipes' date-of-birth and single-name rules choose which inputs collect a datum, which is a composition of components, not the regions of a section.
- The pattern-versus-section boundary is unchanged: a pattern still holds no anatomy, tokens or layout options (36-composition-tiers-and-sections).
- 36-composition-tiers-and-sections states the reworded test in the same terms.

## Version

**Patterns 1.0.1, a PATCH.** No key, sub-field, designation or order moves. It earns a PATCH because it changes a rule an author or agent relies on to decide which layer a brief belongs in.

## Source

The owner's decision on issue #170 (*patterns/_schema.md: does the lintable-honesty heuristic hold?*), 2026-12-15. The issue was found reviewing PR #169. The rule lives in `patterns/_schema.md`, under the `rules` key.
