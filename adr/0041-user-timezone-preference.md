# ADR-0041: User-chosen timezone for displaying dates and times

**Status:** Accepted
**Date:** 2026-12-17

## Context

The web console renders a growing number of timestamps (an observation's `created_at`, a
project's `location_recorded_at`, eventually a check report's or minute's own timestamps) and,
separately, a few plain calendar dates with no time-of-day (a project's `started_at`/
`finished_at`, a progress snapshot's `recorded_on`). Every one of these was being formatted with
`Date.prototype.toLocaleString`/`toLocaleDateString` and no `timeZone` option, which means the
browser's own local zone at render time — fine by accident for a single-timezone team, wrong as
soon as a user views the console from a different zone than the one the data was recorded in
(an admin reviewing a project from another city/country should still see "what time did the
field crew confirm this" correctly converted, not silently reinterpreted as if it happened in
the admin's own zone).

The fix needs to pick a specific IANA zone per *viewer*, not per record. Two ways to get a
default: ask the browser (`Intl.DateTimeFormat().resolvedOptions().timeZone`, which reads the
OS/browser's own configured zone with **no permission prompt** — this is distinct from, and
needs none of, the Geolocation API's GPS-based permission flow) or ask the user. We're doing
both: auto-detect by default, let the user override.

## Decision

- Every **instant** (a value with both date and time, stored server-side as a UTC timestamp —
  `created_at`, `location_recorded_at`, etc.) is rendered in the viewer's chosen IANA zone via
  `Intl`'s `timeZone` option. A plain **calendar date** with no time-of-day (`started_at`,
  `finished_at`, a progress snapshot's `recorded_on`) is never timezone-converted — a project
  that "started on 2026-01-15" started on that calendar day for everyone, regardless of viewer
  zone; converting it risks shifting it to the adjacent day for a negative-UTC-offset viewer.
- The user's zone preference is a new `users.timezone` column (nullable IANA zone name, e.g.
  `America/Mexico_City`), surfaced on the existing `GET/PATCH /me` profile endpoints
  (`organizations` module) as `timezone`. `""`/`NULL` means "unset."
- Default, when unset: the viewing client's own `Intl.DateTimeFormat().resolvedOptions().
  timeZone` (or mobile's platform equivalent) — zero permission prompts, zero extra user action.
  A compact selector (listing every IANA zone, e.g. via `Intl.supportedValuesOf("timeZone")` on
  web) lets the user override it, persisted server-side via `PATCH /me` so it follows them
  across sessions and devices, not just this browser.
- This is stored per-user, not per-organization or per-project: the same project viewed by two
  admins in two cities should show each admin times in their own zone, not one shared "project
  timezone."

## Consequences

- Server-side storage (vs. a client-only `localStorage` preference) means the override follows
  the user between devices and between web and mobile — the point of putting it on the user
  profile instead of in browser storage.
- Mobile should clone this exact shape when it adds the same formatting fix: read/write
  `users.timezone` via its own profile endpoint usage, default to its platform's zero-permission
  local-zone API, offer the same override selector, and apply the same instant-vs-plain-date
  split described above. This ADR is written so mobile has a concrete field and rule set to
  copy rather than a loose pattern to reinvent.
- Every existing date/time display call site on web needed updating to pass the resolved zone
  explicitly — there is no ambient "current timezone" `Intl` will use correctly on its own once
  the viewer's chosen zone can differ from the browser's.

## Alternatives considered

- **Client-only (`localStorage`) override** — rejected: the override wouldn't follow the user
  across devices or into mobile, and mobile would need an entirely separate, unrelated
  mechanism rather than reading the same field this ADR defines.
- **Infer the zone from GPS/geolocation** — rejected: needs a permission prompt for no real
  gain over reading the OS's already-configured zone, which needs none.
- **A per-organization or per-project timezone setting** — rejected: a date's "correct" display
  zone is about who's looking at it, not where the project is, especially once an organization
  has viewers in more than one zone.
