# ADR-0040: Web console scope, and shared vocabulary with mobile

**Status:** Accepted
**Date:** 2026-12-16

## Context

The user confirmed the web console's role: an admin/office surface (organizations, projects,
users/roles, billing, reporting), not a field-capture tool — it does not replace mobile for
creating observations, filling checklists, or recording minutes. This needs a concrete boundary
(what's in, what's read-only, what's entirely out), and since two clients now exist against the
same backend, it's worth locking in shared terms so they don't drift into inconsistent names for
the same concepts — something the mobile audit already showed is valuable (its `Result<T,
AppFailure>` taxonomy and named routes are a pattern worth echoing, not reinventing per client).

## Decision

**In scope for the web console (v1):**
- i10n: es, en, pt
- Organizations: list, create, settings, member management, role assignment (within the same
  ceiling-role rule as mobile, ADR-0030 — enforced backend-side either way, but the UI should
  reflect it, not just fail silently on submit).
- Projects: list, create, settings, membership.
- Billing: plan/entitlements view, checkout-link generation and redemption (`owner` role only,
  same `billing.manage` permission mobile's `BillingCubit` already respects) — reusing
  ADR-0033's flow, opened in a normal browser tab rather than an in-app browser view.
- Tickets: list, respond (useful for staff triaging support from a desk, arguably more natural
  here than on mobile).
- reports over observations, checkreports, and minutes — for oversight
- checklist, sketch for checkreports

**Explicitly out of scope for v1:**
- Anything requiring offline support (confirmed not needed for web).

**Shared vocabulary with mobile, carried over as-is rather than reinvented:**
- Failure taxonomy: a TypeScript `AppFailure` union mirroring mobile's —
  `ConnectionFailure | ServerFailure | TimeoutFailure | UnauthorizedFailure | CancelledFailure`
  — produced by the same fetch wrapper that also distinguishes the backend's inconsistent
  plain-text-vs-JSON error bodies (mobile's `RequestMixin` already had to handle this; the web
  client should assume the same backend quirk rather than rediscover it).
- Route naming: reuse mobile's route names (`home`, `login`, `organizations`, `projectDetail`,
  etc.) for the equivalent console pages, so the two clients' codebases (and anyone's mental
  model moving between them) use the same noun for the same screen.
- API base paths, DTO shapes, and permission names: taken directly from `nodorapp/api`, never
  redefined independently — if a shape is awkward for web, that's a conversation about the
  backend contract, not a web-side reinterpretation of it.

## Consequences

- A clear "no data entry for field work" line keeps the console from slowly turning into a
  second, worse mobile app.
- Read-only reporting is the one assumption in this ADR that wasn't directly confirmed — flagged
  so it's cheap to narrow or drop before any work starts on it.
- Shared vocabulary means a contributor who's worked on mobile can read the web client's error
  handling and routing without relearning conventions, at the cost of occasionally carrying a
  mobile-ism into web that doesn't perfectly fit a browser context (e.g. `CancelledFailure`,
  which matters more for a mobile nav-away mid-request than a browser tab close) — acceptable
  since consistency is the actual goal here, not a perfect-for-web taxonomy from scratch.

## Alternatives considered

- **Full feature parity with mobile (including field-capture)** — rejected per the user's
  explicit choice of "admin/office console" over "full parity."
- **Independent error/routing vocabulary for web** — rejected; nothing about the browser context
  demands different names for the same concepts, and consistency has real value across a small
  team maintaining both clients.
