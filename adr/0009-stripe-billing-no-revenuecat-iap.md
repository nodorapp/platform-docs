# ADR-0009: Payments — Stripe Billing, no RevenueCat/IAP

**Status:** Accepted
**Date:** 2026-12-10

## Context

A subscription purchase is always made by the organization's administrator, never by an individual user from inside the mobile app.

## Decision

The organization subscribes only from the web/admin panel via Stripe; mobile only reads the resulting entitlement.

## Consequences

Because the purchase never happens inside the mobile app, there is no in-app purchase flow to build, and the project avoids the 15–30% commission charged by the mobile app stores on in-app purchases. The mobile-to-web conversion flow for hitting a plan limit on a device is handled separately in ADR-0021.

Geographic payment coverage for the MVP (Mexico, Colombia, Dominican Republic, Brazil) is handled entirely through Stripe. A LatAm-specialized gateway (e.g. dLocal, EBANX) is not evaluated for the MVP; it would only be revisited if real usage data shows Stripe's coverage or payment-method support in one of these markets is insufficient.

## Alternatives considered

- RevenueCat/IAP for the subscription — rejected: the purchase is never made inside the mobile app, so IAP's problem (in-app purchase handling, store receipt validation) doesn't apply here.
