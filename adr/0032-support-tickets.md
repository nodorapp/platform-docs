# ADR-0032: Support tickets added to the domain

**Status:** Accepted
**Date:** 2026-12-12

## Context

The v0.1.3 production dump (`tickets`, `mensajes_tickets`, `archivos_mensajes_tickets`) showed a support-ticket feature in real use that was never part of the original product design discussion. It was folded into the schema (`tickets`, `ticket_messages`, `media_assets.owner_type` including `'ticket_message'`) and the permission catalog (`ticket.create`/`ticket.respond`, both organization-scoped, both granted to the `member` system role) when the schema was first written, but no ADR recorded the decision itself. This one closes that gap after the fact, now that the feature is fully built.

## Decision

Support tickets are a first-class domain feature, not a bolt-on: any organization member can open a ticket and respond on it (`ticket.create`/`ticket.respond`); a platform admin can respond on — and, per this ADR, also list and read — any organization's tickets, via an explicit `rbac.Service.IsPlatformAdmin` fallback wherever plain organization-membership gating would otherwise block a platform admin from seeing a ticket they need to act on. Attachments reuse `observations.Service`'s owner-type-agnostic media-asset primitives (`RequestMediaUpload`/`ConfirmMediaUpload`/`ListMediaByOwner` against `owner_type='ticket_message'`) rather than `tickets` duplicating upload/storage logic or importing `observations`' concrete types directly (module-boundary rule, ADR-0016/0028) — these primitives persist and retrieve by `(owner_type, owner_id)` without enforcing any permission themselves; `tickets.Service` checks `ticket.respond` first, then calls them.

## Consequences

Support tickets get the same permission-catalog, media-asset, and audit treatment as every other domain feature instead of a special-cased side system. The one real gap this surfaced — platform admins could respond to a ticket via the permission bypass but couldn't list or read one first without already having its id out of band, since plain membership checks (unlike permission checks) have no platform-admin bypass — is fixed by this ADR's explicit platform-admin fallback in ticket *read* paths specifically: a deliberate, documented divergence from the plain-membership-only read pattern used elsewhere (e.g. a project's field data, where platform admins do not get blanket read access).

## Alternatives considered

- Leave ticket reads gated on plain organization membership only, requiring support staff to be added as members of every organization to see their tickets — rejected as operationally unworkable for a support team serving many organizations.
