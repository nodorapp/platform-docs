# ADR-0024: English as the documentation and code language

**Status:** Accepted
**Date:** 2026-12-10

## Context

The MVP targets Spanish- and Portuguese-speaking markets (Mexico, Colombia, Dominican Republic, Brazil), but the engineering docs, codebase, and tooling ecosystem (Go, Python, Dart, TypeScript, their libraries, and GitHub itself) are overwhelmingly English-first. Mixing languages across ADRs, code comments, and commit messages — as had happened before this ADR — makes the documentation harder to search, link, and keep consistent, and harder for tooling (linters, AI assistants, external contributors) to work with uniformly.

## Decision

English is the standard language for all engineering documentation (ADRs, `platform-docs/`, READMEs), source code (identifiers, comments, docstrings), commit messages, and PR descriptions. This is a decision about the artifacts engineers produce, not about the product's user-facing language — in-app copy, customer support, and marketing content are translated separately for each target market and are out of scope for this ADR.

Full details and per-language conventions live in `standards/README.md`.

## Consequences

Docs, code, and commit history become uniformly searchable and linkable, and tooling built for English (linters, docs generators, AI assistants) works without friction. The cost is a one-time translation effort for existing Spanish-language docs (this ADR included) and a habit change for any team member more comfortable writing in Spanish or Portuguese day to day.

## Alternatives considered

- Bilingual or per-author language choice — rejected: produces exactly the drift and inconsistency this ADR exists to stop.
- Spanish as the documentation standard — rejected: worse fit for the tooling ecosystem (Go/Python/Dart/TS libraries, GitHub, most third-party docs) that engineers interact with daily, and worse for any future contributor who doesn't read Spanish.
