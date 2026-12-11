# ADR-0023: CI/CD pipeline — GitHub Actions

**Status:** Accepted
**Date:** 2026-12-10

## Context

Task management already lives in GitHub (ADR-0018), so issues, PRs, and CI feedback are already in one place. The codebase spans four languages (Go, Python, Dart, TypeScript — ADR-0004, ADR-0005, ADR-0006) and database migrations must run as an explicit pre-deploy step, never on instance boot (ADR-0017). Infrastructure cost is a primary constraint for this MVP (ADR-0008), which rules out standing up a separate CI/CD platform or self-managed runner infrastructure.

## Decision

GitHub Actions is the only CI/CD system for the project.

- One workflow per deployable unit (Go backend, Python worker, Flutter mobile app, Astro/React web frontend), triggered on pull requests and on pushes to `main`.
- Each workflow runs that unit's linter and automated tests (see `standards/`) and reports test coverage; coverage is visible but does not block merges (see `standards/testing.md`).
- The backend workflow additionally runs `goose` migrations as an explicit step before deploy, per ADR-0017 — never automatically on boot.
- A deploy workflow (on push/tag to `main`) builds the relevant Docker image(s) and deploys to the DigitalOcean infrastructure from ADR-0008.

## Consequences

Using GitHub Actions avoids paying for and operating a second platform (e.g. CircleCI, GitLab CI) or self-hosted runners (e.g. Jenkins) when the team already lives in GitHub for issues and PRs. The tradeoff is being tied to GitHub Actions' pricing and runner model if build minutes ever become a meaningful cost at a larger scale — not a concern at this project's current size.

## Alternatives considered

- A separate CI platform (CircleCI, GitLab CI) — rejected: a second tool to pay for and operate alongside GitHub, without a corresponding benefit for a team already on GitHub Projects.
- Self-hosted Jenkins — rejected: operational overhead not justified at this scale, consistent with the infrastructure-cost principle in ADR-0008.
