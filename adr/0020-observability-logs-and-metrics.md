# ADR-0020: Observability (logs and metrics)

**Status:** Accepted
**Date:** 2026-12-10

## Context

Sentry already covers error tracking and a basic level of performance monitoring; DigitalOcean already provides resource metrics (ADR-0008) at no extra cost.

## Decision

Structured JSON logs (`log/slog` in Go, the standard `logging` module in Python) written to stdout. Resource metrics come from DigitalOcean's native dashboards. Sentry Performance covers request/latency tracing. No self-hosted Prometheus/Grafana stack and no distributed tracing in the MVP.

## Consequences

This covers errors, basic performance, and resource metrics without standing up and operating a separate observability stack before the traffic volume justifies it. The gap is the lack of fine-grained custom metrics and distributed tracing across service boundaries (API → worker), which would need to be revisited if debugging cross-service issues becomes a recurring pain point.

## Alternatives considered

- Self-hosted Prometheus + Grafana from day one — rejected: infrastructure to operate before the volume justifies it.
- Datadog/New Relic — rejected: cost is prohibitive at this volume.
