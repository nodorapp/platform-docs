# ADR-0038: Web architecture — Astro for marketing, a separate React SPA for the console

**Status:** Accepted
**Date:** 2026-12-16

## Context

ADR-0006 (earlier in this project's history) decided the web stack is Astro+React but did not
specify how the two combine. Astro's model (content-first pages, React used as "islands" of
interactivity inside otherwise static markup) fits a marketing site well, but the web client's
actual job — confirmed with the user — is an **admin/office console**: organization and project
management, users/roles, billing, reporting. That is a stateful, route-protected, data-heavy
application, not an interactive sprinkle on static content. Forcing it into Astro's islands model
would fight the framework rather than use it.

No offline support is required for web (confirmed with the user) — unlike mobile, there is no
local database, no sync queue, no conflict resolution to design here. The web client talks
directly to `nodorapp/api` over the network on every request.

## Decision

Two separate apps under one repo (`nodorapp/web`, a monorepo with two workspaces), not one Astro
project trying to do both jobs:

- `apps/marketing` — Astro. Public pages: landing, pricing, docs/blog if needed, sign-up entry
  point. Static/SSG by default, React islands only where a marketing page needs real
  interactivity (e.g. a pricing calculator).
- `apps/console` — a plain Vite + React SPA (React Router for routing), served at a separate
  path or subdomain (e.g. `app.nodora.io` vs `nodora.io`). This is the actual product: everything
  behind login.

Shared between the two, as a workspace package (`packages/ui` or similar): design tokens/theme,
not business logic. The console does not import anything from the marketing app or vice versa.

Data fetching in `apps/console`: **TanStack Query** for all server state (caching, retries,
background refetch) — the closest web equivalent to what `Dio` + the `Result<T, AppFailure>`
wrapper does on mobile. Client-only state (selected organization, UI state) stays in plain React
state/context; no Redux/Zustand unless a real need for cross-tree state shows up that context
can't handle cleanly.

## Consequences

- Two build pipelines, two `package.json`s — more moving parts than a single Astro project, but
  each app stays simple for what it actually does, and a bug or a dependency bump in one can't
  break the other.
- The console can evolve like a normal SPA (code-splitting by route, no fighting Astro's
  island-hydration model) — appropriate for a stateful business app.
- The marketing site keeps Astro's strengths (fast, mostly-static, good SEO) without carrying
  the console's weight.
- Deployment is two separate static/SPA artifacts (or one static + one that needs a tiny
  redirect/rewrite rule for client-side routing) — simpler than SSR hosting, consistent with
  "no backend of its own" for either app.

## Alternatives considered

- **Single Astro project, console pages as heavily-islanded React** — rejected: the console has
  almost no static content: fighting islands for a fully dynamic, auth-gated app adds complexity
  without the benefit Astro is good at.
- **Next.js for everything** — rejected: would mean picking a second meta-framework beyond what
  ADR-0006 already settled (Astro+React), and an SSR Node runtime to host, when nothing in the
  console's requirements (no offline, no SEO needs behind login) asks for server rendering.
