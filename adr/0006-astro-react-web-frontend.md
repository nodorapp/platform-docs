# ADR-0006: Web frontend — Astro + React (SPA)

**Status:** Accepted
**Date:** 2026-12-10

## Context

The public landing/marketing site needs SEO and fast static delivery. The authenticated dashboard is behind a login, so it gets no SEO benefit from server-side rendering.

## Decision

The landing/marketing site is built in Astro (static, SEO-friendly). The authenticated dashboard is a React SPA built with Vite, with no Node server in production. Astro and React share components between the landing site and the dashboard.

## Consequences

Because the dashboard is authenticated content, it doesn't need SSR, so skipping Next.js avoids running and paying for a Node server/process manager (e.g. PM2) in production. The tradeoff is giving up Next.js's built-in SSR/ISR features, which aren't needed here.

## Alternatives considered

- Next.js with SSR — rejected: the RAM/process-manager cost of a Node server isn't justified for a dashboard with no SEO requirement.
- Vue — rejected: no specific advantage over React for this project, and React keeps the component story consistent with the rest of the stack.
