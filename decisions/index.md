---
okf_version: "0.1"
type: decision-log
title: Schema Decisions
description: The one architectural decision log for the three brief schemas, `components/_schema.md`, `patterns/_schema.md` and `sections/_schema.md`. One numbered file per decision that changes a schema's shape or the rules that version it, each naming the schema it changes and the version it drives. 0001 to 0004 took the component schema to 1.1.1; 0005 to 0007 move the log here, set the MAJOR migration rule and the MCP version contract, taking it to 1.1.4; 0008 and 0009 set the pattern and section baselines at 1.0.0; 0010 has a MAJOR add a vault-check rule for its new shape (components 1.1.5), and 0011 rewords the pattern lintable test (patterns 1.0.1).
tags: [index, components, patterns, sections, schema, decisions]
timestamp: 2026-12-15
---

# Schema Decisions

A brief records what a component, pattern or section *is*. This log records why the schemas the briefs conform to are shaped the way they are, and how that shape changed. Curtis's test is the reason it exists: "Is there a record of why the contract is shaped the way it is, and how that shape changed over time?" He is blunt about the alternative: "A contract that changes without governance was never actually a contract" (Curtis, *Component Contracts and Schemas*, Jul 2026, `_source-text/ext-curtis-contracts-and-schemas.txt`). Three schemas are governed here, `components/_schema.md`, `patterns/_schema.md` and `sections/_schema.md`, in one log (ADR-0005). The bump rule is stated in `components/_schema.md`, and the other two point to it.

---

## Decisions

| ADR | Schema | Decision | Decided | Bump | Version |
|---|---|---|---|---|---|
| [0001](0001-keys-locked-values-prose.md) | components | Keys locked, values prose | 2026-06-15 | baseline | 1.0.0 |
| [0002](0002-button-vocabulary-reconciliation.md) | components | Button vocabulary reconciliation: values reconcile downstream, keys do not move | 2026-07-06 | PATCH | 1.0.1 |
| [0003](0003-slots-and-subcomponents.md) | components | `slots` and `subcomponents` added as SCALES keys | 2026-12-06 | MINOR | 1.1.0 |
| [0004](0004-bump-rule-classification.md) | components | The bump rule classifies every shape change: designation, order, named sub-fields | 2026-12-08 | PATCH | 1.1.1 |
| [0005](0005-one-decision-log.md) | components | One decision log for the three brief schemas, moved to `decisions/` | 2026-12-13 | PATCH | 1.1.2 |
| [0006](0006-major-bump-migration.md) | components | A MAJOR bump migrates every brief in the same PR | 2026-12-13 | PATCH | 1.1.3 |
| [0007](0007-mcp-version-contract.md) | components | How a schema version reaches an agent: the MCP server's contract | 2026-12-13 | PATCH | 1.1.4 |
| [0008](0008-pattern-schema-baseline.md) | patterns | Pattern schema baseline, with its unversioned history | 2026-12-13 | baseline | 1.0.0 |
| [0009](0009-section-schema-baseline.md) | sections | Section schema baseline | 2026-12-13 | baseline | 1.0.0 |
| [0010](0010-major-adds-shape-check.md) | components | A MAJOR adds a vault-check rule for its new shape | 2026-12-15 | PATCH | 1.1.5 |
| [0011](0011-pattern-lintable-test.md) | patterns | The pattern lintable test names cross-component contracts | 2026-12-15 | PATCH | 1.0.1 |

0001 to 0003 were written on 2026-12-08 from the commits and PRs that made the decisions, and each says so in its opening line. 0004 to 0011 were recorded the day they were decided; 0008 also backfills the pattern schema's history before it had a version. The current versions are components 1.1.5, patterns 1.0.1 and sections 1.0.0, each stated in its own `_schema.md`.

**Errata, 2026-12-18.** Two accepted records were corrected without a new decision, because each misstated a fact, not a rule. ADR-0006's Context said DSDS validates in CI; its source describes AJV validation and per-bump migration scripts, and says nothing of CI (KB issue #173). ADR-0007's Context cited issue #9 for the planned MCP server; #9 is the closed schema-governance pilot, and the server is tracked as issue #174 (KB issue #175). Neither changes a decision or a version.

**What changed in 0001 to 0004 when the log moved.** The log lived in `components/decisions/` until ADR-0005 moved it here on 2026-12-13, keeping every number and filename. Two mechanical edits were made to those accepted records at the move, and nothing else: each gained `schema: components` in its frontmatter, and ADR-0004's one reference to the old index path now names this file. Their text and their decisions are unchanged. ADR-0003's remark that the pattern and section schemas are not governed by this log was true when written and is left as it stands.

---

## When a decision needs a record

Any change that moves a schema's shape gets an ADR, in the same PR as the change, and the PR bumps `schema-version` in that schema's `_schema.md`. The bump class follows one test: a change that makes an existing conforming brief non-conforming, or removes a name a consumer may read, is MAJOR; a change that adds or rearranges without doing either is MINOR; and a clarification that changes no shape is a PATCH if it states a rule a consumer relies on, otherwise no bump (ADR-0004). `components/_schema.md` applies the test to each kind of shape change, adding, removing, renaming, reordering, redesignating, and changing a named sub-field, and is the one place that list lives; the pattern and section schemas apply the same list to their own keys (ADR-0008, ADR-0009). A brief's own content changes, and a downstream implementation's choice of values, are not schema decisions and get no ADR here; ADR-0002 is the record of why.

**A MAJOR migrates every brief in its own PR.** A MAJOR change lands in the same PR as every affected brief brought into conformance, so the vault is never half-migrated. Its record lists the briefs the PR touched (ADR-0006), and the PR adds a vault-check rule for the new shape wherever it can be checked mechanically, or the record says why not (ADR-0010). A MINOR is still adopted when a brief is next revised, because a brief that has not adopted it still conforms.

## How a version reaches a consumer

The vault's planned MCP server returns each schema's `schema-version` with every brief, pattern and section it serves, read from that schema's `_schema.md`, and serves this log as the changelog, filtered by each record's `schema:` key. Version pinning was not decided and gets its own record when it is (ADR-0007). Because the log is served as written, a record is the changelog entry, not notes toward one.

## Format

One file per decision, named `NNNN-<slug>.md`, numbered in order and never reused. The frontmatter carries the OKF keys every vault file carries (`type: decision`, `title`, `description`, `tags`, `timestamp`) plus `adr`, `status`, `decided`, `schema` (`components`, `patterns` or `sections`: the one schema the record changes) and `schema-version`, the version of that schema the decision produced. A decision that moves more than one schema gets one record per schema. Numbers are global across the three schemas, so one schema's sequence has gaps. The body is short and keeps five sections in this order: **Context** (what forced the decision), **Decision**, **Consequences**, **Version** (the bump class and why), and **Source** (PR, commit, file). `status` is `proposed`, `accepted`, or `superseded by NNNN`. An accepted record is not rewritten when the schema later moves; the later decision gets its own record and the earlier one is marked superseded. Copy an existing ADR as the template; a separate template file would be one more thing to drift.
