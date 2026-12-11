# ADR-0026: Subscriptions vs. purchases — subscriptions is state, purchases is history

**Status:** Accepted
**Date:** 2026-12-11

## Context

Billing needs to answer two different questions: what does an organization have active right now, and what is the full history of monetary events (recurring subscription charges, one-off purchases such as checklist templates, future storage add-ons). A single table can't serve both without mixing "current state" with an audit trail.

## Decision

`subscriptions` is a state table: one row per organization (`UNIQUE organization_id`), updated/upserted on every Stripe webhook, answering "what does this organization have active now," and it is the table the entitlements engine (ADR-0010) reads. It is never appended to as a historical log. `purchases` is an append-only ledger: one row per monetary event, never updated, with a polymorphic `purchasable_type`/`purchasable_id` identifying what was paid for; when the charge comes from a subscription, `subscription_id` links the row to its subscription without mixing "current state" with "history." The 1:1 organization-to-subscription model is confirmed for the MVP: it matches that only the organization's admin purchases and all members inherit the benefit — there's no business case today for an organization to run two simultaneous plans.

## Consequences

Mirrors how Stripe itself separates its `Subscription` object (state) from `Invoice`/`Charge` (history), reducing friction when translating webhooks into rows; separating state from history is also the standard pattern in billing systems. The cost is maintaining two related but distinct tables instead of one, and keeping `subscriptions` correctly upserted (never duplicated) on every webhook.

## Alternatives considered

- A single `subscriptions` table with row history (`version`/`is_current`, the pattern adopted in ADR-0027) — rejected: billing needs an immutable ledger for audit and support, not "the current version of a document."
