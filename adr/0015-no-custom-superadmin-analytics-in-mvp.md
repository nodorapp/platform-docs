# ADR-0015: Superadmin analytics — no custom tooling in the MVP

**Status:** Accepted
**Date:** 2026-12-10

## Context

Platform-level metrics (usage, revenue) are needed, but there's no established need yet for a purpose-built internal analytics dashboard.

## Decision

Firebase Analytics plus Stripe's own dashboard cover platform metrics for the MVP.

## Consequences

This avoids building and maintaining a custom dashboard before there's a real need for metrics beyond what these two existing tools already provide. The tradeoff is less flexibility and no cross-source (usage + revenue) view in one place; that gap would be revisited if a concrete need for it shows up.

## Alternatives considered

- A custom internal dashboard from the start — rejected: premature, builds and maintains tooling ahead of a demonstrated need.
