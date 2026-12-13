# ADR-0030: A linked organization's ceiling role bounds its members' project roles by permission subset

**Status:** Accepted
**Date:** 2026-12-11

## Context

ADR-0025 replaced `project_organizations.access_level` (a fixed `inspector`/`observer` enum) with `project_organizations.ceiling_role_id`, an FK to a project-scoped role, calling it the "access ceiling" of the organization linked to a project. Neither ADR-0025 nor the schema says what actually keeps a `project_memberships.role_id` for that organization's members at or under that ceiling: the `enforce_ceiling_role_scope` trigger only checks that `ceiling_role_id` itself has `scope = 'project'` and, if custom, belongs to the project's owning organization — it says nothing about the *member's own* role. Without that rule, "ceiling" is a name with no enforced meaning: a linked organization's member could be granted any project role at all, including one with more permissions than the ceiling allows.

## Decision

When a `project_memberships` row's `organization_id` differs from the project's owning organization (i.e. the member joins through a linked organization, per `enforce_project_membership_ceiling`), the membership's `role_id` must name a role whose permission set is a subset of — or equal to — the linked `project_organizations.ceiling_role_id`'s permission set. This is checked by the Go backend (the `projects` module, using the `rbac` module's permission data), not by a Postgres trigger: comparing two roles' permission sets needs a join across `role_permissions` for both roles, which is reasonable in application code and avoids a second plpgsql trigger duplicating the authorization engine's own data access.

A ceiling is therefore a cap on capability, not a fixed assignment: the organization's admin can still grant a specific member a narrower project role than the ceiling (e.g. a firm capped at "inspector" assigns one reviewer the more limited "observer" role), but never a role that can do anything the ceiling role can't.

## Consequences

Makes "ceiling" mean what its name says: the strongest access any member of that linked organization can have on the project, with room for the linked organization to still differentiate access among its own members below that cap. The check is a backend-side permission-subset comparison rather than a simple role-identity check, so it costs a bit more code than "role_id must equal ceiling_role_id" would, in exchange for the flexibility ADR-0025's own dynamic-role design implies "ceiling" was meant to have.

## Alternatives considered

- Exact-role-only: every member joining through a linked organization must be granted exactly `ceiling_role_id`. Simpler to implement and reason about (identity comparison, no permission-set join), but removes the linked organization's ability to give its own members different levels of access within the project, which "ceiling" as a maximum — rather than a fixed assignment — implies it should allow.
