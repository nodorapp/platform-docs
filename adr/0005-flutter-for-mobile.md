# ADR-0005: Flutter for mobile

**Status:** Accepted
**Date:** 2026-12-10

## Context

Mobile is the primary tool for field use (construction, mining, roads), so native integration quality and offline tooling maturity matter more than sharing code with the web client.

## Decision

Flutter as the single mobile client.

## Consequences

Flutter has better native integration with Firebase (Auth, Crashlytics, Messaging, Remote Config) and more mature offline-first tooling than React Native. This prioritizes platform maturity over code sharing with the React web frontend (ADR-0006), so mobile and web are maintained as two separate codebases in two different languages (Dart and TypeScript).

## Alternatives considered

- React Native — rejected: weaker offline-first tooling and native integration for this use case, despite the appeal of sharing code with the web frontend.
