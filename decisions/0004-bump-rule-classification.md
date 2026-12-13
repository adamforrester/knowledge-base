---
okf_version: "0.1"
type: decision
title: "ADR-0004: The bump rule classifies every shape change"
description: The schema bump rule gains one test and applies it to the three changes it left unclassified. Adding a key as ALWAYS, or promoting one from SCALES to ALWAYS, is MAJOR; demoting ALWAYS to SCALES, reordering keys and adding a named sub-field are MINOR; removing or renaming a named sub-field is MAJOR. Refines a rule consumers rely on without moving the shape, so a PATCH to 1.1.1.
tags: [components, schema, decision]
adr: "0004"
status: accepted
decided: 2026-12-08
schema: components
schema-version: 1.1.1
timestamp: 2026-12-08
---

# ADR-0004 — The bump rule classifies every shape change

The owner's decision of 2026-12-08 on issue #149, recorded the same day.

## Context

The bump rule as PR #145 set it classified three cases: removing or renaming a key is MAJOR, adding one is MINOR, and a clarification is a PATCH or no bump (`components/_schema.md`). Issue #149 named three changes it left open. Reordering existing keys, which ADR-0003 had read as untouched by the order lock because only position numbers moved. Changing a key's ALWAYS/SCALES designation, where a promotion to ALWAYS leaves existing briefs non-conformant. And changing a key's named sub-fields, such as `slots.allowed` or `min` / `max`, where "values prose" left it unclear whether a sub-field counts as a key at all.

## Decision

We classify by one test. **A change that makes an existing conforming brief non-conforming, or removes a name a consumer may read, is MAJOR. A change that adds or rearranges without doing either is MINOR.** The PATCH and no-bump cases for clarifications are unchanged (ADR-0002). Applied to the three open cases:

- **Designation.** Promoting a key from SCALES to ALWAYS is MAJOR: a brief that omitted the key conformed before and does not after. Adding a new key as ALWAYS is MAJOR for the same reason. Demoting a key from ALWAYS to SCALES is MINOR: every brief that carried the key still conforms, and no key is removed from the schema; consumers that assumed it was always present should check (see Consequences).
- **Order.** Reordering existing keys is MINOR. No name is removed, and a consumer reads keys by name; one that reads by position was already outside the contract (ADR-0001, ADR-0003). Conformance is judged on which keys a brief carries and how it names them; key order is an authoring rule (ADR-0001), so a brief in the earlier order stays conforming and is reordered when next revised.
- **Named sub-fields.** A sub-field that `components/_schema.md` names under a key (`slots.allowed`, `min` / `max`, `accessibility.wcag-criteria`) is a name a consumer may read, so it is treated the same as a key: adding one is MINOR, removing or renaming one is MAJOR. What a sub-field holds stays prose, under ADR-0001.

## Consequences

- `components/_schema.md` states the test and its application to each kind of change, and is the one place the full classification lives. `decisions/index.md` and 03-component-library restate the test sentence verbatim and point to `_schema.md` for the rest, so there is one list to keep current rather than three.
- ADR-0001 to ADR-0003 do not reclassify. ADR-0001 is the baseline. ADR-0002 moved no shape. ADR-0003 added two SCALES keys and the named sub-fields inside them, which is a MINOR under the test, and the position numbers it moved change no key's order relative to another; were it read as a reorder, that is a MINOR too. 1.1.0 stands.
- Order is locked for authors and MINOR for versioning. A brief written in an earlier order is out of order, not out of contract, and is brought into the new order when next revised, the same as a brief adopting a new key.
- A demotion to SCALES means a consumer that assumed the key was always present must handle its absence in briefs written after the bump. The MINOR is the signal to check for that.

## Version

**1.1.1, a PATCH.** The rule is applied to itself. This decision adds, removes, renames, reorders and redesignates nothing in the shape, so it is neither MAJOR nor MINOR. It earns a PATCH rather than no bump because the bump rule is a rule a consumer relies on: it decides which version changes a consumer must treat as breaking.

## Source

The owner's decision on issue #149 (*Which §15 shape changes beyond add/remove/rename are MAJOR?*), 2026-12-08, which was deferred from PR #145 and issue #9. The rule lives in `components/_schema.md`, *Schema version*.
