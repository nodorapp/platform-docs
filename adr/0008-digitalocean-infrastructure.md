# ADR-0008: Infrastructure on DigitalOcean

**Status:** Accepted
**Date:** 2026-12-10

## Context

The team has prior experience with DigitalOcean, and the project has a tight budget.

## Decision

Droplets + managed Postgres + managed Redis + Spaces (S3-compatible object storage) + CDN.

## Consequences

Using Docker, standard Postgres, and an S3-compatible storage API keeps a migration path open to another provider later, even though the initial choice is driven by team familiarity and budget rather than DigitalOcean-specific features. Observability relies on DigitalOcean's native dashboards for resource metrics (see ADR-0020) instead of a separate monitoring stack.

## Alternatives considered

- AWS/GCP/Azure from the start — rejected: more powerful but more expensive and operationally heavier than this MVP's budget and team experience justify.
