# Architecture Decision Records

This directory is the single source of truth for Nodora's architecture and product decisions. Each file is one decision: its context, what was decided, the consequences of that choice, and the alternatives that were ruled out.

Numbers are sequential and never reused or renumbered, even if a decision is later superseded — a superseding ADR says so explicitly in its own text and links back to the one it replaces.

## Format

```
# ADR-XXXX: Title

**Status:** Accepted | Superseded by ADR-YYYY | Deprecated
**Date:** YYYY-MM-DD

## Context
Why this decision needed to be made — the constraint or problem that forced a choice.

## Decision
What was decided, stated plainly.

## Consequences
What this choice gets you, and what it costs or gives up.

## Alternatives considered
What else was evaluated, and why it was rejected.
```

## Index

| ADR | Title |
| --- | --- |
| [0001](0001-modular-monolith-not-microservices.md) | Modular monolith, not microservices |
| [0002](0002-multi-tenant-data-model-and-rbac.md) | Multi-tenant data model and RBAC |
| [0003](0003-offline-first-sync-with-cursor-and-idempotency.md) | Offline-first sync with cursor and idempotency |
| [0004](0004-go-backend-python-worker.md) | Go backend + Python worker |
| [0005](0005-flutter-for-mobile.md) | Flutter for mobile |
| [0006](0006-astro-react-web-frontend.md) | Web frontend — Astro + React (SPA) |
| [0007](0007-rest-api-not-graphql.md) | REST API, not GraphQL |
| [0008](0008-digitalocean-infrastructure.md) | Infrastructure on DigitalOcean |
| [0009](0009-stripe-billing-no-revenuecat-iap.md) | Payments — Stripe Billing, no RevenueCat/IAP |
| [0010](0010-plans-and-entitlements-engine.md) | Plans and entitlements engine |
| [0011](0011-immutable-snapshot-versioning.md) | Versioning via immutable snapshots |
| [0012](0012-resend-transactional-email.md) | Transactional email — Resend |
| [0013](0013-leaflet-openstreetmap-maps.md) | Maps — Leaflet + OpenStreetMap |
| [0014](0014-chartjs-for-dashboard-charts.md) | Charts — Chart.js |
| [0015](0015-no-custom-superadmin-analytics-in-mvp.md) | Superadmin analytics — no custom tooling in the MVP |
| [0016](0016-hexagonal-backend-architecture.md) | Internal backend architecture — hexagonal (ports & adapters) |
| [0017](0017-database-migrations.md) | Database migrations |
| [0018](0018-task-management-github-projects.md) | Task management |
| [0019](0019-authentication-and-tokens.md) | Authentication and tokens |
| [0020](0020-observability-logs-and-metrics.md) | Observability (logs and metrics) |
| [0021](0021-mobile-to-web-purchase-conversion-flow.md) | Mobile-to-web conversion flow for purchases |
| [0022](0022-multi-device-session-management.md) | Multi-device session management |
| [0023](0023-cicd-pipeline-github-actions.md) | CI/CD pipeline — GitHub Actions |
| [0024](0024-english-as-the-documentation-and-code-language.md) | English as the documentation and code language |
| [0025](0025-authorization-permission-catalog-and-scoped-roles.md) | Authorization — permission catalog and scoped roles |
| [0026](0026-subscriptions-state-vs-purchases-history.md) | Subscriptions vs. purchases — state vs. history |
| [0027](0027-content-versioning-adopt-existing-pattern.md) | Content versioning — adopt existing pattern (supersedes ADR-0011) |
| [0028](0028-go-backend-package-structure-by-domain.md) | Go backend package structure — modular monolith by domain (refines ADR-0016) |
| [0029](0029-firebase-to-backend-session-exchange.md) | Firebase ID token exchanged once for the backend's own session |
| [0030](0030-project-organization-ceiling-role-is-a-permission-bound.md) | A linked organization's ceiling role bounds its members' project roles by permission subset |
| [0031](0031-offline-sync-scope-and-protocol.md) | Offline sync — scope, push, and pull protocol (refines ADR-0003) |
| [0032](0032-support-tickets.md) | Support tickets added to the domain |
| [0033](0033-checkout-link-redemption-and-entitlements-engine.md) | Checkout-link redemption and the entitlements engine (refines ADR-0010, ADR-0021) |
| [0034](0034-mobile-architecture-flutter-feature-first-bloc.md) | Mobile architecture — Flutter, feature-first clean architecture with Bloc/Cubit (refines ADR-0005) |
| [0035](0035-mobile-offline-sync-engine.md) | Mobile offline sync engine — adapts the reference app's pipeline to ADR-0031's protocol (refines ADR-0031) |
| [0036](0036-mobile-billing-no-revenuecat.md) | Mobile billing — no RevenueCat, reads entitlements and redeems checkout links from the backend (confirms ADR-0009) |
| [0037](0037-mobile-multi-tenancy-context.md) | Multi-tenancy context in mobile — path-scoped requests, `current_organization_id` for session landing only (refines ADR-0002, ADR-0031) |
| [0038](0038-web-architecture-astro-marketing-react-console.md) | Web architecture — Astro for marketing, a separate React SPA for the console (refines ADR-0006) |
| [0039](0039-web-authentication-google-only-jwt-exchange.md) | Web auth — Firebase Google sign-in only, same backend JWT exchange as mobile (refines ADR-0029) |
| [0040](0040-web-scope-and-shared-client-vocabulary.md) | Web console scope, and shared vocabulary with mobile |
| [0041](0041-user-timezone-preference.md) | User-chosen timezone for displaying dates and times, with a zero-permission browser default |
| [0042](0042-account-deletion-grace-period-and-data-retention.md) | Self-service account deletion, a recovery grace period, and data retention |
| [0043](0043-web-multitenancy-context.md) | Web multi-tenancy context — organization-scoped, no sticky project (refines ADR-0037) |
| [0044](0044-python-worker-job-envelope-and-status-callback.md) | Python worker — job envelope, Redis Streams contract, and status callback to Go (refines ADR-0004) |
