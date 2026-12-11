# Data model

| Entity | Key fields | Relationship |
| --- | --- | --- |
| organizations | name | — |
| users | email | — |
| org_memberships | role | organization + user |
| projects | owning organization | belongs to an organization |
| project_organizations | access scope | organizations linked to a project |
| project_memberships | project-specific role | user + project + organization |
| observations | type, description, geolocation | project |
| media_assets | storage_key, EXIF, checksum | observation or document |
| checklist_templates | name, version | organization |
| checklists | answers, template_version_id | project + template (fixed version) |
| minutes | content, attendees | project |
| entity_versions | snapshot, author | checklists, templates, and minutes |
| plans / plan_features | feature_key, value | plan |
| subscriptions | plan, status | organization |
| usage_counters | metric, value | organization |
| invites | email, role, token | organization/project |
| audit_log | action, diff | any entity |
| platform_admins | platform-level role | user (outside organizations) |

See ADR-0002 (multi-tenant model and RBAC), ADR-0010 (plans/entitlements), and ADR-0011 (versioning via immutable snapshots) for the decisions behind this shape.
