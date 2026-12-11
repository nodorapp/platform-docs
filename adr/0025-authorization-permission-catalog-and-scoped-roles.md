# ADR-0025: Authorization — permission catalog and scoped roles (replaces free-text role)

**Status:** Accepted
**Date:** 2026-12-11

## Context

`org_memberships` and `project_memberships` store role as a free-text column. Fixing role names in application code (`if role == "admin"`) forces a backend change every time an organization needs a role variant. Likewise, `project_organizations.access_level` is a fixed enum, so the access ceiling of an organization linked to a project can only ever be "inspector" or "observer" — never a different, dynamic project role.

## Decision

`org_memberships` and `project_memberships` reference roles via `role_id` instead of a free-text `role`. A permission catalog (`permissions`: `key`, `scope` `organization|project`, `description`) is introduced — fixed and versioned by migration, not user-editable. `roles` groups permissions through `role_permissions` and has two origins: system roles (`organization_id` NULL, `is_system=true`, seeded by the platform — e.g. Owner/Admin/Member/Viewer at organization scope, Manager/Collaborator/Inspector/Observer at project scope) and custom roles per organization (`organization_id` not null), which any organization can create by combining whichever catalog permissions apply to its scope. A role marked `is_owner` is never evaluated against `role_permissions`: it always carries every present and future permission, guaranteeing an organization is never left without a role that has full control. The access ceiling of an organization linked to a project (formerly `project_organizations.access_level`, a fixed enum) becomes `project_organizations.ceiling_role_id`, an FK to project-scoped roles — so the ceiling is dynamic too, and can be any project role, not only "inspector" or "observer".

## Consequences

Separates "what can be done" (permission) from "what it's called" (role): the same permission catalog builds any role combination without touching the authorization engine, and organizations can add role variants without a backend change. The cost is a heavier schema (catalog, roles, role_permissions, role_id FKs) than a plain string column, and a one-time migration of existing free-text roles and `access_level` values into seeded system roles.

## Alternatives considered

- Fixed per-scope role enums — what v0.1.3 already had, with roles as specific as "cadro"/"colegio". Solves today's case but forces a schema migration every time a new kind of collaborator appears.
