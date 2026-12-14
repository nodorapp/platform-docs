# ADR-0034: Mobile architecture — Flutter, feature-first clean architecture with Bloc/Cubit (not Riverpod)

**Status:** Accepted
**Date:** 2026-12-13

## Context

Mobile was decided as Flutter (ADR-0005), but no ADR specified its internal architecture, state management, or package layout. A prior Flutter build of this same product ("Bitácora Digital" v2) already exists, with a mature, previously-shipped feature-first clean architecture: one directory per vertical slice (`lib/features/<name>/{data,domain,presentation}`), Bloc/Cubit for state management throughout, `drift` (SQLite) for the offline cache, `go_router` for navigation, `get_it`+`injectable` for dependency injection, and a sealed `Result<S,F>`/`AppFailure` error vocabulary shared across every repository.

## Decision

The new mobile app adopts the same feature-first clean-architecture shape, Bloc/Cubit for state management, `drift` for the local offline store, `go_router`, `get_it`+`injectable` for DI, and the same `Result<S,F>`/`AppFailure` error vocabulary — carried over as a proven pattern, not copied code, since the new backend's contracts differ in several places (see ADR-0035, ADR-0036, ADR-0037). The reference app's `core/` shared-infrastructure split (`database/`, `dependency_injection/`, `firebase/`, `router/`, `shared/freezed/`, `utils/services/`, `dev_tools/`) is kept as the template for the new app's `core/`.

## Consequences

Reuses a proven, already-shipped architecture instead of re-deriving one from abstract preference — the same reasoning already applied on the backend side to keeping Firebase Auth and the v0.1.3 dump's versioning pattern. Cost: Bloc's more verbose event/state boilerplate compared to Riverpod, accepted because a working `AppBlocObserver` and DI setup already exist to build on.

## Alternatives considered

- Riverpod — a reasonable choice in isolation, and the initial recommendation before the reference app's existence was known, but ruled out once a mature, production-proven Bloc architecture was available to build from instead, for no concrete technical gain.
