---
okf_version: "0.1"
type: decision
title: "ADR-0003: Slots and subcomponents added"
description: Two SCALES keys, `slots` and `subcomponents`, enter the §15 schema between `api` and `states`, so composed components can state a slot's allowed fillers and count and name their parts. Adds keys, removes and renames none, so a MINOR to 1.1.0.
tags: [components, schema, decision]
adr: "0003"
status: accepted
decided: 2026-12-06
schema: components
schema-version: 1.1.0
timestamp: 2026-12-08
---

# ADR-0003 — Slots and subcomponents added

Backfilled on 2026-12-08 from PR #124. The decision itself is unchanged; this file only records it.

## Context

The blocks-and-tiers promotion named a composed tier: button group, card, date picker, carousel, tabs, avatar group (See 36-composition-tiers-and-sections). A composed component has to say which catalogue components may fill a slot and how many, and which of its parts ship as their own exports. `api` and `composition` could hold that only as prose, which no one could check (`components/_schema.md`, *Conformance*).

## Decision

We add two SCALES keys, placed after `api` and before `states`:

- **`slots`**, one entry per named slot: `name`, an `allowed` allow-list of catalogue ids that fails closed, a `min` / `max` count, `repeat`, and a `default-content` note. Default content is an example and outside the contract (Curtis, *Component Examples as Data*, May 2026, `_source-text/ext-curtis-component-examples-as-data.txt`). Figma's native slot limits warn rather than block, so the contract stays the source of truth (`_source-text/ext-figma-slots-ga-changelog.txt`).
- **`subcomponents`**, the named parts a composed component ships, each marked **configuration** (set through the parent's props) or **composable** (placed by the consumer), with the constraints the parent imposes. The split follows Curtis's *Subcomponents* (2022), read from snippets only and so unverified (`components/_schema.md`, *Conformance*).

Existing briefs are not retrofitted in one pass. A brief adopts the keys when it is next revised, and new composed-component briefs carry them from the start.

## Consequences

- The ordinal positions of `states` through `notes` moved from 5–13 to 7–15. Their order relative to each other did not, and the lock is on order, not on position numbers.
- The retrofit of the existing composed briefs is open work, filed as issue #121.
- The same PR gave `sections/` its own schema and `patterns/_schema.md` a `realised-by` key. Neither is governed by this log.

## Version

**1.1.0, a MINOR.** The change adds two keys and removes or renames none. Both are SCALES, so every brief that conformed to 1.0.1 still conforms to 1.1.0 without an edit. A consumer that reads keys by name is unaffected; one that reads them by position was already outside the contract.

## Source

PR #124 (*36: composition tiers and sections — new sections/ layer, decides #10*, merged 2026-12-06), commit 1008554, from the schema edits issue #66 asked for. The keys live in `components/_schema.md`, *Canonical key order*, items 5 and 6.
