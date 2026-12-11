# ADR-0028: Go backend package structure — modular monolith by domain, not by layer (refines ADR-0016)

**Status:** Accepted
**Date:** 2026-12-11

## Context

ADR-0016 settled on the lightweight two-layer hexagonal pattern (domain + adapters) per module, but left the top-level repo layout unspecified. With roughly nine clearly separable business capabilities (organizations, rbac, projects, observations, checklists, minutes, billing, sync, sessions, tickets), a root layout organized first by layer — shared `domain/`, `application/`, `infrastructure/`, `interfaces/` directories spanning the whole codebase — would need every one of those four root directories touched for each feature (poor locality), would impose no real boundary between modules (nothing would stop `checklists` code from importing `billing` repositories directly), and would make it harder to ever extract a module into its own service, should that someday be justified (still ruled out for now per ADR-0001, but worth not foreclosing at zero cost).

## Decision

The repo is organized first by business module under `internal/<module>/` (`organizations`, `rbac`, `projects`, `observations`, `checklists`, `minutes`, `billing`, `sync`, `sessions`, `tickets`), and only inside each module are the hexagonal layers applied (`domain.go`, `errors.go`, `ports.go`, `service.go`, and `postgres/`, `http/` adapters). Code shared across all modules (Firebase ID token verification, the Postgres pool, the Redis client, the HTTP router, the generic audit log, config) lives in `internal/platform/`, not inside any module. Everything sits under `internal/` (no root `domain/application/infrastructure/interfaces` shared across modules), with `cmd/api/main.go` as the single, explicit wiring/DI entry point.

Two adjustments to the original proposal:

1. No separate `ports/input`/`ports/output` package. In Go, each port interface is declared in the same file/package that consumes it (`ports.go` alongside the module's `service.go`), because Go's structural typing never requires an adapter to declare "implements" anywhere. A separate `ports` folder is how Java/C# work around a requirement Go doesn't have.
2. `domain/exceptions` becomes `errors.go`, with domain errors as values (`var ErrChecklistNotFound = errors.New(...)`, or a type implementing `error`), never "thrown." Go has no try/catch, and naming them "exceptions" invites treating them as control flow instead of as return values.

## Consequences

Organizing first by module and only then by layer draws the same module boundary ADR-0016's per-module ports already assume, without paying the cost of microservices today, and `internal/` makes it a compile-time error for code outside a module to import that module's internal types. The two Go-specific adjustments keep the layout idiomatic (no vestigial `ports/` package, no exception-flavored error handling) at the cost of diverging from DDD/Clean Architecture conventions as usually described for Java/Spring.

## Alternatives considered

- The original proposal as written (`ports/input`, `ports/output`, `domain/entities`, `domain/valueobjects`, `domain/exceptions`, `application/services`, `infrastructure/{auth,storage,audit}`, `interfaces/http`, all shared across the whole domain) — valid and well-reasoned DDD, but copies a Clean Architecture convention from Java/Spring that neither exploits Go's structural typing nor separates business modules from one another.
