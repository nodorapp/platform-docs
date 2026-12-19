# ADR-0043: Web multi-tenancy context — organization-scoped, no sticky project

**Status:** Accepted
**Date:** 2026-12-16

## Context

ADR-0037 settled multi-tenancy for mobile: no `X-Organization-UUID`/`X-Project-UUID` headers,
every request scopes via an explicit id in the URL path, and `current_organization_id` is used
only as a session-landing convenience (`GET /me` / `PATCH /me`), never for authorization. Web
needs the same path-based scoping — nothing about a browser changes that reasoning — but its
usage pattern differs enough from mobile's to warrant its own ADR rather than silently inheriting
mobile's "last active project" answer.

Mobile deliberately keeps "last active project" local-only (not synced), because project
switches there are frequent, often offline, and project-level work is the point of the app. The
web console's actual unit of work, per ADR-0040, is mostly organization-level (members, billing,
settings) with project-level screens visited more incidentally (drilling into a specific
project's reports). The two clients don't need the same answer just because they're both clients
of the same backend.

## Decision

- Every console API call scopes via an explicit id in the URL path — identical rule to mobile,
  no exceptions, no header-based scoping introduced for web.
- On login, the console reads `current_organization_id` from `GET /me` and lands there (same
  convenience field mobile uses); switching organizations in the UI calls `PATCH /me` to update
  it — this is the one piece of session state genuinely worth sharing across clients, since
  "which org was I last working in" is a real cross-device convenience for the same user.
- **No "last active project" concept for web at all** — not even local-only. Project-scoped
  pages are reached by navigating there (a normal URL, bookmarkable, shareable between
  colleagues: `/orgs/:orgId/projects/:projectId/...`), and the console does not try to remember
  or restore a "last project" on login. This is a stronger choice than mobile's "local-only, not
  synced" — for web it's "doesn't exist as a concept" — because office use genuinely moves
  between projects within organizations rather than settling into one at a time the way field
  work does, and because URLs already solve "get back to where I was" (back button, bookmarks)
  without needing app-level state to do it too.
- This depends on the same backend fields mobile's ADR-0037 already assumes
  (`current_organization_id` on `GET /me`/`PATCH /me`) — per the last audit, this backend gap is
  still open (not yet confirmed wired). Not a blocker for building the rest of the console, but
  worth closing before this specific piece (org-switch landing) can be tested end-to-end.

## Consequences

- Simpler than mobile on this axis: one less piece of client-side state to design, store, or
  worry about going stale.
- URL-based project navigation means deep-linking "just works" for support/reporting use cases
  (e.g. a ticket response linking straight to the relevant project's page) without any extra
  design.
- If real usage later shows office staff do settle into one project for extended stretches (e.g.
  a project manager working one job for weeks), this can be revisited — same posture as mobile's
  "cheap to add later if usage shows it's wanted," not a permanent ban.

## Alternatives considered

- **Mirror mobile exactly (local-only last-project cache)** — rejected: adds client-side state
  for a usage pattern (settle into one project) that doesn't match what was described for the
  console's actual job; URLs already cover the "get back to it" need.
