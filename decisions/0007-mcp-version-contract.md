---
okf_version: "0.1"
type: decision
title: "ADR-0007: How a schema version reaches an agent"
description: The contract for the vault's planned MCP server. It returns each schema's `schema-version` with every brief, pattern and section it serves, and serves the decision log as the changelog. It offers no version pinning until a consumer needs one. States a rule consumers rely on without moving any shape, so a PATCH to components 1.1.4.
tags: [components, schema, decision, mcp]
adr: "0007"
status: accepted
decided: 2026-12-13
schema: components
schema-version: 1.1.4
timestamp: 2026-12-13
---

# ADR-0007 — How a schema version reaches an agent

The owner's decision of 2026-12-13 on issue #146, recorded the same day.

## Context

The schema carries a version so that consumers "see exactly what's changed and opt in when ready" (Curtis, *Component Contracts and Schemas*, Jul 2026, `_source-text/ext-curtis-contracts-and-schemas.txt`). The consumer that most needs the signal is an agent reading briefs through the vault's planned MCP server (issue #9). Nothing said whether that server exposes the version, a changelog, or a way to pin one, so an agent had no way to learn that the shape under a brief had moved (issue #146).

## Decision

The contract for the MCP server, binding when it is built:

- **It returns the governing schema's `schema-version` with every brief, pattern and section it serves**: the component schema's with a component brief, the pattern schema's with a pattern, the section schema's with a section. The version is read from the `schema-version` field of that schema's `_schema.md`, its one source; briefs still do not declare it.
- **It serves the decision log as the changelog.** The records in `decisions/` are the changelog, filtered by their `schema:` key (ADR-0005), so there is no second changelog to keep in step with them.
- **No version pinning until a consumer needs it.** The server serves the current version only. Pinning waits for a consumer that cannot move with the vault, and that consumer's need gets its own record.

## Consequences

- An agent can compare the version it was built against with the version it is served, and read the records between the two to see what moved. Under ADR-0006 any version it is served is fully migrated, so the comparison is meaningful.
- Because the log is the changelog, every record has to stay accurate as served text: the five-section format and the `schema-version` key in each record are part of what the server returns.
- No pinning means a MAJOR reaches every consumer at once. That is acceptable while the vault is the only producer and the consumers are agents reading it live; a consumer that ships a build against a version is the trigger to revisit.

## Version

**Components 1.1.4, a PATCH.** This decision adds, removes, renames, reorders and redesignates nothing, so it is neither MAJOR nor MINOR. It earns a PATCH because it states a rule a consumer relies on: what the server returns alongside a brief and where the changelog is. The pattern and section schemas take it in their 1.0.0 baselines (ADR-0008, ADR-0009), which land in the same PR.

## Source

The owner's decision on issue #146 (*Schema version: how a bump reaches agents via the MCP server*), 2026-12-13, deferred from PR #145 and issue #9. The contract lives in `decisions/index.md`, *How a version reaches a consumer*, and `components/_schema.md`, *Schema version*.
