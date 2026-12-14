# ADR-0035: Mobile offline sync engine (adapts the reference app's pipeline to ADR-0031's protocol)

**Status:** Accepted
**Date:** 2026-12-13

## Context

The reference app's sync pipeline (a local `sync_queue` table, per-entity dedup keeping the latest payload, triggered by pull-to-refresh, a sync icon, a periodic timer, network-restore with debounce, and after photo capture) is mature and already tested — but it targets a different backend contract than the one just built. It calls `POST /v2/sync`, gets back `202 + sync_uuid`, and polls `GET /v2/sync/:uuid` every 3s for up to 60s; photo binaries go through a separate batched multipart endpoint grouping uploads by project in batches of 20. The new backend's `POST /sync/push` (ADR-0031) responds synchronously — 200, with the full per-mutation result in the same response, confirmed directly in `internal/sync/http/handlers.go` — and media upload is a presigned-URL flow scoped per observation (`POST /observations/{id}/media` to request the URL, a direct PUT to Spaces, then `POST /media/{id}/confirm`), not a custom batch endpoint.

## Decision

Keep the reference app's local architecture as-is: the persistent `sync_queue` table, per-entity dedup, and the same trigger set. Keep the two-phase principle for photos (metadata record first, binary second). Remove the poll-until-done logic entirely: `ProcessSyncQueueUseCase` calls `POST /sync/push` once per flush and applies the synchronous per-mutation result directly from that same response — no `sync_uuid`, no polling loop. Binary upload changes from a custom batched multipart endpoint to a presigned-URL sequence per photo: request the upload URL, PUT the binary directly to Spaces, then confirm — still grouped and queued locally the same way, but each photo's upload is now three calls against the real storage backend instead of one batched call to the API server.

## Consequences

Preserves the hard-won shape of the reference pipeline (what triggers a sync, how failures are tracked locally) while matching the new backend's actual, simpler contract — a net reduction in client complexity: no poll loop, no 60-second timeout handling, no partial-batch-of-20 bookkeeping for photos. Cost: the reference app's `SyncSeedHelper` dev tool needs rewriting against the new contract rather than a straight port.

## Alternatives considered

- Reimplement the old polling-based protocol server-side to avoid touching the mobile pipeline — rejected; the new backend's synchronous design (ADR-0031) was already built, tested, and is simpler. Changing it to match old mobile code would be solving the wrong problem.
