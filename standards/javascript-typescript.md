# JavaScript/TypeScript standards — web

Applies to the web frontend (ADR-0006): the Astro marketing site and the React (Vite) dashboard SPA, which share components.

## Formatting and linting

- Prettier for formatting, ESLint for linting, both run in CI (ADR-0023) as a required check.
- TypeScript in `strict` mode for both the Astro site and the React dashboard. New code is TypeScript, not plain JavaScript.

## Structure

- Shared components between the Astro landing site and the React dashboard live in a common package/directory, not duplicated — that sharing is the reason ADR-0006 picked this combination.
- The dashboard is a client-only SPA with no Node server in production (ADR-0006) — don't introduce a dependency that assumes a Node runtime at request time (e.g. SSR-only data fetching patterns).
- API calls go through a single typed client module, not ad hoc `fetch` calls scattered across components — the backend is REST-only (ADR-0007), so this client is the one place that knows the endpoint shapes.

## Testing

- Vitest (preferred for Vite-based projects) or Jest, with React Testing Library for component tests — test behavior (what the user sees/does), not implementation details.
- Coverage via the test runner's built-in `--coverage` flag; see `testing.md` for the 80% target and why it isn't a gate.
- Chart.js components (ADR-0014) are tested at the data-transformation boundary (does the right data reach the chart config) rather than asserting on canvas pixels.

## Dependencies

- Chart.js for charts (ADR-0014), Leaflet for maps (ADR-0013) — don't add a second charting or mapping library for a one-off need; extend the existing usage first.
