# ADR-0033: Checkout-link redemption and the entitlements engine (refines ADR-0010, ADR-0021)

**Status:** Accepted
**Date:** 2026-12-12

## Context

ADR-0021 specified a "signed, single-use checkout link" for the mobile-to-web purchase flow, and ADR-0010 specified a generic plans/entitlements engine, but neither specified the actual mechanics: how a link is generated and redeemed, or precisely how `usage_counters` rows combine to answer "is this organization within its limit." Both needed a concrete, bounded design before the billing module could be built.

## Decision

**Checkout links.** Follows the same single-use-credential pattern already used by `invites` and `sessions`: a random token is handed to the caller, only its SHA-256 hash is stored, in a new `checkout_links` table. `CreateCheckoutLink` requires `billing.manage`, granted only to the `owner` system role by the seed data — not `admin` — matching ADR-0021's "ask your admin to upgrade" framing more narrowly than originally assumed (owner-only, not any org admin). The real Stripe Checkout Session is created lazily, at redemption time (`GET /billing/checkout/{token}`), not at link-creation time, since a Stripe Session expires within 24h on its own and creating one early risks handing back a URL that's already stale by the time the mobile app's in-app browser opens it.

**Entitlements engine.** `usage_counters` holds one row per *grant* for an organization+asset-type combination, not one row per organization+asset-type: the plan's own baseline (seeded when a subscription's plan changes, `purchase_id IS NULL`, `amount` set to the plan's limit column) and each add-on purchase (its own row, `purchase_id` set) sit side by side. `CheckEntitlement` sums every row's `amount`/`used` to answer limit/usage questions, falling back to the plan's limit column directly only when no baseline row has been seeded yet (e.g. a never-upserted subscription). `IncrementUsage` distributes a usage delta across an organization's counters oldest-grant-first (bin-packing), using `SELECT ... FOR UPDATE` for correctness under concurrent writes. This is a capability other modules can call — it is not yet wired into `projects`'/`observations`' create paths, since enforcing a limit nobody had asked to retrofit onto already-shipped modules was out of scope for the phase that built the engine itself.

**Premium checklist templates.** A premium master template (`checklist_templates.is_premium`) requires a `succeeded` purchase (`purchasable_type='checklist_template'`) before `checklists.Service.CreateChecklist` will instantiate it; an organization's own (non-master) template is never gated this way, since master-vs-own-organization visibility already decides who can use a non-master template at all. Template pricing is mutable metadata (`SetTemplatePricing`), not a new content version — ADR-0027 versions content, not price.

## Consequences

The checkout-link and entitlements mechanics now match an established, already-tested pattern (single-use token, bin-packed usage) instead of being invented per-feature. The explicit "not yet wired into create paths" boundary means limits are enforceable today but not yet enforced anywhere — a known, intentional gap, not a bug, until a future phase deliberately closes it.

## Alternatives considered

- One `usage_counters` row per organization+asset-type, updated in place on every plan change or add-on purchase — simpler table, but loses the ability to distinguish "included in the plan" from "purchased as an add-on," which `purchase_id` existing as a nullable FK was specifically designed to preserve (ADR-0010's schema).
- Eagerly creating the Stripe Checkout Session at link-creation time — rejected due to Stripe's own 24h session expiry risking a stale link by the time it's opened.
