# ADR-0037: Multi-tenancy context in mobile — path-scoped requests, current_organization_id for session landing only

**Status:** Accepted
**Date:** 2026-12-13

## Context

The reference app carried the active organization/project as client-side state (`ActiveOrgCubit`/`ActiveProjectCubit`), injected into every request as `X-Organization-UUID`/`X-Project-UUID` headers via a `TokenInterceptor`, with the active organization's id persisted locally so a new session lands on the last-used organization. The new backend authorizes every request against an explicit organization/project id carried in the URL path — confirmed directly in the `organizations`, `projects`, and `observations` routes — with no implicit "current organization" concept anywhere in how an endpoint is authorized. A schema column, `users.current_organization_id`, already exists for session-landing convenience but was found unwired in the built API: not returned by `GET /me`, with no way to update it.

## Decision

Mobile never sends an organization or project header. Every repository call builds its request URL with the specific organization/project id the action concerns, taken from whatever screen or entity the user is acting on. Authorization is entirely the backend's responsibility, done per request against that explicit id — never against any client-side "active" state. `ActiveOrgCubit`/`ActiveProjectCubit` are kept, but strictly as UI state (which organization's branding/nav to show, which id to pre-fill when building a request), never as something a middleware or interceptor relies on for security.

`users.current_organization_id` gets wired into the backend: `GET /me` returns it, and the existing `PATCH /me` accepts updating it. The app reads it once on login/session-restore to pick `ActiveOrgCubit`'s initial value, and writes it whenever the user switches organization in the UI — purely to land a returning user, on any device, back where they left off; never to authorize anything.

The equivalent "last active project" is deliberately kept local-only (on-device storage, not synced to the backend or through the offline sync protocol, ADR-0031), given how much more frequently a project switch happens compared to an organization switch — often while offline. Syncing it would mean threading a purely cosmetic field through a sync engine ADR-0031 deliberately scoped to five real business aggregates, for little practical benefit.

## Consequences

Removes an entire class of staleness bug the header-based design was exposed to: a queued offline mutation created under one organization's context can never be misrouted to a different organization just because the user switched organizations in the UI before the queue flushed, since every mutation already carries its own concrete ids. Closing the `current_organization_id` wiring gap restores the cross-device "land where I left off" convenience the reference app had, correctly scoped to what's actually low-frequency (organization) rather than high-frequency (project).

## Alternatives considered

- Port the header-based context design as-is — rejected due to the offline-misrouting risk above, with no compensating benefit now that every endpoint already names its own scope explicitly in the path.
- Sync "last active project" to the backend too, for full cross-device continuity — set aside for now, not ruled out permanently. The switching-frequency and offline-exposure cost outweighs the UX benefit today; cheap to add later (one more column, one more field on the existing `PATCH /me`) if real usage shows it's wanted.
