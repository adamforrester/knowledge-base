---
okf_version: "0.1"
type: decision
title: "ADR-0009: Section schema baseline"
description: The section brief schema in `sections/_schema.md` takes a version for the first time, at 1.0.0, as its shape stands since the layer opened on 2026-12-06. It adopts the component schema's bump rule and the rules of ADR-0005 to ADR-0007. No section brief exists yet, so nothing needs migrating.
tags: [sections, schema, decision]
adr: "0009"
status: accepted
decided: 2026-12-13
schema: sections
schema-version: 1.0.0
timestamp: 2026-12-13
---

# ADR-0009 — Section schema baseline

The owner's decision of 2026-12-13 on issue #147, recorded the same day.

## Context

`sections/_schema.md` was written in PR #124 (commit 1008554, merged 2026-12-06), when the owner opened sections as a third layer beside components and patterns (See 36-composition-tiers-and-sections). It has not changed shape since, and no section brief has been written against it. ADR-0005 brings it under the shared log.

## Decision

The section schema takes `schema-version: 1.0.0`, the shape as it stands in `sections/_schema.md` on this date. From here it follows the component schema's bump rule, applied to its canonical keys, their named sub-fields and their ALWAYS/SCALES designations, and the rules of ADR-0005 (one log), ADR-0006 (a MAJOR migrates every brief in its PR) and ADR-0007 (what the MCP server returns). `sections/_schema.md` points to `components/_schema.md` for the classification rather than restating it.

## Consequences

- There is no history to backfill and no brief to migrate. The first section brief, a hero, is written against 1.0.0.
- The schema's own conformance note expects the first brief to refine the shape before it hardens. Any refinement that brief forces is now a versioned change with a record, classified by the same test as any other.

## Version

**Sections 1.0.0, the baseline.** This is the first versioned shape, in the same sense as ADR-0001. It includes ADR-0006 and ADR-0007, which land in the same PR. The component schema does not move.

## Source

PR #124 (commit 1008554, merged 2026-12-06), read from `git log -- sections/_schema.md`. The owner's decision on issue #147, 2026-12-13. The version lives in `sections/_schema.md`.
