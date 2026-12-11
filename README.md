# Project supervision — architecture overview

Dec 10, 2026 · @Ray

Living index of the architecture and product decisions made for the MVP. The decisions themselves live in [`adr/`](adr/README.md) — this page is the entry point, not a second copy of them, so there's exactly one place that can go stale.

## Context

A project-supervision tool for industries like construction, mining, and roads, where organizations collaborate with each other on shared projects. The MVP targets Mexico, Colombia, Dominican Republic, and Brazil, with a ceiling of up to 3,000 users and infrastructure cost as the primary design constraint.

## Decisions

See [`adr/`](adr/README.md) for the full index (ADR-0001 through ADR-0024) with context, consequences, and rejected alternatives for each one.

## Data model

See [`data/model.md`](data/model.md).

## Architecture

See [`architecture/architecture.md`](architecture/architecture.md).

## Engineering standards

See [`standards/README.md`](standards/README.md): documentation/code language (ADR-0024), formatting and linting per language, commit conventions, and the testing/coverage policy.

## Open questions

Items below have no decision yet. Once one is made, it becomes an ADR in `adr/` and is removed from this list — it does not stay duplicated in both places.

- **Usage-anomaly alert threshold.** No internal threshold defined yet for flagging atypical usage of the "unlimited" premium plan; needs calibration against real usage data before a number can be set.
- **Storage budget validation.** The expected volume of photos and documents hasn't been validated against real usage data, so the projected storage budget is still an estimate.
- **Backup and disaster recovery policy.** RPO/RTO targets and restore-test cadence are not yet defined.

Resolved since the last pass (previously listed here, now settled by an ADR, so removed from this list):

- ~~Payment gateway coverage for Dominican Republic~~ — resolved in ADR-0009: Stripe only for the MVP; a LatAm-specialized gateway (dLocal, EBANX) is not evaluated unless real usage shows Stripe is insufficient.
- ~~CI/CD pipeline structure~~ — resolved in ADR-0023: GitHub Actions.
- ~~Token renewal/expiry strategy for a mobile device offline for several days~~ — resolved in ADR-0019.
- ~~Logging/metrics strategy beyond Sentry~~ — resolved in ADR-0020.
