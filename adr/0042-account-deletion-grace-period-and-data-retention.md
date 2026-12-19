# ADR-0042: Self-service account deletion, a recovery grace period, and data retention

**Status:** Accepted
**Date:** 2026-12-18

## Context

`organizations`, `projects`, and now `users` all carry a `deleted_at` column (ADR-0016's schema,
reconciled against the v0.1.3 dump), but nothing has ever let a user delete their own account —
`organization.delete`/`project.delete` exist, there is no `account.delete`. The product's
first release targets users in the USA and Latin America. Neither region has one single rule to
point at: the USA has no comprehensive federal privacy statute (CCPA/CPRA is California-only,
and its deletion right is narrower than what follows below), while Brazil's LGPD and the
similarly GDPR-modeled statutes in Mexico, Argentina, and Colombia give a broader right to
erasure. Rather than build a different deletion flow per jurisdiction (which this app has no
way to reliably detect anyway — a user's billing country isn't their legal residence), this
decision builds to the stricter GDPR/LGPD-shaped behavior everywhere: it satisfies CCPA's
narrower deletion right as a subset, and avoids a product that behaves differently depending on
where a user happens to sign up from.

**This ADR is an engineering decision, not a legal opinion.** It reflects common patterns
(Google's and most consumer SaaS's "delete my account" flows) synthesized from the public
shape of GDPR/LGPD/CCPA, not a compliance certification. Before relying on this for an actual
launch, a real legal/compliance review is still the right move — in particular to confirm
retention lengths for financial/tax records, which are jurisdiction- and record-type-specific
and are called out below as a placeholder, not a settled number.

## Decision

- **Immediate effect of a deletion request** (`DELETE /me`): the user's row gets `deleted_at =
  now()` and every one of their sessions (every device) is revoked. Nothing else changes yet —
  no membership is removed, no organization is deleted — specifically so recovery (below) is a
  clean, complete undo, not a partial one.
- **Precondition**: a request is rejected if the user is the owner of an organization that has
  other members. They must transfer ownership or remove those members (or delete the
  organization, if that's the real intent) first. An organization where they are the *only*
  member has no one else to leave orphaned, so it doesn't block deletion — it is soft-deleted
  along with the account once the grace period lapses (below), the same as if they had deleted
  it directly. The request is also rejected if the user is the platform's sole remaining
  platform admin — `AddPlatformAdmin` itself requires being one already, so letting the last one
  delete their account would leave the platform with no way to ever add another, the same
  invariant `RemovePlatformAdmin` already protects when an admin removes a peer.
- **30-day recovery grace period**: signing back in (any successful `POST /auth/login`) within
  30 days of the deletion request clears `deleted_at` automatically — no separate "undelete"
  endpoint or confirmation step, the same way the account was in good standing before the
  request. 30 days is this project's own default (matching the rough order of magnitude of
  Google's and most SaaS's own "change your mind" windows); it is a product choice, not a
  figure mandated by any statute, and `main.go` wires it as a single constant so it can be
  revisited without a schema change.
- **After the grace period, a scheduled purge anonymizes, not hard-deletes**: `display_name`,
  `phone`, `avatar_url`, and `email` are overwritten with non-identifying placeholders,
  `firebase_uid` is cleared (so the Firebase identity is free to be reused by a brand-new
  account — signing in again after this point creates a fresh, unrelated user row rather than
  reactivating the old one), and `anonymized_at` is set. The row itself, and anything that
  references its id (memberships history, billing records, usage counters), is kept — this is
  what lets aggregate stats and billing/tax history survive a deletion request without holding
  onto the person's actual PII, and is the standard way erasure-rights law is satisfied
  alongside a legitimate retention need, not a loophole around it. At the same purge step, the
  membership/organization cleanup deferred from the request step finally happens: membership in
  organizations the user didn't own is removed (with that organization's usage counter
  decremented the same way an ordinary member removal is), organizations they solely owned are
  soft-deleted, and any platform-admin grant they held is dropped.
- **Financial/tax records are retained under their own rule, not this one.** Several
  jurisdictions in both regions mandate keeping transaction/invoice records for a fixed number
  of years regardless of a user's deletion request (the exact figure varies by jurisdiction and
  record type). This ADR does not set that number — `billing`'s own records are already keyed
  by `organization_id`/`subscription_id`, not by exposing the user's own now-anonymized PII, so
  no code change here is needed to keep them; a future ADR should pin the actual retention
  length once that's been confirmed with real legal guidance.
- No new permission is added for this: `DELETE /me` acts on the caller's own account only,
  gated by nothing but being authenticated (there's no scope to check a permission against —
  the account belongs to the caller, period).

## Consequences

- `organizations.Service` (which already owns `GetMyProfile`/`UpdateMyProfile`) gains
  `DeleteMyAccount` and the scheduled `PurgeExpiredDeletedAccounts`, following it rather than
  creating a new "accounts" module for one more cross-cutting action on the same `users` table.
- `organizations` needs a way to revoke every session on deletion, and `sessions` already
  depends on `organizations` (for `ProvisionDefaultOrganization`) — the reverse constructor
  dependency would be a genuine cycle, so this follows the same setter-injection pattern this
  codebase already uses for `billing` (`SetSubscriptionSeeder`/`SetUsageTracker`): a narrow
  `SessionRevoker` port, wired via `Service.SetSessionRevoker` in `cmd/api/main.go` after both
  services exist.
- The purge is a standalone command (`cmd/purgeaccounts`), not a goroutine ticker inside the API
  process — this repo has no existing scheduler/cron pattern to extend, and a one-shot CLI that
  something outside the app (a host's cron, a scheduled task, a CI pipeline) invokes periodically
  is simpler to reason about and to not run twice concurrently than an in-process ticker would
  be. Wiring an actual periodic trigger is a deployment concern outside this repo's visible
  scope and is left to whoever operates it.
- A short-lived (15-minute) access token issued just before a deletion request keeps working
  until it naturally expires — the same tradeoff this app already accepts for access tokens
  generally (ADR-0029), not something this feature needed to change.
- Mobile, when it adds the same flow, should read this ADR for the exact behavior (immediate
  soft-delete + full session revocation, 30-day login-reactivates window, anonymize-don't-purge
  after) rather than inventing its own.

## Alternatives considered

- **Hard-delete on request, no grace period** — rejected: irreversible by the time the user
  realizes it was a mistake, and (for anyone who owns an organization or has billing history)
  destroys records a retention obligation may require keeping anyway.
- **Hard-delete after the grace period, instead of anonymizing** — rejected: breaks referential
  integrity for everything that points at the user's id (old memberships, invites they sent,
  billing/usage history) and loses the aggregate-stats value entirely, for no benefit over
  anonymizing the same row in place.
- **A separate "please undelete me" endpoint/flow instead of reactivating on login** — rejected:
  more surface area for the same outcome; the user is already proving who they are by logging
  in, so there's nothing a separate confirmation step would add.
- **Different retention/grace-period rules per detected region** — rejected: this app has no
  reliable way to know a user's legal jurisdiction (billing country isn't residence), and
  building to the stricter common behavior everywhere is simpler and at least as protective as
  any per-region branching would be.
