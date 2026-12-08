---
okf_version: "0.1"
type: decision-log
title: Component Schema Decisions
description: The architectural decision records for the component §15 schema in `components/_schema.md`. One numbered file per decision that changes the schema's shape or the rule that versions it, each stating the version bump it drives. 0001 to 0003, backfilled on 2026-12-08, record the decisions that took the schema to 1.1.0; 0004 refines the bump rule, a PATCH to 1.1.1.
tags: [index, components, schema, decisions]
timestamp: 2026-12-08
---

# Component Schema Decisions

A brief records what a component *is*. This log records why the schema every brief conforms to is shaped the way it is, and how that shape changed. Curtis's test is the reason it exists: "Is there a record of why the contract is shaped the way it is, and how that shape changed over time?" He is blunt about the alternative: "A contract that changes without governance was never actually a contract" (Curtis, *Component Contracts and Schemas*, Jul 2026, `_source-text/ext-curtis-contracts-and-schemas.txt`). The schema governed here is `components/_schema.md`; the bump rule is stated there.

---

## Decisions

| ADR | Decision | Decided | Bump | Version |
|---|---|---|---|---|
| [0001](0001-keys-locked-values-prose.md) | Keys locked, values prose | 2026-06-15 | baseline | 1.0.0 |
| [0002](0002-button-vocabulary-reconciliation.md) | Button vocabulary reconciliation: values reconcile downstream, keys do not move | 2026-07-06 | PATCH | 1.0.1 |
| [0003](0003-slots-and-subcomponents.md) | `slots` and `subcomponents` added as SCALES keys | 2026-12-06 | MINOR | 1.1.0 |
| [0004](0004-bump-rule-classification.md) | The bump rule classifies every shape change: designation, order, named sub-fields | 2026-12-08 | PATCH | 1.1.1 |

0001 to 0003 were written on 2026-12-08 from the commits and PRs that made the decisions, and each says so in its opening line. 0004 was recorded the day it was decided.

---

## When a decision needs a record

Any change that moves the schema's shape gets an ADR, in the same PR as the change, and the PR bumps `schema-version` in `components/_schema.md`. The bump class follows one test: a change that makes an existing conforming brief non-conforming, or removes a name a consumer may read, is MAJOR; a change that adds or rearranges without doing either is MINOR; and a clarification that changes no shape is a PATCH if it states a rule a consumer relies on, otherwise no bump (ADR-0004). `components/_schema.md` applies the test to each kind of shape change, adding, removing, renaming, reordering, redesignating, and changing a named sub-field, and is the one place that list lives. A brief's own content changes, and a downstream implementation's choice of values, are not schema decisions and get no ADR here; ADR-0002 is the record of why.

## Format

One file per decision, named `NNNN-<slug>.md`, numbered in order and never reused. The frontmatter carries the OKF keys every vault file carries (`type: decision`, `title`, `description`, `tags`, `timestamp`) plus `adr`, `status`, `decided` and `schema-version`, the version the decision produced. The body is short and keeps five sections in this order: **Context** (what forced the decision), **Decision**, **Consequences**, **Version** (the bump class and why), and **Source** (PR, commit, file). `status` is `proposed`, `accepted`, or `superseded by NNNN`. An accepted record is not rewritten when the schema later moves; the later decision gets its own record and the earlier one is marked superseded. Copy an existing ADR as the template; a separate template file would be one more thing to drift.
