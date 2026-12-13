---
okf_version: "0.1"
type: decision
title: "ADR-0008: Pattern schema baseline"
description: The pattern brief schema in `patterns/_schema.md` takes a version for the first time, at 1.0.0, as its shape stands after three unversioned changes between June and December 2026. It adopts the component schema's bump rule and the rules of ADR-0005 to ADR-0007. One key, `rules`, read as ALWAYS and was carried by none of the six pattern briefs; on the owner's decision of 2026-12-13 it was retrofitted into the six briefs, with no bump, because the baseline already listed `rules` as ALWAYS and the retrofit brings the briefs into conformance.
tags: [patterns, schema, decision]
adr: "0008"
status: accepted
decided: 2026-12-13
schema: patterns
schema-version: 1.0.0
timestamp: 2026-12-13
---

# ADR-0008 — Pattern schema baseline

The owner's decision of 2026-12-13 on issue #147, recorded the same day. The history in Context is backfilled from the commits that made it.

## Context

The pattern schema changed shape three times before it had a version (`git log -- patterns/_schema.md`):

- **Opened, 2026-06-18** (commit 7c80f98). A recommended spine, looser than the component schema on purpose: a small ALWAYS core plus SCALES sections that follow the pattern's tier, with four tiers.
- **Reshaped the same day** (commit 4597fab), from the dual-agent meta-research run. Four tiers collapsed to three (`composition`, `flow`, `layout-and-shell`) and the state-convention tier was dissolved into Foundations; a `goal` facet entered the frontmatter and `identity`; a SCALES *Reference instantiations* section and `reference_instantiations` key were added; `decision_rules` moved toward `{ if, use }` form and `requires` toward typed catalogue ids. Every pattern brief was written after this commit.
- **Extended, 2026-12-06** (PR #124, commit 1008554), from the blocks-and-tiers promotion (See 36-composition-tiers-and-sections). A `rules` key split into `lintable` and `judgement`, and a SCALES `realised-by` key naming the components, sections or templates that instantiate a pattern.

Under today's bump rule the tier collapse would have been MAJOR and the additions MINOR, except one. The §16 key list reads "ALWAYS unless noted", and `rules` is not noted, so it was added as ALWAYS. None of the six pattern briefs carried it. On the owner's decision of 2026-12-13 it was retrofitted into the six briefs; no bump, because the baseline already listed `rules` as ALWAYS and the retrofit brings the briefs into conformance.

## Decision

The pattern schema takes `schema-version: 1.0.0`, the shape as it stands in `patterns/_schema.md` on this date. The earlier states are not given versions after the fact; this record is their history. From here the schema follows the component schema's bump rule, applied to the §16 keys, their named sub-fields and the ALWAYS/SCALES designations of the spine and the §16 block, and the rules of ADR-0005 (one log), ADR-0006 (a MAJOR migrates every brief in its PR) and ADR-0007 (what the MCP server returns). `patterns/_schema.md` points to `components/_schema.md` for the classification rather than restating it.

## Consequences

- **The six pattern briefs did not conform to the baseline on `rules`.** They were written before the key existed, and its December addition as ALWAYS was not migrated. Had the schema been versioned, ADR-0006 would have required the retrofit in PR #124. The baseline recorded the gap rather than resolving it, because the two ways to close it differ: retrofit `rules` into the six briefs, or demote `rules` to SCALES (a MINOR under ADR-0004). That choice was the owner's, and until it was made the MCP contract's promise that a served version is fully migrated did not hold for patterns. **Resolved:** on the owner's decision of 2026-12-13, `rules` was retrofitted into the six briefs; no bump, because the baseline already listed `rules` as ALWAYS and the retrofit brings the briefs into conformance. The promise now holds for patterns 1.0.0.
- Every other ALWAYS key in the §16 block is carried by all six (checked against each brief on 2026-12-13); `realised-by` is SCALES and adopted on next revision, as a MINOR would be.
- The tier collapse is part of the baseline, not a recorded MAJOR. No pattern brief existed in the four-tier shape, so nothing was left non-conforming by it.

## Version

**Patterns 1.0.0, the baseline.** This is the first versioned shape, so it is the baseline in the same sense as ADR-0001. It includes ADR-0006 and ADR-0007, which land in the same PR. The component schema does not move.

## Source

Commits 7c80f98 and 4597fab (2026-06-18, direct commits with no PR) and PR #124 (commit 1008554, merged 2026-12-06), read from `git log -- patterns/_schema.md`. The owner's decision on issue #147, 2026-12-13. The `rules` retrofit: PR #169, on the owner's decision of 2026-12-13. The version lives in `patterns/_schema.md`.
