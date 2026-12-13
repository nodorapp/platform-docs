# ADR-0031: Offline sync — scope, push, and pull protocol (refines ADR-0003)

**Status:** Accepted
**Date:** 2026-12-12

## Context

ADR-0003 fixed the sync protocol's shape in one sentence — incremental cursor for pull, a per-mutation idempotency key for push, conflicts flagged rather than silently overwritten — but left the endpoint shape and, more importantly, the entity scope open. "Everything a field crew could plausibly edit offline" is too vague to build against; narrowing it needed a real product decision, not an engineering guess.

## Decision

One generic endpoint pair, `POST /sync/push` and `GET /sync/pull`, rather than one pair per module. Scope: a whole project can be created entirely offline, with `projects`, `observations`, `documents` (metadata only), `checklists` (including filling/finishing items), and `minutes` as the five top-level aggregates supported — synced as one unit once connectivity returns. Explicitly out of scope: checklist *templates* (pre-existing reference content, never created offline), raw media/photo *bytes* (a document mutation creates metadata only; the actual upload still goes through the existing presigned-upload/confirm flow), and minute *signing* or point/participant edits beyond initial creation (these require a participant physically present, which by definition means connectivity).

Push applies a batch of `Mutation{ClientUUID, EntityType, IdempotencyKey, Payload}` strictly in client-submitted order (parents before children); each mutation's real server-assigned id is mapped back to its `ClientUUID` for the rest of that request, so a later mutation's payload can reference an earlier one by its client-side temporary id with no change to any module's own `Create*` signature. A failed mutation does not abort the batch — every mutation is attempted and reported individually; the session's overall status is `completed`/`partial`/`failed` depending on the mix. Idempotency is enforced by a new `sync_mutations` table (`UNIQUE(user_id, idempotency_key)`), kept separate from `sync_sessions.processed_uuids`, which stays an audit/bookkeeping record rather than the actual dedup mechanism.

Pull is powered by one shared Postgres sequence (`sync_seq`) feeding a `sync_seq` column on all five aggregate tables, bumped by trigger on insert/update — and, for `checklist_items`, also bumping the *parent* checklist's `sync_seq`, so a child-only item fill still surfaces on a per-aggregate pull. `GET /sync/pull` returns one ordered feed across all five tables, scoped to the caller's own active project memberships, ordered by `sync_seq`, with the page's own max value becoming the next cursor.

## Consequences

One generic pair instead of five keeps client integration simple (one push/pull contract, not five) at the cost of a less specialized payload shape per entity type. The chosen scope lets a field crew work a whole project offline for the realistic 15–30 day window (ADR-0003) without requiring connectivity for anything except the handful of inherently-connected actions (media upload, signing) called out above.

## Alternatives considered

- Per-module sync endpoints — rejected for needing five integration surfaces on the client instead of one, with no clear benefit since all five share the same cursor/idempotency mechanics.
- Narrower scope (field-capture entities only, no whole-project creation offline) — rejected directly by the user: a field crew genuinely needs to start a brand-new project with no connectivity at all, not only add content to a project already created online.
