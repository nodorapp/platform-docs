# ADR-0007: REST API, not GraphQL

**Status:** Accepted
**Date:** 2026-12-10

## Context

Offline sync (ADR-0003) already requires custom cursor/idempotency endpoints that a generic query language doesn't resolve any better than a hand-designed REST endpoint would.

## Decision

REST as the single protocol for both the web and mobile clients.

## Consequences

A single protocol reduces the surface area to maintain (one set of conventions, one API client per platform) compared to running REST and GraphQL side by side, or forcing sync's custom semantics through a GraphQL schema that isn't a natural fit for them.

## Alternatives considered

- GraphQL — rejected: doesn't solve the cursor/idempotency sync requirements better than REST, and would add a second protocol surface for no corresponding benefit.
