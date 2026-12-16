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
- Checklist templates: full CRUD (organization-scoped; master/platform templates stay
  read-only here), since a check report can't exist without one and mobile has no
  template-authoring UI of its own to mirror.
- Observations, check reports, and minutes: not read-only after all (see Consequences) — the
  console can create a check report from a checklist template and fill it in, create/edit/hide
  an observation, and create/finish/sign a minute, alongside the oversight dashboards.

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

- The "no data entry for field work" line holds for observations and checklist filling as a
  *mobile-native, in-the-field* activity (photo capture, on-site walkthroughs) — that stays
  mobile-only. It does not hold for data entry generally: confirmed with the user that the
  console creates check reports from templates, observations, and minutes directly, not just
  oversight dashboards over them. This narrows the open question this ADR originally flagged
  ("read-only reporting... wasn't directly confirmed") rather than reversing a settled decision.
- Checklist *templates* are new, web-only authoring surface — mobile only ever picks from them,
  never creates or edits one — so the console isn't mirroring an existing mobile screen here,
  it's the first of its kind.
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
