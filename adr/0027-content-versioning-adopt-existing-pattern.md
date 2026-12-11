# ADR-0027: Content versioning — adopt the existing pattern (supersedes the entity_versions proposal in ADR-0011)

**Status:** Accepted
**Date:** 2026-12-11

## Context

ADR-0011 proposed a generic `entity_versions` table for `checklist_templates`, `checklists`, and `minutes`, so that editing a template never retroactively changes reports already completed against an earlier version. That table has not been built, while v0.1.3 already has a proven versioning pattern in production for the same kind of content.

## Decision

Adopt the pattern already used in v0.1.3 — `root_uuid` + `parent_uuid` + `version` + `is_current` as columns on the same table — for `checklist_templates`, `checklists`, and `minutes`, instead of the generic `entity_versions` table originally proposed in ADR-0011. Each edit creates a new row with its own `id`, the same `root_uuid` as the first version, `parent_uuid` pointing at the previous version, `version` incremented, and `is_current=true` (flipping off the previous row's `is_current`). A completed checklist still references the specific template version `id` it was filled against (never "the current version"), preserving ADR-0011's immutability rule.

## Consequences

The pattern is already proven with real production data, so migrating existing data is more direct than building a parallel generic table. The cost is that versioning logic (and the `root_uuid`/`parent_uuid`/`version`/`is_current` columns) is duplicated across each versioned table instead of living once in a shared `entity_versions` table.

## Alternatives considered

- `entity_versions` as a separate snapshot table (the original ADR-0011 proposal) — more generic, but rewrites something that already works, with no clear benefit at this scale.
