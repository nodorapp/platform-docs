# ADR-0002: Multi-tenant data model and RBAC

**Status:** Accepted
**Date:** 2026-12-10

## Context

A project can be shared between organizations, each with different roles on it. A schema-per-tenant model doesn't fit this: a project crosses organizational boundaries, so there is no single tenant that owns it.

## Decision

A shared schema in Postgres, with `project_organizations` and `project_memberships` separating an organization-level role from a role scoped to a specific project, plus Postgres RLS as a defense-in-depth layer on top of the application-level checks.

## Consequences

Authorization logic has two axes to reason about (organization role vs. project role) instead of one, which adds some complexity to the permission model, but it directly matches how projects are actually shared between organizations. RLS adds a second enforcement layer so a bug in application-level RBAC isn't the only thing standing between a query and another tenant's data.

## Alternatives considered

- One database per organization — rejected: doesn't model a project shared across organizations without duplicating or syncing data between databases.
