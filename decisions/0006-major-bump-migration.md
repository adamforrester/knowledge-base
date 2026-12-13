---
okf_version: "0.1"
type: decision
title: "ADR-0006: A MAJOR bump migrates every brief in the same PR"
description: A MAJOR schema change lands in the same PR as every affected brief brought into conformance, so the vault is never half-migrated. Its decision record lists the briefs it touched, and the vault check gains a rule for the new shape wherever the shape can be checked. States a rule consumers rely on without moving any shape, so a PATCH to components 1.1.3.
tags: [components, schema, decision]
adr: "0006"
status: accepted
decided: 2026-12-13
schema: components
schema-version: 1.1.3
timestamp: 2026-12-13
---

# ADR-0006 — A MAJOR bump migrates every brief in the same PR

The owner's decision of 2026-12-13 on issue #148, recorded the same day.

## Context

The bump rule says when a change is MAJOR (ADR-0004) but not what happens to the briefs when one lands. A MINOR has an answer: a brief adopts new keys when it is next revised and still conforms meanwhile (ADR-0003). A MAJOR has none, because by definition it leaves existing briefs non-conforming, and the component catalogue alone holds more than fifty of them. Issue #148 named the options: retrofit in one pass, retrofit on next revision, or an alias period in which both shapes are accepted. PJ Onori's DSDS scripts a migration per bump and validates in CI (`_source-text/ext-onori-dsds.txt`). No MAJOR has landed here yet.

## Decision

**A MAJOR change lands in the same PR as every affected brief brought into conformance, so the vault is never half-migrated.** There is no alias period and no retrofit-on-next-revision for a MAJOR. The decision record for the bump lists every brief the PR touched. The vault check gains a rule for the new shape wherever the shape can be checked mechanically, in the same PR, so the migration cannot quietly regress after it lands.

The rule is stated once, in `components/_schema.md`, *Schema version*, and the pattern and section schemas point there (ADR-0005).

## Consequences

- A consumer that reads a schema version can trust that every brief served under it conforms to it. A MAJOR is never a promise that briefs will catch up.
- A MAJOR costs a whole-catalogue pass. That cost is the point: it makes a breaking change expensive enough to be argued for.
- Retrofit-on-next-revision stays the rule for a MINOR, where a brief that has not adopted the change still conforms.
- The vault check carries no shape rule today, so the first MAJOR adds the first one. Where a shape cannot be checked mechanically (a prose value, a judgement about content), the record says so rather than adding a check that cannot fail.

## Version

**Components 1.1.3, a PATCH.** This decision adds, removes, renames, reorders and redesignates nothing, so it is neither MAJOR nor MINOR. It earns a PATCH because it states a rule a consumer relies on: that no version is ever served half-migrated. The pattern and section schemas take it in their 1.0.0 baselines (ADR-0008, ADR-0009), which land in the same PR.

## Source

The owner's decision on issue #148 (*Migration procedure for a MAJOR schema bump*), 2026-12-13, deferred from PR #145 and issue #9. The rule lives in `components/_schema.md`, *Schema version*.
