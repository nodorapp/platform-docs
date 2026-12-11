# ADR-0010: Plans and entitlements engine

**Status:** Accepted
**Date:** 2026-12-10

## Context

Several monetization levers already exist and more are expected, so hardcoding plan-specific feature checks in application code would mean a code change (and a deploy) for every pricing adjustment.

## Decision

Generic `plans` / `plan_features` / `usage_counters` tables instead of feature logic hardcoded per plan.

## Consequences

Adding or adjusting a feature becomes a row insert/update instead of a migration and a deploy, which matches the expectation of frequent monetization changes. The cost is a slightly more abstract authorization check (look up the feature in `plan_features` instead of an `if plan == "pro"`), which has to be learned once by anyone touching entitlement checks.

## Alternatives considered

- Hardcoded feature flags per plan — rejected: turns every pricing/packaging change into a code change and a deploy.
