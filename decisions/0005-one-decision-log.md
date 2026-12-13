---
okf_version: "0.1"
type: decision
title: "ADR-0005: One decision log for the three brief schemas"
description: The component, pattern and section schemas share one decision log, moved from `components/decisions/` to a vault-level `decisions/` folder with its numbering and filenames kept. Every record names the schema it changes in a `schema:` key, and the pattern and section schemas adopt the version and bump rule the component schema carries. Moves where consumers find the changelog without moving any shape, so a PATCH to components 1.1.2.
tags: [components, patterns, sections, schema, decision]
adr: "0005"
status: accepted
decided: 2026-12-13
schema: components
schema-version: 1.1.2
timestamp: 2026-12-13
---

# ADR-0005 — One decision log for the three brief schemas

The owner's decision of 2026-12-13 on issue #147, recorded the same day.

## Context

Only the component schema was versioned and logged. `patterns/_schema.md` and `sections/_schema.md` carried no version and no records, although the pattern schema had changed shape since it was written and both are served to the same agents as the component briefs (36-composition-tiers-and-sections; See 09-gaps-and-open-questions §1.35). ADR-0003 said so in passing: the PR that added `slots` also gave the patterns schema a key and opened the sections schema, and "neither is governed by this log". Issue #147 asked whether the two adopt the mechanism, and if so whether each gets its own folder or all three share one.

## Decision

The pattern and section schemas adopt the same mechanism, with **one shared log**:

- The log moves from `components/decisions/` to a vault-level `decisions/` folder. Numbering and filenames are kept, so ADR-0001 to ADR-0004 keep their numbers and their links.
- Every record names the schema it changes in a `schema:` frontmatter key, one of `components`, `patterns` or `sections`. A record changes one schema; a decision that moves more than one gets one record per schema.
- `patterns/_schema.md` and `sections/_schema.md` each carry a `schema-version`, starting at 1.0.0 as the baseline, and each points to the bump rule in `components/_schema.md` rather than restating the classification. The baselines are ADR-0008 (patterns) and ADR-0009 (sections).

One log rather than three because the three schemas share the bump rule, the record format and the consumer. A reader following how the governance changed reads one sequence, and a consumer that wants one schema's history filters on `schema:`.

## Consequences

- ADR-0001 to ADR-0004 gain `schema: components`. That is metadata added to accepted records, not a rewrite of what they decided, and `decisions/index.md` says so. ADR-0004's one reference to the old index path is updated to the new one for the same reason.
- ADR-0003's "neither is governed by this log" was true when it was written and is left as written; this record is where it stops being true.
- The vault check reads `decisions/*.md` in place of `components/decisions/*.md`, and treats `decisions/index.md` as a catalogue index.
- Numbers stay global. A pattern decision takes the next number after a component decision, so a gap in one schema's sequence is expected and means nothing.

## Version

**Components 1.1.2, a PATCH.** No key, sub-field, designation or order moves, so it is neither MAJOR nor MINOR. It earns a PATCH under ADR-0004 because it changes two things a consumer relies on: where the changelog lives, and that each record says which schema it versions. The patterns and sections baselines are set by their own records.

## Source

The owner's decision on issue #147 (*Do patterns/ and sections/ schemas adopt versioning and decision records?*), 2026-12-13, deferred from PR #145 and issue #9. The rule lives in `decisions/index.md` and `components/_schema.md`, *Schema version*.
