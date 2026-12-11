# ADR-0014: Charts — Chart.js

**Status:** Accepted
**Date:** 2026-12-10

## Context

The dashboard needs compliance, activity, and progress charts.

## Decision

Chart.js for the dashboard's compliance, activity, and progress charts.

## Consequences

Chart.js renders to canvas, giving a lighter bundle and better performance as data volume grows than SVG-based alternatives, at the cost of somewhat less granular DOM-level control over individual chart elements than an SVG-based library offers.

## Alternatives considered

- Recharts — rejected: SVG rendering is heavier and scales worse with data volume than Chart.js's canvas rendering.
