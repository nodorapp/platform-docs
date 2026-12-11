# ADR-0016: Internal backend architecture — hexagonal (ports & adapters)

**Status:** Accepted
**Date:** 2026-12-10

## Context

The permissions and entitlements model (ADR-0002, ADR-0010) is complex enough to be worth testing without standing up real Postgres/Redis instances. Go's interfaces satisfy the ports & adapters pattern natively, without needing a dependency-injection framework.

## Decision

Each module of the monolith (Organizations, Projects, Observations, Billing, etc.) separates its domain core (business rules, RBAC, entitlements) behind interfaces (ports); concrete adapters for Postgres, Redis Streams, Stripe, HTTP, etc. implement those ports. This uses the lightweight two-layer version of the pattern (domain + adapters), not the classic four-layer Clean Architecture, which adds more ceremony than is warranted in Go.

## Consequences

Domain logic can be unit-tested against fake/in-memory adapters instead of real infrastructure, which keeps the test suite fast and makes the complex permissions/entitlements logic easier to verify in isolation. The two-layer version is less prescriptive than four-layer Clean Architecture, which keeps module boilerplate down but relies on team discipline to keep framework/DB details out of the domain core rather than a stricter layer boundary enforcing it.

## Alternatives considered

- Classic four-layer Clean Architecture — rejected: more ceremony than this codebase's complexity warrants in Go.
- Traditional layered architecture (MVC / transaction script) — rejected: tends to mix business logic with framework/DB details, which is specifically what this decision is trying to avoid.
