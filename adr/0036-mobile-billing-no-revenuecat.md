# ADR-0036: Mobile billing — no RevenueCat, reads entitlements and redeems checkout links from the backend (confirms ADR-0009 for mobile)

**Status:** Accepted
**Date:** 2026-12-13

## Context

The reference app used RevenueCat as the purchase/entitlement UI (a `PurchasesService` wrapping the RevenueCat SDK) alongside the backend's own `/billing` endpoint, fed by RC webhooks, as a second source of truth — a dual-source design the reference app's own internal audit already flagged as fragile (a webhook race, silent RC-init failures, dead code paths). ADR-0009 already decided Stripe-only billing for the platform, with no RevenueCat/IAP; this ADR confirms that applies to mobile specifically, using the reference app as direct evidence of what the dual-source alternative costs in practice.

## Decision

The new mobile app has no purchase SDK and no client-side app-store integration at all. `BillingCubit` only reads entitlements from the backend's billing endpoints (plan, limits, subscription status) and, when a limit is hit, shows a paywall screen whose only action is requesting a checkout link and opening its redemption URL in a platform in-app browser tab (Custom Tabs on Android, SFSafariViewController on iOS — ADR-0021); the purchase itself happens entirely on the web/Stripe Checkout side, outside the app. If the requesting user is not the organization's owner (the only role granted `billing.manage`, ADR-0033), the paywall shows "ask your admin to upgrade" instead of a purchase action.

## Consequences

Eliminates the dual-source race entirely: there is exactly one source of truth (the backend), read directly, with nothing to reconcile or poll-and-wait for. Also avoids the 15–30% app-store commission the RevenueCat/IAP path would have incurred (ADR-0009's original reasoning). Cost: the purchase flow leaves the app during redemption (an external browser tab) rather than staying in a native paywall — accepted, since ADR-0021 already chose this tradeoff deliberately for the whole platform.

## Alternatives considered

- Keep RevenueCat for mobile purchases only, Stripe for web — rejected; reintroduces the exact dual-source fragility the reference app's own audit already documented, for a store-commission cost the platform already decided not to pay.
