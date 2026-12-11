# ADR-0001: Modular monolith, not microservices

**Status:** Accepted
**Date:** 2026-12-10

## Context

The MVP targets a ceiling of up to 3,000 users, with infrastructure cost as the primary design constraint.

## Decision

A single deployable backend, organized into internal modules with clear boundaries (see ADR-0016 for the internal structure of each module).

## Consequences

At this scale, microservices would add network latency and operational complexity (multiple deployments, service discovery, distributed tracing) without a measurable benefit. A modular monolith keeps deployment and local development simple while still allowing modules to be split out later if a specific one needs to scale independently.

## Alternatives considered

- Microservices from day one — rejected: the operational overhead isn't justified at this user count.
