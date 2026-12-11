# ADR-0017: Database migrations

**Status:** Accepted
**Date:** 2026-12-10

## Context

A single service (the Go backend) owns the schema. Running migrations automatically on every instance boot risks race conditions when multiple replicas start at the same time.

## Decision

Versioned SQL migrations live in the same repository as the Go backend (not an external repo), using goose as the tool. They run as an explicit CI/CD pipeline step before deploy (see ADR-0023), never automatically on process boot.

## Consequences

The schema is versioned alongside the code that depends on it, so a given commit's migrations and the code that assumes they've run travel together. Running migrations as an explicit pre-deploy step avoids the race condition of several replicas trying to migrate concurrently on boot. Goose was chosen over golang-migrate because it supports migrations written in Go code, not only plain SQL, which is needed for data backfills more complex than a single `ALTER TABLE`.

## Alternatives considered

- An external migrations repo run separately — rejected: splits schema ownership from the code that depends on it.
- Auto-migrating on every process boot — rejected: races when multiple replicas start at once.
