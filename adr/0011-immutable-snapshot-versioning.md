# ADR-0011: Versioning via immutable snapshots

**Status:** Superseded by ADR-0027
**Date:** 2026-12-10

## Context

Editing a checklist template must not retroactively change reports that were already completed against an earlier version of that template.

## Decision

A generic `entity_versions` table for checklists, templates, and meeting minutes. Checklist instances reference a fixed `template_version_id`, never the live template.

## Consequences

A completed checklist stays exactly as it was answered, regardless of later edits to the template it was based on, which matters because these records are compliance evidence. The generic `entity_versions` table is simpler to build and query than full event sourcing, at the cost of not getting a full event log of every intermediate change — only immutable snapshots at the points that matter.

## Alternatives considered

- Full event sourcing — rejected: more machinery (event store, replay logic) than this problem needs; immutable snapshots solve the actual requirement (don't let template edits retroactively change completed reports).
