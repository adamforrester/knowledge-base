---
okf_version: "0.1"
type: decision
title: "ADR-0002: Button vocabulary reconciliation"
description: A downstream implementation may reconcile a brief's recommended vocabulary without touching the locked keys. The keys are the contract; the vocabulary is a value. Worked example is Button's intent and appearance terms as the Prism3 engine settled them. A clarification with no shape change, so a PATCH to 1.0.1.
tags: [components, schema, decision]
adr: "0002"
status: accepted
decided: 2026-07-06
schema-version: 1.0.1
timestamp: 2026-12-08
---

# ADR-0002 — Button vocabulary reconciliation

Backfilled on 2026-12-08 from PR #1. The decision itself is unchanged; this file only records it.

## Context

The Button brief recommends a two-axis model, `intent` plus `appearance`, with values drawn from the field study (`components/button.md` §3). When the Prism3 generation engine built Button, it settled on its own terms: appearances `filled` / `outline` / `text` in place of `solid` / `outline` / `plain`, and colours `primary` / `neutral` / `destructive` with an optional `accent` (`components/button.md` §3, *Prism3 adoption*; `Prism3/docs/20-interactive-color-system`). The question was whether the brief, its §15 block or the schema had to change to match.

## Decision

None of them changes shape. The locked keys are the contract and a brief's vocabulary is a value, so a downstream implementation may reconcile the vocabulary without touching any key. The reconciliation is recorded where it is authoritative, in the implementation, and the brief carries a marked note pointing at it. The field research and Button's §15 block stay as researched. This is the brief-upstream, engagement-data-downstream relationship (See 30-generated-from-data-documentation) applied to the schema (PR #1, "approach B").

## Consequences

- `components/_schema.md` gained one paragraph stating the rule, with Button as the worked example.
- `components/button.md` §3 gained the *Prism3 adoption* note. Its §15 block was not edited.
- A consumer reading a brief cannot assume an implementation uses the brief's values. It can assume the implementation uses the brief's keys.

## Version

**1.0.1, a PATCH.** We read the version class from the diff, not the PR title. Commit 26e4d29 changed `_schema.md` by one added paragraph and a timestamp, and `button.md` by a §3 note and a timestamp. No key was added, removed, renamed or reordered, and no brief's §15 block changed. It is not a MAJOR: the PR reconciled *values* downstream, and the issue that later proposed backfilling it calls it a vocabulary reconciliation, not a key rename (issue #9). It is not a MINOR either, because nothing was added to the shape. It earns a PATCH rather than no bump because it states a rule a consumer relies on: a downstream value may differ from the brief's.

## Source

PR #1 (*Button intent/appearance reconciliation*, merged 2026-07-06), commit 26e4d29. The rule lives in `components/_schema.md`; the worked example in `components/button.md` §3.
