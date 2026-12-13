---
okf_version: "0.1"
type: decision
title: "ADR-0001: Keys locked, values prose"
description: The §15 component schema is formalised. Top-level keys, their order and the ALWAYS/SCALES rule are locked; values stay free-form prose; `inherits:` and `notes.unverified:` are locked conventions; typed values are deferred. Sets the schema at 1.0.0.
tags: [components, schema, decision]
adr: "0001"
status: accepted
decided: 2026-06-15
schema: components
schema-version: 1.0.0
timestamp: 2026-12-08
---

# ADR-0001 — Keys locked, values prose

Backfilled on 2026-12-08 from the commit that made the decision. The decision itself is unchanged; this file only records it.

## Context

The first six briefs (Button, Text Field, Textarea, Divider, Icon, Select) carried their §15 block as free-form YAML, so the shape could settle through real use before anything was fixed (`components/index.md`, *The §15 schema*). By the sixth brief it had settled, but five of the six blocks ordered their keys differently from the order that was then locked; only Textarea already matched (commit 4aeb747). Textarea and Select had also grown a convention the others lacked: naming the substrate a component stands on instead of copying it (`components/_schema.md`, *Two locked conventions*).

## Decision

We lock the shape, not the values. The top-level keys, their order (mirroring the brief's prose spine) and the ALWAYS/SCALES rule are fixed. Values stay free-form prose: a string, a list, a map or nested prose, whichever carries the meaning. Two conventions are locked with the keys: `inherits:` on `api`, `states`, `accessibility` and `i18n`, and `notes.unverified:` as the standing home for claims without `_source-text/` backing. Every brief keeps a complete, self-contained §15 block; `components/_schema.md` defines the shape they share and does not replace any of them. A typed, machine-validated schema is deferred until the catalogue is larger.

## Consequences

- All six launch briefs were retrofitted to the canonical key order in the same commit. Values were not touched; only top-level ordering moved (commit 4aeb747).
- A new key enters `_schema.md` first, with an ALWAYS/SCALES designation and a spine mapping, and is used after. ADR-0003 is the first key added under this rule.
- Because values are prose, a downstream implementation can settle a brief's vocabulary without changing the contract. ADR-0002 makes that explicit.
- Nothing machine-validates a brief. Conformance is read, not checked.

## Version

**1.0.0.** This is the first locked shape, so it is the baseline. The free-form blocks before it had no version and no shape to compare against.

## Source

Commit 4aeb747 (*Formalise the §15 component-schema shape; retrofit all six briefs*, 2026-06-15), a direct commit with no PR. The decision text lives in `components/_schema.md`, *What "locked" means here*.
