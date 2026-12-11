# ADR-0013: Maps — Leaflet + OpenStreetMap

**Status:** Accepted
**Date:** 2026-12-10

## Context

Both the web dashboard and the mobile app need maps, and infrastructure/third-party cost is a primary constraint for this MVP (see ADR context).

## Decision

Leaflet on web and `flutter_map` on mobile, both using OpenStreetMap tiles.

## Consequences

There is no per-map-load cost, unlike Google Maps or Mapbox, and both clients use the same tile provider, which keeps map behavior and licensing consistent across platforms.

## Alternatives considered

- Google Maps / Mapbox — rejected: per-load pricing doesn't fit the infrastructure-cost constraint at this stage.
