# ADR-0021: Mobile-to-web conversion flow for purchases

**Status:** Accepted
**Date:** 2026-12-10

## Context

Subscriptions are only purchased on the web (ADR-0009), but mobile is the primary tool for this kind of project. Forcing the organization admin to re-authenticate or re-identify their organization in a browser is the difference between this conversion working and it being abandoned.

## Decision

The paywall is shown natively in Flutter, contextually (e.g. when hitting the free photo limit). The actual checkout happens in-browser via a signed, single-use link that opens an already-authenticated checkout for the organization — no second login — using Custom Tabs/`SFSafariViewController` instead of a full out-of-app redirect.

When payment completes, Stripe's webhook triggers a silent push (FCM) that refreshes the entitlement in the app; as a fallback, the app also re-checks the entitlement when it returns to the foreground after the browser is closed.

If the person who hits the limit is not the organization's admin, the paywall shows "ask your admin to upgrade the plan" instead of a purchase button.

## Consequences

Not requiring re-authentication in the browser removes the single biggest source of drop-off in this flow. The silent push means the user doesn't keep seeing the old, expired limit for minutes after paying; the foreground re-check is a safety net if the push is delayed or missed. This flow has more moving parts (signed single-use links, a webhook-triggered silent push, a foreground-resume fallback check) than a plain redirect, which is deliberate given how much conversion rides on it.

## Alternatives considered

- Redirecting to the public website with no session context — rejected: high friction, expected to tank conversion.
- Waiting for the user to manually refresh the app to see the new plan — rejected: leaves the user looking at a stale, already-paid-for limit.
