---
okf_version: "0.1"
type: decision
title: "ADR-0010: A MAJOR adds a vault-check rule for its new shape"
description: The PR that lands a MAJOR schema change also adds a vault-check rule for the new shape wherever it can be checked mechanically, or its record says why it cannot. This makes ADR-0006's migration hard to quietly undo. It states a rule consumers rely on without moving any shape, so it is a PATCH to components 1.1.5.
tags: [components, schema, decision]
adr: "0010"
status: accepted
decided: 2026-12-15
schema: components
schema-version: 1.1.5
timestamp: 2026-12-15
---

# ADR-0010 — A MAJOR adds a vault-check rule for its new shape

The owner's decision of 2026-12-15 on issue #168, recorded the same day.

## Context

ADR-0006 lands a MAJOR in the same PR as every affected brief brought into conformance, so no version is ever served half-migrated. Nothing kept it that way afterwards. A brief written or revised after the MAJOR could carry the old shape, and only a reviewer reading for it would notice. ADR-0006 left open whether the vault check should guard the new shape (issue #168). PJ Onori's DSDS ships a migration script with each version bump and validates documents against its schema with AJV (`_source-text/ext-onori-dsds.txt`). The vault check (`scripts/vault-check.py`) checks structure today, not any schema's shape.

## Decision

**A MAJOR's PR adds a vault-check rule for the new shape wherever the shape can be checked mechanically.** Examples are a renamed key that must no longer appear, or a promoted key that every brief's YAML block must carry. The rule lands in the same PR as the migration, and it fails by name on a brief in the old shape. Where a shape cannot be checked mechanically, for example a prose value or a judgement about content, the record says so and adds no check that cannot fail. A MINOR adds no rule, because a brief that has not adopted it still conforms.

The rule is stated once, in `components/_schema.md`, *Schema version*. The pattern and section schemas point there (ADR-0005).

## Consequences

- The migration in ADR-0006 cannot quietly regress after it lands. A brief in the old shape fails the vault check, which runs on every PR.
- A MAJOR costs a check as well as a catalogue pass. That fits ADR-0006's aim of making a breaking change expensive enough to be argued for.
- The first MAJOR will add the vault check's first shape rule, and with it the code for reading each brief's YAML block. Until then the vault check stays structural.
- Each new rule is mutation-tested like the existing checks: break one brief in a copy of the tree and confirm the rule fails by name.

## Version

**Components 1.1.5, a PATCH.** This decision adds, removes, renames, reorders and redesignates nothing, so it is neither MAJOR nor MINOR. It earns a PATCH because it states a rule a consumer relies on: a version that has passed a MAJOR stays in its new shape. The pattern and section schemas take no bump of their own. They apply the rules for a MAJOR through their pointer to `components/_schema.md`, *Schema version*, where this rule now lives. Unlike ADR-0006, which their baselines adopted by name (ADR-0008, ADR-0009), this rule reaches them after their baselines. A reader filtering the log by `schema: patterns` or `schema: sections` (ADR-0007) will not see this record; the pointer is how it applies (see KB issue #172).

## Source

The owner's decision on issue #168 (*Decide: should a MAJOR schema bump add a vault-check rule for its new shape?*), 2026-12-15. The question was left open by ADR-0006 in PR #164. The rule lives in `components/_schema.md`, *Schema version*.
