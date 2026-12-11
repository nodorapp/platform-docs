# ADR-0004: Go backend + Python worker

**Status:** Accepted
**Date:** 2026-12-10

## Context

The core business logic (API, RBAC, sync, billing) has different needs than PDF generation and image processing, which have a much richer ecosystem in Python than in Go or Node.

## Decision

The business core (API, RBAC, sync, billing) is built in Go. PDF generation and image processing are isolated in a separate Python worker, communicating over Redis Streams. The boundary is about loose coupling between these two concerns, not a domain split.

## Consequences

Go gives lower memory consumption and a simpler deployment story than Node, which lowers infrastructure cost (see ADR-0008). Python is kept for exactly the part of the system where its ecosystem (PDF/image libraries) is the deciding factor. Running two languages means two toolchains, two sets of language-specific standards (see `standards/`), and a queue (Redis Streams) as the integration point between them.

## Alternatives considered

- Everything in NestJS/Node — rejected: higher memory footprint and deployment overhead than Go for the business core, without a matching benefit.
